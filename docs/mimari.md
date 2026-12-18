# Araç Muayene İstasyonu Yönetim Sistemi — Yazılım Mimarisi Dokümanı

| | |
|---|---|
| Sürüm | 0.1 (taslak) |
| Tarih | 18 Aralık 2026 |
| İlgili doküman | [Analiz](analiz.md) |

---

## İçindekiler

1. [Mimari hedefler ve kısıtlar](#1-mimari-hedefler-ve-kısıtlar)
2. [Genel bakış](#2-genel-bakış)
3. [Servis ayrıştırması](#3-servis-ayrıştırması-bounded-contextler)
4. [Ana akışlar](#4-ana-akışlar)
5. [Veri mimarisi](#5-veri-mimarisi)
6. [Entegrasyon desenleri](#6-entegrasyon-desenleri)
7. [Muayene durum makinesi](#7-muayene-durum-makinesi)
8. [Teknoloji önerileri](#8-teknoloji-önerileri)
9. [Güvenlik mimarisi](#9-güvenlik-mimarisi)
10. [Ölçeklenebilirlik ve dayanıklılık](#10-ölçeklenebilirlik-ve-dayanıklılık)
11. [Gözlemlenebilirlik ve operasyon](#11-gözlemlenebilirlik-ve-operasyon)
12. [Dağıtım ve ortamlar](#12-dağıtım-ve-ortamlar)
13. [Kapasite tahmini](#13-kapasite-tahmini)
14. [Mimari karar kayıtları (ADR) özeti](#14-mimari-karar-kayıtları-adr-özeti)
15. [Riskler, açık sorular ve faz eşleştirmesi](#15-riskler-açık-sorular-ve-faz-eşleştirmesi)

> **Not:** Bu doküman analiz dokümanındaki gereksinimlere dayanır. Mevzuata ilişkin her ifade analizdeki uyarıya tabidir ve bir mevzuat uzmanı tarafından **doğrulanmalıdır**. U-Net, e-Devlet, tescil ve borç sorgulama sistemlerinin teknik arayüz belgeleri elimizde değildir (analiz R2). Bu nedenle bu sistemlerle ilgili tüm arayüzler soyut tutulmuş, adaptör arkasına alınmıştır.

---

## 1. Mimari hedefler ve kısıtlar

### 1.1 Hedefler

| # | Hedef | Kaynak gereksinim | Mimari yanıt |
|---|---|---|---|
| H1 | İstasyon, merkez bağlantısı olmadan muayene yapabilmeli | GG-01, FG-13, R4 | Offline-first istasyon "edge" katmanı, yerel veritabanı, outbox ile eşitleme |
| H2 | Merkez hizmetleri %99,9 erişilebilir | GG-01 | Çok bölgeli (iki veri merkezi) dağıtım, yatay ölçekleme, sağlık denetimi |
| H3 | Hızlı yanıt: kabul < 2 sn, ölçüm ekrana < 1 sn, randevu sorgusu < 1 sn (p95) | GG-02 | Kabul ve ölçüm yolunun tamamen yerel çalışması; randevu için önbellek ve okuma replikaları |
| H4 | Yıl sonu 5–10 kat randevu yükü | GG-03, R5 | Bekleme odası (virtual waiting room), kapasite rezervasyonu için kısa kilit, otomatik ölçekleme |
| H5 | Muayene kayıtları değiştirilemez, 20 yıl saklanır | GG-04, GG-05 | Ek-yalnız (append-only) olay günlüğü + düzeltme kayıtları, WORM nesne deposu, katmanlı arşiv |
| H6 | Kurallar kod değişikliği olmadan güncellenebilmeli | GG-06, FG-15, R1 | Tarih geçerlilikli referans veri, kural motoru, yönetim arayüzü ve onay akışı |
| H7 | KVKK uyumu ve güçlü güvenlik | GG-07 | Kişisel verinin ayrı depoda tutulması, alan şifreleme, RBAC + istasyon kapsamı, MFA, mTLS |
| H8 | Cihaz, hat, U-Net ve kuyruk izlemesi; 2 iş günü arıza kuralı | GG-08 | OpenTelemetry tabanlı gözlemlenebilirlik, iş günü takvimli eskalasyon alarmları |
| H9 | Önceki işleticiden veri devri ve paralel çalışma | GG-09, R7 | Geçiş (migration) hattı, içe aktarma adaptörleri, çift yazım dönemi |
| H10 | Gürültülü ortamda, eldivenle kullanılabilir hat ekranları | GG-10 | Büyük dokunmatik hedefli hat terminali arayüzü, sesli/ışıklı geri bildirim, barkod/şase okuyucu |
| H11 | Cihaz üreticilerinden bağımsızlık | FG-05, R3 | Cihaz adaptör katmanı ve ortak ölçüm şeması |

### 1.2 Kısıtlar ve varsayımlar

| # | Kısıt / varsayım | Not |
|---|---|---|
| K1 | Barındırma Türkiye'deki veri merkezlerinde yapılacak | Kamu verisi ve KVKK nedeniyle varsayım. Analiz açık soru 4 ile **doğrulanmalı** |
| K2 | U-Net, e-Devlet, tescil, borç sorgulama arayüzleri bilinmiyor | Adaptör + sözleşme testi; şartname erken talep edilmeli (R2) |
| K3 | Cihaz markaları belirsiz | Açık soru 3. Adaptör katmanı her protokol için eklenti modeliyle genişler |
| K4 | Seyyar istasyonların bağlantısı zayıf / kesik | Tam çevrimdışı çalışma, sonradan eşitleme |
| K5 | Mevzuat sık değişiyor (son: RG 09.10.2026 / 33395) | Kurallar veri olarak yönetilir, sabit kod değil |
| K6 | Muhasebe/ERP kapsam dışı | Yalnızca entegrasyon olay/akış arayüzü sağlanır (açık soru 5) |
| K7 | Ücret muayene günündeki tarifeyle hesaplanır | Tarife servisi tarih parametresiyle sorgulanır |
| K8 | Yapay zekâ önerileri yalnızca öneri | FG-18, Faz 2+; karar her zaman teknisyende ve amir yardımcısında |

### 1.3 Mimari ilkeler

- **İstasyon tek yazar (single writer):** Bir muayene kaydının sahibi onu oluşturan istasyondur. Merkez bu kayıtları değiştirmez, yalnızca kopyalar ve türetir. Bu sayede eşitlemede çakışma pratikte ortadan kalkar.
- **Merkez referans verinin sahibidir:** Kusur tablosu, tarife, kapasite kuralları ve personel yetkileri merkezde yönetilir, sürümlü olarak istasyonlara dağıtılır.
- **Olay önce, durum sonra:** Muayene süreci olay günlüğü olarak kaydedilir. Ekranlardaki durum bu günlükten türetilir.
- **Dış sistemler adaptör arkasında:** Hiçbir iş servisi dış sistemin protokolünü bilmez.
- **Varsayılan olarak gizlilik:** Kişisel veri yalnızca gereken serviste, şifreli ve maskelenmiş olarak bulunur.

---

## 2. Genel bakış

Sistem üç katmandan oluşur:

1. **Merkez (veri merkezi / yerli bulut):** Randevu, referans veri yönetimi, dış entegrasyon ağ geçidi, raporlama, analitik, kimlik yönetimi, uzun süreli arşiv.
2. **İstasyon edge katmanı:** Her sabit istasyonda iki düğümlü küçük bir küme. Kabul, ödeme, muayene iş akışı, cihaz entegrasyonu, kural değerlendirmesi, rapor üretimi ve kamera eşleştirme yerelde çalışır.
3. **Seyyar istasyon:** Araç üzerinde tek düğümlü, sağlamlaştırılmış (rugged) edge. Bağlı olduğu sabit istasyonun kapsamında çalışır, LTE/uydu üzerinden fırsat buldukça eşitlenir.

### 2.1 C4 — Bağlam diyagramı

```mermaid
flowchart TB
  sahip["Araç sahibi / sürücü"]
  personel["İstasyon personeli<br/>kabul, teknisyen, amir yrd., amir"]
  yonetim["Bölge / merkez yönetimi"]
  denetci["Bakanlık denetçisi"]

  sistem["Araç Muayene İstasyonu<br/>Yönetim Sistemi"]

  unet["U-Net<br/>Bakanlık otomasyonu"]
  edevlet["e-Devlet"]
  tescil["Tescil / araç bilgi sistemi"]
  borc["Borç sorgulama"]
  odeme["Ödeme kuruluşları<br/>POS, sanal POS"]
  efatura["e-Fatura / e-Arşiv entegratörü"]
  bildirim["SMS / e-posta / push sağlayıcıları"]
  cihaz["Muayene cihazları"]
  kamera["Kamera / NVR / ANPR"]
  takip["Araç takip sistemi<br/>seyyar"]
  erp["Muhasebe / ERP"]

  sahip -->|"randevu, ödeme, durum, rapor"| sistem
  personel -->|"kabul, muayene, onay"| sistem
  yonetim -->|"kural, tarife, pano"| sistem
  denetci -->|"salt-okunur erişim"| sistem

  sistem -->|"muayene sonuçları"| unet
  sistem <-->|"randevu, e-rapor"| edevlet
  sistem -->|"araç / ruhsat sorgusu"| tescil
  sistem -->|"borç sorgusu"| borc
  sistem <-->|"tahsilat, iade"| odeme
  sistem -->|"fatura"| efatura
  sistem -->|"bildirim"| bildirim
  cihaz -->|"ölçüm"| sistem
  kamera -->|"görüntü, plaka"| sistem
  takip -->|"konum"| unet
  sistem -->|"gelir, tahsilat kayıtları"| erp
```

> Araç takip sisteminin Bakanlığa doğrudan mı yoksa bu sistem üzerinden mi veri ileteceği **doğrulanmalı**. Diyagram doğrudan iletimi varsayar; sistem konumu yalnızca izleme amacıyla okur.

### 2.2 C4 — Konteyner diyagramı

```mermaid
flowchart TB
  subgraph KANAL["Kanallar"]
    web["Web uygulaması<br/>React SPA"]
    mobil["Mobil uygulama"]
    cagri["Çağrı merkezi arayüzü"]
  end

  subgraph MERKEZ["Merkez - Türkiye veri merkezi, iki bölge"]
    waf["WAF + CDN + Bekleme odası"]
    apigw["API Ağ Geçidi"]
    idp["Kimlik Yönetimi<br/>Keycloak"]
    randevu["Randevu Servisi"]
    refveri["Kusur ve Kural Motoru<br/>referans veri yönetimi"]
    tarife["Ödeme ve Tarife<br/>merkez bileşeni"]
    belge["Raporlama / Belge<br/>merkez arşivi"]
    entgw["Dış Entegrasyon Ağ Geçidi"]
    bildirimS["Bildirim Servisi"]
    personelS["Personel ve Yetki"]
    analitik["Analitik / Pano"]
    denetim["Denetim İzi"]
    esit["Eşitleme Merkezi"]
    kafka[("Kafka olay omurgası")]
    pg[("PostgreSQL kümeleri")]
    redis[("Redis önbellek")]
    s3[("Nesne deposu<br/>S3 uyumlu, WORM")]
    olap[("ClickHouse")]
  end

  subgraph EDGE["İstasyon edge kümesi - 2 düğüm, k3s"]
    kabul["Kabul ve Sıra"]
    odemeE["Ödeme - edge"]
    muayene["Muayene İş Akışı"]
    cihazE["Cihaz Entegrasyonu<br/>adaptörler"]
    kuralE["Kural Motoru - edge kopya"]
    raporE["Rapor üretimi - edge"]
    kameraE["Kamera / ANPR"]
    esitA["Eşitleme Ajanı + Outbox"]
    pgE[("Yerel PostgreSQL")]
    minioE[("Yerel nesne deposu")]
    hatUI["Hat terminalleri / tabletler"]
    salon["Bekleme salonu ekranı"]
  end

  subgraph SAHA["Saha donanımı"]
    cihazlar["Fren, süspansiyon, far,<br/>ön düzen, gürültü, emisyon"]
    nvr["NVR + ANPR kameralar"]
    pos["Fiziksel POS"]
  end

  web --> waf
  mobil --> waf
  cagri --> apigw
  waf --> apigw
  apigw --> randevu
  apigw --> belge
  apigw --> idp
  randevu --> redis
  randevu --> pg
  randevu --> kafka
  refveri --> pg
  personelS --> pg
  entgw --> kafka
  bildirimS --> kafka
  kafka --> analitik
  analitik --> olap
  belge --> s3
  denetim --> s3
  esit --> kafka

  esitA <-->|"mTLS, gRPC akışı"| esit
  hatUI --> muayene
  salon --> kabul
  kabul --> pgE
  muayene --> pgE
  muayene --> kuralE
  cihazE --> muayene
  raporE --> minioE
  kameraE --> muayene
  odemeE --> pgE
  esitA --> pgE
  cihazlar --> cihazE
  nvr --> kameraE
  pos --> odemeE
```

### 2.3 Edge ve seyyar dağıtım modeli

| Özellik | Sabit istasyon edge | Seyyar istasyon edge |
|---|---|---|
| Donanım | 2 endüstriyel sunucu (aktif-aktif), UPS, yerel anahtar | 1 sağlamlaştırılmış sunucu + yedek disk (RAID1), araç güç kaynağı + UPS |
| Bağlantı | Birincil fiber + yedek LTE/5G | LTE/5G, gerekirse uydu |
| Veri | Yerel PostgreSQL (akış replikasyonlu), yerel nesne deposu | Yerel PostgreSQL, yerel disk |
| Çevrimdışı süre hedefi | 7 gün tam çalışma | 30 gün tam çalışma (çalışma programı süresince) |
| Referans veri | Sürümlü kopya, ileri tarihli sürümler önceden indirilir | Aynı; sefer öncesi zorunlu eşitleme |
| Belge numarası | Merkezden ayrılan numara blokları | Aynı, daha büyük blok |
| Kamera | İstasyon NVR'ı, 6 ay saklama | Araç üstü NVR, eşitlemede klip aktarımı |

**Offline-first kuralları**

- Kabul, ödeme (nakit ve fiziksel POS), muayene, ölçüm, kusur, onay, PDF rapor ve kamera eşleştirme merkez olmadan tamamlanır.
- Merkeze bağlı işlemler (U-Net gönderimi, e-Devlet belgesi, e-Fatura, tescil sorgusu, SMS) yerel outbox'a yazılır ve bağlantı gelince sırayla iletilir.
- Tescil/borç sorgusu yapılamıyorsa: istasyon önbelleğindeki araç bilgisiyle devam etme veya bekletme **yapılandırılabilir politika** olarak yönetilir. Hangisinin mevzuata uygun olduğu **doğrulanmalı**.
- Randevular: her gece ve gün içinde periyodik olarak o istasyonun 7 günlük randevu listesi edge'e indirilir. Bağlantı yokken gelen araç, randevu listesine göre veya randevusuz kabul kuralıyla işlenir.
- Kimlikler (UUIDv7) edge'de üretilir, merkezde çakışmaz.

---

## 3. Servis ayrıştırması (bounded context'ler)

### 3.1 Sorumluluk, veri ve konum

| # | Bağlam | Sorumluluk | Sahip olduğu veri | Konum |
|---|---|---|---|---|
| 1 | **Randevu** | Kapasite hesaplama, randevu alma/değiştirme/iptal, kanal yönetimi (web, mobil, çağrı merkezi, e-Devlet), sahte site uyarıları | Randevu, kapasite takvimi, zaman dilimi, kanal kaydı | Merkez (edge'de salt-okunur günlük kopya) |
| 2 | **Kabul ve Sıra** | Araç gelişi, ANPR eşleştirme, ruhsat/tescil doğrulama tetikleme, sıra numarası, hat ataması, kapanış öncesi 30 dk kuralı, bekleme salonu ekranı | Ziyaret (geliş), sıra numarası, hat ataması | Edge |
| 3 | **Ödeme ve Tarife** | Muayene günündeki tarifeyle ücret hesabı, tekrar muayene muafiyeti, tahsilat, iade, fatura talebi, gün sonu kapanış | Ödeme, iade, kasa kapanışı; tarife sürümleri (merkez) | Tarife yönetimi merkez, tahsilat edge |
| 4 | **Muayene İş Akışı** | Muayene durum makinesi, kontrol listesi, adım zaman damgaları, teknisyen/amir yardımcısı atamaları, onay, düzeltme akışı | Muayene olay günlüğü, adım kayıtları, kusur kayıtları, onaylar, düzeltme kayıtları | Edge (merkezde salt-okunur kopya) |
| 5 | **Cihaz Entegrasyonu** | Üretici protokol adaptörleri, ortak ölçüm şemasına dönüştürme, ham verinin değiştirilemez saklanması, cihaz sağlık ve kalibrasyon durumu | Ölçüm (normalize + ham), cihaz kaydı, kalibrasyon kaydı | Edge |
| 6 | **Kusur ve Kural Motoru** | Tarih geçerlilikli kusur tablosu, araç sınıfına göre kusur filtreleme, sonuç önerisi, ölçüm eşikleri, periyot ve süre kuralları, kapasite kuralları | Kusur tablosu sürümleri, kural setleri, eşikler | Yönetim merkez, değerlendirme edge |
| 7 | **Raporlama / Belge** | Muayene raporu PDF, elektronik belge, belge numarası, izinli alan filtresi, arşiv | Rapor meta verisi, PDF nesnesi, belge numara blokları | Üretim edge, arşiv merkez |
| 8 | **Dış Entegrasyon Ağ Geçidi** | U-Net, e-Devlet, tescil, borç, e-Fatura/e-Arşiv, ödeme kuruluşu adaptörleri; yeniden deneme, DLQ, durum takibi | Gönderim kayıtları, dış yanıtlar, adaptör yapılandırması | Merkez |
| 9 | **Bildirim** | SMS/e-posta/push şablonları, hatırlatmalar, iptal/değişiklik, sonuç bildirimi, izin (opt-in) yönetimi | Bildirim şablonları, gönderim kayıtları, iletişim tercihleri | Merkez |
| 10 | **Personel ve Yetki** | Personel, rol, istasyon ataması, vardiya, sertifika/ehliyet/eğitim geçerliliği, yetki otomatik kapanması, 8 teknisyen kuralı | Personel, sertifika, eğitim, vardiya, rol atamaları | Merkez (edge'de imzalı yetki kopyası) |
| 11 | **Kamera / ANPR** | Plaka tanıma olayları, NVR zaman aralığı ile muayene eşleştirme, klip dışa aktarımı, 6 ay saklama | Kamera eşleştirme indeksi, ANPR okumaları, klip referansları | Edge (görüntü NVR'da) |
| 12 | **Analitik / Pano** | Doluluk, bekleme süresi, ret oranları, hat verimi, bölge karşılaştırmaları | Türetilmiş olgu tabloları (kişisel veri içermez) | Merkez |
| 13 | **Denetim İzi** | Tüm yönetici ve kritik iş işlemlerinin hash zincirli kaydı, denetçi erişimi | Denetim kayıtları, günlük zincir kökleri | Edge + merkez |

> Kişisel veri (araç sahibi kimliği, iletişim bilgisi) ayrı bir **Kişi Kasası** (PII vault) bileşeninde tutulur. Diğer bağlamlar yalnızca anlamsız bir kişi belirteci (token) taşır. Bkz. [5.6](#56-kvkk-ve-20-yıl-saklama).

### 3.2 API'ler ve olaylar

Olay adları `bağlam.varlık.olay` biçimindedir. Tüm olaylar ortak zarf (envelope) taşır: `olay_id`, `olay_tipi`, `surum`, `kaynak_istasyon`, `olusma_zamani`, `korelasyon_id`, `idempotency_anahtari`.

| Bağlam | Sunduğu API'ler (özet) | Yayımladığı olaylar | Dinlediği olaylar |
|---|---|---|---|
| Randevu | `GET /musaitlik`, `POST /randevular`, `PATCH /randevular/{id}`, `DELETE /randevular/{id}`, `GET /randevular?plaka=` | `randevu.olusturuldu`, `randevu.degistirildi`, `randevu.iptal_edildi`, `randevu.gelmedi` | `kabul.arac_geldi`, `kural.kapasite_degisti`, `istasyon.hat_durumu_degisti` |
| Kabul ve Sıra | `POST /kabul`, `GET /sira`, `POST /sira/{id}/hat-atama`, salon ekranı için WebSocket | `kabul.arac_geldi`, `kabul.tamamlandi`, `kabul.hatta_atandi`, `kabul.iptal_edildi` | `randevu.*` (yerel kopya), `kamera.plaka_okundu`, `odeme.tamamlandi` |
| Ödeme ve Tarife | `POST /ucret-hesapla`, `POST /odemeler`, `POST /iadeler`, `POST /kasa/kapanis`, `GET /tarifeler?tarih=` | `odeme.tamamlandi`, `odeme.iade_edildi`, `odeme.fatura_istendi`, `tarife.surum_yayimlandi` | `kabul.tamamlandi`, `muayene.tekrar_hakki_dogdu`, `entegrasyon.fatura_sonuclandi` |
| Muayene İş Akışı | `POST /muayeneler`, `POST /muayeneler/{id}/adimlar`, `POST /muayeneler/{id}/kusurlar`, `POST /muayeneler/{id}/degerlendir`, `POST /muayeneler/{id}/onay`, `POST /muayeneler/{id}/duzeltme` | `muayene.basladi`, `muayene.adim_tamamlandi`, `muayene.kusur_eklendi`, `muayene.degerlendirildi`, `muayene.onaylandi`, `muayene.reddedildi`, `muayene.duzeltildi`, `muayene.tekrar_hakki_dogdu` | `cihaz.olcum_alindi`, `kabul.hatta_atandi`, `personel.yetki_degisti`, `kural.surum_yayimlandi` |
| Cihaz Entegrasyonu | Adaptör eklenti arayüzü, `GET /cihazlar/{id}/durum`, `POST /olcum-oturumu`, elle giriş için `POST /olcumler/elle` (yetkili + gerekçeli) | `cihaz.olcum_alindi`, `cihaz.elle_giris_yapildi`, `cihaz.arizalandi`, `cihaz.kalibrasyon_suresi_doluyor` | `muayene.basladi`, `kabul.hatta_atandi` |
| Kusur ve Kural Motoru | `GET /kusurlar?sinif=&tarih=`, `POST /degerlendir`, `GET /kurallar/{anahtar}?tarih=`, yönetim API'si (taslak, onay, yayım) | `kural.surum_yayimlandi`, `kural.kapasite_degisti` | - |
| Raporlama / Belge | `POST /raporlar`, `GET /raporlar/{belgeNo}`, `GET /raporlar/{belgeNo}/pdf`, belge doğrulama (QR) | `rapor.olusturuldu`, `rapor.e_belge_iletildi` | `muayene.onaylandi`, `muayene.reddedildi`, `muayene.duzeltildi` |
| Dış Entegrasyon Ağ Geçidi | İç API: `POST /dis/tescil-sorgu`, `POST /dis/borc-sorgu`; dış adaptörler | `entegrasyon.unet_iletildi`, `entegrasyon.unet_basarisiz`, `entegrasyon.fatura_sonuclandi`, `entegrasyon.dlq_eklendi` | `rapor.olusturuldu`, `muayene.duzeltildi`, `odeme.fatura_istendi`, `randevu.*` (e-Devlet senkronu) |
| Bildirim | `POST /bildirimler`, tercih yönetimi | `bildirim.gonderildi`, `bildirim.basarisiz` | `randevu.*`, `muayene.onaylandi`, `muayene.reddedildi`, `rapor.olusturuldu` |
| Personel ve Yetki | `GET /personel/{id}/yetkiler`, `POST /sertifikalar`, vardiya API'si | `personel.yetki_degisti`, `personel.sertifika_suresi_doldu` | - |
| Kamera / ANPR | `GET /kayitlar?muayene=`, `POST /klipler/disa-aktar` | `kamera.plaka_okundu`, `kamera.klip_eslestirildi`, `kamera.nvr_arizalandi` | `muayene.basladi`, `muayene.adim_tamamlandi`, `muayene.onaylandi` |
| Analitik / Pano | `GET /pano/*` (salt-okunur) | - | Tüm iş olayları (kişisel veri ayıklanmış akış) |
| Denetim İzi | `GET /denetim?varlik=&kullanici=`, `GET /denetim/zincir-dogrula` | `denetim.zincir_koku_imzalandi` | Tüm servislerden denetim kayıtları |

### 3.3 Cihaz adaptör katmanı ve ortak ölçüm şeması

```mermaid
flowchart LR
  subgraph CIHAZLAR["Cihazlar"]
    f1["Fren test cihazı<br/>üretici A"]
    f2["Far ayar cihazı<br/>üretici B"]
    f3["Süspansiyon / ön düzen<br/>üretici C"]
    f4["Emisyon / gürültü"]
  end
  subgraph ADAPTOR["Adaptör katmanı - edge"]
    a1["Seri / RS-232 adaptörü"]
    a2["TCP soket adaptörü"]
    a3["Dosya bırakma adaptörü"]
    a4["OPC UA / Modbus adaptörü"]
    norm["Normalizasyon<br/>birim, ölçek, zaman"]
    ham[("Ham veri deposu<br/>değiştirilemez")]
  end
  ortak["Ortak ölçüm şeması"]
  muay["Muayene İş Akışı"]

  f1 --> a1
  f2 --> a2
  f3 --> a4
  f4 --> a3
  a1 --> norm
  a2 --> norm
  a3 --> norm
  a4 --> norm
  a1 --> ham
  a2 --> ham
  a3 --> ham
  a4 --> ham
  norm --> ortak --> muay
```

Ortak ölçüm şeması (özet):

| Alan | Açıklama |
|---|---|
| `olcum_id` | UUIDv7, edge'de üretilir |
| `muayene_id`, `adim_kodu` | Ölçümün bağlı olduğu muayene ve adım |
| `cihaz_id`, `cihaz_seri_no`, `kalibrasyon_gecerlilik` | Cihaz kimliği ve ölçüm anındaki kalibrasyon durumu |
| `olcum_tipi` | `FREN_KUVVETI`, `FREN_DENGESIZLIK`, `FAR_SAPMA`, `YANAL_KAYMA`, `SUSPANSIYON_VERIM`, `GURULTU_DB`, `EMISYON_*` vb. |
| `eksen` / `konum` | Aks, sol/sağ, ön/arka |
| `deger`, `birim` | Normalize edilmiş değer ve SI birimi |
| `olcum_zamani` | Cihaz saati + edge saati (saat kayması tespiti için ikisi birlikte) |
| `kaynak` | `CIHAZ` veya `ELLE` (elle girişte kullanıcı + gerekçe zorunlu, FG-05) |
| `ham_veri_ref`, `ham_veri_hash` | Ham çıktının nesne deposundaki yeri ve SHA-256 özeti |

Yeni bir cihaz modeli eklemek yalnızca yeni bir adaptör eklentisi ve eşleme yapılandırması gerektirir. Adaptörler, kaydedilmiş cihaz çıktılarıyla çalışan bir **cihaz simülatörü** üzerinden test edilir.

---

## 4. Ana akışlar

### 4.1 (a) Randevu alma

```mermaid
sequenceDiagram
  autonumber
  actor S as Araç sahibi
  participant W as Web / Mobil
  participant BO as Bekleme odası
  participant GW as API Ağ Geçidi
  participant R as Randevu Servisi
  participant C as Redis önbellek
  participant K as Kural Motoru
  participant E as Dış Entegrasyon AG
  participant T as Tescil / Borç
  participant B as Bildirim

  S->>W: Plaka, ruhsat seri no, il, istasyon
  W->>BO: İstek
  alt Yoğunluk eşiği aşıldı
    BO-->>W: Sıra bileti ve tahmini bekleme
    W->>BO: Sıra geldiğinde yeniden dener
  end
  BO->>GW: İmzalı geçiş belirteci ile ilerler
  GW->>R: Araç doğrulama isteği
  R->>E: Tescil ve borç sorgusu
  E->>T: Adaptör çağrısı
  T-->>E: Araç sınıfı, tescil durumu, borç durumu
  E-->>R: Normalize yanıt
  R->>K: Muayene türü ve süre kuralı
  K-->>R: Tür, araç sınıfı süresi
  W->>GW: Müsaitlik sorgusu
  GW->>R: GET musaitlik
  R->>C: Önbellekten slot listesi
  C-->>R: Slotlar
  R-->>W: Uygun zaman dilimleri
  S->>W: Slot seçimi
  W->>GW: POST randevular, idempotency anahtarı ile
  GW->>R: Randevu oluştur
  R->>R: Slot için kısa süreli kilit ve kapasite düşümü
  R-->>W: Randevu numarası
  R-)B: randevu.olusturuldu
  B-)S: SMS / e-posta onayı ve resmi kanal uyarısı
```

Notlar:
- Borç durumunun randevuyu engelleyip engellemeyeceği kural motorunda bir politika anahtarıdır. Kapsam **doğrulanmalı** (analiz 5.1, 9).
- Tescil/borç sorgu sonuçları kısa süreli önbelleğe alınır (ör. 15 dk), dış sistemlere yük azaltılır.

### 4.2 (b) Kabul ve ödeme

```mermaid
sequenceDiagram
  autonumber
  participant CAM as ANPR kamera
  participant KAM as Kamera / ANPR servisi
  participant KG as Kabul görevlisi
  participant KB as Kabul ve Sıra
  participant RK as Yerel randevu kopyası
  participant ES as Eşitleme Ajanı
  participant O as Ödeme - edge
  participant TR as Tarife - edge kopya
  participant POS as Fiziksel POS
  participant OB as Outbox

  CAM->>KAM: Plaka görüntüsü
  KAM->>KB: kamera.plaka_okundu
  KB->>RK: Plaka ile bugünkü randevuyu bul
  RK-->>KB: Randevu ve araç bilgisi
  KG->>KB: Ruhsat bilgisini doğrula
  alt Merkez bağlantısı var
    KB->>ES: Tescil sorgusu isteği
    ES-->>KB: Güncel tescil bilgisi
  else Bağlantı yok
    KB->>KB: Önbellekteki araç bilgisi ve yapılandırılmış politika
    KB->>OB: Sonradan doğrulama görevi
  end
  KB->>KB: Ziyaret kaydı ve sıra numarası
  KB->>O: Ücret hesapla, muayene türü ve bugünün tarihi
  O->>TR: Bugün yürürlükteki tarife sürümü
  TR-->>O: Tutar ve tarife sürüm no
  alt Muayene tekrarı ve süre içinde
    O->>O: Ücretsiz, muafiyet gerekçesi kaydı
  else Normal muayene
    KG->>POS: Tahsilat başlat
    POS-->>O: Onay kodu
  end
  O->>O: Ödeme kaydı, tarife sürümü ile
  O->>OB: odeme.fatura_istendi
  O-->>KB: odeme.tamamlandi
  KB->>KB: Hat ataması
  KB-->>KG: Sıra fişi ve hat bilgisi
```

### 4.3 (c) Hatta muayene, ölçüm, kusur, amir onayı, rapor ve U-Net

```mermaid
sequenceDiagram
  autonumber
  actor TK as Teknisyen
  actor AY as Amir yardımcısı
  participant HT as Hat terminali
  participant M as Muayene İş Akışı
  participant P as Yetki kopyası
  participant CA as Cihaz adaptörü
  participant KM as Kural Motoru - edge
  participant KAM as Kamera servisi
  participant RP as Rapor - edge
  participant OB as Outbox - edge
  participant SY as Eşitleme Merkezi
  participant GW as Dış Entegrasyon AG
  participant U as U-Net

  TK->>HT: Giriş, MFA ve hat seçimi
  HT->>P: Sertifika ve yetki geçerli mi
  P-->>HT: Geçerli
  TK->>HT: Şase no okut
  HT->>M: Muayene başlat
  M->>KAM: Zaman aralığı başlangıcı
  M->>KM: Araç sınıfına göre kontrol listesi ve kusur listesi
  KM-->>M: Liste, tablo sürüm no
  loop Her cihaz adımı
    M->>CA: Ölçüm oturumu aç
    CA-->>M: cihaz.olcum_alindi, normalize değer ve ham veri hash
    M-->>HT: Değer ekranda, 1 sn altı
  end
  TK->>HT: Görsel kontroller ve kusur kodları, fotoğraf
  HT->>M: muayene.kusur_eklendi
  M->>KM: Değerlendir, ölçümler ve kusurlar
  KM-->>M: Önerilen sonuç ve gerekçe
  M-->>HT: muayene.degerlendirildi
  AY->>HT: İnceleme
  alt Amir yardımcısı onaylar
    AY->>M: Onay, MFA ile imzalı
    M->>KAM: Zaman aralığı bitişi ve eşleştirme
    M->>RP: Rapor üret
    RP->>RP: Belge no bloktan, izinli alan filtresi, PDF
    RP->>OB: rapor.olusturuldu ve U-Net gönderim görevi
  else Yeniden kontrol ister
    AY->>M: Gerekçeli iade
    M-->>HT: Muayene hatta geri döner
  end
  alt Merkez bağlantısı var
    OB->>SY: Olay toplu gönderimi
    SY->>GW: Kafka üzerinden iletim
    GW->>U: Muayene sonucu, idempotency anahtarı ile
    U-->>GW: Alındı
    GW-)SY: entegrasyon.unet_iletildi
    SY-)OB: Durum güncellemesi
  else Bağlantı kesik
    OB->>OB: Kuyrukta bekler, alarm sayacı başlar
    Note over OB,SY: Bağlantı gelince sırayla, aynı anahtarlarla iletilir
    OB->>SY: Biriken olaylar
    SY->>GW: İletim
    GW->>U: Gönderim
    U-->>GW: Alındı
  end
```

> U-Net'in gerçek zamanlı aktarımı hangi aşamada (onay anında, rapor sonrası) beklediği ve kesinti durumunda tolerans süresi **doğrulanmalı**. Mimari her iki durumu da destekler.

### 4.4 (d) Muayene tekrarı

```mermaid
sequenceDiagram
  autonumber
  participant KB as Kabul ve Sıra
  participant M as Muayene İş Akışı
  participant SY as Eşitleme Merkezi
  participant KM as Kural Motoru
  participant O as Ödeme
  actor TK as Teknisyen

  KB->>M: Plaka ile önceki ret muayenesini bul
  alt Önceki muayene bu istasyonda
    M-->>KB: Önceki muayene yerelde
  else Aynı ildeki başka istasyonda
    M->>SY: Merkez kopyasından getir
    SY-->>M: Önceki muayene özeti ve kusurlar
  end
  M->>KM: Tekrar uygunluğu, süre ve istasyon kuralı
  KM-->>M: Uygun, kalan gün
  M-->>KB: Tekrar hakkı geçerli
  KB->>O: Ücret hesapla, tür tekrar
  O-->>KB: Ücretsiz veya kurala göre ücret
  KB->>M: Tekrar muayenesi başlat, önceki muayene bağlantısı ile
  M-->>TK: Yalnızca ilgili kusur ve adımlardan oluşan kontrol listesi
  TK->>M: Sonuçlar
  M->>M: Değerlendirme, onay, rapor, U-Net akışı 4.3 ile aynı
```

Bağlantı yoksa ve önceki muayene başka istasyondaysa: edge, gece eşitlemesiyle **aynı ildeki** istasyonların son 1 aylık ret özetlerini önceden indirir (kişisel veri içermeyen plaka belirteci + kusur kodları). Böylece tekrar muayenesi çevrimdışıyken de başlatılabilir.

### 4.5 (e) Seyyar istasyon eşitleme

```mermaid
sequenceDiagram
  autonumber
  participant SE as Seyyar edge
  participant SA as Eşitleme Ajanı
  participant SM as Eşitleme Merkezi
  participant RV as Referans veri
  participant BN as Belge numarası
  participant KF as Kafka
  participant OS as Nesne deposu

  Note over SE,SM: Sefer öncesi zorunlu eşitleme
  SA->>SM: Bağlan, mTLS, cihaz sertifikası
  SM->>RV: Kusur tablosu, tarife, kural, yetki sürümleri
  RV-->>SA: Eksik sürümler ve ileri tarihli sürümler
  SA->>BN: Belge numara bloğu iste
  BN-->>SA: Blok
  SA->>SM: Çalışma programındaki randevular
  SM-->>SA: Randevu listesi
  Note over SE: Sahada çevrimdışı çalışma
  SE->>SE: Muayeneler yerel olay günlüğüne ve outbox'a
  Note over SA,SM: Bağlantı bulununca
  SA->>SM: Son onaylanan sıra no ile devam isteği
  SM-->>SA: Merkezin bildiği son sıra no
  loop Paket paket
    SA->>SM: Olay paketi, sıra no ve hash
    SM->>KF: Idempotent yazım
    SM-->>SA: Paket onayı
  end
  SA->>OS: Fotoğraf, PDF, ham ölçüm, muayene klipleri
  OS-->>SA: Hash doğrulandı
  SM-->>SA: Güncel referans veri farkları
  SA->>SA: Onaylı olayları yerelde eşitlendi olarak işaretle
```

Çakışma kuralları:

| Durum | Çözüm |
|---|---|
| Aynı muayene iki kez gönderildi | `olay_id` ve sıra no ile idempotent kabul, ikinci kopya yok sayılır |
| Randevu merkezde iptal edildi, araç sahada muayene oldu | Muayene geçerli kalır; randevu `iptal-sonrası-hizmet` olarak işaretlenir |
| Sahada kullanılan tarife, merkezde geriye dönük düzeltildi | Muayene kendi tarife sürüm no'sunu taşır; fark bir mali düzeltme kaydıyla ele alınır |
| Personel sertifikası çevrimdışıyken doldu | Edge, imzalı yetki kopyasındaki bitiş tarihini yerel saatle denetler; dolan yetki çevrimdışıyken de kapanır (FG-14) |
| Edge saati kaydı | NTP + GPS zaman kaynağı; olaylarda hem cihaz hem edge saati; kayma eşiği aşılınca alarm |

---

## 5. Veri mimarisi

### 5.1 Ana varlıklar (ER diyagramı)

```mermaid
erDiagram
  ARAC_SAHIBI_TOKEN ||--o{ ARAC : "sahibidir"
  ARAC ||--o{ RANDEVU : "için alınır"
  ARAC ||--o{ MUAYENE : "muayene edilir"
  ISTASYON ||--o{ HAT : "içerir"
  HAT ||--o{ CIHAZ : "barındırır"
  ISTASYON ||--o{ RANDEVU : "ait"
  RANDEVU |o--o| MUAYENE : "karşılanır"
  MUAYENE ||--o{ MUAYENE_OLAYI : "olay günlüğü"
  MUAYENE ||--o{ OLCUM : "içerir"
  MUAYENE ||--o{ KUSUR_KAYDI : "içerir"
  MUAYENE ||--o{ DUZELTME_KAYDI : "düzeltilir"
  MUAYENE |o--o| MUAYENE : "tekrarıdır"
  MUAYENE ||--o| RAPOR : "üretir"
  MUAYENE ||--o{ ODEME : "ödenir"
  MUAYENE ||--o{ KAMERA_KAYDI : "eşleşir"
  RAPOR ||--o{ UNET_GONDERIM : "iletilir"
  CIHAZ ||--o{ OLCUM : "ölçer"
  CIHAZ ||--o{ KALIBRASYON : "kalibre edilir"
  KUSUR_TANIMI ||--o{ KUSUR_KAYDI : "kodu"
  KUSUR_TABLOSU_SURUMU ||--o{ KUSUR_TANIMI : "içerir"
  TARIFE_SURUMU ||--o{ ODEME : "uygulanır"
  ODEME ||--o| FATURA : "faturalanır"
  PERSONEL ||--o{ MUAYENE : "yapar veya onaylar"
  PERSONEL ||--o{ SERTIFIKA : "sahiptir"
  ISTASYON ||--o{ PERSONEL : "atanır"

  ARAC_SAHIBI_TOKEN {
    uuid kisi_token PK
    string kasa_ref "PII kasasında şifreli kayıt"
  }
  ARAC {
    uuid arac_id PK
    string plaka
    string sase_no UK
    string arac_sinifi
    date tescil_tarihi
    date sonraki_muayene_tarihi
  }
  RANDEVU {
    uuid randevu_id PK
    uuid arac_id FK
    uuid istasyon_id FK
    timestamp slot_baslangic
    string kanal
    string durum
  }
  ISTASYON {
    uuid istasyon_id PK
    string tip "sabit, seyyar, traktör, motosiklet"
    string il
  }
  HAT {
    uuid hat_id PK
    uuid istasyon_id FK
    string hat_tipi
  }
  CIHAZ {
    uuid cihaz_id PK
    uuid hat_id FK
    string tur
    string seri_no
    string durum
  }
  KALIBRASYON {
    uuid kalibrasyon_id PK
    uuid cihaz_id FK
    date gecerlilik_bitis
  }
  MUAYENE {
    uuid muayene_id PK
    uuid arac_id FK
    uuid istasyon_id FK
    uuid hat_id FK
    string tur "periyodik, tekrar, özel"
    uuid onceki_muayene_id FK
    string durum
    string sonuc
    int beyan_km
    timestamp baslangic
    timestamp bitis
  }
  MUAYENE_OLAYI {
    uuid olay_id PK
    uuid muayene_id FK
    bigint sira_no
    string olay_tipi
    json yuk
    string onceki_hash
    string hash
    uuid personel_id
    timestamp zaman
  }
  OLCUM {
    uuid olcum_id PK
    uuid muayene_id FK
    uuid cihaz_id FK
    string olcum_tipi
    decimal deger
    string birim
    string kaynak "CIHAZ veya ELLE"
    string ham_veri_hash
  }
  KUSUR_KAYDI {
    uuid kusur_kayit_id PK
    uuid muayene_id FK
    string kusur_kodu FK
    int tablo_surumu
    string derece
    string not_metni
    string fotograf_ref
  }
  KUSUR_TANIMI {
    string kusur_kodu PK
    int tablo_surumu PK
    string derece
    string arac_siniflari
    date gecerlilik_baslangic
    date gecerlilik_bitis
  }
  KUSUR_TABLOSU_SURUMU {
    int tablo_surumu PK
    date yururluk_baslangic
    date yururluk_bitis
    string onay_durumu
  }
  DUZELTME_KAYDI {
    uuid duzeltme_id PK
    uuid muayene_id FK
    string alan
    string eski_deger
    string yeni_deger
    string gerekce
    uuid personel_id
    timestamp zaman
  }
  RAPOR {
    string belge_no PK
    uuid muayene_id FK
    string pdf_ref
    string pdf_hash
    string e_belge_durumu
  }
  UNET_GONDERIM {
    uuid gonderim_id PK
    string belge_no FK
    string idempotency_anahtari UK
    string durum
    int deneme_sayisi
    timestamp son_deneme
  }
  ODEME {
    uuid odeme_id PK
    uuid muayene_id FK
    int tarife_surumu FK
    decimal tutar
    string yontem
    string durum
  }
  TARIFE_SURUMU {
    int tarife_surumu PK
    date yururluk_baslangic
    date yururluk_bitis
  }
  FATURA {
    string fatura_no PK
    uuid odeme_id FK
    string tur "e-Fatura veya e-Arşiv"
    string durum
  }
  PERSONEL {
    uuid personel_id PK
    string rol
    uuid istasyon_id FK
    uuid kisi_token
  }
  SERTIFIKA {
    uuid sertifika_id PK
    uuid personel_id FK
    string tur
    date gecerlilik_bitis
  }
  KAMERA_KAYDI {
    uuid kayit_id PK
    uuid muayene_id FK
    string nvr_kamera_id
    timestamp aralik_baslangic
    timestamp aralik_bitis
    date silinme_tarihi
  }
```

### 5.2 Değiştirilemez muayene kaydı

Seçilen yaklaşım: **Muayene bağlamında olay kaynağı (event sourcing) + projeksiyonlar.** Diğer bağlamlar klasik CRUD + outbox kullanır.

- `MUAYENE_OLAYI` tablosu yalnızca `INSERT` kabul eder. Veritabanı rolünde `UPDATE`/`DELETE` yetkisi yoktur, ek olarak tetikleyici (trigger) ile engellenir.
- Her olay `onceki_hash` ve kendi `hash` değerini taşır (muayene içinde hash zinciri). Onay olayı, amir yardımcısının oturum kimliği ve MFA kanıtıyla imzalanır.
- `MUAYENE` tablosu olaylardan türetilen bir **projeksiyondur**; yeniden üretilebilir.
- **Onay sonrası değişiklik** yalnızca `muayene.duzeltildi` olayıyla yapılır: düzeltilen alan, eski değer, yeni değer, gerekçe (zorunlu), personel ve gerekirse ikinci onay. Eski değer silinmez (GG-05, analiz 5.5).
- Cihaz ham verisi ve fotoğraflar, hash'leri olay içinde olacak şekilde nesne deposuna yazılır; nesne deposu kovası **nesne kilidi (WORM, compliance mode)** ile korunur.
- Düzeltme U-Net'e de iletilmesi gereken bir değişiklikse, Dış Entegrasyon AG yeni bir "düzeltme gönderimi" üretir. U-Net'in düzeltmeyi nasıl kabul ettiği **bilinmiyor, doğrulanmalı**.

### 5.3 Tarih geçerlilikli referans veri

| Veri | Anahtar | Geçerlilik alanları | Kullanım kuralı |
|---|---|---|---|
| Kusur tablosu | `kusur_kodu + tablo_surumu` | `gecerlilik_baslangic`, `gecerlilik_bitis`, araç sınıfı | Muayene başladığı andaki yürürlükteki sürüm kullanılır ve sürüm no kayda yazılır |
| Tarife | `tarife_kalemi + tarife_surumu` | `yururluk_baslangic`, `yururluk_bitis` | **Muayene günündeki** tarife (K7, FG-04) |
| Kapasite ve süre kuralları | `istasyon + hat_tipi + arac_sinifi` | Geçerlilik aralığı | Randevu slot hesabı |
| Periyot ve tekrar kuralları | Kural anahtarı | Geçerlilik aralığı | Tekrar süresi, özel muayene gecikme kuralları |
| Rapor şablonu / izinli alanlar | Şablon sürümü | Geçerlilik aralığı | Rapor üretiminde |

Yönetim süreci: **taslak → iç inceleme → onay (dört göz) → zamanlanmış yayım**. Yayımlanan sürüm değiştirilemez; hata varsa yeni sürüm çıkarılır. İleri tarihli sürümler (ör. yeni yıl tarifesi) yürürlükten önce tüm edge'lere dağıtılır, böylece gece yarısı geçişi bağlantıya bağlı olmaz. Sürüm geçişleri için "bu tarihte hangi sürüm geçerliydi" sorgusu ve otomatik çakışma (örtüşen aralık) denetimi bulunur.

### 5.4 Saklama ve arşiv katmanları

| Katman | Süre (varsayım) | İçerik | Depolama | Erişim süresi |
|---|---|---|---|---|
| Sıcak | 0–2 yıl | Muayene projeksiyonları, olaylar, son raporlar | PostgreSQL (birincil + replika), SSD nesne deposu | Milisaniye |
| Ilık | 2–7 yıl | Bölümlenmiş (partition) eski olaylar, PDF ve fotoğraflar | Ayrı PostgreSQL arşiv şeması veya Parquet + sorgu motoru; HDD nesne deposu | Saniye |
| Soğuk | 7–20 yıl | Tam muayene paketleri (olaylar + PDF + ham veri + hash zinciri), imzalı | WORM nesne deposu, düşük maliyet sınıfı; isteğe bağlı teyp/ikinci veri merkezi | Dakika-saat (geri çağırma) |
| Kamera | En az 6 ay | Sürekli NVR kaydı | İstasyon NVR'ı | Yerel; denetçi için klip dışa aktarımı |
| Kamera klibi (istisna) | İtiraz/denetim süresince | Muayeneyle eşleşmiş, yasal saklama işaretli klip | Merkez WORM kovası | Dakika |

- 20 yıl saklama elektronik muayene kayıtları için geçerlidir (GG-04). Fiziksel evrakın 5 yıl saklanması bu sistemin kapsamında değil; taranmış evrak saklanacaksa ayrı politika gerekir.
- Arşiv paketleri **açık biçimde** (JSON + PDF/A + CSV) tutulur, 20 yıllık dönemde yazılım değişse de okunabilir kalır. Yıllık "geri çağırma tatbikatı" yapılır.
- Kamera kayıtları 6 ay sonunda otomatik silinir; yasal saklama (legal hold) işaretli klipler hariç. Kamera için 6 ayın üst sınır mı alt sınır mı olduğu ("en az 6 ay") KVKK açısından **doğrulanmalı**; varsayılan 6 ay + 7 gün tampon.

### 5.5 Veri sahipliği ve depolar

| Depo | Sahip bağlam | Konum |
|---|---|---|
| `randevu_db` | Randevu | Merkez |
| `muayene_db` (olay deposu) | Muayene İş Akışı, Cihaz, Kusur kayıtları | Edge (birincil), merkez (kopya) |
| `odeme_db` | Ödeme ve Tarife | Edge + merkez |
| `referans_db` | Kusur ve Kural Motoru | Merkez (birincil), edge (salt-okunur kopya) |
| `personel_db` | Personel ve Yetki | Merkez |
| `pii_kasasi` | Kişi Kasası | Merkez, ayrı ağ bölümü, ayrı anahtarlar |
| `entegrasyon_db` | Dış Entegrasyon AG | Merkez |
| `denetim_db` | Denetim İzi | Edge + merkez, WORM'a günlük kök |
| ClickHouse | Analitik | Merkez, kişisel veri yok |

### 5.6 KVKK ve 20 yıl saklama

20 yıl saklama yükümlülüğü ile KVKK'nın "gerekli olandan uzun süre tutmama" ve "en az veri" ilkeleri şu şekilde bağdaştırılır. İşleme şartı olarak hukuki yükümlülüğe dayanılması varsayımı **hukukçu tarafından doğrulanmalı**.

| Veri sınıfı | Örnek | Saklama | Teknik önlem |
|---|---|---|---|
| Muayene kaydı (araç odaklı) | Plaka, şase, ölçümler, kusurlar, sonuç | 20 yıl | WORM, hash zinciri; kişi bilgisi doğrudan bulunmaz |
| Kimlik bağlantısı | Araç sahibi TCKN/VKN, ad-soyad | Muayene kaydıyla aynı süre (yükümlülük gerektiriyorsa), **doğrulanmalı** | PII kasasında, alan bazında şifreli, ayrı anahtar; muayene kaydında yalnızca `kisi_token` |
| İletişim verisi | Telefon, e-posta | Hizmet + makul süre (ör. 2 yıl, politika ile) | PII kasası, süre dolunca silme |
| Pazarlama / bildirim izni | Opt-in kaydı | İzin geri alınana kadar | Ayrı tablo, izin günlüğü |
| Personel verisi | Sertifika, eğitim | İş ilişkisi + yasal süre | personel_db, şifreli alanlar |
| Kamera görüntüsü | Yüz, plaka içerebilir | 6 ay | NVR'da şifreli disk, erişim kaydı, otomatik silme |
| Loglar | Uygulama ve erişim logları | 1–2 yıl (politika) | Log yazımında maskeleme (plaka kısmi, TCKN tamamen) |

Uygulama kuralları:

- **Ayrıştırma:** Kişisel veri yalnızca PII kasasında. Analitik ve loglar belirteçli/maskelenmiş veriyle çalışır.
- **Maskeleme:** Arayüzlerde role göre maskeleme (ör. kabul görevlisi TCKN'nin son 4 hanesini görür). Rapor çıktısı yalnızca izinli alanları içerir (FG-08).
- **Şifreleme:** Taşıma sırasında TLS 1.3 / mTLS; durağan veride disk şifreleme + PII alanlarında uygulama katmanı şifreleme (zarf şifreleme, KMS anahtarları).
- **Silme/anonimleştirme:** Saklama süresi dolan PII için **kripto-silme** (kişiye özel veri anahtarının imhası) veya alanların anonimleştirilmesi. 20 yıl sonunda muayene kaydının kendisi istatistiksel amaçla tutulacaksa plaka ve şase de anonimleştirilir.
- **İlgili kişi talepleri:** Erişim talebi için PII kasası + belirteç üzerinden rapor üretimi; silme talebi, yasal saklama yükümlülüğü olan verilerde gerekçeli reddedilir ve kaydı tutulur.
- **Veri envanteri (VERBİS kaydına girdi):** Her bağlam kendi kişisel veri envanterini kod deposunda tutar; CI'da şema değişikliği yeni kişisel veri alanı eklerse inceleme zorunlu olur.

---

## 6. Entegrasyon desenleri

### 6.1 Transactional outbox

Her servis iş verisini ve yayımlayacağı olayı **aynı veritabanı işleminde** yazar. Bir aktarıcı (relay) outbox tablosunu okuyup olayı Kafka'ya (merkez) veya Eşitleme Ajanı'na (edge) iletir ve iletim durumunu işaretler.

```mermaid
flowchart LR
  is["İş işlemi"] --> tx{"Tek DB işlemi"}
  tx --> veri[("İş tablosu")]
  tx --> outbox[("Outbox tablosu")]
  outbox --> relay["Outbox aktarıcı<br/>CDC veya yoklama"]
  relay -->|"merkez"| kafka[("Kafka")]
  relay -->|"edge"| ajan["Eşitleme Ajanı"]
  ajan -->|"mTLS gRPC"| merkez["Eşitleme Merkezi"]
  merkez --> kafka
  kafka --> tuketici["Tüketiciler<br/>idempotent"]
```

- Merkezde aktarıcı olarak Debezium (CDC) önerilir. Edge'de basit yoklama tabanlı aktarıcı yeterlidir.
- Teslim garantisi **en az bir kez**; tüketiciler idempotent olmak zorundadır.
- Sıralama: Kafka anahtarı `muayene_id` (veya `randevu_id`) olarak seçilir, böylece bir varlığın olayları sırayla işlenir. Edge'de olaylar istasyon başına monoton `sira_no` taşır.

### 6.2 Idempotency anahtarları

| Yer | Anahtar | Saklama |
|---|---|---|
| Randevu oluşturma (istemci) | İstemcinin ürettiği UUID, `Idempotency-Key` başlığı | 24 saat, Redis + DB benzersiz indeks |
| Ödeme / iade | `odeme_id` + işlem tipi | Kalıcı |
| Olay tüketimi | `olay_id` (tüketici başına işlenmiş olaylar tablosu) | 30 gün + Kafka saklama süresinden uzun |
| U-Net gönderimi | `belge_no + gonderim_tipi + surum` | Kalıcı |
| e-Fatura | `fatura_no` | Kalıcı |
| Edge eşitleme | `istasyon_id + sira_no` | Kalıcı |

Dış sistemin idempotency desteği yoksa (U-Net için bilinmiyor), adaptör gönderim öncesi "bu belge iletildi mi" sorgusu yapar veya tekrar gönderimin dış sistemde yan etkisini **doğrulanmış** davranışa göre ele alır.

### 6.3 Yeniden deneme, backoff ve dead-letter kuyruğu

- **Geçici hatalar** (zaman aşımı, 5xx, bağlantı): üstel geri çekilme + rastgele sapma (jitter). Örnek: 1 sn, 2 sn, 4 sn ... en fazla 5 dk aralık; U-Net için toplam deneme penceresi kesinti boyunca sınırsız, ancak her adım izlenir.
- **Kalıcı hatalar** (doğrulama hatası, 4xx iş kuralı): yeniden denenmez, doğrudan DLQ'ya gider.
- **Devre kesici (circuit breaker):** Dış sistem art arda hata verirse adaptör devreyi açar, istekleri kuyrukta tutar, belirli aralıkla yarı-açık deneme yapar. Böylece dış sistem kesintisi iş servislerini yavaşlatmaz.
- **DLQ:** Her dış entegrasyon için ayrı DLQ konusu (`dlq.unet`, `dlq.efatura` ...). DLQ'daki her kayıt için operasyon panosunda inceleme, düzeltme ve yeniden kuyruğa alma ekranı bulunur. DLQ'ya düşüş her zaman alarm üretir.
- **Kuyruk derinliği ve yaşı** metrik olarak izlenir (bkz. bölüm 11).

### 6.4 U-Net gönderim durum makinesi

```mermaid
stateDiagram-v2
  [*] --> Bekliyor: rapor.olusturuldu
  Bekliyor --> EdgeKuyrugunda: bağlantı yok
  EdgeKuyrugunda --> Bekliyor: bağlantı geldi, merkeze aktarıldı
  Bekliyor --> Gonderiliyor: adaptör işi aldı
  Gonderiliyor --> YanitBekleniyor: istek iletildi
  YanitBekleniyor --> Iletildi: alındı yanıtı
  YanitBekleniyor --> GeciciHata: zaman aşımı veya 5xx
  Gonderiliyor --> GeciciHata: bağlantı hatası
  GeciciHata --> Bekliyor: backoff süresi doldu
  YanitBekleniyor --> KaliciHata: doğrulama hatası
  KaliciHata --> DLQ
  DLQ --> ManuelInceleme: operatör aldı
  ManuelInceleme --> Bekliyor: veri düzeltildi, yeni sürüm
  ManuelInceleme --> Iptal: gerekçeli iptal, onaylı
  Iletildi --> DuzeltmeBekliyor: muayene.duzeltildi
  DuzeltmeBekliyor --> Gonderiliyor: düzeltme gönderimi
  Iletildi --> [*]
  Iptal --> [*]
```

`GeciciHata` durumunda geçen toplam süre ve `EdgeKuyrugunda` bekleme süresi, 2 iş günü arıza kuralı için alarm girdisidir. U-Net'in senkron "alındı" mı yoksa asenkron "işlendi" mi döndüğü bilinmediğinden, `Iletildi` öncesi isteğe bağlı bir `IslenmeBekleniyor` ara durumu adaptör yapılandırmasıyla açılabilir.

### 6.5 Dış Entegrasyon Ağ Geçidi adaptör sözleşmesi

Her dış sistem için soyut bir port tanımlanır; somut adaptör şartname geldiğinde yazılır:

| Port | İşlemler (soyut) | Not |
|---|---|---|
| `MuayeneBildirimPort` | `gonder(muayenePaketi)`, `durumSorgula(belgeNo)`, `duzeltmeGonder(...)` | U-Net. Alanlar ve format bilinmiyor |
| `EDevletPort` | `randevuSenkron(...)`, `elektronikRaporYayimla(...)` | Çift yönlü; mekanizma bilinmiyor |
| `TescilSorguPort` | `aracSorgula(plaka, ruhsatSeriNo)` | Gelen |
| `BorcSorguPort` | `borcSorgula(arac)` | Kapsam netleşmeli |
| `OdemePort` | `tahsilEt`, `iadeEt`, `mutabakat` | Birden fazla ödeme kuruluşu |
| `FaturaPort` | `faturaGonder`, `durumSorgula`, `iptal` | Özel entegratör üzerinden |
| `BildirimPort` | `smsGonder`, `epostaGonder`, `pushGonder` | Birden fazla sağlayıcı, yedekli |

Şartname gelene kadar her port için **sahte (mock) adaptör** ve sözleşme testleri (consumer-driven contract) kullanılır.

---

## 7. Muayene durum makinesi

```mermaid
stateDiagram-v2
  [*] --> Randevulu: randevu.olusturuldu
  [*] --> KabulEdildi: randevusuz kabul, kurala göre
  Randevulu --> KabulEdildi: araç geldi
  Randevulu --> Gelmedi: slot süresi doldu
  KabulEdildi --> Odendi: ödeme veya tekrar muafiyeti
  KabulEdildi --> Iptal: araç ayrıldı
  Odendi --> Hatta: hat ataması ve teknisyen başlattı
  Odendi --> Iptal: iade ile iptal
  Hatta --> OlcumTamam: tüm zorunlu adımlar tamam
  Hatta --> YaridaKesildi: cihaz arızası veya araç çekildi
  YaridaKesildi --> Hatta: başka hatta devam
  YaridaKesildi --> Iptal: iade ile iptal
  OlcumTamam --> Degerlendirildi: kural motoru sonuç önerdi
  Degerlendirildi --> Hatta: amir yardımcısı yeniden kontrol istedi
  Degerlendirildi --> Onaylandi: amir yardımcısı onayladı
  state sonuc <<choice>>
  Onaylandi --> sonuc
  sonuc --> Raporlandi: geçti, kusursuz veya hafif kusur
  sonuc --> RetRaporlandi: kaldı, ağır kusur veya emniyetsiz
  Raporlandi --> UNeteIletildi: entegrasyon.unet_iletildi
  RetRaporlandi --> RetUNeteIletildi: entegrasyon.unet_iletildi
  RetUNeteIletildi --> TekrarBekliyor
  TekrarBekliyor --> TekrarMuayenesiAcildi: süre içinde geldi
  TekrarBekliyor --> TekrarSuresiDoldu: süre doldu
  TekrarMuayenesiAcildi --> [*]: yeni muayene, önceki muayeneye bağlı
  UNeteIletildi --> Duzeltildi: düzeltme kaydı
  Duzeltildi --> UNeteIletildi: düzeltme iletildi
  UNeteIletildi --> [*]
  TekrarSuresiDoldu --> [*]
  Gelmedi --> [*]
  Iptal --> [*]
```

Kurallar:

- `Onaylandi` sonrasındaki tüm geçişler yalnızca ek olay yazar; önceki olaylar değişmez.
- `Hatta` durumuna geçiş, teknisyenin yetkisi geçerliyse mümkündür (FG-14). `Onaylandi` geçişi, amir yardımcısının o teknisyenin bağlı olduğu ekipte olmasını ve 8 teknisyen kuralını denetler.
- Tekrar muayenesi yeni bir `MUAYENE` kaydıdır (`tur = tekrar`, `onceki_muayene_id` dolu); önceki kaydın durumu değişmez, yalnızca `TekrarMuayenesiAcildi` olayı eklenir.
- Tekrar süresi (analizde 1 ay) kural motorundan okunur, kodda sabit değildir.

---

## 8. Teknoloji önerileri

**Barındırma varsayımı:** Kamu verisi ve KVKK kapsamındaki kişisel veriler nedeniyle tüm üretim verisi, yedekler ve log/izleme verisi **Türkiye'deki** iki ayrı veri merkezinde (veya Türkiye'de bölgesi olan bir bulut/yerli bulut sağlayıcısında) tutulur. Yurt dışına veri aktarımı yapan SaaS (ör. yurt dışı log/izleme hizmetleri) kullanılmaz. Bu varsayım açık soru 4 ile **doğrulanmalı**.

| Alan | Öneri | Alternatif | Gerekçe |
|---|---|---|---|
| Dil / çatı (arka uç) | Java 21 + Spring Boot 3 (modüler monolit ile başlanıp bağlamlara ayrılabilir) | .NET 8 (ASP.NET Core) | Türkiye'de geniş yetenek havuzu, olgun ekosistem (Kafka, Debezium, Keycloak, OpenTelemetry), kamu projelerinde yaygınlık, uzun süreli destek |
| Ön yüz | React + TypeScript; hat terminali için dokunmatik odaklı PWA | Angular | Tek bileşen kütüphanesi ile web, hat terminali ve salon ekranı; PWA çevrimdışı önbellek |
| Mobil | React Native | Kotlin + Swift yerel | Web ile kod/beceri paylaşımı |
| Veritabanı | PostgreSQL 16 (merkez: Patroni ile HA; edge: iki düğüm akış replikasyonu) | Oracle Database | Lisans maliyeti yok, edge'de de aynı motor, bölümlendirme ve JSONB desteği, güçlü topluluk |
| Analitik veritabanı | ClickHouse | PostgreSQL + TimescaleDB | Büyük hacimli olay analitiği, sıkıştırma |
| Mesajlaşma (merkez) | Apache Kafka (KRaft) | RabbitMQ | Olay günlüğü saklama, yeniden oynatma, yüksek hacim, CDC uyumu |
| Edge-merkez eşitleme | PostgreSQL outbox + gRPC çift yönlü akış (Eşitleme Ajanı) | NATS JetStream leaf node | Edge'de ek mesaj aracısı işletmeden basit, sıra no ile denetlenebilir eşitleme |
| Önbellek | Redis (Sentinel / Cluster) | Valkey | Randevu slot önbelleği, idempotency anahtarları, oran sınırlama |
| Edge donanımı | İstasyon başına 2 adet endüstriyel 1U sunucu (ör. 16 çekirdek, 64 GB RAM, 2x2 TB NVMe RAID1), UPS, yönetilebilir anahtar, TPM 2.0 | Tek sunucu + soğuk yedek | Tek arıza noktası olmadan hat sürekliliği; TPM ile cihaz kimliği |
| Edge yazılımı | k3s + Flux (GitOps), Ubuntu LTS veya benzeri sertleştirilmiş Linux | Docker Compose + Ansible | Merkezle aynı dağıtım modeli, kademeli sürüm, uzaktan yönetim |
| Konteyner orkestrasyonu (merkez) | Kubernetes (vanilla veya Rancher yönetimli) | Red Hat OpenShift | Taşınabilirlik, yerli bulut uyumu; kurumsal destek gerekirse OpenShift |
| Kimlik yönetimi | Keycloak (personel: OIDC + MFA; vatandaş: OIDC, isteğe bağlı e-Devlet ile giriş) | Kurumsal IdP (ör. Azure AD on-prem eşleniği) + ayrı müşteri IdP | Açık kaynak, yerinde barındırılabilir, MFA ve ince ayar yetki |
| Gizli anahtar yönetimi | HashiCorp Vault (veya OpenBao) + donanım güvenlik modülü (HSM) | Bulut sağlayıcının KMS'i (Türkiye bölgesi) | Dinamik kimlik bilgisi, PKI, zarf şifreleme |
| Gözlemlenebilirlik | OpenTelemetry + Prometheus/Mimir + Loki + Tempo + Grafana + Alertmanager | Elastic Stack (ELK + APM) | Açık standart, yerinde barındırma, edge'de hafif toplayıcı |
| Nesne depolama | S3 uyumlu, nesne kilidi destekli depo (MinIO veya yerli bulut S3 servisi) | Ceph RGW | WORM, sürümleme, yaşam döngüsü kuralları (sıcak/ılık/soğuk) |
| İş akışı / durum makinesi | Kod içinde açık durum makinesi + olay deposu | Temporal / Camunda | Muayene akışı istasyon içinde çevrimdışı çalışmalı; harici iş akışı motoru edge'de ek yük |
| Kural motoru | Veri odaklı kural tabloları + sınırlı ifade dili (ör. CEL) | Drools | Kural değişikliği yönetim ekranından; denetlenebilir, test edilebilir |
| PDF | Sunucu tarafı şablonlu PDF/A üretimi (ör. OpenPDF/Apache PDFBox) | Headless tarayıcı ile HTML'den PDF | Uzun süreli arşiv için PDF/A |
| CI/CD | GitLab CI (yerinde) + Argo CD (merkez) + Flux (edge) | Jenkins + Argo CD | Kod deposu ve hattın Türkiye'de barındırılması |
| Altyapı kod olarak | Terraform/OpenTofu + Ansible + Helm | Pulumi | Yaygın, sağlayıcı bağımsız |

---

## 9. Güvenlik mimarisi

### 9.1 Kimlik ve yetki

- **RBAC + istasyon kapsamı (scope):** Yetki = rol × kapsam. Örnek: `teknisyen @ istasyon:34-001 @ hat_tipi:hafif`. Belirteçte (JWT) roller ve kapsamlar taşınır; servisler politika denetimini ortak bir kütüphane veya OPA ile yapar.
- **Öznitelik kuralları (ABAC eki):** Sertifika geçerliliği, vardiya, 8 teknisyen kuralı gibi dinamik koşullar Personel ve Yetki servisinin ürettiği imzalı yetki kopyasından okunur.

| Rol | Kapsam | Örnek yetkiler |
|---|---|---|
| Kabul görevlisi | İstasyon | Kabul, sıra, ödeme alma |
| Teknisyen | İstasyon + hat tipi | Muayene adımları, kusur girişi, fotoğraf |
| Amir yardımcısı | İstasyon + ekip | Onay, yeniden kontrol, elle ölçüm girişi onayı |
| İstasyon amiri | İstasyon | Kapasite, personel, gün sonu, düzeltme ikinci onayı |
| Bölge yöneticisi | Bölge | Panolar, çoklu istasyon raporları |
| Merkez kural yöneticisi | Merkez | Kusur tablosu ve tarife taslağı (yayım için ikinci onay) |
| Denetçi | Atanmış kapsam, süreli | Salt-okunur kayıt, kamera, denetim izi (FG-17) |
| Sistem yöneticisi | Teknik | Altyapı; iş verisine erişim varsayılan olarak yok, "acil erişim" kayıtlı ve onaylı |

### 9.2 Personel MFA

- Tüm personel için MFA zorunlu (GG-07). İstasyonda önerilen: kişisel kart/NFC rozet + PIN veya TOTP; hat terminalinde eldivenle kullanılabilir hızlı yeniden doğrulama (rozet okutma).
- Kritik işlemler (onay, düzeltme, elle ölçüm, iade) **adım yükseltmeli (step-up)** doğrulama ister.
- Çevrimdışı MFA: edge üzerinde Keycloak'un salt-okunur kopyası veya önbelleğe alınmış kimlik doğrulama bilgileri (rozet + PIN karması, TOTP tohumu şifreli) ile. Merkez bağlantısı gelince oturum kayıtları eşitlenir.

### 9.3 Cihaz kimliği (mTLS)

- Her edge düğümü, hat terminali ve (destekliyorsa) cihaz ağ geçidi, istasyon PKI'sinden alınmış X.509 sertifikası taşır. Edge düğüm anahtarları TPM'de saklanır.
- Edge ↔ merkez: karşılıklı TLS, sertifika ömrü kısa (ör. 30 gün), otomatik yenileme.
- Ölçüm cihazları çoğunlukla sertifika desteklemez. Bu cihazlar ayrı bir VLAN'da, yalnızca adaptör ağ geçidine erişebilecek şekilde yalıtılır; adaptör ağ geçidi mTLS ile içeri bağlanır.

### 9.4 Veri şifreleme ve gizli anahtar yönetimi

| Katman | Önlem |
|---|---|
| Taşıma | TLS 1.3; servisler arası mTLS (servis ağı veya sidecar'sız mTLS) |
| Durağan, disk | LUKS / depolama şifrelemesi (merkez ve edge, TPM bağlı) |
| Durağan, alan | PII alanlarında uygulama katmanı zarf şifreleme; veri anahtarları Vault Transit ile, ana anahtar HSM'de |
| Yedekler | Ayrı anahtarla şifreli, ikinci veri merkezinde |
| Gizli bilgiler | Vault; Kubernetes'e External Secrets ile; kod deposunda gizli bilgi yok (CI'da tarama) |
| Anahtar rotasyonu | Yıllık ana anahtar, 90 günlük servis kimlik bilgileri, dinamik DB kimlik bilgileri |

### 9.5 Denetim izi bütünlüğü (hash zinciri)

- Her denetim kaydı: `zaman, kullanici, rol, kapsam, islem, varlik, eski_ozet, yeni_ozet, onceki_hash, hash`.
- `hash = SHA-256(onceki_hash || kanonik_kayit)`; zincir istasyon ve gün bazında tutulur.
- Gün sonunda zincir kökü edge düğüm anahtarıyla imzalanır, merkeze gönderilir ve WORM kovasına yazılır. Merkez kökleri birleştirerek günlük **ana kök** üretir ve isteğe bağlı olarak nitelikli zaman damgası hizmetiyle mühürler.
- Denetçi arayüzünde "zinciri doğrula" işlemi, seçilen aralığın bütünlüğünü bağımsız olarak hesaplar.
- Denetim kaydı yazılamazsa ilgili kritik işlem engellenir (fail-closed).

### 9.6 Tehdit modeli özeti (STRIDE)

| Tehdit | Örnek senaryo | Önlem |
|---|---|---|
| **S**poofing (kimlik sahteciliği) | Sahte cihazın ölçüm göndermesi; sahte randevu sitesi | Cihaz VLAN + adaptör mTLS; ölçümde cihaz seri no ve kalibrasyon denetimi; resmi kanal uyarıları, SMS doğrulama (R6) |
| **T**ampering (kurcalama) | Onaylı muayene sonucunun değiştirilmesi | Append-only olay deposu, hash zinciri, WORM, DB yetki kısıtı |
| **R**epudiation (inkâr) | Amir yardımcısının onayı inkâr etmesi | MFA'lı imzalı onay olayı, denetim izi, kamera eşleşmesi |
| **I**nformation disclosure (ifşa) | Araç sahibi bilgilerinin sızması | PII kasası, alan şifreleme, maskeleme, en az yetki, log maskeleme |
| **D**enial of service | Yıl sonu randevu sistemine bot saldırısı | WAF, bekleme odası, oran sınırlama, CAPTCHA, edge'in merkezden bağımsız çalışması |
| **E**levation of privilege | Sertifikası dolmuş personelin muayene yapması; yöneticinin iş verisi değiştirmesi | Otomatik yetki kapanması (FG-14), yönetici rolünde iş verisi yetkisi yok, dört göz ilkesi |

---

## 10. Ölçeklenebilirlik ve dayanıklılık

### 10.1 Yük profili

- ~250 istasyon, ~34 milyon araç (GG-03).
- Muayene tarafı istasyon başına doğal olarak sınırlı (hat sayısı × süre) ve edge'e dağıtılmış olduğundan merkez yükü görece düşüktür.
- Asıl ölçek sorunu **randevu** tarafıdır: yıl sonu ve tarife değişimi öncesi 5–10 kat trafik (R5).

### 10.2 Randevu servisi için önlemler

```mermaid
flowchart LR
  kul["Kullanıcılar"] --> cdn["CDN + WAF<br/>statik içerik, bot filtresi"]
  cdn --> bo["Bekleme odası<br/>sıra bileti, kabul hızı ayarlı"]
  bo --> gw["API Ağ Geçidi<br/>oran sınırlama"]
  gw --> rs["Randevu servisi<br/>yatay ölçekli pod'lar"]
  rs --> cache[("Redis<br/>slot müsaitlik önbelleği")]
  rs --> rr[("PostgreSQL okuma replikaları<br/>sorgular")]
  rs --> pr[("PostgreSQL birincil<br/>yalnızca rezervasyon yazımı")]
  rs --> kq[("Kafka<br/>bildirim, e-Devlet senkronu")]
```

- **Bekleme odası:** Eşik aşıldığında kullanıcılar imzalı sıra bileti alır; içeri kabul hızı (ör. saniyede N kullanıcı) arka uç sağlığına göre dinamik ayarlanır. Sıradaki kullanıcıya tahmini süre gösterilir.
- **Okuma/yazma ayrımı:** Müsaitlik sorguları Redis + okuma replikalarından; rezervasyon yalnızca birincil veritabanında, slot satırı üzerinde kısa işlemle (`SELECT ... FOR UPDATE SKIP LOCKED` veya sayaçlı koşullu güncelleme).
- **Önbellek:** Slot müsaitliği istasyon-gün bazında önbellekte; rezervasyon sonrası olayla geçersiz kılınır. Kısa süreli tutarsızlıkta son kontrol veritabanında yapılır.
- **Bölümlendirme:** Randevu tabloları tarih (ay) + il bazında bölümlendirilir.
- **Kapasite önyüklemesi:** Yoğun dönem öncesi otomatik ölçekleme alt sınırları yükseltilir; yük testleri 10 kat + %50 pay ile yapılır.
- **Kanal koruma:** e-Devlet ve çağrı merkezi kanallarına ayrı kota ayrılır; web trafiği bu kanalları aç bırakmaz.

### 10.3 RPO / RTO hedefleri

| Bileşen | RPO | RTO | Yöntem |
|---|---|---|---|
| Edge muayene verisi | 0 (tamamlanmış işlem) | 15 dk (düğüm arızası) | İki düğüm senkron akış replikasyonu, otomatik yük devri |
| Edge, istasyon tamamen kayıp | Son eşitleme anı (normalde < 1 dk) | 1 iş günü (yedek donanım) | Merkezde tam kopya; yedek donanım havuzu, GitOps ile yeniden kurulum |
| Merkez randevu | ≤ 1 dk | ≤ 1 saat | Bölge içi senkron, bölgeler arası asenkron replikasyon |
| Merkez muayene kopyası / arşiv | ≤ 5 dk | ≤ 4 saat | Edge'de birincil kopya bulunduğundan yeniden eşitlenebilir |
| Kafka | ≤ 1 dk | ≤ 1 saat | Bölgeler arası yansıtma (MirrorMaker 2) |
| Kimlik yönetimi | ≤ 5 dk | ≤ 30 dk | Aktif-pasif; edge'de önbellekli doğrulama sayesinde istasyonlar etkilenmez |
| Analitik | ≤ 24 saat | ≤ 24 saat | Kafka'dan yeniden oluşturulabilir |

Merkez hizmetleri için hedef erişilebilirlik %99,9 (GG-01): yılda yaklaşık 8,8 saat kesinti bütçesi.

### 10.4 Felaket kurtarma

- İki Türkiye veri merkezi (ör. farklı şehirlerde), aktif-pasif başlangıç; randevu servisi için ileride aktif-aktif.
- Yedekler: günlük tam + sürekli WAL arşivi, 3-2-1 kuralı, en az bir kopya değiştirilemez.
- Altı ayda bir felaket kurtarma tatbikatı; yılda bir edge istasyonu "sıfırdan kurulum" tatbikatı.
- Merkez tamamen kapalıyken istasyonlar muayeneye devam eder (offline-first); yeni randevu alınamaz, istasyonlar mevcut randevu kopyası ve randevusuz kabul politikasıyla çalışır.

---

## 11. Gözlemlenebilirlik ve operasyon

### 11.1 Telemetri

| Tür | Kapsam | Araç |
|---|---|---|
| Metrikler | RED (istek hızı, hata, süre) her servis için; USE (kullanım, doygunluk, hata) altyapı için; iş metrikleri | Prometheus / Mimir |
| Loglar | Yapılandırılmış JSON, `korelasyon_id` ve `muayene_id` ile, kişisel veri maskeli | Loki |
| İzler | Uçtan uca: kabul → muayene → rapor → U-Net; edge-merkez arası bağlam aktarımı | OpenTelemetry + Tempo |
| Edge | OTel toplayıcı yerelde tamponlar, bağlantı gelince iletir; edge'in kendi yerel Grafana'sı istasyon ekranında | OTel Collector |

İş metrikleri örnekleri: istasyon başına açık muayene, hat başına ortalama muayene süresi, ret oranı, U-Net kuyruk derinliği ve en eski kayıt yaşı, DLQ sayısı, cihaz başına ölçüm hatası, elle ölçüm giriş oranı, randevu dönüşüm/iptal oranı, bekleme odası kuyruk uzunluğu.

### 11.2 Alarmlar ve 2 iş günü arıza kuralı

Altyapı arızalarının 2 iş günü içinde giderilmesi (analiz 5.6) ve seyyar araç takip arızasının 3 iş günü içinde giderilmesi (analiz 5.8) için alarmlar **iş günü takvimine** (resmi tatiller dahil, merkezden yönetilen takvim) göre eskalasyon yapar.

| Alarm | Tetik | Eskalasyon |
|---|---|---|
| U-Net bağlantısı yok | Edge veya merkez U-Net adaptörü 15 dk boyunca başarısız | 15 dk: NOC uyarısı → 4 saat: istasyon amiri + entegrasyon ekibi → 1 iş günü: yönetim → 1,5 iş günü: "2 iş günü ihlal riski" kritik |
| U-Net kuyruk yaşı | En eski gönderilmemiş kayıt > 30 dk | Aynı zincir |
| Edge merkez bağlantısı | Eşitleme kalp atışı 10 dk yok | NOC + istasyon; yedek hat devreye girdi mi kontrolü |
| Cihaz arızası | Cihaz sağlık denetimi başarısız veya art arda ölçüm hatası | Hat teknik sorumlusu; cihaz servis kaydı; 2 iş günü sayacı |
| Kalibrasyon | Bitişe 30 gün / 7 gün kala; bitince cihaz kullanım dışı | İstasyon amiri |
| Hat durdu | Hat 20 dk boyunca muayene açmadı (mesai içinde) | İstasyon amiri |
| DLQ | Herhangi bir DLQ kaydı | Entegrasyon ekibi |
| Kamera / NVR | Kayıt durdu veya disk doluluğu > %85 | İstasyon + NOC (6 ay saklama riski) |
| Seyyar araç takip | Konum verisi gelmiyor | 3 iş günü sayacı ile eskalasyon |
| Denetim zinciri | Doğrulama hatası | Güvenlik ekibi, kritik |
| Saat kayması | Edge veya cihaz saati > 2 sn sapma | NOC |

Her arıza bir olay (incident) kaydı açar; açılış, müdahale ve kapanış zamanları raporlanarak Bakanlık denetimine kanıt üretilir.

### 11.3 SLO tablosu

| Hizmet / gösterge | SLI | SLO |
|---|---|---|
| Randevu sorgusu | p95 yanıt süresi | < 1 sn (GG-02), aylık %99 isteklerde |
| Randevu API erişilebilirliği | Başarılı istek oranı | %99,9 aylık |
| Kabul ekranı | p95 ekran yanıtı (edge) | < 2 sn (GG-02) |
| Ölçümün ekrana gelişi | Cihaz çıktısından ekrana p95 | < 1 sn (GG-02) |
| U-Net iletimi (bağlantı varken) | Onaydan "iletildi"ye p95 | < 60 sn |
| U-Net kuyruk temizlenmesi | Bağlantı dönüşünden kuyruk boşalmasına | < 30 dk |
| Rapor üretimi | Onaydan PDF hazır olmasına p95 | < 5 sn |
| Edge eşitleme gecikmesi | Olayın merkeze ulaşma p95 (bağlantı varken) | < 30 sn |
| Bildirim | Randevu onay SMS'i p95 | < 2 dk |

---

## 12. Dağıtım ve ortamlar

### 12.1 Ortamlar

| Ortam | Amaç | Veri | Edge |
|---|---|---|---|
| dev | Geliştirici entegrasyonu | Sentetik | Sanal edge (cihaz simülatörü) |
| test | Otomatik testler, sözleşme testleri | Sentetik | Sanal edge + kayıtlı cihaz çıktıları |
| staging | Üretim benzeri, yük testleri, kabul testleri | Anonimleştirilmiş veya sentetik (gerçek PII yok) | Laboratuvar istasyonu: gerçek cihazlarla 1 hat |
| prod | Üretim | Gerçek | 250 istasyon + seyyarlar |

Ayrıca: **pilot halkası** (prod içinde 1–3 istasyon) ve dış sistemlerin test ortamlarına bağlı **entegrasyon sandbox'ı** (U-Net/e-Devlet test ortamı varsa).

### 12.2 CI/CD

```mermaid
flowchart LR
  kod["Kod deposu<br/>GitLab, Türkiye"] --> ci["CI<br/>derleme, birim test, SAST, bağımlılık ve gizli bilgi taraması"]
  ci --> img["İmzalı konteyner imajı<br/>SBOM ile"]
  img --> reg[("İç imaj kayıt defteri")]
  reg --> test["test ortamı<br/>sözleşme ve uçtan uca testler"]
  test --> stg["staging<br/>yük testi, laboratuvar hattı"]
  stg --> onay{"Değişiklik onayı"}
  onay --> merkezProd["Merkez prod<br/>Argo CD, canary"]
  onay --> halka0["Edge halka 0<br/>laboratuvar + pilot"]
  halka0 --> halka1["Halka 1<br/>%5 istasyon"]
  halka1 --> halka2["Halka 2<br/>%25 istasyon"]
  halka2 --> halka3["Halka 3<br/>tüm istasyonlar + seyyarlar"]
```

- İmajlar imzalanır (ör. cosign) ve edge yalnızca imzası doğrulanan imajları çalıştırır.
- Veritabanı şema değişiklikleri **geri uyumlu** (genişlet → taşı → daralt) yapılır; edge ve merkez farklı sürümlerde bir süre birlikte çalışabilmelidir. Olay şemaları sürümlüdür; tüketiciler en az N-1 sürümü destekler.

### 12.3 Edge sürüm dağıtımı

- **GitOps:** Her istasyon Flux ile kendi halka dalını/etiketini izler. Merkezde istasyon envanteri ve halka ataması tutulur.
- **Zaman penceresi:** Güncellemeler mesai dışında veya hat boşken uygulanır; açık muayene varken muayene servisi güncellenmez (bakım kilidi).
- **İki düğümlü yuvarlanan güncelleme:** Önce yedek düğüm güncellenir, sağlık denetimi geçerse iş yükü taşınır.
- **Otomatik geri alma:** Güncelleme sonrası sağlık denetimi veya iş metrikleri (ör. muayene başlatma hatası) eşiği aşarsa önceki sürüme dönülür. Geri alınamayan şema değişikliği edge'de yapılmaz.
- **Seyyar istasyonlar:** Yalnızca sabit istasyona döndüğünde veya planlı bağlantı penceresinde güncellenir; sahada sürüm değişmez.
- **Referans veri dağıtımı** kod dağıtımından ayrıdır (eşitleme kanalıyla, sürümlü).

### 12.4 Altyapı kod olarak

- Merkez: Terraform/OpenTofu ile ağ, Kubernetes kümeleri, veritabanları, nesne deposu; Helm + Argo CD ile uygulamalar.
- Edge: Altın imaj (önceden kurulu işletim sistemi + k3s + Flux önyükleyici) ile sıfır dokunuşlu kurulum; istasyon kimliği ve sertifikası kurulum sırasında kaydedilir. Ansible ile işletim sistemi yamaları.
- Politikalar: OPA/Gatekeeper ile küme politikaları (imzasız imaj yasak, root konteyner yasak vb.).

---

## 13. Kapasite tahmini

> Aşağıdaki rakamlar **kaba varsayımlardır**; gerçek muayene sayıları, periyotlar ve dosya boyutları pilot ve mevcut işletici verisiyle **doğrulanmalı**.

### 13.1 Varsayımlar

| # | Varsayım | Değer |
|---|---|---|
| V1 | Araç sayısı | 34 milyon (GG-03) |
| V2 | Yıllık periyodik muayene oranı (araç başına) | 0,40 (araçların bir kısmı yıllık, bir kısmı daha uzun periyotlu; bir kısmı muayeneye gelmez) |
| V3 | Tekrar muayenesi oranı | Periyodik muayenelerin %20'si |
| V4 | Çalışma günü | Yılda 300 gün |
| V5 | Yoğun gün katsayısı | Ortalamanın 1,5 katı |
| V6 | Muayene başına olay sayısı | 40 (durum, adım, ölçüm, kusur, onay, rapor, entegrasyon) |
| V7 | Olay ortalama boyutu | 1 KB |
| V8 | Muayene başına yapılandırılmış veri + ham ölçüm | 50 KB |
| V9 | Muayene başına fotoğraf | Ortalama 3 adet × 300 KB |
| V10 | Rapor PDF | 150 KB |
| V11 | Kamera | İstasyon başına 12 kamera, H.265, 2 Mbit/sn, günde 12 saat kayıt |

### 13.2 Muayene ve olay hacmi

| Ölçü | Hesap | Sonuç |
|---|---|---|
| Yıllık periyodik muayene | 34 M × 0,40 | ~13,6 M |
| Yıllık tekrar muayenesi | 13,6 M × 0,20 | ~2,7 M |
| Yıllık toplam muayene | | **~16,3 M** |
| Günlük ortalama | 16,3 M / 300 | **~54.000** |
| Yoğun gün | × 1,5 | ~81.000 |
| İstasyon başına günlük | 54.000 / 250 | ~220 (yoğun gün ~325) |
| Günlük olay | 54.000 × 40 | ~2,2 M olay/gün |
| Olay hızı (10 saatlik mesai) | 2,2 M / 36.000 sn | ~60 olay/sn ortalama, yoğun gün tepe ~250 olay/sn |
| Kafka günlük hacim (olay) | 2,2 M × 1 KB | ~2,2 GB/gün (çoğaltma hariç) |
| Randevu (yoğun dönem) | Günlük ~60.000 randevu, 10 kat trafik | Müsaitlik sorgusu tepe ~2.000 istek/sn tasarım hedefi |

### 13.3 Depolama büyümesi (kamera hariç)

| Kalem | Hesap | Yıllık |
|---|---|---|
| Yapılandırılmış kayıt + ham ölçüm | 16,3 M × 50 KB | ~0,8 TB |
| Fotoğraf | 16,3 M × 900 KB | ~14,7 TB |
| PDF rapor | 16,3 M × 150 KB | ~2,4 TB |
| **Toplam (tek kopya)** | | **~18 TB/yıl** |
| 20 yıl (büyüme hariç) | 18 TB × 20 | ~360 TB |
| Çoğaltma/yedek ile (×2,5 varsayım) | | ~0,9 PB (20 yılda) |

Yorum: Fotoğraflar depolamanın ~%80'ini oluşturur. Fotoğraf sıkıştırma/çözünürlük politikası ve 2. yıldan sonra ılık/soğuk katmana taşıma maliyeti belirgin biçimde düşürür. Yapılandırılmış veri (PostgreSQL) 20 yılda ~16 TB civarındadır ve sıcak katmanda yalnızca son 2 yıl (~1,6 TB + indeksler) tutulur.

### 13.4 Kamera (ayrı)

| Ölçü | Hesap | Sonuç |
|---|---|---|
| Kamera başına günlük | 2 Mbit/sn × 43.200 sn / 8 | ~10,8 GB |
| İstasyon başına günlük | 12 × 10,8 GB | ~130 GB |
| İstasyon başına 6 ay (~183 gün) | 130 GB × 183 | **~24 TB** |
| Tüm istasyonlar | 24 TB × 250 | ~6 PB (dağıtık, NVR'larda) |

Sonuç: Kamera kayıtları **merkeze taşınmaz**; istasyon NVR'larında 6 ay tutulur (NVR başına ~30 TB kullanılabilir alan önerilir). Merkeze yalnızca muayeneyle eşleşen indeks ve itiraz/denetim için dışa aktarılan klipler gelir.

### 13.5 Edge boyutlandırma

- Yerel PostgreSQL: istasyon başına yıllık ~65.000 muayene × 50 KB ≈ 3,3 GB; edge'de 2 yıl sıcak veri + fotoğraf önbelleği (merkeze aktarılana ve 90 gün geçene kadar) için 2 TB NVMe yeterli.
- Çevrimdışı 7 gün: ~1.500 muayene × ~1,1 MB ≈ 1,7 GB outbox + nesne verisi; sorun değil.

---

## 14. Mimari karar kayıtları (ADR) özeti

| ADR | Başlık | Bağlam | Karar | Sonuç |
|---|---|---|---|---|
| ADR-001 | Offline-first istasyon edge katmanı | Bağlantı kesintisinde hizmet durmamalı (GG-01, R4) | Her istasyonda iki düğümlü edge kümesi; muayene akışı tamamen yerel | Ek donanım ve uzaktan işletim maliyeti; buna karşılık yerel hız ve süreklilik |
| ADR-002 | Muayene için olay kaynağı | Kayıt değiştirilemez olmalı, düzeltmeler iz bırakmalı (GG-05) | Muayene bağlamında append-only olay deposu + projeksiyonlar | Denetim kolaylığı; projeksiyon ve şema evrimi karmaşıklığı |
| ADR-003 | İstasyon tek yazar modeli | Eşitleme çakışmaları riski | Muayene kayıtlarını yalnızca oluşturan istasyon yazar; merkez kopyalar | Çakışma çözümü basitleşir; istasyonlar arası işlem (tekrar) için önceden indirme gerekir |
| ADR-004 | Transactional outbox + idempotent tüketiciler | Dış sistem ve ağ hataları, en az bir kez teslim | Tüm olay yayımı outbox üzerinden; her tüketici `olay_id` ile idempotent | Veri kaybı yok; ek tablo ve aktarıcı işletimi |
| ADR-005 | Dış sistemler için port-adaptör | U-Net/e-Devlet arayüzleri bilinmiyor (R2) | Soyut portlar, sahte adaptörler, sözleşme testleri | Şartname geldiğinde yalnızca adaptör yazılır; erken uçtan uca test sınırlı |
| ADR-006 | Tarih geçerlilikli referans veri ve kural motoru | Mevzuat ve tarife sık değişiyor (GG-06, R1) | Sürümlü, dört göz onaylı, ileri tarihli dağıtılan kural verisi | Kod değişikliği gerekmez; kural yönetimi için yetkin bir rol gerekir |
| ADR-007 | Kişisel veri kasası ve belirteçleme | KVKK ile 20 yıl saklama birlikte (GG-04, GG-07) | PII ayrı depoda, alan şifreli; diğer veriler yalnızca belirteç taşır | Sızıntı etkisi azalır; kişi bilgisi gereken ekranlarda ek çağrı |
| ADR-008 | Türkiye'de barındırma, açık kaynak yığın | Kamu verisi, yurt dışı aktarım kısıtı varsayımı | PostgreSQL, Kafka, Keycloak, Kubernetes, MinIO, Grafana yığını, iki Türkiye veri merkezi | Lisans maliyeti düşük, taşınabilir; işletim yetkinliği gerekir |
| ADR-009 | Modüler monolit ile başlama | Faz 1'de küçük ekip ve pilot istasyon | Merkez ve edge'de bağlam sınırları korunmuş modüler monolit; yük gerektirince (önce Randevu) ayrıştırma | Hızlı teslim; modül sınırlarının disiplinle korunması gerekir |
| ADR-010 | Randevu için bekleme odası | Yıl sonu 5–10 kat yük (GG-03, R5) | CDN + WAF + bekleme odası + Redis + okuma replikaları | Sistem çökmesi yerine kontrollü bekleme; kullanıcı deneyiminde kuyruk |
| ADR-011 | Kamera görüntüsü istasyonda kalır | 6 ay kamera kaydı merkezde PB ölçeğinde olurdu | NVR'da saklama, merkezde yalnızca indeks ve dışa aktarılan klipler | Ağ ve depolama maliyeti düşük; denetçi erişimi için klip aktarım akışı gerekir |

---

## 15. Riskler, açık sorular ve faz eşleştirmesi

### 15.1 Riskler

| # | Risk | Analiz bağlantısı | Mimari önlem | Kalan risk |
|---|---|---|---|---|
| R1 | Mevzuat sık değişiyor | R1 | Kural motoru, tarih geçerlilikli veri, kodda sabit kural yok | Kural kapsamı dışında kalan yapısal değişiklikler kod gerektirebilir |
| R2 | U-Net / e-Devlet arayüz belgesi yok | R2 | Port-adaptör, sahte adaptör, sözleşme testi | Faz 1 takvimi şartnameye bağımlı; **kritik yol** |
| R3 | Cihaz protokolleri farklı | R3 | Adaptör katmanı, ortak ölçüm şeması, cihaz simülatörü | Kapalı protokollerde üretici desteği gerekir |
| R4 | Bağlantı kesintileri | R4 | Offline-first edge, outbox | Uzun kesintide dış doğrulama (tescil) yapılamaması politika sorunu |
| R5 | Yıl sonu yükü | R5 | Bekleme odası, önbellek, ölçekleme, yük testi | Dış sistemlerin (tescil sorgu) aynı yükü kaldıramaması; önbellek ve kota |
| R6 | Sahte randevu siteleri | R6 | Resmi kanal uyarısı, SMS doğrulama, WAF | Sistem dışı; iletişim ve hukuki süreç gerekir |
| R7 | 2027 işletici devri, veri geçişi | R7, GG-09 | İçe aktarma adaptörleri, geçmiş kayıtlar için ayrı "devralınan kayıt" türü, paralel çalışma | Kaynak veri biçimi bilinmiyor |
| R8 | Edge filosunun işletimi (250+ küme) | Yeni | GitOps, altın imaj, halka dağıtım, uzaktan izleme | Saha müdahalesi için bölgesel teknik ekip gerekir |
| R9 | Çevrimdışı MFA ve yetki kopyası güvenliği | Yeni | TPM, şifreli önbellek, kısa ömürlü yetki kopyası | Uzun çevrimdışı sürede iptal edilen yetkinin geç yansıması |
| R10 | 20 yıllık okunabilirlik | GG-04 | Açık biçimli arşiv paketleri, yıllık geri çağırma tatbikatı | Teknoloji değişimi; periyodik format göçü gerekebilir |
| R11 | KVKK yorumunun belirsizliği | GG-07 | PII kasası, kripto-silme yeteneği, veri envanteri | Hukuki doğrulama yapılmadan saklama süreleri kesinleşmez |

### 15.2 Analizdeki açık sorular ve mimariye etkisi

| # | Açık soru (analiz) | Mimariye etkisi | Mimarinin varsayımı |
|---|---|---|---|
| 1 | Sistem kimin için (işletici adayı, alt işletici, ürün)? | Ürün olacaksa çok kiracılı (multi-tenant) tasarım, kiracıya göre kural seti ve marka gerekir | Tek işletici; bağlam sınırları ileride kiracı ayrımına izin verecek şekilde `isletici_id` alanı korunur |
| 2 | Pilot kaç istasyon? | Faz 1 altyapı boyutu, edge donanım alımı | 1–3 istasyon pilot halkası |
| 3 | Hangi cihaz markaları? | Faz 1 adaptör iş yükü | Hafif araç hattı için en az 1 fren, 1 far, 1 süspansiyon/ön düzen adaptörü |
| 4 | Bulut / on-prem / hibrit, kamu verisi kısıtları? | Barındırma, KMS, yedek konumları | Türkiye'de iki veri merkezi; sağlayıcı bağımsız yığın (K1) |
| 5 | Muhasebe/ERP var mı? | Ödeme ve fatura entegrasyon akışı | ERP'ye olay akışı veya günlük dosya ile entegrasyon; adaptör |

Mimarinin eklediği açık sorular:

6. U-Net gönderimi onay anında mı, rapor sonrası mı bekleniyor; düzeltme gönderimi nasıl kabul ediliyor; idempotency desteği var mı?
7. Tescil/borç sorgusu yapılamadığında kabul devam edebilir mi?
8. Kamera kayıtları için 6 ay alt sınır mı, üst sınır mı; denetçi kamera erişimi uzaktan mı, istasyonda mı?
9. Araç sahibi kimlik bilgisinin 20 yıl muayene kaydıyla birlikte tutulması zorunlu mu?
10. Elektronik rapor ve belge numarası biçimi Bakanlıkça mı belirleniyor?

### 15.3 Faz planı ile bileşen eşleştirmesi

| Bileşen | Faz 1 — MVP (pilot) | Faz 2 | Faz 3 |
|---|---|---|---|
| Randevu | Web + çağrı merkezi, temel kapasite | Mobil, e-Devlet kanalı, bekleme odası tam ölçek | Çoklu bölge aktif-aktif |
| Kabul ve Sıra | Elle plaka girişi, sıra numarası | ANPR, bekleme salonu ekranı | - |
| Ödeme ve Tarife | Tarife sürümleri, POS + nakit, e-Arşiv/e-Fatura | İade senaryolarının tamamı, sanal POS | ERP derin entegrasyonu |
| Muayene İş Akışı | Hafif araç hattı, olay deposu, onay, düzeltme | Ağır araç, motosiklet, traktör hatları; özel muayene | - |
| Cihaz Entegrasyonu | Hafif araç hattı cihaz adaptörleri, simülatör | Ağır araç ve diğer hat cihazları | - |
| Kusur ve Kural Motoru | Kusur tablosu ve tarife sürümleme, sonuç önerisi | Kapasite ve periyot kuralları için yönetim ekranı | Yapay zekâ önerisi (FG-18), yalnızca öneri |
| Raporlama / Belge | PDF rapor, belge numarası | e-Devlet elektronik belge (arayüze bağlı) | - |
| Dış Entegrasyon AG | U-Net (şartnameye bağlı), tescil, ödeme, e-Fatura | e-Devlet, borç sorgu | Geçiş araçları (GG-09) |
| Bildirim | SMS + e-posta | Push | - |
| Personel ve Yetki | Temel roller, MFA, sertifika süresi kontrolü | Vardiya, eğitim takibi, 8 teknisyen kuralı otomasyonu | - |
| Kamera / ANPR | Muayene zaman aralığı ile NVR eşleştirme | ANPR | Görüntü tabanlı öneriler |
| Analitik / Pano | Temel istasyon raporları | Yönetim panosu (FG-16) | Gelişmiş analitik |
| Denetim İzi | Hash zincirli denetim kaydı | Denetçi portalı (FG-17) | - |
| Edge | Sabit istasyon iki düğümlü edge | Seyyar edge (çevrimdışı eşitleme, FG-13) | Filo ölçeğinde otomasyon |
| Altyapı | Tek veri merkezi + yedek, temel gözlemlenebilirlik | İkinci veri merkezi, felaket kurtarma tatbikatı | Çoklu bölge ölçekleme |

Faz 1 kritik yolu: **U-Net şartnamesine erişim** (R2) ve **pilot istasyon cihaz markalarının netleşmesi** (açık soru 3). Bu ikisi gecikirse Faz 1, sahte adaptörlerle laboratuvar hattında tamamlanıp üretime geçiş şartnameye bağlanır.

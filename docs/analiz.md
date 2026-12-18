# Araç Muayene İstasyonu Yönetim Sistemi — Analiz Dokümanı

| | |
|---|---|
| Sürüm | 0.1 (taslak) |
| Tarih | 18 Aralık 2026 |
| Durum | İnceleme bekliyor |
| İlgili doküman | [Mimari](mimari.md) |

---

## 1. Amaç ve kapsam

Bu doküman, bir araç muayene işleticisinin istasyonlarında kullanacağı yazılım sisteminin iş analizini içerir. Sistem; randevudan rapora kadar bir aracın istasyondaki yolculuğunu, muayene hatlarındaki ölçüm cihazlarıyla entegrasyonu, Bakanlık sistemlerine veri aktarımını ve istasyon yönetimini kapsar.

**Kapsam içi**

- Randevu yönetimi (web, mobil, çağrı merkezi, e-Devlet kanalı)
- Araç kabulü, kimlik/ruhsat doğrulama ve sıra yönetimi
- Ödeme ve tahsilat
- Muayene hatlarında iş akışı, cihaz ölçümlerinin otomatik alınması
- Kusur tespiti ve değerlendirmesi (kusurlar tablosu)
- Muayene raporu ve elektronik belge üretimi
- Muayene tekrarı ve özel muayeneler
- Bakanlık otomasyon sistemine (U-Net) gerçek zamanlı veri aktarımı
- Kamera kayıtlarının muayeneyle ilişkilendirilmesi
- Personel, vardiya ve yetki yönetimi
- Sabit, seyyar, traktör ve motosiklet istasyonları
- Yönetim raporları ve denetim kayıtları

**Kapsam dışı (ilk sürüm)**

- Muhasebe/ERP'nin kendisi (yalnızca entegrasyon)
- Cihazların gömülü yazılımları
- Egzoz emisyon ölçümü için ayrı yetkilendirme süreçleri (yalnızca ölçüm verisinin alınması kapsamda)
- İstasyon inşaatı, tesis yönetimi

## 2. Bağlam

- Türkiye'de araç muayenesi, Ulaştırma ve Altyapı Bakanlığı denetiminde imtiyaz sözleşmesiyle yetkilendirilmiş bir işletici tarafından yapılır. Bugünkü işletici TÜVTÜRK'tür. **15 Ağustos 2027'den itibaren** hizmet 2027–2047 dönemi için **TURKA** markasıyla yeni işleticiye geçecek.
- Temel mevzuat: *Araç Muayene İstasyonlarının Açılması, İşletilmesi ve Araç Muayenesi Hakkında Yönetmelik* (6 Ocak 2021, RG 31356). Yönetmelik 2023, 2024 ve en son **9 Ekim 2026 (RG 33395)** tarihinde değiştirildi. Son değişiklik idari şartları denetim kapsamına aldı ve işleticiye 17.376 TL ile 100.000 TL arasında kademeli para cezası getirdi.
- Sektör yönü: otomasyon ağırlıklı "yeni nesil muayene", yapay zekâ destekli değerlendirme (teknisyenin yerine geçmeden), bekleme salonu ekranlarından muayene takibi, kartla komisyonsuz ödeme.

> **Uyarı:** Aşağıdaki mevzuat kuralları 2021 metnine dayanır. Sonraki değişikliklerle birlikte bir hukuk/mevzuat uzmanı tarafından doğrulanmalıdır. Sistem bu kuralları kodda sabit tutmamalı, yapılandırılabilir kural olarak yönetmelidir (bkz. GG-06).

## 3. Paydaşlar ve aktörler

| Aktör | Rolü | Sistemle etkileşimi |
|---|---|---|
| Araç sahibi / sürücü | Muayene hizmetini alan | Randevu, ödeme, durum takibi, rapor görüntüleme |
| Danışma / kabul görevlisi | Aracı kabul eder | Plaka/ruhsat kontrolü, sıra numarası, ödeme |
| Teknisyen | Hatta muayeneyi yapar | Mobil/terminal ekranında kontrol listesi, kusur girişi |
| İstasyon amir yardımcısı | Muayeneden ortak sorumlu | Sonucu onaylar, itirazları inceler (en fazla 8 teknisyeni denetler) |
| İstasyon amiri | İstasyonun sorumlusu | Kapasite, personel, günlük kapanış, raporlar |
| Bölge / merkez yönetimi | Çoklu istasyon yönetimi | Performans panoları, kural ve tarife yönetimi |
| Bakanlık (U-Net) | Düzenleyici | Gerçek zamanlı muayene verisi, tescil kontrolü |
| e-Devlet | Kamu kanalı | Randevu ve elektronik rapor |
| Emniyet / tescil sistemleri | Araç kaydı | Araç bilgisi ve tescil durumu sorgusu |
| Denetçi | Bakanlık denetimi | Kayıtlara, kamera görüntülerine, denetim izine erişim |
| Ödeme kuruluşu | Tahsilat | Kart, nakit, sanal POS |

## 4. Mevcut süreç (yüksek seviye)

```mermaid
flowchart LR
  A[Randevu] --> B[İstasyona geliş]
  B --> C[Kabul: plaka / ruhsat / borç kontrolü]
  C --> D[Ödeme]
  D --> E[Sıra / hat ataması]
  E --> F[Muayene hattı: görsel + cihaz testleri]
  F --> G[Kusur değerlendirmesi]
  G --> H{Sonuç}
  H -->|Kusursuz / Hafif kusur| I[Onay + rapor + U-Net]
  H -->|Ağır kusur / Emniyetsiz| J[Ret + rapor + U-Net]
  J --> K[1 ay içinde muayene tekrarı]
  K --> F
```

## 5. İş süreçleri ayrıntısı

### 5.1 Randevu

- Kanallar: web, mobil uygulama, çağrı merkezi, e-Devlet.
- Girdiler: plaka, ruhsat seri no, il/istasyon, tarih-saat, araç sınıfı.
- Kontroller: araç kaydının varlığı, muayene türü (periyodik, tekrar, özel), muayene tarihi, randevuyu engelleyen borç durumu (mevzuat ve entegrasyonla netleşmeli).
- Kapasite: istasyon + hat tipi + zaman dilimi bazında; araç sınıfına göre süre (hafif araç ~15 dk, traktör/motosiklet ~7 dk, ağır araç 20–30 dk).
- Randevu ücretsizdir. Sistem kullanıcıyı resmi kanallar dışındaki ücret taleplerine karşı uyarmalı (sahte site sorunu sık yaşanıyor).
- Bildirim: SMS / e-posta / push hatırlatma, iptal ve değişiklik.

### 5.2 Kabul ve sıra

- Plaka okuma (ANPR kamera) ile otomatik tanıma; randevuyla eşleştirme.
- Ruhsat ve araç bilgisinin tescil sisteminden doğrulanması.
- Kapanıştan 30 dakika öncesine kadar gelen araçlara sıra numarası verilir ve hizmet zorunludur.
- Bekleme salonu ekranı: sıra, hat, muayene adımı.

### 5.3 Ödeme

- Ücret tarifesi yıllık değişir. Tarife tarihe bağlı tutulmalı: ücret, randevu tarihine göre değil **muayene gününde yürürlükteki tarifeye** göre hesaplanır.
- Muayene tekrarı, 1 ay içinde ve kurallara uygunsa ücretsiz.
- Kart, nakit, sanal POS; e-Arşiv / e-Fatura üretimi.
- İade ve iptal senaryoları.

### 5.4 Muayene hattı

- Hat tipleri: hafif araç, ağır araç, motosiklet, traktör, seyyar.
- Adımlar: kimlik eşleştirme (şase no), görsel kontroller, fren, süspansiyon, far ayarı, ön düzen (yanal kayma), lastik diş derinliği, gürültü, gaz kaçağı, alt kontrol (çukur/lift), gerekirse egzoz emisyonu.
- Cihaz sonuçları **elle girilmeden**, doğrudan cihazdan alınmalı ve değiştirilemez şekilde saklanmalı.
- Teknisyen tablet/terminalde araç sınıfına uygun kontrol listesini görür. Kusurlar tablosundan kod seçer, gerekirse fotoğraf ekler.
- Her adım zaman damgalı. Kamera kaydı muayene kimliğiyle eşleştirilir.

### 5.5 Kusur değerlendirmesi ve sonuç

| Derece | Sonuç | Sonrası |
|---|---|---|
| Kusursuz | Onay | Rapor |
| Hafif kusur | Onay | Kusurlar rapora yazılır, sahibine bildirilir |
| Ağır kusur | Ret | 1 ay içinde onarım ve muayene tekrarı |
| Emniyetsiz | Ret | Araç trafiğe çıkamaz; 1 ay içinde tekrar |

- Kusurlar tablosu Bakanlıkça belirlenir. Her kusurun kodu, derecesi, geçerlilik başlangıç/bitiş tarihi ve araç sınıfı vardır. Sistem tabloyu **tarih geçerlilikli sürümler** hâlinde tutar.
- Amir yardımcısı sonucu onaylar. Onay sonrası kayıt yalnızca tanımlı düzeltme akışıyla değiştirilebilir (eski değer korunur, gerekçe zorunlu).

### 5.6 Rapor ve Bakanlık entegrasyonu

- Muayene raporu: yalnızca mevzuatın izin verdiği alanlar (yönetmelik eki). PDF + elektronik belge (e-Devlet).
- U-Net'e gerçek zamanlı aktarım. Tescil kontrolleri bu veriye dayanır.
- Bağlantı kesintisinde kuyruğa alma ve sonradan gönderme. Altyapı arızaları 2 iş günü içinde giderilmeli (izleme ve alarm gerekir).
- Kilometre bilgisi raporda yer alır, ancak işletici doğruluğundan sorumlu tutulmaz. Arayüzde "beyan edilen değer" olarak gösterilmeli.

### 5.7 Muayene tekrarı ve özel muayene

- Tekrar: aynı veya aynı ildeki başka sabit istasyonda, 1 ay içinde. Sistem önceki muayeneyi bulup yalnızca ilgili kusurları yeniden kontrol ettirir.
- Özel muayene: kaza sonrası, tadilat, Bakanlıkça gerekli görülen durumlar; gecikme ücretleri bu türe özgü kurallarla.

### 5.8 Seyyar istasyonlar

- Sabit istasyona bağlı, onaylı çalışma programına göre hizmet verir.
- Araç takip sistemi zorunlu (Bakanlık izleyebilmeli). Arıza 3 iş günü içinde giderilmeli.
- Zayıf veya kesik bağlantıda **çevrimdışı çalışma** ve sonradan eşitleme gerekir.

### 5.9 Personel ve yetki

- Roller: kabul görevlisi, teknisyen, amir yardımcısı, istasyon amiri, bölge yöneticisi, denetçi, sistem yöneticisi.
- Kurallar: her hatta en az bir teknisyen; amir yardımcısı başına en fazla 8 teknisyen; yıllık eğitim takibi; sertifika ve ehliyet geçerlilik kontrolü (süresi dolmuş personel muayene yapamaz).

## 6. Fonksiyonel gereksinimler

| Kod | Gereksinim | Öncelik |
|---|---|---|
| FG-01 | Araç sahibi plaka ve ruhsat seri no ile randevu alabilmeli, değiştirebilmeli, iptal edebilmeli | Zorunlu |
| FG-02 | Kapasite; istasyon, hat tipi ve araç sınıfına göre süre bazlı hesaplanmalı | Zorunlu |
| FG-03 | Kabulde ANPR ile plaka tanınmalı ve randevuyla eşleşmeli | Yüksek |
| FG-04 | Ücret, muayene günündeki tarifeye göre hesaplanmalı; tekrar muayene kuralları uygulanmalı | Zorunlu |
| FG-05 | Cihaz ölçümleri cihazdan otomatik alınmalı; elle giriş yalnızca yetkili ve gerekçeli olmalı | Zorunlu |
| FG-06 | Teknisyen, araç sınıfına göre filtrelenmiş kusur listesinden kod seçebilmeli | Zorunlu |
| FG-07 | Sistem kusur derecelerine göre sonucu önermeli; amir yardımcısı onaylamalı | Zorunlu |
| FG-08 | Rapor PDF ve elektronik belge olarak üretilmeli; yalnızca izinli alanları içermeli | Zorunlu |
| FG-09 | Sonuçlar U-Net'e gerçek zamanlı gönderilmeli; hata durumunda tekrar denenmeli | Zorunlu |
| FG-10 | Muayene tekrarı önceki muayeneyle ilişkilendirilmeli ve süre kontrolü yapılmalı | Zorunlu |
| FG-11 | Kamera kayıtları muayene kimliği ve zaman damgasıyla ilişkilendirilmeli | Zorunlu |
| FG-12 | Bekleme salonu ve mobil uygulamada canlı muayene durumu gösterilmeli | Orta |
| FG-13 | Seyyar istasyonlar çevrimdışı çalışabilmeli ve eşitlenebilmeli | Yüksek |
| FG-14 | Personel sertifika/ehliyet süresi dolduğunda muayene yetkisi otomatik kapanmalı | Yüksek |
| FG-15 | Kusurlar tablosu ve tarifeler tarih geçerlilikli sürümlerle yönetilmeli | Zorunlu |
| FG-16 | Yönetim panosu: istasyon doluluğu, bekleme süresi, ret oranları, hat verimi | Orta |
| FG-17 | Denetçi salt-okunur erişimle kayıt, kamera ve denetim izine ulaşabilmeli | Yüksek |
| FG-18 | Yapay zekâ destekli öneri (ör. fotoğraftan lastik/far kusuru önerisi) yalnızca öneri olmalı, karar teknisyende kalmalı | Düşük (faz 2) |

## 7. Fonksiyonel olmayan gereksinimler

| Kod | Gereksinim |
|---|---|
| GG-01 **Erişilebilirlik** | İstasyon içi işlemler merkez bağlantısı kesilse de sürmeli (yerel çalışma + eşitleme). Merkez hizmetleri hedef %99,9 |
| GG-02 **Performans** | Kabul ekranı < 2 sn; cihaz ölçümü ekrana < 1 sn; randevu sorgusu < 1 sn (p95) |
| GG-03 **Ölçek** | ~250 istasyon, ~34 milyon araç, yoğun dönemde (yıl sonu, tarife değişimi öncesi) randevu trafiğinde 5–10 kat artış |
| GG-04 **Veri saklama** | Elektronik muayene kayıtları 20 yıl; fiziksel evrak 5 yıl; kamera kaydı en az 6 ay |
| GG-05 **Değiştirilemezlik** | Kaydedilen muayene verisi değiştirilemez; düzeltmeler ek kayıt olarak, gerekçe ve kullanıcıyla tutulur (denetim izi) |
| GG-06 **Yapılandırılabilir kurallar** | Kusur tablosu, tarifeler, süreler, kapasite kuralları ve periyotlar kod değişikliği olmadan güncellenebilmeli |
| GG-07 **Güvenlik** | KVKK uyumu; rol tabanlı yetki; personel için çok faktörlü giriş; kişisel verilerin şifrelenmesi; yönetici işlemlerinin kaydı |
| GG-08 **Gözlemlenebilirlik** | Cihaz, hat, U-Net bağlantısı ve kuyruk durumu için izleme ve alarm (2 iş günü arıza süresi kuralı) |
| GG-09 **Geçiş** | Mevcut işleticiden devirde geçmiş muayene verisinin aktarımı ve paralel çalışma dönemi |
| GG-10 **Kullanılabilirlik** | Hat ekranları eldivenle, gürültülü ortamda kullanılabilir; Türkçe; erişilebilir müşteri arayüzleri |

## 8. Temel veri varlıkları

- **Araç**: plaka, şase no, sınıf, tescil tarihi, son muayene, sonraki muayene tarihi
- **Araç sahibi**: kimlik bilgileri (KVKK kapsamında en az veri)
- **Randevu**: istasyon, zaman dilimi, araç, kanal, durum
- **Muayene**: tür, istasyon, hat, personel, başlangıç/bitiş, sonuç, ilişkili tekrar
- **Ölçüm**: cihaz, değer, birim, zaman, ham veri
- **Kusur kaydı**: kusur kodu (tablo sürümü), derece, not, fotoğraf
- **Rapor**: belge numarası, PDF, e-belge durumu, U-Net gönderim durumu
- **Ödeme**: tutar, tarife sürümü, yöntem, fatura
- **Personel**: rol, sertifikalar, eğitimler, istasyon ataması
- **İstasyon / hat / cihaz**: tip, kapasite, kalibrasyon tarihi, durum
- **Kamera kaydı**: muayene ile ilişki, saklama süresi

## 9. Entegrasyonlar

| Sistem | Yön | Not |
|---|---|---|
| U-Net (Bakanlık) | Giden, gerçek zamanlı | Muayene sonuçları; kesintide kuyruk |
| e-Devlet | Çift yönlü | Randevu, elektronik rapor |
| Tescil / araç bilgi sistemi | Gelen | Araç ve ruhsat doğrulama |
| Borç sorgulama | Gelen | Randevuyu engelleyen borçlar (kapsam netleşmeli) |
| Ödeme kuruluşları | Çift yönlü | POS, sanal POS, iade |
| e-Fatura / e-Arşiv | Giden | Gelir İdaresi entegratörü |
| SMS / e-posta / push | Giden | Bildirimler |
| Muayene cihazları | Gelen | Fren, süspansiyon, far, ön düzen, lastik, gürültü, emisyon (üretici protokolleri farklı) |
| Kamera / NVR, ANPR | Gelen | Kayıt eşleştirme, plaka tanıma |
| Araç takip (seyyar) | Giden | Bakanlık izlemesi |

## 10. Riskler ve açık konular

| # | Konu | Etki | Öneri |
|---|---|---|---|
| R1 | Mevzuat sık değişiyor (son değişiklik Ekim 2026) | Uyumsuzluk cezası | Kural motoru + mevzuat takibi sorumlusu |
| R2 | U-Net ve e-Devlet arayüz belgeleri erişimi | Entegrasyon gecikmesi | Bakanlıktan teknik şartname erken talep edilmeli |
| R3 | Cihaz üreticilerinin farklı protokolleri | Yüksek entegrasyon maliyeti | Cihaz adaptör katmanı, ortak ölçüm şeması |
| R4 | İstasyon bağlantı kesintileri | Hizmet durması | Yerel (edge) çalışma modeli |
| R5 | Yıl sonu yoğunluğu ve tarife değişimi | Randevu sisteminde aşırı yük | Ölçeklenebilir randevu servisi, bekleme kuyruğu |
| R6 | Sahte randevu siteleri | İtibar ve kullanıcı mağduriyeti | Doğrulanmış kanallar, uyarılar, SMS doğrulama |
| R7 | 2027 işletici devri | Veri geçişi ve paralel çalışma | Geçiş planı ve veri aktarım araçları |

**Açık sorular**

1. Bu sistem kimin için? İşletici adayı, alt işletici veya bir yazılım ürünü olarak mı konumlanacak?
2. Kaç istasyonla başlanacak (pilot)?
3. Hangi cihaz markaları kullanılacak?
4. Bulut mu, yerinde (on-prem) mi, hibrit mi? Kamu verisi barındırma kısıtları var mı?
5. Mevcut bir muhasebe/ERP sistemi var mı?

## 11. Önerilen fazlar

| Faz | İçerik |
|---|---|
| Faz 1 — MVP (pilot istasyon) | Randevu, kabul, ödeme, hafif araç hattı, kusur girişi, rapor, U-Net aktarımı, temel roller |
| Faz 2 | Ağır araç / motosiklet / traktör hatları, seyyar istasyon (çevrimdışı), ANPR, bekleme salonu ekranı, yönetim panosu |
| Faz 3 | Yapay zekâ destekli öneriler, gelişmiş analitik, çoklu bölge ölçekleme, geçiş araçları |

## Kaynaklar

- Araç Muayene İstasyonlarının Açılması, İşletilmesi ve Araç Muayenesi Hakkında Yönetmelik, RG 06.01.2021 / 31356
- Yönetmelik değişikliği, RG 09.10.2026 / 33395
- TURKA devir sürecine ilişkin kamuya açık haberler (2025–2026)

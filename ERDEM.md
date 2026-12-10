# SPEC.md – Final Projesi Spesifikasyonu

**BLP211 Mobil Programlama · Final Projesi**

| | |
|---|---|
| Ad Soyad | Seyit Erdem Boynueğri |
| Öğrenci No | 25380101032 |
| Uygulamanın adı | Freelance Defterim |
| Sürüm | 1.0 |
| Tarih | 10.12.2026 |

---

## 1. Uygulamanın özeti

Freelance Defterim, serbest çalışan birinin aldığı işleri, müşterilerini, ücretleri ve teslim tarihlerini tek bir yerde tutan bir uygulamadır. Grafik tasarım, yazılım gibi alanlarda freelance çalışan öğrenciler ve yeni başlayanlar kullanır. İşler WhatsApp mesajlarına, notlara ve akla dağılınca hangi işin ne durumda olduğu ve hangi teslimin yaklaştığı unutulur; uygulama bunu tek listede, tek bakışta gösterir.

## 2. Kapsam

### 2.1 Zorunlu özellikler

1. İş listesi görüntülenir; her satırda işin adı, müşteri adı, teslim tarihi ve durumu (Bekliyor / Devam ediyor / Teslim edildi) yer alır.
2. Yeni iş eklenir (iş adı, müşteri adı, ücret, teslim tarihi); yeni iş "Bekliyor" durumuyla başlar.
3. Bir işe dokununca o işin tüm bilgilerinin göründüğü detay sayfası açılır.
4. Detay sayfasında işin durumu değiştirilir; listeye dönünce yeni durum görünür.
5. İşler uygulama kapatılıp açıldığında kaybolmaz.

### 2.2 Vakit kalırsa

- İş silme
- Listenin üstünde, henüz teslim edilmemiş işlerin toplam ücretinin gösterilmesi
- Listeyi duruma göre süzme (yalnızca "Devam ediyor" olanları gösterme gibi)

### 2.3 Kapsam dışı

- Kullanıcı girişi ve hesap yok.
- Fatura ya da PDF oluşturma yok.
- Online ödeme, banka bağlantısı veya döviz yok; ücret yalnızca TL'dir.
- Bildirim ve teslim tarihi hatırlatması yok.
- Bulut yedekleme ya da cihazlar arası senkronizasyon yok.
- Eklenmiş bir işin adını, müşterisini, ücretini veya tarihini sonradan düzenleme yok; yalnızca durumu değişir.

## 3. Ekranlar ve akış

| Ekran | Üzerinde ne var? | Buradan nereye gidilir? |
|---|---|---|
| İş listesi | İş satırları (ad, müşteri, teslim tarihi, durum), "İş ekle" düğmesi | İş ekle, İş detayı |
| İş ekle | İş adı, müşteri adı ve ücret kutuları; teslim tarihi seçimi (takvimden); "Kaydet" düğmesi | Kaydedince listeye döner |
| İş detayı | Seçilen işin tüm bilgileri, durum seçimi (üç seçenek), "Güncelle" düğmesi | Geri okuyla listeye döner |

Listeden detay ekranına, dokunulan işin bilgileri gönderilir.

Akış: Liste → İş ekle → Liste; Liste → Detay → Liste

## 4. Kullanıcı senaryoları

1. Kullanıcı uygulamayı ilk kez açar; liste boştur ve "Henüz iş eklemedin" yazısı görünür.
2. Kullanıcı "İş ekle"ye dokunur, bilgileri girip kaydeder; iş listenin sonunda "Bekliyor" durumuyla görünür.
3. Kullanıcı iş adı kutusunu boş bırakıp kaydetmeye çalışır; iş eklenmez ve "İş adı boş olamaz" uyarısı görünür.
4. Kullanıcı ücret kutusunu boş bırakır ya da 0 yazar; iş eklenmez ve "Geçerli bir ücret gir" uyarısı görünür.
5. Kullanıcı teslim tarihi seçmeden kaydetmeye çalışır; iş eklenmez ve "Teslim tarihi seç" uyarısı görünür.
6. Kullanıcı listede bir işe dokunur; o işin adı, müşterisi, ücreti, teslim tarihi ve durumu detay sayfasında görünür.
7. Kullanıcı detayda durumu "Teslim edildi" yapıp günceller; listeye dönünce o işin satırında "Teslim edildi" yazar.
8. Kullanıcı uygulamayı kapatıp yeniden açar; eklediği işler ve durumları aynen durur.

## 5. Veri

| Bilgi | Alanları |
|---|---|
| İş | iş adı, müşteri adı, ücret (TL), teslim tarihi, durum |

Veri nerede durur? Cihazda kalıcı; çünkü bir freelance iş günler, haftalar sürer ve uygulama kapanınca kayıtlar silinmemelidir.

## 6. Kısıtlar ve kurallar

- Flutter ile yazılacak; Android emülatör ve gerçek telefonda çalışacak.
- Kullanılacak ek paketler: yalnızca shared_preferences (işleri kalıcı kaydetmek için).
- Bu belgede yazmayan özellik eklenmeyecek.
- Değişken ve sınıf adları İngilizce olacak; ekranda görünen tüm yazılar Türkçe olacak.
- Ücret kuruşsuz, tam sayı TL olarak girilecek ve binlik ayraçla gösterilecek (örnek: 2.500 TL).
- Tarihler gün.ay.yıl biçiminde gösterilecek (örnek: 20.12.2026).
- Durum yalnızca üç değerden biri olabilir: Bekliyor, Devam ediyor, Teslim edildi.

## 7. Kabul ölçütleri

| No | Özellik | Adım | Beklenen sonuç |
|---|---|---|---|
| K1 | İş ekleme | Listede "İş ekle"ye dokun; iş adı "Logo tasarımı", müşteri "Ali Usta Kafe", ücret "2500" yaz; takvimden 20.12.2026'yı seç; "Kaydet"e dokun | Liste sayfasına dönülür; son satırda "Logo tasarımı – Ali Usta Kafe – 20.12.2026 – Bekliyor" görünür |
| K2 | Boş ad denetimi | "İş ekle"de iş adı kutusunu boş bırakıp "Kaydet"e dokun | Sayfa kapanmaz; "İş adı boş olamaz" uyarısı görünür |
| K3 | Ücret denetimi | "İş ekle"de ücret kutusuna "0" yaz, diğer alanları doldurup "Kaydet"e dokun | Sayfa kapanmaz; "Geçerli bir ücret gir" uyarısı görünür |
| K4 | Detay açma | Listede "Logo tasarımı" satırına dokun | Detay sayfası açılır; başlıkta "Logo tasarımı", altında "Ali Usta Kafe", "2.500 TL", "20.12.2026" ve "Bekliyor" yazar |
| K5 | Durum güncelleme | Detayda durumu "Teslim edildi" seç, "Güncelle"ye dokun, geri okuna dokun | Listede "Logo tasarımı" satırında "Teslim edildi" yazar |
| K6 | Kalıcılık | Uygulamayı tamamen kapat ve yeniden aç | "Logo tasarımı" satırı ve "Teslim edildi" durumu durur |

## 8. Açık sorular ve varsayımlar

- Aynı adla iki iş eklenebileceğini varsaydım (aynı müşteriye iki ayrı logo işi olabilir).
- Geçmiş tarihli iş eklenebileceğini varsaydım; işi uygulamaya geç giren biri de kaydedebilmeli.
- Liste sırası: şimdilik eklenme sırası. Teslim tarihine göre sıralamanın daha kullanışlı olup olmayacağına henüz karar vermedim.
- Teslim tarihi geçmiş ama teslim edilmemiş işlerin farklı renkte gösterilip gösterilmeyeceğine henüz karar vermedim; şimdilik ayrı bir gösterim yok.

## 9. Değişiklik günlüğü

| Sürüm | Tarih | Ne değişti? | Neden? |
|---|---|---|---|
| 1.0 | 10.12.2026 | İlk sürüm | - |

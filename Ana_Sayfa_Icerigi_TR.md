# Varkeep Ana Sayfa Rehberi ve Özellik Özeti

> Bu belge; Varkeep'in ana ekranını, garanti takibini, araçlarını ve güvenlik özelliklerini anlatan resmî kullanım kılavuzudur. Son güncelleme: 24 Aralık 2026.

---

## 1. Genel Bakış ve Çevrimdışı (Offline-First) Mimari

Varkeep; satın aldığınız ürünlerin garanti sürelerini, iade sürelerini, faturalarını ve mülkiyet kanıtlarını takip eden bağımsız bir dijital envanter ve kasa uygulamasıdır. Mevcut sürüm ücretsizdir: tüm özellikler sınırsız açıktır, reklam ve uygulama içi satın alma yoktur.

- **Çevrimdışı ve Yerel Depolama:** Kayıtlarınız, faturalarınız ve fotoğraflarınız cihazınızdan çıkmaz; Varkeep sunucusu, kullanıcı hesabı veya bulut veritabanı yoktur. Uygulama içinde Firebase, Crashlytics, reklam veya üçüncü taraf analitik SDK'sı yoktur (1.2.0 ve sonrası; bkz. Gizlilik Politikası).
- **Şifreli Yerel Kasa:** Kayıtlarınız AES-256 ile şifrelenmiş bir veritabanında (SQLCipher) saklanır. Fatura fotoğrafları, belgeler ve videolar cihazınızda uygulamanın özel depolama alanında tutulur.
- **Kullanıcı Sorumluluğu ve Yedekleme:** Verileriniz yalnızca cihazınızda bulunduğundan düzenli yedek almak sizin sorumluluğunuzdadır. Cihazınız kaybolur, sıfırlanır veya bozulursa geliştirici verilerinizi kurtaramaz. **Ayarlar > Veri Yönetimi > Yedekle (Dışa Aktar)** ile şifreli `.vcb` dosyasını dilerseniz parolayla koruyarak seçtiğiniz yere kaydedin; aynı veya yeni telefonda **Geri Yükle (İçe Aktar)** ile geri getirin.

---

## 2. Üst Uygulama Çubuğu

- **Takvim:** Takvim simgesi, garanti bitiş tarihlerini gösteren aylık bir takvim açar. Bir güne dokunarak o gün süresi dolan ürünleri görebilirsiniz. Tekrarlanan belge ve abonelikler her dönemde görünür.
- **Kullanım Rehberi & S.S.S.:** Soru işareti simgesi; yedekleme, gizlilik, tarama, raporlar ve diğer konulardaki uygulama içi cevapları açar.
- **Ayarlar:** Dişli simgesi ayarlar ekranını açar (içeriği 8. bölümün sonunda).
- **Seçim Modu:** Herhangi bir garanti kartına uzun basarak seçime başlayın. Üst çubuk seçilen ürün sayısını gösterir; tümünü tek seferde çöp kutusuna taşıyabilir veya seçimi iptal edebilirsiniz.

---

## 3. Kayıtlı Ürünler Kartı

Listenin en üstündeki kart, kayıtlı ürünlerinizin toplam değerini gösterir.

- **Para Birimine Göre Toplamlar:** Tutarlar her para birimi için ayrı toplanır (örneğin ₺, $, €, ¥); para birimleri birbirine çevrilmez.
- **Döküm:** Karta dokunarak para birimi bazındaki dökümü açıp kapatabilirsiniz.

---

## 4. Arama, Sıralama ve Filtreleme

- **Arama Çubuğu:** Yazdıkça listeyi ürün adına veya kategoriye göre süzer. Tek dokunuşla temizleme düğmesi vardır.
- **Sıralama Çipleri:** **Eklenme Tarihi**, **Bitiş Tarihi** ve **İsim**. Seçili çipe tekrar dokunarak sırayı tersine çevirebilirsiniz.
- **Para Birimi Filtresi:** **Tüm Ürünler**'i veya yalnızca tek bir para birimiyle kaydedilmiş ürünleri gösterir.

---

## 5. Garanti Kartları

Her kart; ürün görselini veya simgesini, ürün adını, kategorisini (Elektronik, Giyim & Moda, Ev & Yaşam, Otomotiv, Kişisel Bakım, Diğer), fiyatını ve bir geri sayım rozetini gösterir:

- **Tema rengi:** 30 gün veya daha fazla kaldı.
- **Sarı (açık temada koyu kehribar):** 30 günden az kaldı.
- **Kırmızı:** 3 günden az kaldı. Son 24 saatte rozet saat, dakika ve saniye olarak geri sayar.
- **Koyu kırmızı:** Garantinin süresi doldu.
- **Gri “Fiş” etiketi:** Bitiş tarihi girilmemiş kayıt. Geri sayım göstermez.

Ürün detayını açmak için karta dokunun; seçim modunu başlatmak için uzun basın. Garanti bitiş tarihleri, QR transferiyle gelen ek garanti süresini de içerir.

---

## 6. Ürün Ekleme (+ Düğmesi)

Sağ alt köşedeki `+` düğmesi üç seçenek sunar:

- **Elle Ekle:** Ürün adı, simge, fiyat ve para birimi, kategori, bitiş tarihi ve **İade Hakkı** (1–90 gün, varsayılan 14 gün) alanlarını içeren form. Bitiş tarihini boş bırakırsanız kayıt fiş olarak saklanır: fiyatı toplam değere girer ve iade hatırlatması çalışır, garanti sayılarına, takvime ve bitiş bildirimlerine girmez. Diğer alanlar **Ayrıntılar** bölümündeki kutulardadır ve isteğe bağlıdır. Buradaki **Belge** kutusuyla tek seferde en fazla 5 fotoğraf veya PDF ekleyebilirsiniz (büyük fotoğraflar otomatik küçültülür, PDF en fazla 50 MiB); ayrıca ürün görseli ve kanıt videosu ekleyebilir, fiziksel kopyanın nerede durduğunu kaydedersiniz. **Seri Giriş Modu**, kaydettikten sonra formu açık tutarak arka arkaya birden çok ürün girmenizi sağlar.
- **Cümleyle ekle:** Formun üstündeki alana bildiklerinizi istediğiniz sırayla yazın, ör. *Buzdolabı 24 ay 15.000 TL*. Varkeep ad, fiyat, satın alma ve bitiş tarihi, iade süresi ve saklama yerini siz yazarken ilgili alanlara yerleştirir. Kaydetmeden önce kontrol edin. Bu alan test aşamasındadır. **Sesle söyle** düğmesiyle konuşarak da yazabilirsiniz; ses yalnızca telefonunuzda yazıya çevrilir, desteklemeyen telefonlarda bu özellik kapalıdır.
- **Garanti Yakala:** Fiş, fatura veya garanti belgesinin fotoğrafını çekin ya da seçin. Metin cihazınızda okunur; ürün adı, fiyat, para birimi ve tarihler önerilir, belgede açıkça yazmayan değerler "Tahmini" olarak işaretlenir. Kaydetmeden önce alanları mutlaka orijinal belgeyle karşılaştırın. Taranan görsel ürünün belgelerine eklenir.
- **Termal Fiş Kurtarıcı:** Silikleşmiş termal fişleri okunabilir hâle getirir: gölgeyi ve lekeyi ayıklar, soluk harf çizgilerini kumlanmadan ayırıp koyulaştırır; tamamen silinmiş yazıyı geri getiremez ve sonuçları kendi arşivinde saklar.

Listeyi aşağı kaydırdığınızda başa dönme düğmesi belirir.

---

## 7. Ürün Detayı

- **Faturalar ve Belgeler:** Eklenen tüm fotoğraf ve PDF'ler; birine dokunarak tam boyutta görüntüleyin veya PDF'i açın.
- **Olası İade Aktif:** Girdiğiniz iade süresinde kalan günleri gösterir. İade koşulları ülkeye ve kategoriye göre değişir.
- **Kanıt Videosu:** Zaman damgalı kanıt videosunu oynatın veya indirin.
- **Takvime ekle:** Bitiş tarihini telefonunuzun takvim uygulamasına hazır etkinlik olarak gönderir. Belge düzenleme sayfasında da vardır.
- **Servis Geçmişi:** Başlık, açıklama ve ücret içeren servis kayıtları ekleyin.
- **Seçenekler menüsü:** **Düzenle**, **Paylaş / Satış İlanı** (hazır bir satış metnini kopyalar), **PDF Sertifikası Oluştur**, **Kanıt Videosunu Paylaş**, **QR ile Aktar** (başka telefona), **Fiziksel Kopya Nerede?** ve **Sil** (ürünü çöp kutusuna taşır).

---

## 8. Alt Gezinme Çubuğu

- **Garantiler (Ana Sayfa):** Envanter listeniz ve Kayıtlı Ürünler kartı.
- **Belgeler:** Araç muayenesi, pasaport, sözleşme veya bakım gibi süresi dolan belgeleri ve tarihleri takip edin. Her kayıtta başlık, kategori, isteğe bağlı kısa etiket, bitiş tarihi, kaç gün önce hatırlatılacağı, not ve 5 adede kadar fotoğraf veya PDF bulunur. Abonelik gibi aylık veya 3 aylık kayıtlar kendiliğinden yenilenir. Bir kayda basılı tutarak birden çok belge seçip birlikte silebilirsiniz.
- **Analiz:** Toplam Ürün Değeri, Yaklaşan Bitişler, ürün sayısı, Ortalama Garanti Ömrü, En Değerli Ürün, Kategori Dağılımı ve son 6 ayın Aylık Girişleri. Fişler garantilerden ayrı sayılır. Tüm hesaplamalar cihazınızda yapılır.
- **Araçlar:**
  - **QR ile Al:** Ürünü eklemek için gönderen telefondaki QR kodu tarayın. QR kod ürün adı, fiyat, para birimi, tarihler, ek garanti süresi ve kategori bilgilerini okunabilir biçimde taşır; fotoğraflar ve belgeler aktarılmaz. Kod 10 dakika geçerlidir; imzalı olmadığından göndereni kanıtlamaz. Yalnızca tanıdığınız birinin gösterdiği kodu ekleyin.
  - **Termal Fiş Kurtarıcı**
  - **Ürün Listesini Paylaş:** Tüm ürünlerinizi PDF ya da Excel (CSV) dosyası olarak paylaşır.
  - **Eşya Videosu** kanıt videosu özelliğini anlatır; **Uygulama Rengi** dokunduğunuz rengi hemen uygular.
  - **Süre ve Tarih Hesaplayıcı:** Başlangıç tarihine 14 gün, 6 ay veya 1, 2, 3, 5 ya da 10 yıl ekleyip bitiş tarihini ve kalan günü gösterir; sonucu yeni garanti veya belge olarak kaydedebilirsiniz.
- **Ayarlar (sağ üstteki dişli simgesi):**
  - **Genel Ayarlar:** Tema Seçimi (sistem, açık, koyu), Tema Vurgusu, Animasyonlu Arka Plan, Uygulama Dili, Bildirim Tercihleri ve Hatırlatma ayarları.
  - **Veri Yönetimi:** Uygulama kilidi (parmak izi, yüz veya ekran kilidi), Yedekle (Dışa Aktar), Geri Yükle (İçe Aktar), Çöp Kutusu (ürünleri geri yükleyin veya kalıcı olarak silin) ve Tüm Verileri Sıfırla (iki kez onay ister).
  - **Hakkında:** Hata Bildir & Geri Bildirim, Yasal Koşullar & Aydınlatma ve Sürüm Bilgisi.

---

## 9. Bildirimler ve Ana Ekran Widget'ı

- **Hatırlatmalar:** Bildirim izni verirseniz Varkeep garanti bitişinden 30, 7, 3 ve 1 gün önce ve son gün, iade süresinin bitmesine 2 gün kala ve dönemsel olarak yedek almanız için hatırlatma gönderir. İpuçları ve özel gün mesajları haftada en fazla iki kez gelir. Bazı telefonlar uzun süre açılmayan uygulamaları durdurur; **Ayarlar > Hatırlatma ayarları** neyin kapalı olduğunu gösterir ve doğru ekrana götürür.
- **Belge hatırlatmaları:** Belgeler bölümündeki kayıtlar için seçtiğiniz gün sayısı kala, 7 gün ve 1 gün kala ve bittiği gün bildirim gönderilir.
- **Widget'lar:** Ana ekranınıza üç widget'tan istediğinizi ekleyebilirsiniz: **Kasa Özeti** (kaç ürünün güvende olduğunu, bitişi yaklaşanları ve süresi dolanları gösterir), **Yaklaşan Bitişler** (süresi en yakın kayıtlar; satıra dokununca o kayıt açılır) ve **Hızlı İşlemler** (fiş tarama, garanti ve belge ekleme). Renkleri uygulamada seçtiğiniz renge uyar.

---

## 10. Güvenlik Notları

- **Root'lu cihazlar:** Root belirtisi tespit edilirse Varkeep bir uyarı gösterir; riski kabul ederek devam edebilir veya çıkabilirsiniz.
- **Uygulama kilidi:** Açıksa Varkeep her açılışta ve bir dakikadan uzun süre arka planda kaldığında doğrulama ister. Doğrulamayı Android yapar. Ana ekran widget'ları kilitlenmez.
- **Kaybolan şifreleme anahtarı:** Telefonun şifreleme anahtarı kullanılamaz hâle gelirse Varkeep açılamayan kayıtları ayrı bir klasörde saklar ve yedekten geri yükleme ya da boş kasayla başlama seçeneği sunar.

---

## 11. Destek ve Geri Bildirim

- Hata bildirmek veya öneri göndermek için **Ayarlar > Hakkında > Hata Bildir & Geri Bildirim** menüsünü kullanın (günde en fazla iki bildirim). Mesajınız ve temel cihaz ile uygulama sürümü bilgileri e-posta uygulamanızda hazır açılır; geliştiriciye oradan siz gönderirsiniz.
- Geliştiriciye Google Play mağaza sayfasındaki doğrulanmış iletişim kanalından da ulaşabilirsiniz.
- *Spam botlarına ve otomatik tarayıcılara karşı korunmak amacıyla bu rehberde e-posta adresleri açık metin olarak yayımlanmamıştır.*

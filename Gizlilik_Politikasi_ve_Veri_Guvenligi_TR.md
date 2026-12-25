# Gizlilik Politikası ve Veri Güvenliği

> Bu belge, Varkeep uygulamasının veri işleme prensiplerini, güvenlik tedbirlerini ve gizlilik standartlarını düzenleyen Türkçe politika metnidir. Son güncelleme: 25 Aralık 2026.

**Sürüm notu:** Varkeep'in eski adı Vancrone'dur. Bu belge 1.2.0 ve sonraki sürümleri anlatır. 1.1.7 ve önceki sürümlerin internet izni vardır ve bunlar Google Firebase Crashlytics içerir: uygulama hata verdiğinde hata yığını, cihaz modeli, Android ve uygulama sürümü, rastgele kurulum kimliği ve hatanın zamanı, hataları gidermek amacıyla otomatik yolla toplanır ve yurt dışında da sunucuları bulunan Google'a (Google Ireland Limited / Google LLC) gider; 90 gün saklanır, kayıtlarınızı içermez. Bu sürümlerde Ayarlar > Hakkında > "Çökme Raporları" anahtarıyla kapatabilirsiniz; 1.2.0'a güncellediğinizde bu toplama tamamen sona erer.

## 1. Giriş

Bu Gizlilik Politikası, Geliştiricinin Varkeep Android uygulamasıyla bağlantılı olarak bilgileri nasıl ele aldığını açıklar. Bu politikayı temel bir ilke üzerine kurduk: Biz, yani Geliştirici, kişisel envanterinizi, garanti belgelerinizi, faturalarınızı veya fotoğraflarınızı görmüyoruz ve toplamıyoruz. Bu politika, bu durumun tam olarak ne anlama geldiğini; uygulamaya entegre Google hizmetleri aracılığıyla toplanan sınırlı teknik verileri ve geri bildirim formuyla kendi isteğinizle gönderdiğiniz bilgileri açıklar.

Sorumluluk Kimde: Varkeep, bağımsız bireysel geliştirici Ömer Faruk SAĞLAM (bu politikada "Geliştirici") tarafından yayımlanır; veri sorumlusu odur. Geliştiriciye vancrone.app@gmail.com adresinden ulaşabilirsiniz; Google tarafından doğrulanan yayıncı bilgileri Google Play mağaza sayfasında gösterilmektedir. Garanti kayıtlarınız, faturalarınız ve fotoğraflarınız münhasıran kendi cihazınızın yerel depolama alanında saklandığından, Geliştirici bu içeriği hiçbir zaman uzaktan almaz ve bu içerik bakımından veri sorumlusu olarak hareket etmez. Geliştirici yalnızca 7. bölümde açıklanan sınırlı veriler, yani geri bildirim e-postasıyla gönderdiğiniz mesajlar bakımından veri sorumlusudur.

## 2. Yaklaşımımız: Tasarımı Gereği Önce Yerel (Offline-First)

Varkeep, "önce çevrimdışı" (offline-first) bir mimari üzerine kurulmuştur. Uygulamaya girdiğiniz ürün bilgilerini, fiyatları, tarihleri, notları, fatura fotoğraflarını veya kasa kanıt videolarını saklayan, dizinleyen ya da bunlara erişebilen merkezî bir Varkeep sunucusu yoktur. Bu durum bilinçli bir mimari tercihtir ("tasarımı gereği gizlilik").

## 3. Toplamadığımız Veriler

Aşağıdakileri kesinlikle toplamıyor, iletmiyor, görüntülemiyor, satmıyor, kiralamıyor veya bunlara erişmiyoruz:

- Ürün envanteri ve garanti kayıtlarınız (adlar, fiyatlar, tarihler, iade süreleri, servis kayıtları, notlar);
- Belge ve süre takibi kayıtlarınız (örneğin araç muayenesi, pasaport, sözleşme veya bakım tarihleri) ve bunların ekleri;
- Fatura, fiş fotoğraflarınız veya kasa kanıt videolarınız;
- Uygulamanın sizin için cihazda hesapladığı toplam değer, kategori ve bitiş tarihi özetleri.

Bu veriler tamamen sizin tarafınızdan oluşturulur ve siz bunları kendiniz dışa aktarana kadar yalnızca cihazınızın yerel belleğinde kalır.

## 4. Cihazınızda Yerel Olarak Saklanan Veriler

Kayıtlarınız (ürün adları, fiyatlar, tarihler, iade süreleri, servis kayıtları, belge ve süre takibi kayıtları ile fiziksel belgelerin nerede durduğuna ilişkin notlar) cihazınızdaki yerel bir veritabanında SQLCipher ile AES-256 şifrelenerek saklanır. Veritabanı anahtarı cihazınızda üretilir ve Android Keystore'daki (destekleyen cihazlarda donanım destekli) bir anahtarla korunan EncryptedSharedPreferences içinde tutulur. Fatura fotoğrafları, ürün görselleri ve kanıt videoları ise uygulamanın özel depolama alanında saklanır; bu alan Android tarafından diğer uygulamalardan yalıtılır ve cihazın kendi depolama şifrelemesiyle korunur, ancak Varkeep bu medya dosyalarına ayrıca bir şifreleme katmanı uygulamaz. Root'lu cihazlarda diğer uygulamalar bu korumaları aşabilir. Belgeler bölümü kimlik numarası, sağlık bilgisi veya başka bir hassas veri istemez; girmenizi de önermeyiz. Yine de girerseniz bu bilgi yalnızca cihazınızda kalır.

Uygulama Kilidi ve Takvim: Ayarlar'dan uygulama kilidini açarsanız doğrulamayı Android yapar; Varkeep parmak izinizi, yüzünüzü veya ekran kilidinizi görmez ve saklamaz, yalnızca doğrulamanın başarılı olup olmadığını öğrenir. "Takvime ekle" düğmesi, telefonunuzdaki takvim uygulamasını kaydın adı ve bitiş tarihiyle açar; Varkeep takviminizi okuyamaz. Etkinliği kaydederseniz bu bilgi, seçtiğiniz takvim uygulamasının kurallarına tabi olur ve takviminiz bulutla eşitleniyorsa oraya da kopyalanabilir.

Kamera ve Mikrofon: Kamera yalnızca siz fotoğraf, belge taraması, QR okuma veya kanıt videosu başlattığınızda; mikrofon yalnızca kanıt videosu çekerken veya "Ne aldınız?" alanında "Sesle söyle" düğmesine bastığınızda kullanılır. Sesli giriş için Android'in cihaz içi konuşma tanıyıcısı kullanılır: Varkeep sesinizi kaydetmez ve saklamaz, yalnızca yazıya çevrilmiş metni alır. Telefonunuzda cihaz içi tanıma yoksa (Android 12'den eski sürümler ve bazı modeller) Varkeep internetli bir tanıyıcıya geçmez, sesli girişi kapalı tutar. Bir dilin çevrimdışı konuşma paketi gerekiyorsa onu Android'in kendisi indirir. Klavyenizdeki mikrofon düğmesi klavye uygulamanıza aittir ve onun gizlilik kurallarına tabidir.

## 5. Storage Access Framework (SAF) ile Şifreli Manuel Yedekleme

Varkeep herhangi bir Google Drive API senkronizasyonu veya merkezi bulut yedekleme sunucusu barındırmaz. Bunun yerine, verilerinizi yedekleyebilmeniz için Android'in Storage Access Framework (SAF) altyapısını kullanır:

- Manuel Dışa Aktarma: Ayarlar menüsünden yedek aldığınızda; yerel veritabanınız, garanti medyalarınız (fatura fotoğrafları, ürün görselleri, kanıt videoları) ve Termal Fiş Kurtarıcı ile kaydettiğiniz görseller tek bir arşivde toplanır ve AES-256-GCM ile şifrelenerek tek bir dosya (.vcb) haline getirilir.
- İsteğe Bağlı Yedek Parolası: Yedek parolası belirlerseniz şifreleme anahtarı bu paroladan türetilir (PBKDF2-HMAC-SHA256, 600.000 tekrar) ve dosya parola olmadan açılamaz. Unutulan parolayı Geliştirici kurtaramaz. Parola belirlemezseniz dosya uygulamaya gömülü bir anahtarla şifrelenir: yedeği yine her cihazda geri yükleyebilirsiniz, ancak dosyayı ve Varkeep uygulamasını birlikte ele geçiren herkes de açabilir. Özellikle yedeği paylaşılan bir konumda veya bulut depolamada saklıyorsanız parola belirlemenizi öneririz.
- Tam Kullanıcı Denetimi: Bu dosya yalnızca sizin SAF iletişim penceresinde belirlediğiniz konuma (cihaz hafızası, SD kart, USB bellek veya bilgisayarınız) kaydedilir.
- Geliştiricinin Erişimi Yoktur: Bu yedek dosyası Varkeep tarafından Geliştiricinin veya herhangi bir üçüncü tarafın sunucusuna iletilmez. Yedeğin saklanması, harici ortamlara aktarılması ve korunması tamamen kullanıcının sorumluluğundadır.

## 6. Varkeep'in Kullandığı Üçüncü Taraf Hizmetler

Varkeep, Android'in internet iznini istemez; bu nedenle ağ üzerinden kendi başına veri gönderemez veya alamaz. Aşağıdaki Google bileşenlerinden Google Play Hizmetleri'nin sunduğu özellikler, Varkeep'ten ayrı olarak Google'ın kendi sürecinde çalışır.

- Üçüncü Taraf Çökme Raporlama / Analitik (v1.2.0 itibarıyla YOK): v1.2.0 sürümünden itibaren Google Firebase Crashlytics ve google-services eklentisi uygulamadan tamamen kaldırılmıştır. Uygulama içinde hiçbir üçüncü taraf çökme raporlama, analitik veya reklam SDK'sı bulunmaz.
- Google ML Kit ve Google Play Hizmetleri — Cihaz Üzerinde Fatura Tarama (OCR), Belge ve QR Tarayıcı: Türkçe, İngilizce, Almanca ve İspanyolca metin tanıma modeli uygulamanın içindedir ve cihazınızda çalışır. Belge tarayıcı, QR tarayıcı ve yalnızca Çince ya da Japonca seçerseniz indirilen tanıma modeli Google Play Hizmetleri tarafından sağlanır. Görselleriniz ve metinleriniz cihazınızda işlenir, Google sunucularına yüklenmez. Google Play Hizmetleri bu özelliklerin kullanımına ilişkin sınırlı cihaz ve tanılama bilgilerini (cihaz modeli, cihaz veya kurulum kimliği, performans ve hata ölçümleri gibi) kendi Gizlilik Politikası kapsamında Google'a iletebilir; bu bilgiler görsellerinizi veya metinlerinizi içermez ve Geliştiriciye ulaşmaz.
- Reklam ve satın alma (YOK): Varkeep reklam göstermez, reklam SDK'sı içermez, uygulama içi satın alma sunmaz ve Google Play Faturalandırma'ya bağlanmaz.
- Google Play Değerlendirme Penceresi: Uygulamayı bir süre kullandıktan sonra Google Play'in kendi değerlendirme penceresi açılabilir. Puan ve yorumunuz doğrudan Google Play'e gider; Varkeep pencerede ne yaptığınızı öğrenmez.

## 7. Sunucu Tarafı Altyapı Yok; Geri Bildirim Formu

Varkeep kendine ait herhangi bir sunucu işletmez. Geliştirici; kayıtlarınız için hiçbir bulut arka ucu (backend), kullanıcı hesabı veya uzak veritabanı çalıştırmaz. 6. bölümde açıklanan Google hizmetleri dışında cihazınızdan yalnızca sizin başlattığınız durumlarda veri çıkar:

- Geri Bildirim: Ayarlar > "Hata Bildir & Geri Bildirim" ekranında Gönder'e dokunduğunuzda Uygulama hiçbir veri iletmez; kendi e-posta uygulamanızı, vancrone.app@gmail.com adresine hazırlanmış bir e-postayla açar. Bu e-posta mesajınızı, cihaz üreticisi ve modelini, Android sürümünü ve uygulama sürümünü içerir. E-postayı göndermeden önce görebilir ve düzenleyebilirsiniz; yalnızca siz kendi e-posta hesabınızdan gönderirseniz, e-posta adresinizle birlikte Geliştiricinin Gmail (Google) posta kutusuna ulaşır. Bu bilgiler yalnızca size yanıt vermek ve bildirilen sorunu gidermek için kullanılır ve bu amaç için gerektiği süre boyunca saklanır. Lütfen geri bildirim mesajlarına hassas kişisel veri yazmayın.
- Dışa Aktarma ve Paylaşım: PDF/CSV raporları, yedekler ve paylaştığınız dosyalar yalnızca sizin seçtiğiniz hedefe gider.
- QR ile Aktar: Kod; ürün adı, fiyat, para birimi, tarihler, ek garanti süresi ve kategori bilgilerini taşır ve yalnızca siz ekranı açtığınızda oluşturulur. Kodu gören herkes okuyabilir; bu yüzden kod 10 dakika geçerlidir ve ekrandayken ekran görüntüsü alınamaz.

## 8. Güvenlik Önlemleri

Yerel AES-256 veritabanı şifrelemesinin yanı sıra; SQL enjeksiyonuna karşı parametreli veritabanı sorguları kullanılır, görseller yerel OCR motoruna verilmeden önce cihazda çözülüp küçültülür, yedekler geri yüklenmeden önce bütünlükleri doğrulanır (kimlik doğrulamalı AES-GCM şifreleme ve arşivdeki dosyaların SHA-256 özetleri) ve cihazda root belirtisi tespit edilirse uyarı gösterilir. Hiçbir dijital güvenlik tedbiri mutlak koruma sağlayamayacağından, cihaz güvenliğinizi sağlamak sizin sorumluluğunuzdadır.

## 9. Veri Saklama ve Kontrolünüz

Verileriniz cihazınızda bulunduğu için tüm kontrol sizdedir:

- Uygulama içi "Tüm Verileri Sıfırla": Yerel şifreli veritabanındaki tüm garanti, servis, belge ve süre takibi kayıtlarınızı, bunlara bağlı fatura fotoğrafları, ürün görselleri ve kanıt videolarıyla birlikte kalıcı ve geri döndürülemez biçimde siler. Termal Fiş Kurtarıcı ile kaydedilen görselleri ve uygulamanın özel depolama alanında herhangi bir kayda bağlı olmadan kalmış medya dosyalarıyla geçici kamera dosyalarını da siler.
- Uygulamayı kaldırmak: Cihaz işletim sistemi tarafından uygulamanın tüm yerel verilerinin kalıcı olarak silinmesini sağlar.
- Geliştirici kayıtlarınızın hiçbir kopyasına sahip olmadığından, silinen kayıtların kurtarılması mümkün değildir. Dışa aktardığınız yedek dosyaları siz silene kadar kaydettiğiniz yerde kalır.
- Geri bildirim mesajları yalnızca 7. bölümde belirtilen süre boyunca saklanır.

## 10. Çocukların Gizliliği

Varkeep 13 yaşından küçük çocuklara yönelik değildir ve çocuklardan bilerek kişisel veri toplanmaz.

## 11. Kullanıcı Seçenekleri

- Reklamlar ve Reklam Kimliği: Mevcut sürüm reklam göstermez ve Reklam Kimliğinizi toplamaz.
- Çökme Raporları (v1.2.0): Uygulama içinde Crashlytics SDK'sı kaldırıldığı için Ayarlar'da ayrı bir çökme raporu anahtarı gerekmez. Sistem düzeyinde Android Vitals verileri yalnızca kendi Android ve Google Play ayarlarınıza göre Google tarafından yönetilir.
- Yedekleme: Ayarlar menüsünden dilediğiniz zaman Storage Access Framework (SAF) ile şifreli yedek (.vcb) alabilir, yedeğinizi parolayla koruyabilir veya mevcut yedeğinizi geri yükleyebilirsiniz.
- Veri İmhası: Dilediğiniz an Ayarlar > "Tüm Verileri Sıfırla" adımıyla verilerinizi sıfırlayabilirsiniz.

## 12. Uluslararası Veri Aktarımları

Uygulamanın kendisi yurt dışına veri aktarmaz. Bize e-posta yazarsanız mesajınız, Geliştiricinin Gmail posta kutusunda, yani sunucuları Amerika Birleşik Devletleri dâhil olmak üzere ülkenizin dışında bulunabilen Google altyapısında saklanır; bu ülkelerde kendi ülkenizdekine eşdeğer bir koruma bulunmayabilir. Bu durum yalnızca sizin başlattığınız, süreklilik göstermeyen yazışmalarla ve yazdıklarınızla sınırlıdır. Bunu istemiyorsanız e-posta göndermeyin; Uygulamanın tüm özellikleri bize yazmadan da çalışır. Google Play'in ve Google Play Hizmetleri'nin işlediği veriler Google'ın kendi şartlarına tabidir.

## 13. Gizlilik Haklarınız

Yürürlükteki veri koruma mevzuatları (KVKK, GDPR, CCPA, APPI) kapsamında; erişim, düzeltme, silme ve itiraz gibi haklarınız bulunmaktadır. Kullanıcı İçeriğiniz doğrudan sizin cihazınızda bulunduğundan, bu içeriğe ilişkin erişim, düzeltme ve silme haklarını doğrudan uygulama üzerinden kendiniz kullanabilirsiniz. Geri bildirim mesajları için vancrone.app@gmail.com adresine yazabilirsiniz.

## 14. Bölgeye Özgü Gizlilik Bilgileri

- Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre: Gönderdiğiniz geri bildirimlerin yanıtlanması için meşru menfaat hukuki sebebine dayanılır (GDPR m. 6/1-(f)). Meşru menfaate dayalı işlemeye itiraz etme ve yerel veri koruma otoritenize başvurma hakkınız saklıdır.
- Amerika Birleşik Devletleri: Geliştirici, California Tüketici Gizliliği Yasası (CCPA) kapsamında kişisel bilgileri satmaz veya paylaşmaz.
- Japonya: Kişisel Bilgilerin Korunması Kanunu (APPI) kapsamındaki haklarınız saklıdır.
- Türkiye: 6698 sayılı KVKK kapsamındaki haklarınız saklıdır; veri sorumlusu sıfatıyla Geliştiriciye vancrone.app@gmail.com adresinden ulaşabilirsiniz. Bu kapsamdaki başvurular en geç 30 gün içinde ücretsiz sonuçlandırılır; ayrıntılar KVKK Aydınlatma Metni'ndedir.

Geliştirici bağımsız bir bireysel geliştirici olduğundan, genel destek e-postalarına makul bir süre içinde ve geliştirme olanakları çerçevesinde yanıt verilmektedir.

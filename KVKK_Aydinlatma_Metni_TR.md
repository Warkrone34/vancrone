# KVKK Aydınlatma Metni ve Sorumluluk Reddi

> Bu belge, Varkeep uygulamasının veri işleme prensiplerini ve sorumluluk sınırlarını düzenleyen Türkçe aydınlatma metnidir. Son güncelleme: 25 Aralık 2026.

**Sürüm notu:** Varkeep'in eski adı Vancrone'dur. Bu belge 1.2.0 ve sonraki sürümleri anlatır. 1.1.7 ve önceki sürümlerin internet izni vardır ve bunlar Google Firebase Crashlytics içerir: uygulama hata verdiğinde hata yığını, cihaz modeli, Android ve uygulama sürümü, rastgele kurulum kimliği ve hatanın zamanı, hataları gidermek amacıyla otomatik yolla toplanır ve yurt dışında da sunucuları bulunan Google'a (Google Ireland Limited / Google LLC) gider; 90 gün saklanır, kayıtlarınızı içermez. Bu sürümlerde Ayarlar > Hakkında > "Çökme Raporları" anahtarıyla kapatabilirsiniz; 1.2.0'a güncellediğinizde bu toplama tamamen sona erer.

## Bu Belgenin Amacı

Bu Aydınlatma Metni; 6698 sayılı Kişisel Verilerin Korunması Kanunu'nun ("KVKK") 10. maddesi ve uygulanabildiği ölçüde Avrupa Birliği Genel Veri Koruma Tüzüğü'nün ("GDPR") 13–14. maddeleri uyarınca, bağımsız Geliştiricinin Varkeep uygulamasıyla bağlantılı olarak kişisel verilerinizi nasıl işlediği hakkında sizi bilgilendirmek amacıyla hazırlanmıştır.

## 1. Veri Sorumlusunun Kimliği ve Sorumluluğun Kapsamı

Veri Sorumlusu: Ömer Faruk SAĞLAM (gerçek kişi, Varkeep uygulamasının bağımsız geliştiricisi; bu metinde "Geliştirici").

İletişim: vancrone.app@gmail.com

Sorumluluğun Kapsamı: Geliştirici, yalnızca aşağıda açıklanan sınırlı veriler bakımından veri sorumlusudur: geri bildirim e-postasıyla gönderdiğiniz mesajlar ve bu mesajlarla gelen bilgiler. Garanti, servis, belge ve süre takibi kayıtlarınız, faturalarınız, kasa kayıtlarınız ve fotoğraflarınız yalnızca kendi cihazınızın yerel belleğinde saklanır; Storage Access Framework (SAF) aracılığıyla dışa aktardığınız şifreli yedekleriniz (.vcb) ise tamamen sizin belirlediğiniz dosya dizininde kalır. Geliştirici bu içerik için hiçbir kullanıcı hesabı, bulut veritabanı veya uzak sunucu işletmez; bu verilere hiçbir erişimi yoktur ve bu verilerin veri sorumlusu değildir.

## 2. Hangi Kişisel Verileri, Neden İşliyoruz

Varkeep'in envanter, fatura, garanti, belge ve süre takibi verileri ("Kullanıcı İçeriği"), Uygulamanın temel işlevlerini size çevrimdışı (offline-first) olarak sunmak amacıyla cihazınızda yerel olarak işlenir. Geliştirici bu Kullanıcı İçeriğini almaz, uzaktan depolamaz ve işlemez.

Uygulamayla bağlantılı olarak işlenen sınırlı veri kategorileri şunlardır:

- Çökme tanılamaları (v1.2.0 itibarıyla YOK): Google Firebase Crashlytics uygulamadan tamamen kaldırılmıştır. Uygulama içinde üçüncü taraf çökme raporlama veya analitik SDK'sı bulunmaz.
- Geri bildirim mesajları (yalnızca siz gönderdiğinizde): Mesajınız, gönderdiğiniz e-posta adresi, cihaz üreticisi ve modeli, Android sürümü, uygulama sürümü ve gönderim zamanı; size yanıt vermek ve bildirilen sorunu gidermek amacıyla işlenir.

Uygulama reklam göstermez, uygulama içi satın alma sunmaz ve bunlar için veri işlemez.

Kamera ve mikrofon: Fotoğraf, belge taraması ve kanıt videosu yalnızca siz başlattığınızda alınır ve cihazınızda kalır. "Sesle söyle" düğmesine bastığınızda konuşmanız Android'in cihaz içi tanıyıcısıyla yazıya çevrilir; ses kaydedilmez, saklanmaz ve Geliştiriciye ya da yurt dışına aktarılmaz. Cihaz içi tanıma bulunmayan telefonlarda sesli giriş kapalıdır.

## 3. Toplama Yöntemi ve Hukuki Sebep

Toplama yöntemi: Geri bildirim mesajları, elektronik ortamda ve kısmen otomatik yolla, kendi e-posta uygulamanızdan vancrone.app@gmail.com adresine e-posta göndermeyi seçtiğinizde doğrudan sizden elde edilir. Uygulama bu mesajları kendisi iletmez. Uygulamada çökme raporlama veya analitik kütüphanesi bulunmaz; otomatik tanılama verisi toplanmaz.

Hukuki sebep: Geri bildirim mesajları, KVKK m. 5/2-(f) uyarınca, ilgili kişinin temel hak ve özgürlüklerine zarar vermemek kaydıyla, veri sorumlusunun başlattığınız talebi yanıtlama ve bildirilen sorunu giderme konusundaki meşru menfaati için işlenir (GDPR bakımından m. 6/1-(f)). Açık rızaya dayalı bir işleme yapılmaz.

## 4. Verilerinizin Kimlere ve Hangi Amaçla Aktarılabileceği

Uygulamanın kendisi verilerinizi hiç kimseye aktarmaz; internet izni yoktur. Kullanıcı İçeriğiniz Geliştiriciye ulaşmadığından üçüncü kişilere aktarılması veya satılması da söz konusu değildir. İçeriğiniz cihazınızdan yalnızca siz dışa aktarır, paylaşır, yedekler veya QR ile aktarırsanız ve yalnızca sizin seçtiğiniz hedefe çıkar.

- Geri bildirim e-postaları: Bize yazarsanız mesajınız, yalnızca yazışmanın saklanması ve size yanıt verilebilmesi amacıyla, Geliştiricinin destek posta kutusunu barındıran e-posta hizmeti sağlayıcısında (Gmail: Google Ireland Limited / Google LLC) tutulur.
- Google Play ve Google Play Hizmetleri: Belge ve QR tarayıcıyı, yalnızca Çince veya Japonca için indirilen metin tanıma modelini ve değerlendirme penceresini Google kendi sürecinde ve kendi şartlarıyla sunar. Google bu sırada sınırlı cihaz ve tanılama bilgisi işleyebilir; bu bilgiler görsellerinizi veya metinlerinizi içermez ve Geliştiriciye ulaşmaz.

## 5. Sınır Ötesi Veri Aktarımları

Uygulamanın kendisi yurt dışına veri aktarmaz. Bize e-posta yazarsanız mesajınız, Geliştiricinin Gmail posta kutusunda, yani sunucuları Amerika Birleşik Devletleri dâhil olmak üzere ülkenizin dışında bulunabilen Google altyapısında saklanır; bu ülkelerde kendi ülkenizdekine eşdeğer bir koruma bulunmayabilir. Bu durum yalnızca sizin başlattığınız, süreklilik göstermeyen yazışmalarla ve yazdıklarınızla sınırlıdır. Bunu istemiyorsanız e-posta göndermeyin; Uygulamanın tüm özellikleri bize yazmadan da çalışır. Google Play'in ve Google Play Hizmetleri'nin işlediği veriler Google'ın kendi şartlarına tabidir.

## 6. Saklama Süresi

- Cihazınızda yerel olarak saklanan Kullanıcı İçeriğiniz; siz silene, Ayarlar menüsünden "Tüm Verileri Sıfırla" seçeneğini kullanana veya Uygulamayı cihazınızdan kaldırana kadar saklanır.
- v1.2.0 itibarıyla uygulama içi çökme raporlama SDK'sı bulunmamaktadır; çökme tanılaması saklanmaz.
- Geri bildirim mesajları yalnızca size yanıt vermek ve bildirilen sorunu çözmek için gerekli olduğu süre boyunca saklanır.

## 7. Haklarınız ve Doğrudan Kontrol

KVKK'nın 11. maddesi uyarınca Geliştiriciye başvurarak kişisel verilerinizin:

- işlenip işlenmediğini öğrenme ve işlenmişse buna ilişkin bilgi isteme,
- işlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme,
- yurt içinde veya yurt dışında aktarıldığı üçüncü kişileri bilme,
- eksik veya yanlış işlenmişse düzeltilmesini isteme,
- KVKK m. 7'deki şartlarla silinmesini veya yok edilmesini isteme,
- düzeltme, silme veya yok etme işlemlerinin, verilerin aktarıldığı üçüncü kişilere bildirilmesini isteme,
- yalnızca otomatik sistemlerle analiz edilmesi sonucu aleyhinize çıkan bir sonuca itiraz etme,
- kanuna aykırı işlenmesi nedeniyle zarara uğrarsanız zararın giderilmesini isteme

haklarına sahipsiniz. GDPR kapsamındaysanız 15-21. maddelerdeki erişim, düzeltme, silme, kısıtlama ve itiraz hakları da geçerlidir.

ÖNEMLİ NOT: Varkeep merkezi bir veritabanı veya kullanıcı hesabı tutmadığı için, Kullanıcı İçeriğinize (envanter, fatura ve görseller) dair tüm kontrol ve silme yetkisi doğrudan sizin elinizdedir. Uygulama içerisinden kayıtlarınızı dilediğiniz an tek tek silebilir veya Ayarlar > "Tüm Verileri Sıfırla" adımıyla tüm garanti, servis, belge ve süre takibi kayıtlarınızı, eklerini ve Termal Fiş Kurtarıcı ile kaydedilen görselleri kalıcı olarak silebilirsiniz. Mevcut sürüm Reklam Kimliğinizi toplamaz.

## 8. Haklarınızı Nasıl Kullanabilirsiniz ve Yanıt Süreçleri

Varkeep, kurumsal bir çağrı merkezi veya tam zamanlı bir müşteri destek birimi bulunmayan bağımsız bir bireysel geliştirici tarafından geliştirilmekte ve sürdürülmektedir.

Yukarıdaki haklarınızı kullanmak için vancrone.app@gmail.com adresine yazabilirsiniz; Kurul'un Veri Sorumlusuna Başvuru Usul ve Esasları Hakkında Tebliği'nde sayılan diğer yollar da açıktır. Başvurunuz, niteliğine göre en kısa sürede ve en geç 30 gün içinde ücretsiz olarak sonuçlandırılır; işlem ayrıca bir maliyet gerektirirse Kurul'un belirlediği tarife uygulanabilir. Başvurunuz reddedilirse, yanıtı yetersiz bulursanız veya süresinde yanıt alamazsanız, yanıtı öğrendiğiniz tarihten itibaren 30 ve her hâlde başvuru tarihinden itibaren 60 gün içinde Kişisel Verileri Koruma Kurulu'na şikâyette bulunabilirsiniz. Geliştirici, Kullanıcı İçeriğinize teknik olarak sahip olmadığından ve bunları uzaktan göremediğinden, içerik silme veya yedek kurtarma taleplerini uzaktan yerine getiremez. Genel destek ve öneri mesajlarına makul bir süre içinde yanıt verilmesi amaçlanır.

## 9. "Aydınlatma" ile "Açık Rıza" Arasındaki Ayrım Üzerine Not

Bu Aydınlatma Metni, verilerinizin nasıl işlendiği konusunda sizi bilgilendirme yükümlülüğümüzü yerine getirir — kendisi tek başına bir rıza beyanı değildir. Uygulamanın mevcut sürümü açık rızaya dayalı bir veri işleme yapmamaktadır.

## 10. Bölgeye Göre Şikâyet Mercileri

Haklarınız konusunda yerel düzenleyici denetim kurumlarına başvurma hakkınız saklıdır:

- Türkiye: Kişisel Verileri Koruma Kurumu (KVKK Kurumu).
- Avrupa Ekonomik Alanı (AEA): Yaşadığınız AB üye ülkesinin yetkili veri koruma kurumu (DPA).
- Birleşik Krallık: Information Commissioner's Office (ICO).
- İsviçre: Federal Veri Koruma ve Bilgi Komiseri (FDPIC).
- Japonya: Kişisel Bilgilerin Korunması Komisyonu (PPC).
- Diğer ülkeler: İlgili yerel tüketici hakları veya veri koruma kurumunuz.

Her durumda öncelikle vancrone.app@gmail.com adresine yazarak bilgi alabilirsiniz.

# UEG Studio statik sitesi

Bu klasör Unity projesinden bağımsız GitHub Pages kaynağıdır. Takip, çerez, analitik ve haricî bağımlılık içermez.

## Yayın öncesi zorunlu yapılandırma

`public-assets/site.js` içindeki `SUPPORT_EMAIL` değerini izlenen UEG Studio Gmail adresiyle güncel tutun. Bu değer kişisel veri veya gizli anahtar değildir; yayımlanacak destek adresidir.

Gizlilik politikası, hizmet şartları ve hesap silme sayfası 25 Aralık 2026 itibarıyla yayındadır (veri sorumlusu: Uğur Eren Gürlevik; saklama: hesap silinene kadar, satın alma kayıtları 10 yıl, reklam doğrulama kaydı 7 gün).

## Güvenli haricî hesap silme akışı

E-posta bağlantısı yalnız bir **talep başlatma** kanalıdır; takma ad tek başına hesap silme yetkisi vermez. Mevcut uygulamada kullanıcıyla paylaşılabilir oyuncu kodu doğrulanmadığı için, destek ekibi hesabı güvenli biçimde eşleştiremeden silme yapmamalıdır. Uygulamanın yeni bir tek-kullanımlık silme doğrulama kodu veya eşdeğer güvenli doğrulama yöntemi üretmesi gerekir. Bu sunucu/uygulama geliştirmesi tamamlanmadan “e-posta ile silme” süreci sadece talep alma ve güvenli doğrulama için kullanılabilir.

## GitHub Pages ile ücretsiz yayın

1. Bu `website` klasörünün **içeriğini** ayrı `ugreren/ugreren.github.io` deposunun köküne koyun. Unity projesini veya gizli dosyaları depoya eklemeyin. Klasördeki `.gitignore`, yalnız yayın varlıklarını beyaz listeleyerek kazara Unity/server dosyalarının eklenmesini önler.
2. GitHub deposunda **Settings > Pages** açın.
3. **Build and deployment > Source** altında **Deploy from a branch** seçin; dal olarak `main`, klasör olarak `/(root)` seçin ve **Save** yapın. `.nojekyll` dosyasını depoda bırakın.
4. GitHub'ın verdiği HTTPS adresini açın. `.../app-ads.txt` düz metin, `/privacy/` ve `/account-deletion/` erişilebilir olmalıdır.
5. Bu site bir proje alt dizininde değil, alan adı kökünde yayınlanırsa AdMob için adres `https://KULLANICI.github.io/app-ads.txt` olur. Proje Pages adresinde kök `https://KULLANICI.github.io/DEPO/` olduğundan AdMob alan adı kökü doğrulaması için uygun bir özel alan adı veya kullanıcı/organizasyon Pages deposu gerekir.

## Ayrı, güvenli yayın deposu planı

Yeni bir GitHub deposu oluşturun (ör. `ugreren.github.io` veya alan adı köküne bağlanacak ayrı bir Pages deposu). Yalnız bu klasörün içeriğini depoya alın: HTML, CSS, JavaScript, `public-assets/images/` ve `app-ads.txt`. Unity projesi, `server/`, `docs/`, anahtarlar, keystore'lar, APK/AAB'ler ve `.git/` asla bu depoya taşınmamalıdır. Önce GitHub'da **Settings > Pages** ile HTTPS adresinde `app-ads.txt` dosyasının düz metin açıldığını doğrulayın; ancak ondan sonra Play Console ve AdMob'a nihai URL'leri girin.

Nihai Play Console URL'leri, yayın alan adınız belirlendiğinde şöyledir: `https://ALAN_ADINIZ/privacy/` ve `https://ALAN_ADINIZ/account-deletion/`. AdMob kaydı: `https://ALAN_ADINIZ/app-ads.txt`.

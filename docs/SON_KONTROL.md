# Son teslim kontrolü - 2 Aralık 2026

G211210575 · 2. öğretim · K08 Nobel Ödülleri · b Kimya · ek kural 7.

Bu kayıt, mevcut uygulamanın son teslim incelemesidir. Kaynak: yerel ödev PDF'si, s.1, 2, 5 ve 9. PDF depoya eklenmez. Kodun ve bağımlılıkların tabanı `749fa00`; APK'nın uygulama/yapılandırma tabanı `7bda615`tir. Bu iki commit arasında uygulama kodu veya native bağımlılık değişikliği yoktur.

Durumlar: **PASS** gerçekten başarılı kontrol; **FAIL** doğrulanmış hata veya sağlanmayan şart; **PARTIAL** kısmi doğrulama; **BLOCKED** erişim/ortam nedeniyle tamamlanamayan kontrol; **N/A** uygulanmaz.

## GitHub

- PASS - İncelemenin başlangıcında `master`, yerel HEAD ve GitHub `master`: `749fa00f024a19894c1f2f506d518488753fc02f`. `git fetch origin --no-tags`, `git ls-remote` ve `git rev-list --left-right --count HEAD...origin/master` ile doğrulandı; fark `0/0` idi. Başlangıçta çalışma dizini temizdi.
- PASS - Depo public; adı `bsm447-odev-G211210575`. GitHub bağlantısı ve README herkese açık istekle HTTP 200 döndürdü.
- PASS - Rapor tabanı `749fa00` sürümünde, 5 Kasım-15 Aralık 2026 aralığında **10 commit** vardı. Author ve committer tarihleri Türkiye saatine göre incelendi; zaman damgaları her commit'te aynıydı. Geçmiş veya tarihler değiştirilmedi.
- FAIL - Rapor tabanında **7 farklı gün** vardı: 16, 17, 21, 23, 25, 27 ve 28 Kasım. Öğrencinin onayladığı bu belge çalışmasının gerçek 2 Aralık commit'i sekizinci günü tamamlar; en az 10 gün şartı için ardından **iki gerçek çalışma günü daha gerekir**. Yeni commit/push sonucu Git geçmişinden ayrıca doğrulanır.
- Mesajların dokuzu yapılan işi açıklıyor. İlk `Initial commit` proje başlangıcıdır; mesajı genel olsa da geçmiş yeniden yazılmaz. Ek gerçek çalışmalarla hem gün hem anlamlı commit şartını karşılayın; nihai değerlendirme hocanındır.
- Önerilen gerçek oturumlar: 2 Aralık bu kontrol ve gerekli onaylı düzeltmeler; 3 Aralık fiziksel telefon/Expo Go kontrolü ve bulguların giderilmesi; 4 Aralık onaylı sürümün son APK/ZIP ve teslim dokümantasyonu. Yalnız yapılan iş commit edilir; çalışma başka güne kalırsa o günün gerçek tarihi kullanılır.

## Expo ve komut sonuçları

- FAIL - `npx expo-doctor --verbose`, expo-doctor **1.21.9**: **19/20**, exit **1**. Expo config schema bu çalışmada başarılı. Tek başarısız kontrol: paket sürümü, kurulu `expo 58.0.26`, beklenen `~58.1.0`.
- FAIL - `npx expo install --check`: exit **1**, aynı Expo sürüm farkı. Bu kontrolün hatası bugün ağ/schema hatası değildir.
- PASS - `npm test`: **105/105**, exit **0**, 0 fail/skip. ZIP'ten ayrı temiz dizine çıkarılan kaynakta da **105/105** başarılı.
- PASS - `git diff --check`: inceleme başında ve belge değişikliklerinden sonra exit **0**.
- N/A - 20/20 Doctor sonucu veya güncellenmiş APK iddia edilmez. `expo.install.exclude` ile kontrol gizlenmedi; `npm audit fix --force` kullanılmadı.
- Node'un `MODULE_TYPELESS_PACKAGE_JSON` uyarısı testleri başarısız kılmadı. Sadece bu uyarıyı susturmak için projenin modül sistemi değiştirilmedi.

### Sürüm farkı için uygulanmamış öneri

En küçük doğrudan öneri `expo` aralığını `~58.1.0` yapmak ve lockfile'ı buna göre üretmektir. npm paket metadata'sı incelendi: bu değişim yalnız CLI değildir; `expo-modules-core` aralığı `~58.1.0 → ~58.2.0`, `expo-file-system` `~58.0.14 → ~58.0.15` olur; ayrıca Metro/config/Babel bağımlılıkları değişir.

Bu nedenle ana projeye bağımlılık güncellemesi uygulanmadı. Onaydan sonra ayrı kopyada çözümleme, Doctor/install check/test, ardından yeni native APK ve cihaz kontrolü gerekir. SDK ailesi 58 olarak kalır; farklı bir SDK'ya veya React Native sürümüne körlemesine geçiş önerilmez. Expo Go'nun öğrenci telefonundaki sürümü ayrıca kontrol edilmelidir. Eski APK, güncellenmiş bağımlılıkların testi sayılmaz.

Resmî başvuru: [Expo sürüm yükseltme rehberi](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/).

## Kod ve çalışma kontrolleri

- PASS - `App.js`, üç ekran, `src/utils/` ve yapılandırmalar okundu. Tasarım ve uygulama kaynakları değiştirilmedi. Doğrulanmış bir uygulama kodu kusuru bulunmadı; bu ifade tüm olası hataların yokluğu anlamına gelmez.
- PASS - Mevcut kaynak gerçek Metro web paketine derlendi. Geçici JSDOM ortamında **20/20 çalışma kontrol grubu** başarılı; yakalanmış JavaScript hatası yok. Bu bir APK testi değildir.
- PASS - Liste: canlı atanmış API, 30 Chemistry kaydı, id anahtarı, ödül yılına göre azalan sıra, büyük/küçük harfe duyarsız arama. Üretime JSON kopyalanmadı. İlgili dosyalar: `src/screens/ListeScreen.js`, `src/utils/nobel.js`, `src/utils/kayitlar.js`.
- PASS - Detay: seçilen tam kayıt, doğum tarihi/ülke, motivasyon, Wikipedia bilgisi, yıl farkıyla yaklaşık yaş; kısmi/eksik/bozuk alanlar için güvenli metinler. Dosyalar: `src/screens/DetayScreen.js`, `src/utils/odulYasi.js`.
- PASS - JavaScript çalışma testlerinde Kaydet/Çıkar, ortak state, Kaydedilenler'den Detay'a geçiş, yeni uygulama örneğinde kalıcılık ve yazma hatasında kayıtların korunması kontrol edildi. Dosya: `App.js` ve Kaydedilenler/Detay ekranları.
- PASS - Ek kural 7: web çalışma testlerinde tüm ekran/header/tab/düğme renkleri, açık/koyu seçiminin ayrı anahtarda saklanması, okuma/yazma hatası ve gecikme korumaları doğrulandı. Dosyalar: `App.js`, `src/utils/tema.js`.
- PASS - Loading, HTTP/ağ/JSON/yanıt şekli/kategori hatası, boş yanıt, timeout ve retry denendi. Hata senaryoları test düzeninde üretildi; 20 saniyelik timeout testte hızlandırıldı.
- PARTIAL - Web kalıcılığı ortak bir test deposuyla yeni uygulama örnekleri açılarak denendi. Fiziksel telefonun process kapatma testi değildir.

## Android APK

- PASS - `eas.json`: `preview`, `distribution: internal`, `android.buildType: apk`. `app.json`: `com.khalidalmuanen.nobelchemistry`, 1.0.0 / versionCode 1.
- PASS - Yerel APK **76.883.157 bayt**. CRC ve `apksigner verify --verbose` başarılı, APK v2 imzası doğrulandı. `aapt dump badging` paket/sürüm bilgisini doğruladı.
- PASS - README'deki APK URL'si Node ile tam GET: **HTTP 200**, **76.883.157 bayt**, yerel dosyayla aynı SHA-256:
  `c5678637f6e0fbdce9f678c0adc2db498faa8696abb8bf6f37ff39908e8ff3c0`.
- PASS - Yalnız izinli `NobelChemistry_Phase7` emülatöründe AVD adı ve qemu durumu doğrulandı; `adb install -r` **Success** döndürdü. Fiziksel telefon kontrol edilmedi.
- PARTIAL - Paket başlatıldı ve canlı Liste ekranında 2024/2023/2022 kayıtları gözlendi. Tam gezinme/kalıcılık testinin bugünkü tekrarı tamamlanamadı.
- BLOCKED - Android `System UI isn't responding` diyaloğu tekrarlandı. Veri silmeden cold boot ve bir bekleme denemesi yapıldı; tam native test yine bu diyalogda durdu. Sorunun kökü kesinleştirilmedi; bu gözlem doğrudan Nobel Kimya kaynak hatası diye etiketlenmedi.
- Önceki 27 Kasım APK testleri tarihsel kanıttır. Bugün tüm Android akışları yeniden PASS sayılmadı. Test ekran çözünürlüğü eski durumuna döndürüldü ve yalnız başlatılan emülatör kapatıldı; kayıtlar silinmedi.
- Mevcut uygulama kodu/native bağımlılıklar APK tabanından beri aynı olduğundan sırf bu belge güncellemesi için yeni APK gerekmez. Expo önerisi uygulanırsa yeni APK gerekir.

## README, görseller ve bağlantılar

- PASS - Öğrenci no, K08-b Kimya, ek kural 7, AsyncStorage 2.2.0 ve gerekli bağlantılar README'de mevcut.
- PASS - `docs/liste.png`, `docs/detay.png`, `docs/kaydedilenler.png` açılıp incelendi; sırasıyla üç gerçek ekranı gösteriyor. Orijinal görseller değiştirilmedi.
- PASS - `docs/ekran-kaydi.mp4`: **46,998 saniye**, 720×1560, 109 kare, **1.142.048 bayt**. Liste, Detay ve Kaydedilenler kareleri doğrudan videodan çıkarılıp incelendi.
- PASS - Dört medya dosyası GitHub'dan HTTP 200 ile tekrar alındı; içerikleri yerel dosyalarla birebir aynı. README'deki video indirme URL'si de HTTP 200.
- PASS - Ana README'deki altı dış URL Node üzerinden doğrulandı; GitHub, API, APK, EAS build sayfası, APK rehberi ve video erişilebilir. Göreli bağlantılar mevcut dosyalara gidiyor.
- Python urllib API ve APK isteklerinde HTTP 403 görüldü; Node aynı URL'lerde HTTP 200 ve geçerli içerik döndürdü. Tek istemcinin 403 sonucu bozuk URL diye değerlendirilmedi.

## Satır sonları ve ZIP

- PASS - İnceleme başında gerçek Git değişikliği yoktu. Beş dosya checkout'ta CRLF, `.easignore` karışık satır sonları kullanıyordu; altısının LF-normalize içeriği HEAD ile aynıydı. `core.autocrlf=true`. Gerçek değişiklik kaybolmasın diye reset/renormalize uygulanmadı; Türkçe karakterler korundu.
- PASS - Önceden onaylanmış `749fa00` ZIP'i: **67 dosya**, **1.486.690 bayt**, CRC doğru; dosya listesi ve her dosyanın baytları commit ile aynı. Ayrı temiz dizine çıkarıldı ve 105 test geçti.
- Onaylanmış ZIP SHA-256: `be88a0c6aa1cc5723778930a16841c35aa7329c17dadb802e21411851dfc2017`.
- Hariç tutulanlar: `node_modules`, `.expo`, `.git`, yerel REQUIREMENTS/PDF, APK, ZIP, ortam sırları ve geçici çıktılar. Kaynak ekranlar, assets, package/lockfile ve Expo/EAS yapılandırması mevcut.
- PARTIAL - Öğrenci yalnız README ve bu kontrol belgesinin commit/push işlemini onayladı. Önceden onaylanmış ZIP bu yeni belgeleri içermez; güncel Git sürümünün arşivi diye sunulmaz. Öğrencinin talebiyle bu oturumda ZIP korunur; son teslim sürümü onaylandığında arşiv ayrıca üretilip doğrulanmalıdır.
- İnceleme sırasında ayrı bir **onaylanmamış aday ZIP** hazırlandı. Bu aday yalnız inceleme anındaki kaynak ve belgeleri temsil eder; sonraki belge düzeltmelerini veya son onaylı teslim sürümünü temsil etmez. Yerel aday arşivler ve ayrıntılı kanıtlar GitHub'a yüklenmez.

## Kalan işler ve karar

**READY AFTER MANUAL ACTIONS - bugün henüz teslim için hazır değildir.**

1. Expo paket önerisinin native etkisini inceleyip güncelleme kararını verin; uygulanırsa yeni Doctor/test/APK kontrolleri tamamlanmalı.
2. Kararlı bir Android ortamında üç ekran, arama, kaydetme/çıkarma ve tam yeniden açılışta kayıt/tema kalıcılığını tekrar gösterin. Telefonda Expo Go/SDK uyumu, klavye ve performansı kontrol edin.
3. Bu belge çalışmasının sekizinci gün olarak kaydedilmesinden sonra kalan iki farklı gerçek Git çalışma gününü tamamlayın. Gelecek commit/push işlemleri için ayrı açık izin gereklidir; tarih değiştirilmez.
4. Son onaylı kaynak ile ZIP/README/APK tutarlılığını doğrulayın. OBİS'e öğrenci yükleyip başarılı teslimi bizzat doğrular. Son tarih: **15 Aralık 2026, 23.59 Türkiye saati**.
5. 17 Aralık kontrolündeki 150 saniyelik canlı görev ve kod açıklamasını desteksiz çalışın; saat OBİS'ten takip edilir.

Ayrıntılı komut logları, indirilmiş doğrulama kopyaları ve emülatör kanıtları yerel olarak korunur; uygulamanın bağımlılığı değildir ve depoya eklenmez. Bu belge yalnız sonuçları ve sınırlarını yayımlar.

Öğrenci 2 Aralık 2026'da yalnız `README.md` ve `docs/SON_KONTROL.md` için normal commit/push işlemine açık izin verdi. Onaylanan mesaj: `Son teslim kontrollerini belgeledim`. Expo, bağımlılıklar, uygulama kodu, APK ve onaylı ZIP bu işlemin kapsamı dışındadır; Android/Expo çalışması ayrı oturuma bırakıldı. OBİS yüklemesi yapılmadı.

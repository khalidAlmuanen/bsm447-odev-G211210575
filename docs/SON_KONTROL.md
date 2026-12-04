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

### 3 Aralık 2026 - emülatör tanısı ve native test denemesi

- Mevcut APK kullanıldı; yerel dosyanın ve emülatörde kurulu `base.apk` dosyasının SHA-256 değeri yukarıdaki doğrulanmış değerle aynı. Yeni APK üretilmedi; uygulama kaynakları, Expo ve bağımlılıklar değiştirilmedi.
- Başlangıçta Windows'ta yaklaşık **280 MiB** boş fiziksel RAM vardı. Öğrenci kullanılmayan programları kendisi kapattıktan sonra yaklaşık **7,1 GiB** kullanılabilir oldu. Bu bellek boşaltma aşamasında agent hiçbir Windows programını/sistem işlemini kapatmadı; eski AVD daha sonra öğrencinin açık onayıyla normal kapatıldı.
- AVD `NobelChemistry_Phase7` ve verileri korundu. `-read-only`, `-no-snapshot`, 2048 MiB RAM, 720×1560 ekran, SwiftShader ve Vulkan kapalı profil denendi. Asıl cache dosyasını silmek/onarmak yerine ayrı bir geçici test cache'i kullanıldı. Veri silme, fabrika ayarı, AVD yeniden oluşturma veya `pm clear` yapılmadı.
- Tanı sırasında ANGLE, Android/uygulama başlamadan OpenGLES başlatma hatası verdi. Başka bir denemede QEMU mevcut cache QCOW2 dosyasını açarken refcount hatası verdi. Ayrı cache ile Android açıldı. Bu bulgu tek başına disk bozulmasını kanıtlamaz; orijinal cache değiştirilmedi.
- **Uygulamadan önce sistem ANR'leri doğrulandı:** Android logcat içinde `com.android.systemui` için **16:40:14.512**, gerekçe `executing service ...SystemUIAuxiliaryDumpService`; Nobel Kimya için `START ...MainActivity` **16:40:55.229**. Aynı log saatinde yaklaşık **41 saniye önce** sistem sorunu vardı. Dialer, klavye ve Google Play Services ANR'leri de uygulama başlatılmadan önce kaydedildi.
- Android'in bu boot sırasındaki bellek basıncı ölçümünde `some avg10=77.30` görüldü; test durduğunda guest `MemAvailable` yaklaşık 810 MiB idi. Host RAM artırılması tek başına sorunu gidermedi. Bulgular mevcut Android/emülatör ortamında sistem hizmeti ve kaynak sorununu gösterir; tek kök neden kesinleştirilmedi ve Nobel Kimya kaynak hatası kanıtlanmadı.
- Uygulama ekranı canlı kayıtlarla çizildi; fakat `System UI isn't responding` diyaloğu etkileşimi engelledi. `uiautomator dump` exit **137** ile durdu; logda `Timeout while connecting UiAutomation` ve accessibility/system_server kilit beklemeleri vardı. Aynı emülatörü sonuçsuz biçimde tekrar başlatmaya devam edilmedi.

Eski `NobelChemistry_Phase7` AVD'sindeki bu denemenin 12 native kontrol sonucu:

1. **PARTIAL** - Açılış: `am start` başarılı, Liste çizildi; System UI diyaloğu kararlı etkileşimi engelledi.
2. **PARTIAL** - Liste/canlı veri: ekran görüntüsünde gerçek isimler ve 2024/2023/2022 yılları görüldü; tam liste etkileşimi doğrulanamadı.
3. **BLOCKED** - Büyük/küçük harfe duyarsız arama.
4. **BLOCKED** - Detay ekranı kontrolü.
5. **BLOCKED** - Ödül yılındaki yaş hesabının native gösterimi.
6. **BLOCKED** - Yeni kaydı ekleyip çıkarma.
7. **BLOCKED** - Kaydedilen kaydı Detay'da açma.
8. **BLOCKED** - Kaydın tam process yeniden başlatmasından sonra korunması.
9. **BLOCKED** - Açık/koyu mod geçişleri.
10. **BLOCKED** - Temanın tam process yeniden başlatmasından sonra korunması.
11. **BLOCKED** - Navigasyon ve Android geri düğmesi.
12. **BLOCKED** - Ağ kesilmesi, hata ve Tekrar dene.

**Eski AVD'deki bu denemenin tam native sonucu PASS değildir:** 2 PARTIAL, 10 BLOCKED. Önceki JavaScript veya 27 Kasım testleri bu denemenin yerine sayılmadı. Aşağıdaki ayrı AVD testi daha sonra tamamlandı.

Yerel, Git dışındaki kanıt klasörü `bsm447-android-20261203/`: `native-results.json`, `native-run.log`, `before-logcat.txt`, `stopped-logcat.txt`, `stopped.png`, `pre-app-process.json`, `before-recovered-boot.json`, `commands.jsonl`, `recovered-launch-arguments.json`. Ham loglar GitHub'a eklenmez.

### 3 Aralık 2026 - ayrı temiz AVD ile tamamlanan native test

- Öğrencinin açık onayıyla eski AVD normal `adb emu kill` komutuyla kapatıldı. Eski emulator/qemu işlemleri bittikten sonra `NobelChemistry_Stability_20261203` oluşturuldu; iki AVD birlikte çalıştırılmadı. Eski AVD silinmedi, yeniden oluşturulmadı veya Wipe Data uygulanmadı.
- Başlatmadan önce host'ta yaklaşık 4,5 GiB boş RAM vardı. Yeni profil: kurulu Android 13 / API 33 Google APIs x86_64 imajı, **3072 MiB RAM**, **720×1560**, 2 CPU, SwiftShader ve Vulkan kapalı. Çalışan guest `MemTotal=3043088 kB` ve ekran boyutu doğrulandı.
- İlk açılışta siyah Home ve UiAutomation `null root node` / exit 137 görüldü. Aynı boot beklenip Home gözlendikten sonra, yeniden başlatma veya ayar değişikliği yapılmadan **üç kararlılık örneği PASS** oldu; bildirim paneli ve Android geri düğmesi de çalıştı. Bu aşamada Nobel Kimya henüz kurulu değildi.
- Sonra yalnız mevcut onaylı APK kuruldu (`Success`); hem yerel APK hem kurulu `base.apk` SHA-256 değeri yukarıdaki `c5678637…8ff3c0` ile aynıydı. APK yeniden derlenmedi.
- Test aracı Kaydedilenler'deki açma ve çıkarma düğmelerini aynı adla eşleştirdiği için bir kez durdu. Yalnız Git dışındaki test aracının seçicisi düzeltildi ve aynı kayıt/ekrandan devam edildi; bu duraklama uygulama hatası olarak sayılmadı. Uygulama kaynakları değiştirilmedi.

Gerçek native sonuçlar (**12 PASS, 0 FAIL, 0 BLOCKED**):

1. **PASS** - Uygulama açılışı; doğrulanmış kurulu APK'nın MainActivity ekranı açıldı.
2. **PASS** - Liste/canlı Chemistry verisi; David Baker 2024, Aleksey Yekimov 2023 ve Carolyn Bertozzi 2022 azalan sırada görüntülendi.
3. **PASS** - `AZIZ` ve `aziz` aramaları aynı Aziz Sancar sonucunu verdi.
4. **PASS** - Detay'da seçilen kişi, doğum tarihi/ülke, ödül gerekçesi ve Wikipedia bilgisi doğrulandı.
5. **PASS** - Aziz Sancar için 1946-09-08, ödül yılı 2015 ve yaklaşık **69 yaş** gösterildi; yıl farkı açıklaması görünürdü.
6. **PASS** - Aaron Ciechanover test kaydı eklendi, sonra çıkarıldı; tam process yeniden başlatmasından sonra da silinmiş kaldı.
7. **PASS** - Kaydedilenler'den Aaron Ciechanover kaydı doğru Detay/2004 bilgisiyle açıldı.
8. **PASS** - Kaydedilen kayıt, iki ayrı tam process kapatma/açma sonrasında korundu.
9. **PASS** - Aydınlık ve karanlık mod Liste, Kaydedilenler ve Detay'da görüntülendi ve ekran görüntüleri alındı.
10. **PASS** - Her iki tema ayrı ayrı `am force-stop` ve yeni process ile açılıştan sonra korundu; farklı PID'ler kaydedildi.
11. **PASS** - Bottom Tabs, Stack Detay ve Android geri düğmesi çalıştı; geri dönüşte filtreli Liste korundu.
12. **PASS** - Yalnız test AVD'sinde ağ kapatılınca hata/Tekrar dene gösterildi; kaydedilen Detay çevrimdışı açıldı. Önceki Wi-Fi ve mobil veri ayarları geri yüklenince Tekrar dene canlı Liste'yi getirdi.

- Test sonunda yeni test kaydı silindi, ilk tema ve bağlantı ayarları geri getirildi. Kayıt/tema testleri yalnız React yeniden render'ı değil, gerçek uygulama process yeniden başlatmalarıyla yapıldı.
- Son SHA-256 karşılaştırmasında **70 korunan proje dosyası** (uygulama/bağımlılıklar, README, APK, ZIP ve yerel REQUIREMENTS dahil) aynı kaldı. Eski AVD'nin config, userdata, şifreleme anahtarı dosyaları ve kayıt INI'si de normal kapatma sonrası alınan manifest ile birebir aynıydı; sonuçlar `preservation-verification.json` içindedir. Native test oturumunda depoda yalnız bu kontrol belgesi değiştirildi; staging/commit/push yapılmadı. Test sonunda yeni AVD inceleme için açık bırakıldı, eski AVD kapalıydı.
- Bu test sırasında System UI diyaloğu tekrarlanmadı. Loglarda Google Play Services ANR'si de bulundu; bu, Nobel Kimya veya System UI ANR'si diye sunulmaz. Uygulamanın exit kayıtları testteki kullanıcı isteği/force-stop nedenlerini gösterdi. Eski AVD'deki uygulamadan önce başlayan sistem ANR'si ve ayrı AVD'de aynı APK'nın çalışması ortam/kaynak sorununu destekler; tek kök neden kesinleşmedi.
- Fiziksel Android telefon bu oturumda test edilmedi. Bu sonuç onaylı APK'nın bu Android 13 AVD'sindeki belirtilen akışları içindir; bütün cihazlar veya Expo Go uyumluluğu için genel garanti değildir. Expo güncellemesi uygulanmadı.

Kanıtlar yerel, Git dışındaki `D:\CodexTemp\bsm447-android-20261203\clean-avd\` klasöründedir: `systemui-preflight.json` (ilk engel), `systemui-settled-preflight.json` (üç PASS), `apk-install.json`, `native-results.json`, `native-run.log`, `native-resume.log`, `commands.jsonl`, `after-logcat.txt`, `after-activity-exit.txt`, `final-anr-crash-events.txt`; ekranlar `liste.png`, `detay.png`, `kaydedilenler.png`, `dark.png`, `light.png`, `saved-dark.png`, `saved-light.png`, `detail-dark.png`, `detail-light.png`, `offline.png`, `final.png`. Ham loglar depoya eklenmez.

Yayın öncesindeki Git kontrolünde yerel/uzak HEAD `a8d40f7` ve geçerli tarih aralığında **11 commit / 8 farklı gün** doğrulandı; o anda **2 gün daha** gerekiyordu. Native test oturumunda commit/push yapılmadı. Öğrenci daha sonra 3 Aralık 2026'da yalnız bu belgenin normal commit/push işlemini onayladı; yayın sonrası gün sayısı Git geçmişinden ayrıca doğrulanır. Onaylanan mesaj: `APK'nin Android test sonuçlarını belgeledim`.

## 4 Aralık 2026 - Expo uyumluluk incelemesi ve kararlı sürüm kararı

- **ONAYLI SÜRÜM: Expo 58.0.26.** Mevcut APK 3 Aralık'ta ayrı Android 13 emülatöründe **12/12 native PASS** aldı; fiziksel telefon testi değildir. Bugünkü mevcut kaynak unit testleri **105/105 PASS**. Uygulama kodu, onaylı package/lockfile, APK ve ZIP değiştirilmedi.
- Mevcut sürümde Doctor tekrar sonucu **19/20**, exit 1; tek kalan başarısız kontrol `expo 58.0.26` yerine **~58.1.1** önerilmesidir. `expo install --check` exit 1 verdi. İlk Doctor çalışmasındaki ek TLS/şema erişim hatası tekrarında geçti. Resmî SDK 58 uzak sürüm haritası ~58.1.1 öneriyor; ~58.0.26 aralığı bunu kapsamaz. Bu uyarı gizlenmedi ve çözülmüş sayılmadı.
- Git dışındaki izole **Expo 58.1.1 adayı**: Doctor 1.21.9 **20/20 PASS**, install check exit 0, unit **105/105 PASS**, gerçek Metro web paketi/JSDOM çalışma kontrolleri **20/20 PASS**. Web kalıcılık testleri Android process testi değildir. Aday ana projeye uygulanmadı.
- Adayda expo-modules-core **58.1.0 → 58.2.1**, expo-modules-jsi **58.0.23 → 58.0.24**, expo-file-system **58.0.14 → 58.0.16** ve native kaynaklar değişiyor. JavaScript başarısı yeni APK'nın native doğrulaması yerine geçmez; adayın kabulü için ayrı APK ve Android testi gerekir.
- **EAS DURUMU - kontrol anında deneysel Build oluşturulmamış:** resmî EAS CLI 27.11.0 ile `build:list --platform android --limit 10 --json --non-interactive` exit 0 verdi. Listede yalnız **27 Kasım 2026**, `preview`, **FINISHED**, ID `4e0402c9-d387-4754-bc9e-804a9c20ea90` vardı. Bu eski onaylı APK'nın build'idir; adayın sonucu değildir. Deneysel build ID'si/APK/boyut/SHA-256 yok; aday kuyrukta, başarısız veya tamamlandı diye raporlanamaz.
- Yerel EAS isteği (PID 28688) arşiv yükleme ve fingerprint hesabından sonra bekledi; son kontrolde süreç artık mevcut değildi. Komut sonuç kaydı **4 Aralık 21:28:13 (+03), exit 1** ve `getaddrinfo ENOTFOUND api.expo.dev` DNS hatasını gösterdi. Süreç kendiliğinden sonlandı; agent tarafından durdurulmadı. Resmî CLI ile tekrar okunan geçmişte yine yalnız eski build vardı: deneysel istek başarısız, sunucuda deneysel build oluşturulmamış. Bu, Android derleme/test hatası değildir. Yeni build gönderilmedi veya mevcut build iptal edilmedi.
- Eski build kaydındaki `expirationDate` **11 Aralık 2026 17:30 UTC** olarak döndü. Bu, mevcut APK bağlantısının şu anda bozuk olduğunu göstermez; ancak 15 Aralık teslimine kadar erişilebilirliği ayrıca güvenceye alınmalıdır. Bu oturumda README bağlantısı veya APK değiştirilmedi.
- **Native aday testleri: 12 BLOCKED, 0 uygulanmış test.** Yaklaşık **4,38 GiB** boş host RAM ile ayrı `NobelChemistry_Expo5811_20261204` AVD'si Android 13, 3072 MiB RAM ve 720×1560 olarak açıldı. İlk Home örneği geçti; sonra **APK kurulmadan önce System UI isn't responding** görüldü. Paket yokluğu ayrıca doğrulandı. Bu bulgu Expo 58.1.1 uygulama hatası diye etiketlenmez; tek kök neden kesinleşmedi.
- Öğrencinin onayıyla yalnız bu deneysel AVD normal `adb emu kill` ile kapatıldı; bağlantısının kesildiği doğrulandı. Wipe Data/Factory Reset, veri silme, diğer emülatörleri açma veya kapatma yapılmadı. Deneysel kopya ve kanıtlar korunuyor. **Karar: native doğrulanmış eski sürüm korunur; deneysel güncelleme onaylanmaz.**
- Yerel kanıt klasörü: `D:\CodexTemp\bsm447-expo-20261204\`. İlgili kayıtlar: `baseline-doctor-retry.log`, `candidate-doctor.log`, `candidate-unit.log`, `candidate-runtime.log`, `runtime-results.json`, `native-source-delta.json`, `experimental-eas-submit.log`, `experimental-eas-submit-result.json`, `final-official-eas-history.log`, `publication-official-eas-history.log`, `native/systemui-preflight.json`, `native/apk-absence-proof.json`, `native/preinstall-systemui-anr.png`, `native/native-results.json`, `native/normal-shutdown.json`. Ham loglar, imzalı geçici URL'ler, kimlik bilgileri ve deneysel dosyalar depoya eklenmez.
- Yayın öncesi Git durumu: **12 commit / 9 gerçek gün**, HEAD `9b46d5a`; bu inceleme henüz commit edilmedi. Önerilen anlamlı mesaj: `Expo uyumluluk testlerini belgeledim`. Commit/push öğrenci onayını bekler; tarihler veya geçmiş değiştirilmez.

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

1. Expo kararı 4 Aralık'ta verildi: native doğrulanmış **58.0.26 korunur**, ~58.1.1 uyumluluk uyarısı açık sınırlama olarak belgelenir. Güncelleme ertelendi; gelecekte ayrı APK/native test olmadan uygulanmaz. Deneysel EAS isteği DNS hatasıyla kendiliğinden sonlandı; yeni build oluşturulmadı.
2. Üç ekran, arama, kaydetme/çıkarma, geri düğmesi, ağ hatası/tekrar dene ve tam process yeniden açılışında kayıt/tema kalıcılığı 3 Aralık'ta ayrı Android 13 AVD'sinde **12/12 PASS** ile tamamlandı. Fiziksel telefonda Expo Go/SDK uyumu, klavye ve performans ayrıca kontrol edilmelidir.
3. Yayın öncesi kontrolde Git'te **9 gerçek gün** vardı. Bugünkü gerçek incelemenin dokümantasyonu onaylanıp doğal tarihiyle commit/push edilirse 10. gün ayrıca geçmişten doğrulanır; yalnız belge değişikliğiyle tamamlanmış sayılmaz. Commit/push için açık izin gerekir; tarih değiştirilmez.
4. Son onaylı kaynak ile ZIP/README/APK tutarlılığını doğrulayın. OBİS'e öğrenci yükleyip başarılı teslimi bizzat doğrular. Son tarih: **15 Aralık 2026, 23.59 Türkiye saati**.
5. 17 Aralık kontrolündeki 150 saniyelik canlı görev ve kod açıklamasını desteksiz çalışın; saat OBİS'ten takip edilir.

Ayrıntılı komut logları, indirilmiş doğrulama kopyaları ve emülatör kanıtları yerel olarak korunur; uygulamanın bağımlılığı değildir ve depoya eklenmez. Bu belge yalnız sonuçları ve sınırlarını yayımlar.

Öğrenci 2 Aralık 2026'da yalnız `README.md` ve `docs/SON_KONTROL.md` için normal commit/push işlemine açık izin verdi. Onaylanan mesaj: `Son teslim kontrollerini belgeledim`. Expo, bağımlılıklar, uygulama kodu, APK ve onaylı ZIP bu işlemin kapsamı dışındadır; Android/Expo çalışması ayrı oturuma bırakıldı. OBİS yüklemesi yapılmadı.

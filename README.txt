LINKY UNLIMITED - ANDROID STUDIO PROJESİ (v1.1)

BU PAKET NEDİR?
Bu, Android Studio ile açılabilen WebView tabanlı bir Android uygulama projesidir. Bu paket derlenmiş APK değildir. Bu sürümde karakter profilleri ve sohbetler cihazda localStorage ile saklanır; sohbet geçmişi açılabilir/silinebilir. WebView destekliyorsa Türkçe sesli okuma ve mikrofonla konuşma da kullanılabilir. Mikrofon için Android çalışma zamanı izni istenir.

APK OLUŞTURMA (GITHUB ACTIONS)
1. ZIP'i bilgisayarında aç ve içindeki proje klasörünü GitHub'da yeni bir depoya yükle.
2. GitHub'da Actions sekmesini aç.
3. "Build Linky Unlimited APK" iş akışını çalıştır (Run workflow).
4. İşlem başarılı olursa çalıştırmanın Artifacts bölümünden LinkyUnlimited-debug-apk dosyasını indir.
5. ZIP içinden app-debug.apk dosyasını çıkarıp Android telefonuna kur.

ANDROID STUDIO
Projeyi Android Studio'da Open ile aç. JDK 17, Android SDK Platform 35 ve Gradle 8.9 gereklidir. Komut satırından gradle assembleDebug çalıştırılabilir.

ÖZELLİKLER / SINIRLAR
- Karakter seçme ve yeni karakter oluşturma.
- Duyguya göre basit avatar hareketleri.
- Sohbetleri cihazda saklama, geçmişten açma ve silme.
- İsteğe bağlı tarayıcı TTS/STT; destek cihazın Android System WebView sürümüne bağlıdır.
- OpenAI-uyumlu /chat/completions API veya yerel ağdaki Ollama/LM Studio benzeri sunucu ayarlanabilir.
- Demo modu internetsiz çalışır ancak gerçek üretken AI değildir.
- Uygulama kendi içinde reklam veya mesaj limiti koymaz. AI sağlayıcısı ücret/limit uygulayabilir.
- API anahtarı localStorage'da tutulur; bu prototip üretim için güvenli değildir. Gerçek dağıtımda anahtarı istemciye koymak yerine proxy sunucusu kullanılmalıdır.
- HTTP yerel ağ bağlantısı kolaylığı için açık bırakılmıştır; herkese açık dağıtım öncesi ağ güvenliği yapılandırılmalıdır.
- Bu proje debug APK üretimine yönelik prototiptir; Play Store için imzalı release APK/AAB, gizlilik politikası ve kapsamlı cihaz testleri ayrıca gerekir.

DERLEME DURUMU
Bu çalışma ortamında Android SDK/Gradle bulunmadığından APK burada derlenip test edilemedi. GitHub Actions iş akışı derleme için projeye eklenmiştir; gerçek APK ancak GitHub Actions veya Android Studio'da başarılı derlemeden sonra elde edilir.

# Vocarepeat

Duyduğun İngilizce ifadeleri kaydet ve aralıklı tekrar kartlarıyla çalış.

## Kullanım

index.html dosyasını indirip tarayıcıda aç. Kurulum gerekmez. Kart ekle ile İngilizce ifadeyi, Türkçe anlamını ve istersen kaynağını yaz. Dinle özelliği cihazın İngilizce ses desteğine bağlıdır.

Tekrar sor kartı sıranın sonuna taşır. Bildim seçeneği sonraki tekrarı sırasıyla 1, 3, 7, 14, 30 ve 60 gün ileri alır. Tümünü çalış seçeneği de tekrar tarihlerini günceller.

Kartlar tarayıcıda localStorage içinde kalır. Cihaz, adres veya dosya konumu değiştirirken önce Yedek indir ile JSON dosyasını sakla. Yükle işlemi mevcut kartların yerini alır. Kişisel yedeklerini herkese açık depoya yükleme.

## Otomatik yedekleme

Masaüstü Chrome veya Edge üzerinden Otomatik yedekle düğmesiyle bir klasör seç. Her bağlantıda ayrı bir tarihli JSON dosyası oluşur. Sayfa açıkken aynı dosya güncellenir. Sayfayı yenileyince klasörü tekrar seç. Başka cihazda Yükle ile en güncel JSON dosyasını açabilirsin. Yükle mevcut kartların yerine yedeği koyar. Önce mevcut kayıtlarını indir. Klasör yedeği cihazlar arasında eşitleme yapmaz.

## Bilgisayar ve telefonda GitHub eşitlemesi

1. KingJack17 hesabında Vocarepeat-data isimli Private depo oluştur. Add README seçeneğini aç. Bu depoyu daima özel tut. cards.json ve silinen kartlar dahil geçmiş sürümler depo erişimi olanlarca okunabilir.
2. Her cihazda GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens üzerinden ayrı bir süreli anahtar oluştur. Only select repositories ile yalnızca Vocarepeat-data deposunu seç. Contents iznini Read and write yap. Anahtarı parola yöneticinde sakla ve kimseyle paylaşma.
3. https://kingjack17.github.io/Vocarepeat/ sayfasındaki GitHub ile bağlan ekranına anahtarı gir. İlk bağlantıda yerel kartlarını birleştir. Aynı tür, ifade, anlam ve nota sahip kartlarda depodaki tekrar geçmişi korunur. İlk aktarımdan sonra tekrar birleştirmek silinen yerel kartları geri getirebilir.
4. İkinci cihazda aynı siteye bağlan. Bağlıyken kayıtlar doğrudan özel depoya yazılır. Açık diyalog yoksa her 30 saniyede ve pencereye dönüldüğünde güncellemeler alınır. Çakışma olursa değişikliğini kopyala, pencereyi kapat, eşitlemeyi bekle ve tekrar dene.

Anahtar sekme boyunca sessionStorage içinde saklanır. Bu cihazda hatırla seçilirse localStorage kullanılır. Her iki durumda da aynı alan adındaki betikler anahtara erişebilir. Yalnızca güvenilir cihazda kullan. GitHub bağlı → Bağlantıyı kes ve unut ile kaldır. GitHub modunda kayıt internet gerektirir. Dosya sınırı 1 MB. Bağlantı değiştirince klasör yedeklemesi durur. Kayıp cihazın anahtarını GitHub ayarlarından iptal et.

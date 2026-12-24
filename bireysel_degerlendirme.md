# Görev 5 – Bireysel Değerlendirme

- **Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?**
  İlk bakışta `174/200 (%87)` genel doğruluk oranı iyi gibi görünse de, sistemin spam olarak işaretlediği e-postaların yalnızca **%65,22'sinin** (`30/46`) gerçekten spam olması ve **16 normal e-postanın (%10)** yanlışlıkla spam klasörüne düşmesi beni şaşırttı. Yani her 10 normal e-postadan 1'i kaybolma riski taşıyor.

- **Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?**
  **Basit prompt** ile belirsiz e-posta denendiğinde yapay zekânın gönderici adresi, bağlantı uzantısı veya alternatif doğrulama yöntemlerinden bahsetmeden sadece *"büyük ihtimalle spam olabilir"* şeklinde yüzeysel bir yanıt vermesini yetersiz buldum.

- **İnsan kontrolünün gerekli olduğu bir durum:**
  Skoru **%50–%89** bandında kalan ve resmi bir uyarı/doğrulama dili kullanan belirsiz e-postalar (örneğin **Görev 3'teki B (%85), C (%67) ve D (%52)** e-postaları ile **Görev 4'teki olağan dışı giriş uyarısı e-postası**) mutlaka insan kontrolüne gitmelidir. Bu tür mesajlarda otomatik engelleme ya da otomatik onay yüksek risk taşır.

- **Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?**
  İlk olarak tek eşikli "ya spam ya normal" karar yapısını kaldırıp **Sistem 2**'deki gibi bir **İnsan Kontrolü** ara bölgesi eklerdim. Buna ek olarak, e-posta metninin yanında gönderici alan adı (`.edu.tr` vb.) kontrolünü ve bağlantı hedefi doğrulamasını sisteme zorunlu kural olarak tanımlardım.

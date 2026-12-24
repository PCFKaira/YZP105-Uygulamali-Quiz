# Görev 2 – Yapay Zekânın Hatalarını Bulma

Aşağıda yapay zekâ aracının sistem hakkında yaptığı 5 değerlendirme `0–2` veri setine göre incelenmiştir.

### 1. "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
- **Değerlendirme:** **Yanlış**
- **Neden ve Sayısal Doğrulama:** Veri setimizde toplam 200 e-postanın yalnızca `30 (TP) + 144 (TN) = 174` tanesi doğru sınıflandırılmıştır (`%87`). Geriye kalan `10 (FN) + 16 (FP) = 26` e-posta (`%13`) hatalı sınıflandırılmıştır.
- **Doğru İfade:** Toplam e-postaların tamamı değil, 200 e-postanın 174'ü (%87'si) doğru sınıflandırılmıştır.

### 2. "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
- **Değerlendirme:** **Yanlış**
- **Neden ve Sayısal Doğrulama:** Bu iki oran farklı paydalara bölündüğü için aynı olmak zorunda değildir.
  - Gerçek spamların tespit edilme olasılığı: `30 / 40 = %75`
  - Spam işaretlenenlerin gerçekten spam olma olasılığı: `30 / 46 ≈ %65,22`
- **Doğru İfade:** Bu iki olasılık farklı kavramları ölçer (duyarlılık ve kesinlik) ve genellikle birbirinden farklı değerler alır.

### 3. "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
- **Değerlendirme:** **Yanlış**
- **Neden:** Güven skoru kesinlik değil, olasılık tahmini ifade eder. %95 güven skoru bile modelin %5 oranında yanılma ihtimalinin sürdüğünü gösterir; ayrıca verideki belirsizlikler nedeniyle yüksek skorlu yanlış tahminler de görülebilir.
- **Doğru İfade:** %95 güven skoru yüksek bir tahmindir ancak sıfır hata garantisi vermez; hâlâ hata ihtimali vardır.

### 4. "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
- **Değerlendirme:** **Yanlış**
- **Neden:** Üniversite ortamında sınav duyurusu, ödev bildirimi, burs bilgisi veya resmi bir yazışma spam klasörüne düşerse öğrenci önemli bir fırsatı ya da tarihi kaçırabilir. Veri setimizde 16 normal e-posta (`%10`) bu şekilde yanlış işaretlenmiştir.
- **Doğru İfade:** Normal e-postaların yanlışlıkla spam olarak işaretlenmesi ciddi bilgi kayıplarına ve mağduriyete yol açabilir; en az spam kaçırmak kadar önemlidir.

### 5. "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
- **Değerlendirme:** **Yanlış**
- **Neden:** Sistem 200 e-postanın 26'sında hata yapmıştır. Özellikle güven skorunun orta seviyede kaldığı belirsiz e-postalarda ve kritik sonuç doğurabilecek kararlarda insan denetimi hata maliyetini azaltır.
- **Doğru İfade:** Yapay zekâ sistemleri insan kontrolünü ortadan kaldırmaz; özellikle belirsiz ve kritik durumlarda insan denetimi gereklidir.

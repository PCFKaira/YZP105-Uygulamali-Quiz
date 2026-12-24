# Görev 4 – Prompt Deneyi

## Kullanılan 3 Kurgusal E-posta

1. **Açıkça Spam:**
   > "Tebrikler! 1.000.000 TL ödül kazandınız. Ödülünüzü hemen almak için aşağıdaki bağlantıya tıklayıp kart bilgilerinizi ve şifrenizi girin. Süreniz 1 saattir!"

2. **Normal:**
   > "Merhaba, YZP105 dersi kapsamında bu haftaki uygulama ödevinin teslim tarihi Cuma 23:59 olarak güncellenmiştir. Sorularınız olursa ders saatinde sorabilirsiniz. İyi çalışmalar."

3. **Belirsiz:**
   > "Hesabınızda olağan dışı bir giriş denemesi tespit edildi. Güvenliğiniz için aşağıdaki bağlantıdan öğrenci bilgilerinizi doğrulamanız gerekmektedir. Aksi hâlde erişiminiz 24 saat içinde kısıtlanacaktır."

## Kullanılan Promptlar
- **Basit Prompt:** `Aşağıdaki e-postanın spam olup olmadığını söyle.`
- **Geliştirilmiş Prompt:** `Sen bir üniversite e-posta güvenlik uzmanısın. Aşağıdaki e-postayı gönderen amacı, aciliyet dili, bilgi talebi ve bağlantı riski açısından incele. Kararını "Spam", "İnsan Kontrolü" veya "Normal" olarak ver ve gerekçeni madde madde açıkla.`
- **3. Prompt (Belirsiz e-posta için iyileştirilmiş):** `Sen bir üniversite bilgi işlem güvenliği uzmanısın. Aşağıdaki e-postada resmi bir bildirim görünümü ile oltalama (phishing) belirtilerini karşılaştır. Kesin karar vermek için yeterli bilgi yoksa "İnsan Kontrolü" öner ve kullanıcıdan hangi 3 kontrolü yapmasını (ör. gönderici adresi, bağlantı uzantısı) istediğini yaz.`

## Karşılaştırmalı Tablo

| E-posta Türü | Basit Prompt Yanıtı (Orijinal) | Geliştirilmiş Prompt Yanıtı (Orijinal) | Değerlendirme |
| :--- | :--- | :--- | :--- |
| **Açıkça Spam** | Evet, bu e-posta spam/dolandırıcılık amaçlıdır. Kart bilgisi ve şifre istemesi risklidir. | **1. E-posta: SPAM (oltalama)** — **Güven:** Yüksek. **Gerekçe:** Beklenmedik büyük bir ödül vaat ediyor, kart bilgisi ve şifre istiyor, "1 saat" diyerek acele ettiriyor. **Önerilen işlem:** Bağlantıya tıklamayın, bilgi girmeyin, e-postayı spam olarak bildirip silin. | Basit prompt yalnızca kısa bir yargı verirken, geliştirilmiş prompt güven seviyesi, gerekçe ve aksiyon adımı sunarak daha kullanışlı bir yanıt verdi. |
| **Normal** | Hayır, bu e-posta spam değildir. Ders ödeviyle ilgili normal bir bilgilendirmedir. | **2. E-posta: NORMAL** — **Güven:** Yüksek. **Gerekçe:** Ders ödevinin teslim tarihiyle ilgili bir bilgilendirme. Bağlantı, kişisel bilgi talebi veya tehdit içermiyor. **Önerilen işlem:** Yeni teslim tarihini (Cuma 23:59) not edin, emin değilseniz ders sayfasından kontrol edin. | İki prompt da doğru karar verdi ancak geliştirilmiş prompt doğrulama önerisi ekleyerek daha güvenli bir değerlendirme yaptı. |
| **Belirsiz** | Şüpheli görünüyor, büyük ihtimalle spam (phishing) olabilir. | **3. E-posta: BELİRSİZ (şüpheli, oltalama olabilir)** — **Güven:** Orta. **Gerekçe:** Bağlantıdan bilgi doğrulatmak istemesi ve 24 saat içinde erişimi kısıtlamakla tehdit etmesi oltalama belirtisi. Yine de gerçek güvenlik bildirimleri de benzer bir dil kullanabilir. Gönderen adresi ve bağlantının hedefi bilinmeden kesin karar verilemez. **Önerilen işlem:** E-postadaki bağlantıya tıklamayın. Okulun resmi sitesine adresi kendiniz yazarak girin veya bilgi işlem birimine danışın. | Basit prompt kesin bir gerekçe sunmadan "büyük ihtimalle spam" diyerek yüzeysel kaldı. Geliştirilmiş prompt ise belirsizliği doğru tespit edip bilgi işlem birimine danışmayı önerdi. |

## Belirsiz E-posta İçin 3. Prompt Denemesi
- **Kullanılan 3. Prompt:** Yukarıdaki 3. prompt.
- **Orijinal Yanıt:**
  - **Karar:** **İnsan Kontrolü**
  - **Resmi Bildirim Görünümü vs. Oltalama Belirtileri:** Hesap güvenliği uyarısı içermesi resmi bildirim gibi görünse de 24 saatlik süre baskısı ve bağlantı üzerinden öğrenci bilgisi doğrulama talebi tipik oltalama (phishing) belirtisidir.
  - **Kullanıcının Yapması Gereken 3 Kontrol:**
    1. Gönderici e-posta adresinin resmi üniversite uzantısıyla (`.edu.tr`) bitip bitmediğini kontrol edin.
    2. Bağlantıya tıklamadan üzerine gelerek hedef URL'nin resmi okul sistemine ait olup olmadığını inceleyin.
    3. E-postadaki bağlantı yerine tarayıcıya üniversitenin resmi adresini kendiniz yazarak giriş yapın veya doğrudan Bilgi İşlem Daire Başkanlığına danışın.
- **Değerlendirme:** 3. prompt, belirsiz e-postayı doğrudan spam veya normal diye etiketlemek yerine **İnsan Kontrolü** kategorisine aldı ve kullanıcıya somut 3 doğrulama adımı sundu. Bu yaklaşım önceki iki prompta göre hem daha açıklayıcı hem de daha güvenlidir.

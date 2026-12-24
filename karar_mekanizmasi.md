# Görev 3 – Karar Mekanizması Tasarlama

## Sistemlerin Karar Aralıkları

- **Sistem 1 (Daha fazla spam mesajı engellemeyi amaçlayan):**
  - **Spam:** `%70 – %100`
  - **İnsan Kontrolü:** `%35 – %69`
  - **Normal:** `%0 – %34`

- **Sistem 2 (Normal mesajların yanlışlıkla engellenmesini azaltmayı amaçlayan):**
  - **Spam:** `%90 – %100`
  - **İnsan Kontrolü:** `%50 – %89`
  - **Normal:** `%0 – %49`

## Karşılaştırmalı Tablo

| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı |
| :---: | :---: | :---: | :---: |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan Kontrolü |
| **C** | %67 | İnsan Kontrolü | İnsan Kontrolü |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü |
| **E** | %29 | Normal | Normal |
| **F** | %8 | Normal | Normal |

## Tercih ve Gerekçe
Ben bir üniversite e-posta sistemi için **Sistem 2’yi** tercih ederim.
- **Neden:** %85 skorlu **B** e-postası Sistem 1'de doğrudan spam klasörüne giderken, Sistem 2'de **insan kontrolüne** alınır. Bir üniversitede önemli bir ders, sınav veya resmi duyurunun yanlışlıkla spam’a düşmesi (`FP`), bir spam mesajın gelen kutusunda görülmesinden daha büyük bir mağduriyet yaratır. Sistem 2, kesin spam olan A'yı (%98) yine engellerken sınırda kalan B'yi koruma altına alır.

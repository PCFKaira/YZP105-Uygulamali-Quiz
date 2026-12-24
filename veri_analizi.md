# Görev 1 – Veri Analizi ve Olasılık

**Kullanılan Veri Seti Aralığı:** `0–2`

## Verilen Değerler
- **Toplam e-posta:** 200
- **Gerçek spam:** 40
- **Spam olarak işaretlenen:** 46
- **Tespit edilemeyen gerçek spam (FN):** 10

## Temel Sayıların Hesaplanması
1. **Doğru tespit edilen spam e-posta (TP):**
   - `Gerçek spam − Tespit edilemeyen gerçek spam` = `40 − 10` = **30**
2. **Yanlışlıkla spam olarak işaretlenen normal e-posta (FP):**
   - `Spam olarak işaretlenen − Doğru tespit edilen spam` = `46 − 30` = **16**
3. **Toplam gerçek normal e-posta:**
   - `Toplam e-posta − Gerçek spam` = `200 − 40` = **160**
4. **Doğru sınıflandırılan normal e-posta (TN):**
   - `Toplam normal e-posta − Yanlışlıkla spam işaretlenen normal e-posta` = `160 − 16` = **144**

## Dört Sınıflandırma Sonucu Tablosu

| Gerçek Durum / Sistem Kararı | Spam Olarak İşaretlendi | Normal Olarak İşaretlendi | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçek Spam** | **30** (Doğru tespit edilen – TP) | **10** (Tespit edilemeyen – FN) | **40** |
| **Gerçek Normal** | **16** (Yanlışlıkla spam – FP) | **144** (Doğru sınıflandırılan – TN) | **160** |
| **Toplam** | **46** | **154** | **200** |

## Olasılık Hesaplamaları

1. **Bir e-postanın gerçekten spam olma olasılığı:**
   - `Gerçek spam / Toplam e-posta` = `40 / 200` = **0,20 (%20)**

2. **Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall):**
   - `TP / Gerçek spam` = `30 / 40` = **0,75 (%75)**

3. **Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision):**
   - `TP / Spam olarak işaretlenen` = `30 / 46` ≈ **0,6522 (%65,22)**

4. **Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (Yanlış Pozitif Oranı):**
   - `FP / Toplam normal e-posta` = `16 / 160` = **0,10 (%10)**

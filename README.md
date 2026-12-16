EN: "NETA - Disaster Assistant that works when internet doesn't."
TR: "NETA - İnternet yokken bile çalışan Afet Yardımcısı."

Licensed under Apache 2.0 - Copyright 2026 Mete KÖSEMAN


# NETA - Afet Yardımcısı

## 📥 İNDİRMEK İÇİN BURAYA TIKLA
### 👉 [TABLET / TELEFON İÇİN İNDİR - NETA AI_v3.1-.apk](https://github.com/metekoseman548-jpg/NETA-Disaster-Assistant/raw/main/NETA%20AI_v3.0.apk)

**Nasıl kurulur?**
1. Yukarıdaki linke bas
2. İndikten sonra bildirime bas
3. "Bilinmeyen kaynaklara izin ver" de
4. "Yükle" de, bitti!

---

## Temel Afet Özellikleri / Core Disaster Features

1. **Toplanma Alanı (Assembly Area — `toplanma_alanlari.json`):**
   - **TR:** Konuma göre en yakın AFAD toplanma alanını bildirir. İnternet yokken kayıtlı afet bilgisinden yanıt verir (`"İnternet yok, kayıtlı bilgiden söylüyorum"`). Doğrulanmayan bilgilerde uydurmaz (`"Doğrulanmadı, AFAD sitesinden kontrol edelim"`).
   - **EN:** Locates the nearest verified AFAD assembly area based on location; seamlessly falls back to saved offline shelter data when there is no internet connection.

2. **İlk Yardım (First Aid — `ilk_yardim.json`):**
   - **TR:** Kanama, bayılma ve kırık durumlarında sakin, kısa ve en fazla 3 adımlı ilk yardım yönlendirmesi sunar; her zaman **"112'yi ara"** uyarısını verir.
   - **EN:** Provides calm, concise, 3-step first aid instructions (bleeding, fainting, fracture) without unsafe medical advice, always instructing to call emergency services (`112`).

3. **Yakınlara Haber Verme (Notify Relatives — `yakinlar.json`):**
   - **TR:** `"Anneme haber ver, iyiyim de"` komutuyla kopyalamaya hazır konum/durum mesajı oluşturur: `"İyiyim, toplanma alanındayım. Konumum: [konum]. - NETA ile gönderildi"`.
   - **EN:** Prepares an instant copy-ready status and shelter location message for registered family contacts (`Anne`, `Baba`, `Kardeş`).

---

## Kurulum ve Çalıştırma / Quick Start

```bash
python3 neta.py
```

Açılış çıktısı: `NETA Afet Yardımcısı - Hazır`

Örnek komutlar:
- `NETA afet modu aç`
- `Deprem oldu, nereye gideyim?`
- `Yaralandı, ne yapayım?`
- `Anneme haber ver, iyiyim de`
- `NETA asker modu aç`

---

## Lisans / License

Licensed under Apache 2.0 - Copyright 2026 Mete KÖSEMAN. Ayrıntılar için `LICENSE` dosyasına bakınız.

## ⚠️ Why does it say "Virus / Unknown Source"?

This is normal. This APK is not from Google Play, so Android warns you.

NETA is safe:
- Open source under Apache 2.0 - Copyright 2026 Mete KÖSEMAN
- No data collection, no ads
- You can check the code and LICENSE file in this repo

How to install safely:
1. Download NETA AI_v1.0.apk
2. Allow "Install from unknown sources" for this file only
3. Install

If you don't trust APK, you can wait for Play Store version

## ⚠️ Neden "Virüs Olabilir" Diyor?

Korkma, bu virüs demek değil.

Bu APK Google Play'den indirilmediği için telefonun "Bilinmeyen Kaynak" uyarısı veriyor. Her Play dışı APK'da aynı uyarı çıkar.

NETA güvenlidir:
- Apache 2.0 lisanslı, açık kaynak - Copyright 2026 Mete KÖSEMAN
- Verilerini toplamaz, reklam yok
- Kodu ve LICENSE dosyasını bu repoda görebilirsin

Nasıl kuracaksın:
1. NETA AI_v1.0.apk dosyasını indir
2. "Bilinmeyen kaynaklara izin ver" de (sadece bu dosya için)
3. Kur

İstersen Play Store sürümünü bekleyebilirsin.



## 🙏 Destekleri İçin Teşekkür Sunarız

Özellikle;
- **Elif Hocama,**
- **Baki Abime,**
- **ve Aileme,**

Destekleri için teşekkür sunarız. Siz olmasaydınız NETA olmazdı. İyi ki varsınız. 🇹🇷

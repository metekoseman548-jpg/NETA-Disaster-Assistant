EN: "NETA - Disaster Assistant that works when internet doesn't."
TR: "NETA - İnternet yokken bile çalışan Afet Yardımcısı."

Licensed under Apache 2.0 - Copyright 2026 Mete KÖSEMAN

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


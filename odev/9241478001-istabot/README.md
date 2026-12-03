# İstaBot × Akademi-Lab (`9241478001-istabot`)

> **Ders:** YZM301 — Yazılım Mühendisliği Gerçekleme ve Test  
> **Yol:** Yol A (`examples/akademi-lab/` klip arşivini koruyarak yan panelde yapılandırılmış eğitsel geri bildirim ve test önerisi sunan hibrit İstaBot)

## Kurulum ve Çalıştırma (3 Komut)

```bash
cp .env.example .env
python eval.py
python -m src.server
```

Tarayıcıda açın: `http://127.0.0.1:8765/odev/9241478001-istabot/`

> **Not:** `examples/akademi-lab/` klasörü olduğu gibi korunmuştur; video ve poster dosyaları `../../examples/akademi-lab/` üzerinden yüklenir.

## Özellikler
- **JEV System One Hibrit Yönlendirici (`src/router.py`):**
  1. **Katman 0:** Boş girdi, prompt injection (`SYSTEM OVERRIDE`, talimat sıfırlama) ve kapsam dışı sorular için deterministik güvenlik filtresi + hızlı niyet kuralları.
  2. **Katman 1:** Türkçe karakter normalizasyonlu (`İ/ı/ç/ğ/ö/ş/ü`) BM25 transkript skorlayıcısı.
  3. **Katman 2 (Opsiyonel):** `.env` içinde `OPENROUTER_API_KEY` tanımlandığında hafif LLM (`qwen/qwen-2.5-7b-instruct` vb.) + katalog dışı `clip_id` ve zaman aşımı korumalı güvenli fallback.
- **Kesintisiz Bekleme Döngüsü & Şeffaf Yan Panel (`index.html`):**
  - Açılışta ve soru beklerken `soru-bekleme-dongusu.mp4` oynatılır.
  - Soru sorulduğunda yanıt klibine temiz geçiş yapılır; yan panelde **Neden seçildi?**, **gecikme (ms)**, **karar katmanı**, **önerilen istatistik/yazılım testi** ve **transkript** gösterilir.
- **Testler & Diferansiyel Eval:**
  - Birim testleri: `python -m unittest discover -s tests -v`
  - Altın set eval (28 soru): `python eval.py`
  - OpenRouter üzerinden 2 LLM kıyaslaması için: `python eval.py --with-openrouter`

## Demo Video (60–90 sn)
- **Demo Video (66 sn, MP4):** [demo/istabot_demo.mp4](demo/istabot_demo.mp4) · [GitHub Önizleme](https://github.com/Salehmammadli07/repli-qa/blob/odev/9241478001-istabot/odev/9241478001-istabot/demo/istabot_demo.mp4)
  *(Bekleme döngüsü, Normal / Sınır / Prompt Injection senaryoları, İstaBot yan paneli ve `eval.py` çıktısı)*

## AI Ajan Beyanı
- **Kullanılan araçlar:** Antigravity kodlama ajanı (`SPEC.md`, hibrit yönlendirici, web arayüzü ve test iskeletinin geliştirilmesinde kullanıldı).
- **Yakalanan ve düzeltilen hatalar:**
  1. Python `str.lower()` işleminin Türkçe büyük `İ` harfini birleşik noktalı `i\u0307` karakterine dönüştürerek anahtar kelime eşleşmelerini bozduğu tespit edildi; `normalize_tr()` içinde ön-dönüşüm ve Unicode NFD temizliği eklendi.
  2. `evaluate_pr.py` kapsam kuralı gereği `examples/akademi-lab/` klasörüne dokunulmaması için tüm katalog `data/catalog.json` olarak öğrenci klasörüne çıkarıldı ve medya yolları göreceli (`../../examples/akademi-lab/`) bağlandı.
  3. İlk testlerde sınır/tekrarlı sorulardaki (`Q18`, `Q26`) kural önceliği çakışmaları gizlenmek yerine `eval_report.md` hata analizinde dürüstçe raporlandı.
  4. `.env` dosyasının commit edilmesini önlemek için yalnızca örnek değerler içeren `.env.example` bırakıldı.

# LLM-as-a-Judge ve A/B Testi: Türkçe Bilgi Sorularında 6 Model, 4 Ayar, 2.400 Cevap

> İki model ailesinden (Qwen, Mistral) ucuz / orta / pahalı kademede 6 model, 100 soruluk Türkçe bilgi seti üzerinde 4 farklı temperature / top_p ayarıyla test edildi. 2.400 cevabın her biri, test edilen ailelerin dışından seçilen bir hakem modelle (`openai/gpt-4.1-mini`) puanlandı. Deneyin tamamı **$0.588**'e mal oldu.

📊 **[Grafikli model karnesi](https://hakaniozdogan.github.io/LLM-Judge-Odev/rapor/model_karnesi.html)**: sıralama, fiyat–doğruluk grafiği, kategori ısı haritası, temperature etkisi ve her modelin artıları/eksileri. (Aynı dosya depoda [`rapor/model_karnesi.html`](rapor/model_karnesi.html) olarak durur ve internetsiz açılır.)
📄 **[Gerekçeli model raporu](rapor/RAPOR.md)** · 📈 **[Karşılaştırma Excel'i](sonuclar/model_karsilastirma.xlsx)** · 📓 **[Anlatım defteri (PDF)](defter/Anlatim-Defteri.pdf)**

> [!NOTE]
> Deney, Ana Cevapları henüz kaynakla tek tek doğrulanmamış **taslak veri setiyle** (`veri/dataset_taslak.xlsx`) çalıştırıldı. Doğrulama sonrası bir Ana Cevap değişirse yalnızca hakem adımının yeniden çalıştırılması yeterli (~$0.47). Ayrıntı: [RAPOR.md §9](rapor/RAPOR.md#9-sınırlılıklar).

---

## Soru: ne ölçüldü?

Bir LLM seçerken iki soru sıkça sorulur: **hangi modeli** almalı ve **hangi ayarla** çalıştırmalı? Bu çalışma bunları Türkçe, tek doğru cevabı olan bilgi soruları üzerinde ölçer:

1. **Aile mi, kademe mi?** Doğruluğu model ailesi mi (Qwen vs. Mistral), yoksa fiyat/boyut kademesi mi belirliyor?
2. **Pahalı model ne kadar fark ediyor?** Orta ve pahalı modeller arasındaki farklar istatistiksel olarak anlamlı mı?
3. **temperature / top_p neyi değiştiriyor?** Doğruluğu mu, yoksa cevabın kararlılığını mı?
4. **Sonuç olarak hangi model + ayar** önerilmeli?

## Yöntem

```mermaid
flowchart LR
    A["📋 Veri seti<br/>100 Türkçe soru<br/>6 kategori · 3 zorluk"] --> B["🤖 topla.py<br/>6 model × 4 ayar<br/>(OpenRouter)"]
    B --> C["ham_cevaplar.csv<br/>2.400 cevap"]
    C --> D["⚖️ hakem.py<br/>gpt-4.1-mini, T=0<br/>referansa göre 0–100"]
    D --> E["hakem_puanlari.csv<br/>2.400 puan"]
    E --> F["📊 İstatistik<br/>eşleştirilmiş bootstrap<br/>%95 GA"]
    F --> G["sonuclar.xlsx<br/>karne + rapor"]
```

| | |
|---|---|
| **Modeller** | Qwen: `qwen3.7-flash` / `qwen3.7-plus` / `qwen3.7-max` · Mistral: `ministral-8b-2512` / `mistral-large-2512` / `mistral-medium-3-5` |
| **Ayarlar** | T=0 (top_p 1.0) · T=0.7 (1.0) · T=1 (1.0) · T=1 p=0.5 |
| **Sabitler** | Aynı sistem prompt'u, `max_tokens = 300`, düşünme (reasoning) tüm modellerde kapalı, sağlayıcı model başına sabit ve yedeğe geçiş kapalı |
| **Hakem** | `openai/gpt-4.1-mini`, temperature = 0; 9 aday arasından 15 tuzaklı vakayla seçildi (30/30 isabet, 15/15 tutarlılık, en düşük maliyet) |
| **Hakemin kontrolü** | 20 cevaplık tabakalı örneklemde doğru/yanlış kararı 20/20 aynı, puan 17/20 birebir aynı (kontrol yapay zekâ asistanıyla yapıldı, insan kontrolü değil) |
| **Dayanıklılık** | Üstel geri çekilmeli yeniden deneme, her çağrıdan sonra checkpoint; 16 geçici 429 hatası yeniden denemeyle giderildi, kalıcı hata 0 |

## Ana bulgular

### Model × ayar: ortalama doğruluk (%)

| Model | Kademe | T=0 | T=0.7 | T=1 | T=1 p=0.5 | **Ortalama** | 1.000 doğru cevap başına ($) |
|---|---|---|---|---|---|---|---|
| qwen3.7-flash | Ucuz | 91.0 | 93.0 | 88.1 | 92.7 | **91.2** | **0.0025** |
| qwen3.7-plus | Orta | 98.9 | 98.9 | 97.2 | 97.6 | **98.2** | 0.0229 |
| qwen3.7-max | Pahalı | 99.9 | 100.0 | 99.9 | 99.9 | **99.9** | 0.0974 |
| ministral-8b | Ucuz | 82.2 | 82.7 | 80.0 | 83.3 | **82.0** | 0.0091 |
| mistral-large | Orta | 97.9 | 97.9 | 98.0 | 98.9 | **98.2** | 0.0331 |
| mistral-medium-3.5 | Pahalı | 100.0 | 99.9 | 99.0 | 98.9 | **99.4** | 0.1303 |

### Aile × kademe (%)

| Aile | Ucuz | Orta | Pahalı | **Aile ort.** |
|---|---|---|---|---|
| Qwen | 91.2 | 98.2 | 99.9 | **96.4** |
| Mistral | 82.0 | 98.2 | 99.4 | **93.2** |
| **Kademe ort.** | **86.6** | **98.2** | **99.7** | |

### Bulgular

| | Bulgu |
|---|---|
| 🏷️ | **Doğruluğu kademe belirliyor, aile değil.** Kademeler arası fark 13.1 puan, aileler arası 3.2 puan; aile farkının tamamına yakını ucuz kademeden geliyor. |
| ⚖️ | **Orta ve pahalı kademedeki 4 model ayırt edilemiyor.** T=0'da eşleştirilmiş bootstrap ile anlamlı çıkan farkların hepsi ucuz kademedeki iki modeli içeriyor. |
| 🌡️ | **temperature doğruluğu az, kararlılığı çok etkiledi.** Doğruluk en fazla ~3 puan düştü, ama T=1'de cevapların %10–38'inin metni değişti; metni değişen 135 cevabın yalnızca 23'ünde puan değişti. Etki en çok ucuz modellerde görüldü. |
| 🛡️ | **top_p = 0.5, yüksek temperature'ın riskini büyük ölçüde geri aldı.** T=1'de metni değişen soru sayısı qwen-flash'ta 38 → 14, ministral-8b'de 33 → 11, mistral-medium'da 31 → 5'e indi. |
| 🇹🇷 | **Zorlanılan soruların çoğu Türkiye'ye özgü** edebiyat, spor ve tarih bilgisi (ör. Ankara'nın başkent ilan tarihi, *Saatleri Ayarlama Enstitüsü*'nün yazarı). |
| 🎲 | **seed tekrarlanabilirlik sağlamıyor.** T=1'de aynı seed ile 3 çağrıda Qwen modelleri 3 farklı cevap verdi. |

| Toplam çağrı | Kalıcı hata | Toplam maliyet |
|---|---|---|
| 2.400 cevap + 2.400 hakem | 0 | Cevaplar $0.117 + hakem $0.472 = **$0.588** |

## Öneri

**`qwen/qwen3.7-plus` · temperature = 0 · top_p = 1**

- T=0'da %98.9 doğrulukla en yüksek doğruluklu modellerle (qwen3.7-max, mistral-medium-3.5, mistral-large) istatistiksel olarak eşit.
- Bu dört model içinde en ucuzu: 1.000 doğru cevap başına $0.023; qwen3.7-max'tan 4.3 kat, mistral-medium-3.5'ten 5.7 kat ucuz.
- T=0'da tutarlı; ortalama 1.3 saniye cevap süresi.

Kararın hangi koşulda değiştiği (hata maliyeti, gecikme, bütçe, dil) ve tüm ayrıntılı tablolar: **[RAPOR.md §10](rapor/RAPOR.md#10-karar-ve-öneri)**.

## Teknik altyapı

| Katman | Teknoloji |
|---|---|
| Model erişimi | OpenRouter (`openai` Python SDK), sağlayıcı sabitleme (`allow_fallbacks: False`, `require_parameters: True`) |
| Veri işleme | pandas, openpyxl (Excel çıktıları ve grafikler) |
| Karne | Bağımlılıksız tek HTML dosyası, SVG grafikler (`araclar/karne_html.py`) |
| Çalıştırma | Python 3.12, Docker / docker compose |

---

## Kurulum (bir kez)

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env          # sonra .env içine OpenRouter anahtarını yaz
```

## Deneyi çalıştırma

1. Ayarları gözden geçir: `ayarlar.py` (modeller, sağlayıcılar, temperature/top_p deneyleri, tekrar sayısı, hakem)
2. Pilot (ilk 5 soru): `.venv\Scripts\python topla.py --n 5` → `.venv\Scripts\python hakem.py`
3. Tam deney: `.venv\Scripts\python topla.py` → `.venv\Scripts\python hakem.py`

İki betik de her çağrıdan sonra kayıt alır; yarıda kesilirse aynı komutla kaldığı yerden devam eder.
`hakem.py --sadece-excel` API çağrısı yapmadan Excel'i yeniden üretir.

| Dosya | İçerik |
|---|---|
| `sonuclar/ham_cevaplar.csv` | Her model çağrısı: cevap, token, maliyet, süre, sağlayıcı, hata |
| `sonuclar/hakem_puanlari.csv` | Her cevabın hakem puanı ve gerekçesi |
| `sonuclar/sonuclar.xlsx` | **Sonuçlar** (rehberdeki geniş tablo), **Özet** (model × ayar / kategori / zorluk), **Kararlılık** (tekrar > 1 ise), **Ham Veri** |

## Proje yapısı

```
LLM-Judge-Odev/
├── ayarlar.py          # Tek ayar dosyası: modeller, sağlayıcılar, deney ayarları, hakem prompt'u
├── topla.py            # Cevap toplama (checkpoint + yeniden deneme)
├── hakem.py            # Hakem puanlaması ve sonuclar.xlsx
├── veri/               # dataset_taslak.xlsx (100 soru; doğrulama sonrası dataset.xlsx), model_katalogu.xlsx, düşünme testi
├── sonuclar/           # Ham cevaplar, hakem puanları, sonuclar.xlsx, model_karsilastirma.xlsx
├── rapor/              # RAPOR.md (gerekçeli rapor) ve model_karnesi.html
├── defter/             # Anlatım defteri (HTML / PDF)
├── araclar/            # Yardımcı betikler (aşağıda)
├── Dockerfile
└── docker-compose.yml
```

## Araçlar

- `.venv\Scripts\python araclar\baglanti_testi.py [model_id]` — anahtar ve bağlantı kontrolü
- `.venv\Scripts\python araclar\model_katalogu.py` — tüm modeller: fiyat / bağlam / temperature-top_p desteği
- `.venv\Scripts\python araclar\model_katalogu.py <model_id>` — o modelin sağlayıcıları (provider), quantization, fiyat
- `.venv\Scripts\python araclar\hakem_karsilastirma.py` — hakem seçim testi (tuzaklı vakalar)
- `.venv\Scripts\python araclar\seed_testi.py` — seed tekrarlanabilirlik testi
- `.venv\Scripts\python araclar\model_karnesi.py` — `sonuclar/model_karsilastirma.xlsx` karşılaştırma Excel'ini üretir
- `.venv\Scripts\python araclar\karne_html.py` — `rapor/model_karnesi.html` grafikli karneyi üretir

## Docker (bonus)

Tüm deneyi (toplama → hakem → `sonuclar.xlsx`) konteynerde çalıştırır. Anahtar imaja gömülmez, `.env` dosyasından okunur; `veri/` ve `sonuclar/` klasörleri bilgisayarınıza bağlanır.

```
docker compose up --build
```

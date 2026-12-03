# CineMatch Bot

**Yapay Zekâ Destekli, Sohbet Tabanlı ve Açıklanabilir Kişiselleştirilmiş Film Öneri Sistemi**

Bitirme projesi · Danışman: Dr. Öğr. Üyesi Muhammed Davud
Proje ekibi: Çınar Atakul, Selim Berdiyev

---

## Proje hakkında

CineMatch Bot, kullanıcıların doğal dilde sohbet ederek kişisel zevklerine uygun film
önerileri almasını sağlayan bir sistemdir. Kullanıcı *"Interstellar gibi ama daha kısa ve
biraz hüzünlü bir şey öner"* gibi serbest bir istekte bulunur; sistem tür, tema, atmosfer
ve ruh hâli tercihlerini anlar, geçmiş etkileşimleri dikkate alır ve her önerinin
**neden** yapıldığını açıklar.

Sistem, mevcut Cinematch platformunun film
verileri ve kullanıcı özellikleriyle entegre çalışacak şekilde tasarlanmıştır.

### Temel fikir

> Büyük dil modeli (LLM) öneriyi **üretmez**; kullanıcıyı **anlar** ve öneriyi **açıklar**.
> Önerileri ölçülebilir, hibrit bir öneri motoru seçer.

Bu yaklaşım, yalnızca LLM'e dayanan sistemlerde görülen *var olmayan film önerme*
(halüsinasyon) sorununu azaltmayı ve öneri kalitesini nesnel metriklerle ölçmeyi hedefler.

---

## Hedef mimari

```text
┌────────────────────────────┐
│  Cinematch web sohbeti     │   (Telegram: opsiyonel kanal)
└─────────────┬──────────────┘
              ▼
┌────────────────────────────┐
│  Backend API               │   oturum, profil, kayıt
└─────────────┬──────────────┘
              ▼
┌──────────── Sohbet katmanı (LLM) ────────────┐
│  Niyet ve tercih çıkarma │  Açıklama üretme  │
└──────────────┬───────────┴─────────▲─────────┘
               ▼                     │
┌──────────── Hibrit öneri motoru ─────────────┐
│ İçerik tabanlı │ İşbirlikçi filtre │ Hibrit   │
│ (embedding)    │ (benzer kullanıcı)│ sıralama │
└───────▲────────┴────────▲──────────┴────▲─────┘
        │                 │               │
   Film verisi       MovieLens       Firestore
 (TMDB / OMDb)    (eğitim ve test)  (profil, geçmiş)
```

### Bir mesajın yolculuğu

1. **Niyet çıkarma (LLM):** mesaj yapılandırılmış tercihe dönüştürülür
   (`referans film`, `süre`, `ruh hâli`, `tür`).
2. **İçerik tabanlı modül:** film özetlerinin embedding benzerliğiyle aday filmler bulunur.
3. **İşbirlikçi filtre:** benzer kullanıcıların beğenileriyle adaylar puanlanır.
4. **Hibrit sıralama:** skorlar birleştirilir, filtreler uygulanır, izlenmiş filmler çıkarılır.
5. **Doğrulama:** her film veri kaynağında gerçekten var mı kontrol edilir.
6. **Açıklama (LLM):** her öneri için kısa bir gerekçe üretilir.
7. **Geri bildirim:** "izledim / beğenmedim" gibi tepkiler kullanıcı profiline işlenir.

---

## Mevcut durum (prototip)

Bu repo, projenin çıkış noktası olan **çalışan prototipi** içerir. Prototip, sohbet
tabanlı önerinin uygulanabilirliğini göstermektedir; bitirme projesi kapsamında aşağıdaki
yol haritasına göre yeniden yapılandırılacaktır.

| Bileşen | Prototipteki durum |
|---|---|
| Sohbet ve öneri | LLM (OpenRouter) tabanlı; öneriler doğrudan modelden geliyor |
| Film verisi | OMDb API ile canlı film bilgisi |
| Kullanıcı geçmişi | Firestore'da oturum, sohbet geçmişi ve özetler |
| Sonuç sınıflandırma | Kural tabanlı niyet / sonuç sistemi ([docs/OUTCOME_SYSTEM.md](docs/OUTCOME_SYSTEM.md)) |
| Admin paneli | Konuşma, araç çağrısı ve değerlendirme verileri (`/api/admin/...`) |
| Gözlemlenebilirlik | Prometheus, Grafana, Loki, OpenTelemetry ([docs/OBSERVABILITY.md](docs/OBSERVABILITY.md)) |
| Ses (sonraki aşama) | WebRTC tabanlı sesli asistan altyapısı ([docs/VOICE_API.md](docs/VOICE_API.md)) |

---

## Yol haritası

- [ ] **Aşama 0 – Tanım ve literatür:** problem tanımı, öneri sistemleri ve sohbet tabanlı
      öneri (CRS) literatürü, gereksinim analizi
- [ ] **Aşama 1 – Veri ve öneri motoru:** MovieLens + TMDB verisi, popülerlik baseline,
      içerik tabanlı model, işbirlikçi filtreleme, hibrit model, soğuk başlangıç
- [ ] **Aşama 2 – Sohbet katmanı:** LLM ile niyet çıkarma (function calling), öneri
      motorunun araç olarak çağrılması, açıklama üretimi, profil güncelleme
- [ ] **Aşama 3 – Mühendislik:** katmanlı mimari, testler, CI, izleme
- [ ] **Aşama 4 – Değerlendirme:** Precision@K, NDCG, halüsinasyon oranı,
      kullanıcı çalışması; *yalnız LLM / yalnız motor / hibrit* karşılaştırması
- [ ] **Aşama 5 – Teslim:** rapor, sunum, demo; sesli asistan gelecek çalışma olarak

---

## Ücretsiz çalışma ilkesi

Sistem yalnızca açık kaynak kütüphaneler ve ücretsiz servis katmanlarıyla, sıfır işletme
maliyetiyle çalışacak şekilde tasarlanmaktadır.

| Katman | Seçenek |
|---|---|
| LLM | OpenRouter ücretsiz modeller, Gemini / Groq ücretsiz katmanı, yerel Ollama |
| Embedding ve vektör arama | `sentence-transformers` + FAISS / Chroma (yerel) |
| İşbirlikçi filtreleme | `scikit-learn`, `implicit` veya `Surprise` |
| Veri | TMDB API, MovieLens |
| Veritabanı ve hosting | Firebase Spark planı, Render ücretsiz planı |

LLM katmanı sağlayıcıdan bağımsız tasarlanacak; bir sağlayıcının kotası dolduğunda
diğerine geçilebilecektir.

---

## Kurulum

Gereksinimler: Python 3, bir Firebase projesi (Firestore) ve gerekli API anahtarları.

```bash
git clone https://github.com/cinaratac/cinematchbotai.git
cd cinematchbotai
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Ortam değişkenleri

Tüm yapılandırma ortam değişkenleriyle yapılır. Şablon için
[`.env.example`](.env.example) dosyasına bakın. En azından şunlar gereklidir:

| Değişken | Açıklama |
|---|---|
| `OPENROUTER_API_KEY` | LLM, konuşmayı yazıya çevirme ve seslendirme çağrıları |
| `OMDB_API_KEY` | Film bilgisi |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Firestore servis hesabı (JSON içeriği) |
| `FIREBASE_STORAGE_BUCKET` | Ses kayıtları için depolama alanı |
| `ADMIN_API_KEY` | Admin API erişimi (`X-Admin-Key` başlığı) |
| `TELEGRAM_BOT_TOKEN` | *(opsiyonel)* Telegram kanalı |
| `PUBLIC_BASE_URL` | *(opsiyonel)* Telegram webhook için dış adres (ör. ngrok) |

> ⚠️ Gerçek anahtarları **asla** koda veya repoya yazmayın. `.env` dosyası `.gitignore`
> içindedir.

### Çalıştırma

```bash
python webrtc_server.py          # varsayılan port: 5001
```

Render üzerinde başlatma komutu [`Procfile`](Procfile) içinde tanımlıdır.

### Testler

```bash
python -m unittest discover -p "test_*.py"
```

---

## Proje yapısı

```text
.
├── main.py                  # Flask uygulaması, sohbet API'si, Telegram webhook
├── webrtc_server.py         # Giriş noktası (HTTP + ses sunucusu)
├── ai_service.py            # LLM, konuşmayı yazıya çevirme, seslendirme, film verisi araçları
├── database.py              # Firestore erişimi (oturum, sohbet, profil, kayıtlar)
├── outcome_service.py       # Kural tabanlı niyet / sonuç sınıflandırma
├── evaluation_service.py    # Konuşma değerlendirme
├── admin_api.py             # Admin paneli uç noktaları
├── app_guide.py             # Cinematch uygulama rehberi içeriği
├── observability.py, otel_config.py, logging_config.py
├── voice/                   # Sesli asistan (WebRTC, akış, araya girme)
├── observability/           # Prometheus, Grafana, Loki, Alloy yapılandırması
├── templates/               # Ses kalite kontrol paneli
├── docs/                    # Teknik dokümanlar
└── test_*.py                # Birim testleri
```

---

## Dokümanlar

- [MovieLens kullanım rehberi](docs/MOVIELENS.md)
- [Niyet / sonuç sistemi](docs/OUTCOME_SYSTEM.md)
- [Gözlemlenebilirlik](docs/OBSERVABILITY.md)
- [Firestore optimizasyonları](docs/FIRESTORE_OPTIMIZATIONS.md)
- [Ses API'si](docs/VOICE_API.md)

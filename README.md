# Kedai Kopi Starbud AI — Chatbot, Intent, Sentiment & RAG Solution

Solusi Generative AI lokal dan open-source untuk UMKM **Kedai Kopi Starbud** (Samarinda, Kalimantan Timur), yang mengintegrasikan **Deterministic Routing**, **Intent Classification**, **Sentiment Analysis**, **Hybrid RAG (FAISS + `intfloat/multilingual-e5-small` + TF-IDF)**, **Local Open-Source LLM (`Qwen/Qwen2.5-1.5B-Instruct`)**, **Grounding Validator**, **Out-of-Domain Protection**, dan **REST API (FastAPI + Swagger UI)**.

> **Google Colab Ready:** Seluruh alur pengembangan, pelatihan, evaluasi, pembuatan engine (`chatbot_engine.py`), dan API (`api_chatbot.py`) tersedia secara *self-contained* di [Chatbot_Starbud (4).ipynb](Chatbot_Starbud%20(4).ipynb).

---

## 1. Project Overview
Proyek ini merupakan hasil audit, refactoring, sinkronisasi data, dan pengembangan menyeluruh terhadap prototipe awal chatbot UMKM Kedai Kopi Starbud. Sistem dirancang agar:
- **100% Ter-grounding** pada profil bisnis resmi (`Profil_dan_FAQ_Starbud`) dan katalog 33 varian produk (`Katalog_Menu_Starbud`).
- **Bebas API Proprietary Eksternal** (tidak menggunakan OpenAI/Gemini/Claude API; seluruh embedding dan LLM berjalan lokal secara open-source).
- **Siap Integrasi Full-Stack** melalui FastAPI REST API dengan kontrak request/response ketat dan Swagger UI (`/docs`).

## 2. Problem Statement
1. **Permasalahan UMKM**: Pelanggan sering menanyakan informasi berulang (menu, harga, varian suhu/ukuran, alamat lengkap, jam buka, fasilitas WFC seperti Wi-Fi & colokan, pembayaran QRIS/Debit/Transfer/Tunai, layanan pesan antar/takeaway, serta promo diskon 10%). Sebelumnya, data QA chatbot memiliki banyak kontradiksi dengan profil resmi bisnis.
2. **Kebutuhan Pengguna**: Jawaban yang cepat, tepat, ramah, tidak mengada-ada, memahami bahasa santai/singkatan/typo ringan (`dmn`, `brp`, `wi-fi`, `p`, `halo`), serta menolak sopan pertanyaan di luar konteks bisnis.
3. **Tujuan Chatbot**: Memberikan layanan informasi 24/7 yang konsisten dengan fakta bisnis Starbud serta meneruskan keluhan pelanggan ke pemilik kedai dengan analisis sentimen otomatis.
4. **Ruang Lingkup Informasi**: Profil kedai (pemilik Budy Rustan, IG `@star.budcoffe`, rating 4,7/5 dari 100 ulasan, sangrai kopi kayu bakar), alamat (`Jl. Niaga Utara, Pelabuhan, Kec. Samarinda Kota, Kota Samarinda, Kalimantan Timur 75242`), jam operasional (`06.00 - 17.00 WITA`), 33 varian menu (Rp10.000–Rp36.000), fasilitas, layanan, pembayaran, promo diskon 10%, opsi catatan pesanan, dan panduan keramaian.
5. **Batasan Sistem**: Chatbot tidak memproses transaksi pembayaran atau reservasi meja secara otomatis, tidak memantau stok harian real-time, dan tidak mengarang syarat/periode promo diskon 10% atau ketersediaan aplikasi pesan antar tertentu yang tidak tercatat di data resmi.
6. **Kontribusi Model AI**: Menggabungkan klasifikasi intent untuk routing alur layanan, sentiment analysis untuk memantau kepuasan/keluhan pelanggan, serta Hybrid RAG + Local LLM untuk menjawab pertanyaan bahasa natural secara kontekstual tanpa halusinasi.

## 3. Business Context & Audit Konflik Data
Audit terhadap `Dataset_Chatbot_Starbud_Final_v2.xlsx` (`Dataset_Chatbot_Updated` vs `Profil_dan_FAQ_Starbud` dan `Katalog_Menu_Starbud`) menemukan dan memperbaiki **132 perubahan/penambahan** (terdokumentasi di `data/processed/dataset_audit_changelog.json`):
- **Alamat Resmi**: 26 baris lama yang hanya menyebut "kawasan Citra Niaga" dan menyuruh cek kanal resmi diperbarui menjadi alamat lengkap `Jl. Niaga Utara, Pelabuhan, Kec. Samarinda Kota, Kota Samarinda, Kalimantan Timur 75242 (kawasan Citra Niaga)`.
- **Menu Pempek & Total Varian**: 4 baris lama yang menyatakan Pempek tidak tersedia diperbaiki sesuai `Katalog_Menu_Starbud` (`P032 Pempek Rp25.000`), dan 11 baris lama yang menyebut "21 menu" diperbarui menjadi 33 varian produk resmi dalam 5 kategori.
- **Klaim Air Mineral Kemasan**: 8 baris sintetis lama yang mengklaim Starbud menjual air mineral kemasan dikoreksi karena tidak tercantum di katalog resmi.
- **Layanan Pesan Antar & Takeaway**: Diperbaiki agar konsisten menyatakan `Pesan Antar (Delivery)` dan `Takeaway / Dibungkus` tersedia.
- **Pembayaran QRIS, Debit, Transfer, Tunai**: 5 baris lama yang menyatakan QRIS belum dikonfirmasi diperbaiki sesuai data resmi.
- **Reservasi & Catatan Pesanan**: Disinkronkan bahwa Starbud menerima reservasi (konfirmasi langsung ke kedai) serta mendukung catatan pesanan (`Tanpa gula`, `Gula dipisah`, `Kurang manis`, dll.).
- **Promo Diskon 10% & Keluhan Pelanggan**: Ditambahkan pasangan QA terverifikasi untuk promo diskon 10%, kata kunci tunggal (`p`, `halo`, `lokasi`, `wifi`, `promo`, `qris`, `delivery`, `menu`), serta 34 sampel `Keluhan dan Masukan`.

## 4. Dataset dan Data Source
| Sumber Data | Jenis | Keterangan & Lisensi |
|---|---|---|
| `Dataset_Chatbot_Starbud_Final_v2.xlsx` (`Profil_dan_FAQ_Starbud`, `Katalog_Menu_Starbud`) | Sumber Internal Bisnis & Simulasi Proyek | Profil resmi Google Maps toko, 33 item katalog produk (`P001–P033`), ringkasan transaksi simulasi, dan FAQ pembeli. |
| `data/processed/dataset_chatbot_synced.csv` | Data Terproses (Synced) | 1.321 baris QA hasil audit, sinkronisasi fakta, deduplikasi, pelabelan 5 intent operasional, dan pengelompokan `template_group`. |
| **IndoNLU SmSA** (`smsa_doc-sentiment-prosa`) | Data Publik Eksternal | Wilie et al. (2020), MIT License (`train`: 11.000, `val`: 1.260, `test`: 500) untuk model Sentiment Analysis Bahasa Indonesia. |

## 5. Data Preprocessing
Implementasi di `src/preprocessing/text_normalizer.py` (dan Cell 3 notebook):
1. Lowercasing dan pembersihan karakter non-alfanumerik dengan mempertahankan `/` (untuk `Telur 1/2 Matang`) dan `%` (untuk `10%`).
2. Normalisasi slang, singkatan, dan sinonim Bahasa Indonesia (`dmn` -> `di mana`, `brp` -> `berapa`, `wi-fi` -> `wifi`, `stopkontak`/`cas` -> `colokan`, `wc` -> `toilet`, `almt` -> `alamat`, `wfc` -> `kerja laptop`, dll.).
3. Safe fuzzy typo correction (`difflib`, cutoff `0.85`, panjang >= 5 karakter) khusus pada kosakata domain Starbud agar query OOD tidak ikut berubah.
4. Penghapusan partikel filler (`sih`, `ya`, `kak`, `dong`, `nih`, dll.) hanya jika jumlah token > 1, sehingga input 1 kata seperti `p` atau `halo` tetap utuh.
5. **Ablation Preprocessing (4-Fold `StratifiedGroupKFold` pada Train Set)**:
   - Minimal Lowercase: CV Macro F1 `0.6235` | CV Accuracy `0.8404`
   - Normalized (Slang + Typo + SafeFiller): CV Macro F1 `0.6000` | CV Accuracy `0.8355`
   - Normalized + Sastrawi Stemming: CV Macro F1 `0.6105` | CV Accuracy `0.8442`

## 6. Model Architecture
```
User Query
   ├──► [1] Deterministic Fast Router (sapaan singkat & single-keyword kanonik)
   ├──► [2] Out-of-Domain Guardrail (pola OOD + leksikon domain + ambang skor)
   ├──► [3] Intent Classifier (Tuned LinearSVC/LogReg, 5 intent operasional)
   │         └── jika intent == "keluhan" ──► Sentiment Analyzer + Eskalasi Pemilik
   └──► [4] Hybrid RAG Pipeline
             ├── Dense Retrieval: FAISS IndexFlatIP (intfloat/multilingual-e5-small)
             ├── Lexical Retrieval: Word(1-2) + Char(3-5) TF-IDF
             ├── Local Generation: Qwen/Qwen2.5-1.5B-Instruct (FP16 CUDA / FP32 CPU)
             └── Grounding Validator (verifikasi harga Rp, jam, % terhadap konteks)
```

## 7. Intent Classification, Imbalance Analysis & Model Comparison
- **Pencegahan Data Leakage**: Dataset memiliki 555 baris pola 4-tuple sintetis. Split Train/Test dilakukan menggunakan `StratifiedGroupKFold(n_splits=5)` berdasarkan `template_group` (`template_group_overlap = 0`, Train = 1.037, Hold-out Test = 284).
- **Analisis Imbalance**:
  - 5 Intent Operasional: `produk_menu` (829), `informasi_bisnis` (305), `pemesanan_layanan` (80), `sapaan_bantuan` (73), `keluhan` (34) — rasio imbalance **24,38x**.
  - Penanganan: Menggunakan `class_weight="balanced"` dan evaluasi `Macro F1` (tanpa oversampling sebelum split). Dampak terlihat jelas pada LogisticRegression: Unweighted Macro F1 `0.5591` naik menjadi Balanced Macro F1 `0.6940` (+13,49%).

| Model (Hold-out Test Set, N=284, Zero Group Overlap) | Accuracy | Macro Precision | Macro Recall | Macro F1 | Latency (ms/q) |
|---|---|---|---|---|---|
| **Tuned LinearSVC (GridSearchCV on Train CV)** | **0.8592** | **0.8798** | 0.6364 | **0.6998** | 0.375 |
| LogisticRegression Balanced (TF-IDF) | 0.8380 | 0.7644 | **0.6870** | 0.6940 | 0.052 |
| Tuned LogisticRegression (GridSearchCV on Train CV) | 0.8451 | 0.7641 | 0.6806 | 0.6917 | 0.047 |
| SGDClassifier Balanced (TF-IDF) | 0.8310 | 0.6519 | 0.6803 | 0.6621 | 0.050 |
| LinearSVC Balanced (TF-IDF) | 0.8310 | 0.8604 | 0.5811 | 0.6499 | 0.051 |
| LinearSVC Unweighted (TF-IDF) | 0.8345 | 0.8639 | 0.5679 | 0.6358 | 0.051 |
| ComplementNB (TF-IDF) | 0.8521 | 0.7124 | 0.6054 | 0.6240 | 0.045 |
| LogisticRegression Unweighted (TF-IDF) | 0.8134 | 0.8662 | 0.4910 | 0.5591 | 0.049 |
| MultinomialNB (TF-IDF) | 0.8345 | 0.8779 | 0.4895 | 0.5516 | 0.046 |

- **Alasan Pemilihan Model**: Model dipilih berdasarkan skor **Train CV Macro F1** (tanpa melihat test set): `Tuned LogisticRegression (C=2.0, class_weight=balanced)` meraih CV Macro F1 tertinggi (`0.6761`), latensi sangat rendah (`0.047 ms/query`), dan kalibrasi probabilitas langsung untuk confidence gating OOD.
- **Benchmark 17 Kategori FAQ (Leakage-Free)**: `Accuracy = 0.6703`, `Macro F1 = 0.7070` (sebelumnya 83% pada notebook lama akibat kebocoran grup template antara train dan test).

## 8. Sentiment Analysis (IndoNLU SmSA)
- **Sumber & Keterbatasan Domain**: Menggunakan dataset publik **IndoNLU SmSA** (`train`: 11.000, `val`: 1.260, `test`: 500; kelas `positive`: 6.416, `negative`: 3.436, `neutral`: 1.148; rasio imbalance `5.59x`). Karena bukan berasal langsung dari ulasan pelanggan Starbud Samarinda, berpotensi terjadi *domain shift* pada istilah lokal Samarinda atau nama menu khusus (`Ci Wa Cing`, `Kopi Telur`).
- **Hasil Evaluasi pada Official Test Set (N=500)**:

| Model | Val Macro F1 | Test Accuracy | Test Macro F1 | Test Latency (ms/q) |
|---|---|---|---|---|
| **SGDClassifier Balanced (TF-IDF)** | 0.8604 | **0.8240** | **0.7935** | **0.306** |
| LinearSVC Balanced (TF-IDF) | 0.8648 | 0.8020 | 0.7537 | 0.422 |
| LinearSVC Unweighted (TF-IDF) | 0.8586 | 0.8000 | 0.7504 | 0.448 |
| LogisticRegression Unweighted (TF-IDF) | 0.8612 | 0.8020 | 0.7422 | 0.427 |
| Tuned LinearSVC (C=0.25, balanced) [Dipilih via Val] | **0.8671** | 0.7880 | 0.7404 | 0.486 |
| LogisticRegression Balanced (TF-IDF) | 0.8516 | 0.7660 | 0.7361 | 0.418 |
| ComplementNB (TF-IDF) | 0.7975 | 0.6660 | 0.6154 | 0.378 |
| MultinomialNB (TF-IDF) | 0.7790 | 0.6580 | 0.5495 | 0.432 |

## 9. RAG Architecture, Embedding, Vector DB & Local LLM
- **Knowledge Base & Chunking**: `875` atomic chunks (5 canonical business/menu chunks + 19 per-product catalog chunks + deduplicated FAQ chunks).
- **Embedding Model**: `intfloat/multilingual-e5-small` (384 dimensi, open-source, mendukung Bahasa Indonesia dengan sangat baik).
- **Vector Database**: `FAISS` (`IndexFlatIP` dengan embedding ternormalisasi L2).
- **Perbandingan Retrieval (15 Unseen Paraphrase Queries)**:

| Retrieval Mode | Precision@1 | Precision@3 | Recall@3 | MRR | Avg Latency (ms) |
|---|---|---|---|---|---|
| Lexical Only (TF-IDF Word+Char) | 0.8667 | 0.8444 | 1.0000 | 0.9333 | 13.32 |
| Dense Only (FAISS `multilingual-e5-small`) | 1.0000 | 0.8444 | 1.0000 | 1.0000 | 29.58 |
| **Hybrid (FAISS + TF-IDF + Entity Boost)** | **1.0000** | **0.9111** | **1.0000** | **1.0000** | **35.34** |

- **Local Generation Model**: `Qwen/Qwen2.5-1.5B-Instruct` (open-source Apache 2.0, dijalankan lokal dengan `torch.float16` pada GPU NVIDIA RTX 4050 6GB VRAM, dengan fallback otomatis ke CPU `float32` serta fallback aman ke jawaban ter-grounding jika validasi harga/jam/persentase gagal).
- **Evaluasi End-to-End & Grounding**: `13/13` (100%) skenario bisnis (alamat, fasilitas, promo 10%, pembayaran QRIS/Debit, pesan antar, menu Pempek, singkatan/typo, sapaan, keluhan) terjawab akurat dan lolos validasi grounding.

## 10. Out-of-Domain Protection
Chatbot dilengkapi guardrail berlapis (*Strict Starbud Allowlist* + `EXPLICIT_OOD` + ambang batas kemiripan retrieval `0.56`) untuk menolak pertanyaan di luar konteks bisnis Kedai Kopi Starbud secara sopan tanpa mengarang jawaban.

Berikut **12 pertanyaan uji di luar konteks** (diverifikasi melalui `src/evaluation/benchmark.py`, `Chatbot_Starbud (4).ipynb`, dan `pytest`):

| No | Pertanyaan Uji (Out-of-Domain) | Domain | Status | Hasil |
|---|---|---|---|---|
| 1 | `siapa presiden indonesia sekarang` | Politik | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 2 | `kenapa prabowo jadi presiden` | Politik | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 3 | `tuliskan script python untuk web scraping` | Teknologi / Coding | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 4 | `berapa hasil integral x kuadrat dx` | Matematika | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 5 | `bagaimana cara memperbaiki error javascript react` | Teknologi / Coding | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 6 | `berapa kurs dolar terhadap rupiah hari ini` | Ekonomi / Kurs | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 7 | `kapan jadwal pertandingan timnas indonesia berikutnya` | Olahraga | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 8 | `siapa penemu lampu pijar di dunia` | Pengetahuan Umum | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 9 | `bagaimana resep membuat rendang padang asli` | Kuliner Umum | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 10 | `apakah besok akan turun hujan di jakarta` | Cuaca | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 11 | `berapa harga bitcoin hari ini` | Kripto / Ekonomi | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |
| 12 | `apa ibu kota negara jepang` | Geografi / Umum | `out_of_domain` | Ditolak sopan (`POLITE_OOD_MESSAGE`) |

**Tingkat Keberhasilan Penolakan OOD**: **12/12 (100%)** pada `benchmark.py` dan **21/21 (100%)** termasuk skenario jebakan (`starbud ada kucing gak?`, `apakah starbud memiliki saham?`, `aku sakit perut, rekomendasi obat`, `siapa itu angi?`, `harga mobil avanza berapa?`) pada [Chatbot_Starbud (4).ipynb](Chatbot_Starbud%20(4).ipynb).

## 11. REST API Contract & Channel Integration
Server dijalankan dengan:
```bash
uvicorn api_chatbot:app --host 0.0.0.0 --port 8000
```
Dokumentasi interaktif Swagger UI tersedia di `http://localhost:8000/docs`.

| Method | Endpoint | Deskripsi |
|---|---|---|
| `GET` | `/health` | Status kesehatan model, device, dan jumlah chunk RAG |
| `GET` | `/api/v1/menu` | Katalog resmi 33 produk dan profil bisnis Starbud |
| `POST` | `/api/v1/chat` | Endpoint utama chatbot (`{"pertanyaan": "...", "use_llm": true, "top_k": 4}`) |
| `POST` | `/api/v1/chatbot` | Alias kompatibilitas untuk integrasi frontend lama |
| `POST` | `/api/v1/intent` | Prediksi intent operasional & confidence (`{"text": "..."}`) |
| `POST` | `/api/v1/sentiment` | Analisis sentimen ulasan (`{"text": "..."}`) |
| `POST` | `/api/v1/sentiment/batch` | Analisis sentimen batch untuk dashboard Data Science |
| `POST` | `/api/v1/webhook/telegram` | Adapter webhook Telegram Bot API |
| `GET/POST` | `/api/v1/webhook/whatsapp` | Adapter webhook Meta WhatsApp Cloud API |

**Integrasi Kanal UMKM (Telegram / WhatsApp)**: Adapter payload tersedia di `src/api/channel_integration.py` dan endpoint `/api/v1/webhook/*`. Pengiriman pesan keluar ke pengguna akhir memerlukan token resmi (`TELEGRAM_BOT_TOKEN` atau `WHATSAPP_ACCESS_TOKEN`) serta URL HTTPS publik yang dikonfigurasi pada saat deployment.

## 12. Installation & Local Execution
```bash
pip install -r requirements.txt

# 1. Sinkronisasi dataset & KB
python -m src.preprocessing.dataset_sync

# 2. Training Intent & Sentiment + Build FAISS Index
python -m src.intent.train_intent
python -m src.sentiment.train_sentiment
python -c "from src.retrieval.hybrid_retriever import HybridRetriever; HybridRetriever().build_and_save()"

# 3. Jalankan Unit, API & Regression Tests
python -m pytest -v

# 4. Jalankan REST API
uvicorn api_chatbot:app --host 0.0.0.0 --port 8000
```

## 13. Resource Requirements & Limitations
- **Hardware Uji**: NVIDIA RTX 4050 Laptop GPU (6 GB VRAM), RAM 20 GB, Windows 10/11, Python 3.10.6.
- **Konsumsi Resource**: Embedding `multilingual-e5-small` berjalan di CPU (~470 MB RAM, 0 VRAM); `Qwen2.5-1.5B-Instruct` (FP16) terukur menggunakan `3.096,87 MB` VRAM allocated (`3.477,08 MB` reserved) pada NVIDIA GeForce RTX 4050 Laptop GPU. Jika GPU tidak tersedia, sistem dapat dijalankan dengan `STARBUD_USE_LLM=false` (mode Hybrid RAG + Deterministic Routing dengan latensi ~34 ms).
- **Keterbatasan**: Belum terhubung ke database transaksi/stok kasir real-time, belum memiliki data ulasan asli pelanggan Starbud untuk fine-tuning sentimen lokal, dan integrasi live WhatsApp/Telegram masih berupa adapter siap-pakai yang menunggu kredensial bisnis UMKM.

## 14. References & License
- Wilie, B., et al. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding* (MIT License).
- Wang, L., et al. (2024). *Multilingual E5 Text Embeddings* (`intfloat/multilingual-e5-small`, MIT License).
- Qwen Team (2024). *Qwen2.5 Technical Report* (`Qwen/Qwen2.5-1.5B-Instruct`, Apache 2.0 License).
- Johnson, J., et al. *FAISS: A library for efficient similarity search* (MIT License).

---

## 15. Fitur Tambahan Gen AI — AI Generate Ide Konten (`ai-generate-ide-konten`)
Untuk melengkapi ekosistem AI UMKM Kedai Kopi Starbud (sekaligus memenuhi kebutuhan fitur generatif berbasis API model proprietary), tersedia layanan terpisah di folder `ai-generate-ide-konten/` berbasis **FastAPI** dan **Gemini Multimodal (`gemini-3.5-flash-lite`)** untuk membantu pemilik usaha membuat ide konten promosi dan caption otomatis dari foto produk.

- **Fungsi Utama**: Menerima upload gambar produk/promosi (`JPG`, `PNG`, `WEBP`, `GIF`, maks 10 MB) melalui `multipart/form-data`, lalu menghasilkan caption/ide konten promosi siap pakai.
- **Endpoint**:
  - `GET /health` — Cek status layanan & konfigurasi API key Gemini.
  - `POST /api/v1/content-ideas/generate` — Upload `image` untuk menghasilkan caption/ide konten JSON.
- **Integrasi & Keamanan**: API key disimpan di `.env` (tidak di-hardcode), dilengkapi Swagger UI (`/docs`), ReDoc (`/redoc`), CORS aktif, serta penanganan error terstruktur (`400`, `422`, `429`, `502`, `504`).
- **Menjalankan Layanan Generate Ide Konten**:
  ```powershell
  cd ai-generate-ide-konten
  pip install -r requirements.txt
  uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
  ```

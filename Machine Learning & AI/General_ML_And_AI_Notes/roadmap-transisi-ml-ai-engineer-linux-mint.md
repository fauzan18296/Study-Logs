# 🚀 Roadmap & Ide Proyek Transisi Menuju ML/AI Engineer
**Konteks Spesifikasi:** Linux Mint 21.3 (Virginia) | Intel Core i5 Gen 4 | RAM 8GB | NVIDIA GT 710  
**Bekal Skill Saat Ini:** Scikit-Learn, Pandas, Polars, NumPy, Matplotlib, Seaborn  

---

## 📌 Ringkasan Strategi Utama
Dengan bekal *Data Science* dan *Machine Learning* klasik yang sudah solid (terutama **Polars** yang sangat hemat memori), lompatan terbaik menuju **ML/AI Engineer** adalah membungkus analisis data/model menjadi sistem produksi (*end-to-end*) dan mengintegrasikannya dengan **Cloud LLM API**.

* **Hindari Komputasi Berat Lokal:** GPU GT 710 tidak mendukung akselerasi AI modern (Tensor Cores/CUDA baru). Biarkan driver bawaan Linux Mint (`nouveau`) menanganinya agar sistem tetap stabil.
* **Terapkan Arsitektur Hybrid (Lokal + Cloud):** Gunakan PC Linux Mint untuk *coding*, *data processing* ringan, dan menjalankan *database* vektor kecil. Serahkan proses berat (*inference* LLM besar & *fine-tuning*) ke layanan *cloud* gratis.

---

## 🛠️ Setup Lingkungan Kerja Optimal di Linux Mint 21.3
Agar RAM 8GB dan CPU i5 Gen 4 tetap responsif saat ngoding:

1. **Gunakan `uv` sebagai Manajer Paket Python**
   * Hindari Anaconda/Conda karena memakan banyak RAM dan penyimpanan. Gunakan `uv` yang jauh lebih cepat dan ringan untuk membuat *virtual environment*.
2. **Instal PyTorch Versi CPU Saja**
   * Jika membutuhkan *library* berbasis PyTorch (seperti `sentence-transformers`), gunakan versi khusus CPU agar ukurannya kecil dan bebas konflik driver:
     ```bash
     uv pip install torch --index-url https://pytorch.org
     ```
3. **Gunakan Docker Engine Native (Tanpa Docker Desktop)**
   * Jalankan kontainer seperti Qdrant atau PostgreSQL langsung melalui terminal Linux untuk menghemat penggunaan RAM.

### Pembagian Beban Kerja Perangkat

| Komponen Tugas | Tempat Eksekusi | Alasan & Keuntungan |
| :--- | :--- | :--- |
| **Coding, Git, FastAPI, Streamlit** | PC Linux Mint (Lokal) | Sangat ringan dan responsif di i5 Gen 4 & RAM 8GB. |
| **Vector DB & Model Embedding Kecil** | PC Linux Mint (Lokal) | Konsumsi RAM di bawah 1.5 GB menggunakan model CPU ringan. |
| **Inference LLM Besar (7B–70B+)** | Groq / Google Gemini API (Cloud) | Nol beban komputasi lokal, respon sangat cepat, tersedia *free tier*. |
| **Training / Fine-Tuning Model** | Google Colab / Kaggle (Cloud) | Memanfaatkan GPU T4 / P100 gratis tanpa membebani PC lokal. |

---

## 💡 3 Jalur Proyek Terbaik Sesuai Skill & Spesifikasi

### Jalur 1: Transisi Tercepat — *End-to-End* ML Engineering
Mengubah model `sklearn` dari sekadar file Jupyter Notebook (`.ipynb`) menjadi layanan API dan aplikasi web siap pakai.
* **Ide Proyek:** Sistem Prediksi Harga Properti/Kendaraan Dinamis atau Deteksi Anomali/Penipuan Transaksi (*Fraud Detection*).
* **Tech Stack Baru:**
  * **FastAPI:** Membungkus model `sklearn` menjadi REST API.
  * **MLflow:** Mencatat riwayat eksperimen, parameter, dan akurasi model secara lokal.
  * **Streamlit:** Membuat antarmuka web interaktif untuk menampilkan hasil prediksi dan grafik Matplotlib/Seaborn.

### Jalur 2: Jembatan ke GenAI — *Data Analyst Agent* (Rekomendasi Utama ⭐)
Memanfaatkan keahlian **Polars/Pandas** dan visualisasi data dengan membuat AI yang mampu menulis dan mengeksekusi kode analisis data secara otomatis dari pertanyaan bahasa manusia.
* **Ide Proyek:** **Asisten Analisis CSV Otomatis (Upload Data -> Tanya Apa Saja)**. Pengguna mengunggah file CSV/Excel, bertanya dalam bahasa Indonesia, lalu AI menulis kode Polars/Pandas, menjalankannya, dan menampilkan tabel atau grafik Seaborn.
* **Tech Stack Baru:**
  * **Google Gemini API / Groq API:** Menerjemahkan bahasa manusia menjadi kode Python/Polars.
  * **LangChain / PydanticAI:** Mengatur alur eksekusi kode dan mekanisme perbaikan *error* otomatis (*self-correction*).

### Jalur 3: RAG Cerdas untuk Dokumen (Advanced RAG)
Memanfaatkan kemampuan *data cleaning* dan manipulasi teks untuk membangun sistem tanya-jawab dokumen yang akurat dan bebas halusinasi.
* **Ide Proyek:** Chatbot Asisten Dokumen Teknis, Regulasi Pajak/Hukum, atau SOP Perusahaan dengan sitasi sumber yang jelas.
* **Tech Stack Baru:**
  * **ChromaDB / Qdrant:** *Vector database* ringan untuk menyimpan potongan teks.
  * **Sentence-Transformers:** Model *embedding* berbasis CPU (misalnya `BAAI/bge-small-en-v1.5` atau `all-MiniLM-L6-v2`).

---

## 🌐 Topik Tren Industri AI/ML Saat Ini (Referensi Pengembangan)
Jika sudah menguasai 3 jalur dasar di atas, perluas portofolio ke topik yang paling dicari perusahaan saat ini:
1. **Agentic AI & Workflow Automation:** Sistem AI otonom yang bisa memanggil API, membaca/menulis *database*, dan mengambil keputusan (Tools: *LangGraph, CrewAI, MCP*).
2. **Small Language Models (SLM) & Quantization:** Melatih model kecil (1.5B–3B parameter) di Google Colab menggunakan *Unsloth*, lalu mengonversinya ke format **GGUF (4-bit)** via `llama.cpp` agar bisa berjalan *offline* di CPU Linux Mint.
3. **Evaluasi & LLMOps:** Membangun pengujian otomatis untuk mengukur tingkat halusinasi dan keamanan *chatbot* (Tools: *Ragas, DeepEval, Langfuse*).

---

## 📅 Peta Jalan Belajar (4 Minggu)

| Minggu | Fokus Belajar | Target Praktik di Linux Mint |
| :--- | :--- | :--- |
| **Minggu 1** | **Engineering Mindset** | Instalasi `uv`, merapikan struktur proyek Python (modular `.py`, bukan `.ipynb`), dan membuat endpoint API pertama dengan **FastAPI** untuk model `sklearn`. |
| **Minggu 2** | **Integrasi LLM API** | Membuat akun **Google AI Studio (Gemini)** atau **Groq**. Belajar membuat *script* Python untuk mengirim *prompt* dan memaksa output berformat JSON terstruktur. |
| **Minggu 3** | **Membangun Proyek Inti** | Menggabungkan **Polars/Pandas/Sklearn** dengan **LLM API** (membangun *Asisten Analisis CSV* atau *API Prediksi + Penjelasan AI*). |
| **Minggu 4** | **UI & Deployment** | Membuat tampilan web dengan **Streamlit**, lalu melakukan *deployment* gratis ke **Streamlit Community Cloud** atau **Hugging Face Spaces** untuk portofolio CV/LinkedIn. |

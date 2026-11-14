# 🐻‍❄️ Panduan Lengkap Polars: Lazy API & Penggabungan Dataset Relasional

> **Konteks & Posisi Catatan (`EDA & Preprocessing Notes`):** Catatan ini adalah pelengkap dari catatan *preprocessing* **Pandas**. Gunakan **Pandas** untuk eksplorasi cepat pada dataset kecil–menengah (< 500 MB), dan beralihlah ke **Polars Lazy API** ketika ukuran dataset mulai besar (> 500 MB hingga puluhan GB) atau melibatkan banyak tabel relasional agar proses pembersihan dan penggabungan data jauh lebih cepat serta aman dari *out-of-memory* (RAM penuh).

---

## 📑 Daftar Isi
1. [Jembatan Sintaks: Pandas vs. Polars (Lazy API)](#1-jembatan-sintaks-pandas-vs-polars-lazy-api)
2. [Apa itu Lazy API dalam Polars?](#2-apa-itu-lazy-api-dalam-polars)
3. [Kapan Menggunakan Eager vs. Lazy API?](#3-kapan-menggunakan-eager-vs-lazy-api)
4. [Perbedaan `pl.read_csv()` vs. `pl.scan_csv()`](#4-perbedaan-plread_csv-vs-plscan_csv)
5. [Mengubah Eager ke Lazy & Menyalin Query Plan](#5-mengubah-eager-ke-lazy--menyalin-query-plan)
6. [Strategi Menggabungkan Banyak File CSV](#6-strategi-menggabungkan-banyak-file-csv)
7. [Studi Kasus: Dataset OpenTender (Relasional)](#7-studi-kasus-dataset-opentender-relasional)

---

## 1. Jembatan Sintaks: Pandas vs. Polars (Lazy API)

Tabel ini membantu Anda menerjemahkan alur kerja *preprocessing* yang biasa dilakukan di Pandas ke dalam *Query Plan* Polars:

| Operasi Preprocessing | Sintaks Pandas (Eager) | Sintaks Polars (Lazy API) |
| :--- | :--- | :--- |
| **Baca File CSV** | `df = pd.read_csv("data.csv")` | `q = pl.scan_csv("data.csv")` |
| **Cek Nama Kolom** | `df.columns.tolist()` | `q.collect_schema().names()` |
| **Pilih Kolom (*Select*)** | `df[["kolom_a", "kolom_b"]]` | `q.select(["kolom_a", "kolom_b"])` |
| **Saring Baris (*Filter*)** | `df[df["nilai"] > 100]` | `q.filter(pl.col("nilai") > 100)` |
| **Tambah / Ubah Kolom** | `df["baru"] = df["a"] + df["b"]` | `q.with_columns((pl.col("a") + pl.col("b")).alias("baru"))` |
| **Gabung Tabel (*Join*)** | `pd.merge(df1, df2, on="id", how="left")` | `q1.join(q2, on="id", how="left")` |
| **Tumpuk Banyak File** | `pd.concat([pd.read_csv(f) for f in files])` | `pl.scan_csv("folder/*.csv")` |
| **Agregasi (*Group By*)** | `df.groupby("kategori")["nilai"].sum()` | `q.group_by("kategori").agg(pl.col("nilai").sum())` |
| **Eksekusi Akhir** | *(Langsung dieksekusi di tiap baris)* | `.collect()` *(Wajib di akhir untuk menarik hasil)* |
| **Konversi ke Pandas / NumPy** | *(Sudah berbentuk Pandas DataFrame)* | `q.collect().to_pandas()` atau `q.collect().to_numpy()` |

### 📌 Tips Integrasi ke Model Machine Learning
Lakukan seluruh proses berat (*scan*, *filter*, *join*, agregasi) di Polars terlebih dahulu. Konversi ke NumPy atau Pandas hanya pada tabel akhir yang sudah ringkas untuk dilatih ke model (**Scikit-Learn**, **XGBoost**, atau **LightGBM**):

```python
# 1. Tarik hasil akhir yang sudah bersih dan ringkas ke RAM
df_polars = q_fitur_prediksi.collect()

# 2. Konversi ke NumPy untuk masuk ke model prediksi
X = df_polars.drop("target").to_numpy()
y = df_polars["target"].to_numpy()
```

---

## 2. Apa itu Lazy API dalam Polars?

**Lazy API** adalah metode di mana Polars **menunda eksekusi perintah** (transformasi data) sampai Anda secara eksplisit memanggil fungsi `.collect()`. Alih-alih langsung memproses setiap baris kode saat dijalankan (*eager*), Polars mencatat semua instruksi ke dalam sebuah **Rencana Kueri (*Query Plan*)**.

### ✨ Keunggulan Utama Lazy API
* **Optimasi Kueri Otomatis (*Query Optimization*):** Polars melihat seluruh alur kode dari awal hingga akhir sebelum mengeksekusinya.
  * *Predicate Pushdown:* Menerapkan filter (`.filter()`) sedini mungkin saat membaca file, sehingga baris yang tidak relevan langsung diabaikan.
  * *Projection Pushdown:* Hanya membaca kolom yang dibutuhkan (`.select()`), menghemat penggunaan RAM dan waktu baca *disk* (I/O).
* **Pengolahan Data Raksasa (*Larger-than-memory*):** Mampu memproses dataset yang ukurannya lebih besar dari kapasitas RAM komputer menggunakan mode *streaming*.
* **Deteksi Kesalahan Skema Lebih Awal:** Memvalidasi nama kolom dan tipe data (*schema*) sebelum menghabiskan waktu memproses seluruh data.

---

## 3. Kapan Menggunakan Eager vs. Lazy API?

Jika Anda hanya sekadar membaca dataset untuk melihat beberapa baris awal atau mengecek isi data sederhana, **Lazy API tidak wajib digunakan**.

| Kebutuhan Pengguna | Pendekatan Tepat | Contoh Kode |
| :--- | :--- | :--- |
| **Eksplorasi awal** (cek isi tabel, nama kolom, tipe data pada file kecil-menengah) | **Eager API** | `df = pl.read_csv("data.csv")`<br>`print(df.head())` |
| **Mengolah data ukuran kecil–menengah** yang muat sepenuhnya di RAM | **Eager API** | `df.filter(pl.col("umur") > 20)` |
| **Membaca sebagian kecil dari file raksasa** (misal: ambil 3 dari 100 kolom) | **Lazy API** | `pl.scan_csv("data.csv").select(["a", "b"]).collect()` |
| **Transformasi kompleks & penggabungan tabel** (*filter, join, group_by*) | **Lazy API** | `pl.scan_csv("data.csv").filter(...).join(...).collect()` |

---

## 4. Perbedaan `pl.read_csv()` vs. `pl.scan_csv()`
# 🐻‍❄️ Panduan Lengkap Polars: Lazy API & Penggabungan Dataset Relasional

> **Konteks & Posisi Catatan (`EDA & Preprocessing Notes`):** Catatan ini adalah pelengkap dari catatan *preprocessing* **Pandas**. Gunakan **Pandas** untuk eksplorasi cepat pada dataset kecil–menengah (< 500 MB), dan beralihlah ke **Polars Lazy API** ketika ukuran dataset mulai besar (> 500 MB hingga puluhan GB) atau melibatkan banyak tabel relasional agar proses pembersihan dan penggabungan data jauh lebih cepat serta aman dari *out-of-memory* (RAM penuh).

---

## 📑 Daftar Isi
1. [Jembatan Sintaks: Pandas vs. Polars (Lazy API)](#1-jembatan-sintaks-pandas-vs-polars-lazy-api)
2. [Apa itu Lazy API dalam Polars?](#2-apa-itu-lazy-api-dalam-polars)
3. [Kapan Menggunakan Eager vs. Lazy API?](#3-kapan-menggunakan-eager-vs-lazy-api)
4. [Perbedaan `pl.read_csv()` vs. `pl.scan_csv()`](#4-perbedaan-plread_csv-vs-plscan_csv)
5. [Mengubah Eager ke Lazy & Menyalin Query Plan](#5-mengubah-eager-ke-lazy--menyalin-query-plan)
6. [Strategi Menggabungkan Banyak File CSV](#6-strategi-menggabungkan-banyak-file-csv)
7. [Studi Kasus: Dataset OpenTender (Relasional)](#7-studi-kasus-dataset-opentender-relasional)

---

## 1. Jembatan Sintaks: Pandas vs. Polars (Lazy API)

Tabel ini membantu Anda menerjemahkan alur kerja *preprocessing* yang biasa dilakukan di Pandas ke dalam *Query Plan* Polars:

| Operasi Preprocessing | Sintaks Pandas (Eager) | Sintaks Polars (Lazy API) |
| :--- | :--- | :--- |
| **Baca File CSV** | `df = pd.read_csv("data.csv")` | `q = pl.scan_csv("data.csv")` |
| **Cek Nama Kolom** | `df.columns.tolist()` | `q.collect_schema().names()` |
| **Pilih Kolom (*Select*)** | `df[["kolom_a", "kolom_b"]]` | `q.select(["kolom_a", "kolom_b"])` |
| **Saring Baris (*Filter*)** | `df[df["nilai"] > 100]` | `q.filter(pl.col("nilai") > 100)` |
| **Tambah / Ubah Kolom** | `df["baru"] = df["a"] + df["b"]` | `q.with_columns((pl.col("a") + pl.col("b")).alias("baru"))` |
| **Gabung Tabel (*Join*)** | `pd.merge(df1, df2, on="id", how="left")` | `q1.join(q2, on="id", how="left")` |
| **Tumpuk Banyak File** | `pd.concat([pd.read_csv(f) for f in files])` | `pl.scan_csv("folder/*.csv")` |
| **Agregasi (*Group By*)** | `df.groupby("kategori")["nilai"].sum()` | `q.group_by("kategori").agg(pl.col("nilai").sum())` |
| **Eksekusi Akhir** | *(Langsung dieksekusi di tiap baris)* | `.collect()` *(Wajib di akhir untuk menarik hasil)* |
| **Konversi ke Pandas / NumPy** | *(Sudah berbentuk Pandas DataFrame)* | `q.collect().to_pandas()` atau `q.collect().to_numpy()` |

### 📌 Tips Integrasi ke Model Machine Learning
Lakukan seluruh proses berat (*scan*, *filter*, *join*, agregasi) di Polars terlebih dahulu. Konversi ke NumPy atau Pandas hanya pada tabel akhir yang sudah ringkas untuk dilatih ke model (**Scikit-Learn**, **XGBoost**, atau **LightGBM**):

```python
# 1. Tarik hasil akhir yang sudah bersih dan ringkas ke RAM
df_polars = q_fitur_prediksi.collect()

# 2. Konversi ke NumPy untuk masuk ke model prediksi
X = df_polars.drop("target").to_numpy()
y = df_polars["target"].to_numpy()
```

---

## 2. Apa itu Lazy API dalam Polars?

**Lazy API** adalah metode di mana Polars **menunda eksekusi perintah** (transformasi data) sampai Anda secara eksplisit memanggil fungsi `.collect()`. Alih-alih langsung memproses setiap baris kode saat dijalankan (*eager*), Polars mencatat semua instruksi ke dalam sebuah **Rencana Kueri (*Query Plan*)**.

### ✨ Keunggulan Utama Lazy API
* **Optimasi Kueri Otomatis (*Query Optimization*):** Polars melihat seluruh alur kode dari awal hingga akhir sebelum mengeksekusinya.
  * *Predicate Pushdown:* Menerapkan filter (`.filter()`) sedini mungkin saat membaca file, sehingga baris yang tidak relevan langsung diabaikan.
  * *Projection Pushdown:* Hanya membaca kolom yang dibutuhkan (`.select()`), menghemat penggunaan RAM dan waktu baca *disk* (I/O).
* **Pengolahan Data Raksasa (*Larger-than-memory*):** Mampu memproses dataset yang ukurannya lebih besar dari kapasitas RAM komputer menggunakan mode *streaming*.
* **Deteksi Kesalahan Skema Lebih Awal:** Memvalidasi nama kolom dan tipe data (*schema*) sebelum menghabiskan waktu memproses seluruh data.

---

## 3. Kapan Menggunakan Eager vs. Lazy API?

Jika Anda hanya sekadar membaca dataset untuk melihat beberapa baris awal atau mengecek isi data sederhana, **Lazy API tidak wajib digunakan**.

| Kebutuhan Pengguna | Pendekatan Tepat | Contoh Kode |
| :--- | :--- | :--- |
| **Eksplorasi awal** (cek isi tabel, nama kolom, tipe data pada file kecil-menengah) | **Eager API** | `df = pl.read_csv("data.csv")`<br>`print(df.head())` |
| **Mengolah data ukuran kecil–menengah** yang muat sepenuhnya di RAM | **Eager API** | `df.filter(pl.col("umur") > 20)` |
| **Membaca sebagian kecil dari file raksasa** (misal: ambil 3 dari 100 kolom) | **Lazy API** | `pl.scan_csv("data.csv").select(["a", "b"]).collect()` |
| **Transformasi kompleks & penggabungan tabel** (*filter, join, group_by*) | **Lazy API** | `pl.scan_csv("data.csv").filter(...).join(...).collect()` |

---

## 4. Perbedaan `pl.read_csv()` vs. `pl.scan_csv()`

Analogi sederhananya seperti membaca buku: `read_csv()` menyalin seluruh isi buku ke meja kerja sekaligus, sedangkan `scan_csv()` hanya membaca **daftar isi** bukunya saja.

| Aspek Perbandingan | `pl.read_csv()` (Eager) | `pl.scan_csv()` (Lazy) |
| :--- | :--- | :--- |
| **Objek yang Dihasilkan** | **`DataFrame`** (Tabel berisi data nyata). | **`LazyFrame`** (Rencana kueri / *Query Plan*). |
| **Konsumsi RAM Awal** | Langsung memakan RAM sebesar ukuran file. | Hampir **0 MB** saat dipanggil. |
| **Kecepatan Eksekusi Awal** | Butuh waktu tunggu sesuai besar file. | Instan (hitungan milidetik), walau file puluhan GB. |
| **Melihat Isi Data** | Bisa langsung memakai `df.head()`. | Tidak bisa dilihat sebelum memanggil `.collect()`. |

> 💡 **Catatan:** Hasil akhir dari `pl.scan_csv("data.csv").collect()` tanpa filter akan sama persis dengan `pl.read_csv("data.csv")`. Keuntungan `scan_csv` muncul saat Anda menyisipkan filter atau seleksi kolom **sebelum** `.collect()`.

---

## 5. Mengubah Eager ke Lazy & Menyalin Query Plan

### A. Mengubah DataFrame Eager ke Lazy (`.lazy()`)
Jika data sudah terlanjur dimuat ke RAM menggunakan `pl.read_csv()`, Anda tetap bisa mengoptimalkan proses *join* dan agregasinya menggunakan `.lazy()`.

```python
# Tahap Eager (Data sudah di RAM)
df1 = pl.read_csv("transaksi.csv")
df2 = pl.read_csv("pelanggan.csv")

# Diubah ke LazyFrame agar urutan filter & join dioptimalkan CPU
hasil = (
    df1.lazy()
    .join(df2.lazy(), on="id_pelanggan")
    .filter(pl.col("kota") == "Surabaya")
    .collect()
)
```
* **Plus:** Optimasi urutan pemrosesan tetap berjalan (filter didahulukan sebelum *join*) dan tidak menggandakan memori (*zero-copy*).
* **Minus:** Penghematan RAM saat membaca file dari *disk* tidak lagi berlaku karena file sudah terlanjur dimuat di awal.

### B. Menyalin Variabel `scan_csv()` (Percabangan Kueri)
Menyalin variabel `LazyFrame` sangat ringan karena yang disalin hanyalah rencana kuerinya (*immutable*). Jika Anda memiliki beberapa cabang kueri dari sumber yang sama, gunakan **`pl.collect_all()`** agar file sumber hanya dibaca satu kali dari *disk*.

```python
q_dasar = pl.scan_csv("transaksi.csv")

# Membuat 2 cabang rencana kueri tanpa mengubah q_dasar
q_surabaya = q_dasar.filter(pl.col("kota") == "Surabaya")
q_jakarta = q_dasar.filter(pl.col("kota") == "Jakarta")

# Mengeksekusi semua cabang secara paralel dalam sekali baca file
df_surabaya, df_jakarta = pl.collect_all([q_surabaya, q_jakarta])
```

---

## 6. Strategi Menggabungkan Banyak File CSV

Penggunaan *query plan* untuk memproses banyak file CSV **100% aman untuk analisis dan pelatihan model prediksi (*Machine Learning*)**, karena hasil matematisnya dijamin sama persis dengan cara biasa namun jauh lebih hemat memori.

Cara menggabungkannya terbagi menjadi dua skenario:

1. **Kasus A — Struktur Kolom Sama (Menumpuk Data / *Concat*):**
   Cocok untuk pecahan data berdasarkan waktu (misal: `jan.csv`, `feb.csv`). Cukup gunakan *wildcard* (`*`).
   ```python
   q_semua = pl.scan_csv("folder_data/*.csv")
   ```
   *(Waspada: Pastikan nama kolom dan tipe data di seluruh file konsisten agar tidak terjadi `SchemaError`).*

2. **Kasus B — Struktur Tabel Berbeda (Relasional / `.join()`):**
   Cocok untuk tabel yang saling terhubung melalui kunci relasi (*primary/foreign key*). Masing-masing file di-*scan* lalu dirangkai dengan `.join()`.

---

## 7. Studi Kasus: Dataset OpenTender (Relasional)

Untuk dataset **OpenTender (`indonesia_opentender_full.csv`)** yang terdiri dari berbagai tabel terpisah (`main.csv`, `awards.csv`, `parties.csv`, `tender_items.csv`, dll.) dengan ukuran total **> 1,3 GB**, pendekatan yang wajib digunakan adalah **Kasus B (Relasional dengan Lazy API)**.

### 🛠️ Kerangka Kode Implementasi

```python
import polars as pl

# 1. Scan HANYA tabel yang relevan untuk fitur prediksi (0 MB RAM)
q_main = pl.scan_csv("main.csv")
q_awards = pl.scan_csv("awards.csv")
q_suppliers = pl.scan_csv("awards_suppliers.csv")

# 2. Rangkai penggabungan & seleksi kolom di dalam Query Plan
q_fitur_prediksi = (
    q_main
    .join(q_awards, on="ocid", how="left")
    .join(q_suppliers, on="ocid", how="left")
    .select([
        "ocid",
        "kolom_dari_main",
        "nilai_kontrak_dari_awards",
        "nama_pemenang_dari_suppliers"
    ])
)

# 3. Tarik hasil akhir yang sudah bersih dan ringkas ke RAM
df_siap_latih = q_fitur_prediksi.collect()
```

### ⚠️ Checklist Penting Sebelum Eksekusi
* **Cek Nama Kolom Tanpa Memuat Data:**
  Gunakan `.collect_schema().names()` untuk mengintip daftar kolom dan mencari kunci penghubungnya (seperti `ocid` atau `_link`).

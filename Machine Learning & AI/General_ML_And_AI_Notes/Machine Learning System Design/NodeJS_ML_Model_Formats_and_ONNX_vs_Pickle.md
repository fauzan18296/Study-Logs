# Panduan Format Model Machine Learning untuk Node.js (ONNX vs Pickle)

> **Ringkasan Konteks:** Catatan ini membahas format file model *machine learning* yang didukung oleh Node.js, perbandingan mendalam antara `.onnx` dan `.pkl`, serta alur kerja yang tepat untuk mengonversi model Python (`joblib`) ke format `.onnx`.

---

## 1. Format File Model yang Didukung di Node.js

Node.js tidak bisa membaca file serialisasi bawaan Python secara langsung. Untuk menjalankan inferensi langsung di lingkungan Node.js, gunakan salah satu format berikut:

* **`.onnx` (ONNX Runtime)**
  * **Pustaka:** `onnxruntime-node`
  * **Karakteristik:** Standar industri lintas *platform*. Mendukung hasil konversi dari scikit-learn, PyTorch, TensorFlow, hingga XGBoost.
* **`.json` + `.bin` (TensorFlow.js)**
  * **Pustaka:** `@tensorflow/tfjs-node`
  * **Karakteristik:** Format bawaan ekosistem TensorFlow. File `model.json` menyimpan arsitektur dan *manifest*, sedangkan `.bin` menyimpan bobot (*weights*) tensor.
* **`.json` (JavaScript Murni)**
  * **Pustaka:** `brain.js` atau pustaka JS sejenis.
  * **Karakteristik:** Cocok untuk model ringan yang dilatih langsung di lingkungan JavaScript.

> **Catatan untuk format Python (`.pkl`, `.joblib`, `.h5`, `.pt`):**  
> Node.js tidak mendukung pembacaan file ini secara natif. Solusinya adalah mengonversi model ke `.onnx` atau membungkus model di dalam *microservice* Python terpisah (misalnya menggunakan FastAPI) yang diakses via HTTP API.

---

## 2. Perbedaan Format `.onnx` vs `.pkl` (Pickle)

| Aspek Perbandingan | `.onnx` (Open Neural Network Exchange) | `.pkl` (Python Pickle) |
| :--- | :--- | :--- |
| **Dukungan Bahasa** | **Lintas bahasa** (Node.js, Python, C++, C#, Java, Browser). | **Hanya Python** (tidak kompatibel dengan Node.js). |
| **Isi File** | Grafik komputasi (operasi matematika) dan bobot (*weights*). | Seluruh objek Python (kode kelas, variabel, struktur memori). |
| **Kecepatan Inferensi** | **Sangat cepat** (dioptimalkan oleh mesin *ONNX Runtime*). | **Lebih lambat** (bergantung pada *interpreter* Python). |
| **Keamanan** | **Aman** (hanya memuat definisi matematika dan angka). | **Berisiko tinggi** (rentan *arbitrary code execution* jika dari sumber asing). |
| **Stabilitas Versi** | **Stabil** (tahan terhadap perbedaan versi *library* saat *deploy*). | **Rentan rusak** (sering gagal *load* jika versi Python/*library* berbeda). |

### Kapan Memilih Masing-Masing?
* **Pilih `.onnx` jika:** Model akan dijalankan langsung di Node.js, membutuhkan performa tinggi di produksi, atau lintas bahasa pemrograman.
* **Pilih `.pkl` / `.joblib` jika:** Masih dalam tahap eksperimen/prototipe, *backend* sepenuhnya menggunakan Python, atau memakai fungsi kustom yang tidak didukung standar ONNX.

---

## 3. Alur Konversi Model (`joblib` ke `.onnx`)

Menyimpan model menggunakan `joblib.dump()` **tidak bisa** menghasilkan file `.onnx`. Fungsi `joblib` hanya menyimpan objek Python (`.joblib` atau `.pkl`), bukan grafik komputasi standar ONNX.

Untuk menghasilkan file `.onnx`, diperlukan pustaka konverter sesuai *framework* asalnya:
* **Scikit-learn:** `skl2onnx` (`convert_sklearn()`)
* **PyTorch:** `torch.onnx.export()`
* **TensorFlow / Keras:** `tf2onnx`
* **XGBoost / LightGBM:** `onnxmltools`

### Skenario Alur Kerja
1. **Model sudah terlanjur disimpan sebagai `.joblib`:**
   Muat kembali file di Python (`joblib.load()`), konversi menggunakan pustaka konverter (misalnya `skl2onnx`), lalu simpan sebagai `model.onnx`.
2. **Model baru selesai dilatih di memori:**
   Langsung konversi objek model ke `model.onnx` tanpa perlu menyimpannya dengan `joblib` terlebih dahulu.

> **Penting:** Jika model scikit-learn menggunakan `Pipeline` dengan fungsi Python kustom (*custom transformer*), proses konversi ke ONNX memerlukan pendaftaran operator tambahan karena ONNX hanya mengenali operasi matematika standar.

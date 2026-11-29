# 🚀 Panduan Lengkap Konversi Model Scikit-Learn (.joblib / .pkl) ke ONNX

Catatan ini merangkum alur kerja mengubah model *Machine Learning* dari Scikit-Learn yang sudah disimpan (`.joblib` atau `.pkl`) menjadi format standar **ONNX (`.onnx`)** agar siap digunakan di lingkungan produksi lintas bahasa (seperti Node.js, C++, atau Web).

---

## 🛠️ 1. Persiapan & Instalasi Library

Pastikan dua library utama berikut sudah terpasang di environment Python Anda:
* **`skl2onnx`**: Untuk menerjemahkan model/pipeline Scikit-Learn ke grafik ONNX.
* **`onnxruntime`**: Untuk menjalankan dan memverifikasi hasil prediksi file `.onnx`.

```bash
pip install skl2onnx onnxruntime
```

---

## 🔄 2. Langkah Setelah `joblib.load()`

Setelah memuat model menggunakan `model = joblib.load("file_model.joblib")`, langkah penentu keberhasilan konversi ada pada **penyesuaian struktur input** dan **opsi output algoritma**.

### A. Menyesuaikan Input Berdasarkan Cara Preprocessing

| Kondisi Preprocessing | Cara Mendefinisikan Input (`X_sample`) | Catatan Penting |
| :--- | :--- | :--- |
| **1. Sudah di dalam `Pipeline`** *(Sangat Disarankan)* | Gunakan **1 baris data asli (DataFrame)** sebelum di-*encode* / di-*scale* (`X_train[:1]`). | Proses *scaling*, *encoding*, dan PCA otomatis ikut terbawa ke dalam file `.onnx`. |
| **2. Terpisah dari Model** *(Hanya Algoritma Inti)* | Gunakan **array `float32`** dengan jumlah kolom yang **sama persis** dengan hasil akhir preprocessing. | Logika preprocessing harus ditulis ulang secara manual di aplikasi tujuan (misal: di Node.js). |

#### Contoh Kode Input:
```python
import joblib
import numpy as np
from skl2onnx import to_onnx

# SKENARIO 1: Preprocessing sudah tergabung di dalam Pipeline
pipeline = joblib.load("full_pipeline.joblib")
onnx_model = to_onnx(pipeline, X_train[:1])

# SKENARIO 2: Model terpisah (misal total fitur akhir setelah OneHot/PCA adalah 15)
model_only = joblib.load("model_only.joblib")
X_dummy = np.zeros((1, 15), dtype=np.float32)
onnx_model = to_onnx(model_only, X_dummy)
```

---

### B. Mengatur Opsi Output (Supervised vs. Unsupervised)

Setiap jenis algoritma memiliki perilaku output yang berbeda saat dikonversi ke ONNX:

#### 1. Supervised: Klasifikasi *(Random Forest, Logistic Regression, SVM, dll.)*
* **Masalah:** Secara default, `skl2onnx` membungkus probabilitas kelas ke dalam format *dictionary* (`ZipMap`) yang sering error atau sulit dibaca di Node.js/JavaScript.
* **Solusi:** Matikan opsi `zipmap` agar output berupa array angka biasa.

```python
onnx_model = to_onnx(
    model, 
    X_sample, 
    options={id(model): {'zipmap': False}}
)
```

#### 2. Supervised: Regresi *(Linear Regression, Ridge, Gradient Boosting Regressor)*
* Tidak memerlukan `options` khusus. Output langsung berupa array nilai prediksi numerik.

#### 3. Unsupervised *(K-Means, PCA, Isolation Forest)*
* Tidak memerlukan `options` khusus.
* **K-Means:** Otomatis menghasilkan 2 output sekaligus: `[0]` label *cluster* dan `[1]` jarak ke masing-masing *centroid*.
* **PCA:** Output berupa array fitur baru dengan dimensi yang sudah direduksi.

---

## ✅ 3. Menyimpan & Memvalidasi Hasil Konversi

Jangan langsung menggunakan file `.onnx` sebelum memastikan hasil prediksinya **identik** dengan model Scikit-Learn asli.

```python
import onnxruntime as rt
import numpy as np

# 1. Simpan model ke format .onnx
with open("model_final.onnx", "wb") as f:
    f.write(onnx_model.SerializeToString())

# 2. Prediksi menggunakan model asli (Scikit-Learn)
pred_sklearn = pipeline.predict(X_train[:1])

# 3. Prediksi menggunakan ONNX Runtime
sess = rt.InferenceSession("model_final.onnx", providers=["CPUExecutionProvider"])

# Format input disesuaikan jika memakai DataFrame multi-kolom
inputs = {col: X_train[:1][col].values.reshape(-1, 1) for col in X_train.columns}
pred_onnx = sess.run(None, inputs)

print("Prediksi Sklearn :", pred_sklearn)
print("Prediksi ONNX    :", pred_onnx[0])
```

---

## ⚠️ 4. Aturan & Batasan Penting (Caveats)

1. **Hindari `FunctionTransformer` Kustom:** `skl2onnx` hanya mengenali *transformer* bawaan Scikit-Learn (`StandardScaler`, `PowerTransformer`, `SimpleImputer`, `OneHotEncoder`, dll.). Jika ada fungsi Python kustom di dalam `Pipeline`, proses konversi akan gagal.
2. **Standar Tipe Data:**
   * Kolom numerik wajib dikonversi ke `np.float32` (bukan `float64`) agar kompatibel penuh dengan ONNX Runtime.
   * Kolom kategorikal/teks pastikan bertipe `str` (`object` / `string`).
3. **Model Eksternal (XGBoost / LightGBM):** Jika model di dalam `Pipeline` menggunakan `XGBClassifier` atau `LGBMClassifier`, Anda perlu menginstal `onnxmltools` dan mendaftarkan konverternya ke `skl2onnx` sebelum menjalankan `to_onnx()`.

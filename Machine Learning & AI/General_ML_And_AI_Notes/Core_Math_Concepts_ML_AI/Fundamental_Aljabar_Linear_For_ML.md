# 📘 Bab 2 — Fundamental Aljabar Linear untuk ML

[![Tonton Video Fundamental Aljabar Linear For ML](./video/video-thumbnail-fundamental-aljabar-linear-for-ML.png)](./video/video_core_concept_ml_ai_aljabar_linear.mp4)

**🎯 Kenapa kamu perlu ini:** di ML, _semuanya_ adalah array angka. Dataset kamu = matriks. Gambar = tensor. Kata "kucing" di LLM = vektor. Satu layer neural network = perkalian matriks. GPU dipuja-puja justru karena jago ngalikan matriks. Jadi aljabar linear bukan "materi pendukung" — ini bahasa ibunya ML.

🗺️ Peta bab:

1. Hierarki data: skalar → vektor → matriks → tensor
2. Operasi vektor + dot product (konsep terpenting di bab ini)
3. Norm dan cosine similarity — fondasi search & embeddings
4. Perkalian matriks — aturan main + intuisinya
5. Matriks = transformasi ruang (ini yang bikin "klik")
6. Matriks spesial: identitas, transpose, invers
7. Eigenvalue & eigenvector
8. SVD singkat + koneksi ke ML

> 📌 Semua code pakai NumPy. Run All aman.

---

### 🔗 Nyambung dari materi sebelumnya

**Sebelumnya**, di materi "Kalkulus", kamu sudah belajar menghitung turunan dan menjalankan gradient descent.

**Nah, sekarang** muncul persoalan baru. Kalkulus memberi arah perbaikan. Tapi data berupa tabel besar, dan kita perlu cara berhitung dengan tabel itu.

**Makanya** materi ini membahas **Aljabar Linear**.

---

### 💡 Kenalan dulu: bab ini tentang apa?

Data di machine learning hampir selalu berupa tabel angka: satu baris per orang atau rumah, satu kolom per ciri. Aljabar linear adalah ilmu cara berhitung dengan tabel dan daftar angka seperti itu.

Bayangkan tabel Excel berisi data rumah: luas, jumlah kamar, jarak ke kota. **Satu baris** (ciri satu rumah) disebut **vektor**, dan **seluruh tabel** disebut **matriks**. Menghitung harga rumah dari cirinya pada dasarnya adalah mengalikan tabel itu dengan daftar bobot. Aljabar linear mengajarkan aturan main perkalian itu, dan juga cara mengukur 'seberapa mirip' dua rumah.

**📖 Istilah yang akan kamu temui:**

- **Vektor**: daftar angka, misalnya ciri-ciri satu rumah
- **Matriks**: tabel angka berbaris dan berkolom
- **Dot product**: perkalian dua daftar angka yang menghasilkan satu angka; dipakai untuk mengukur kemiripan
- **Transformasi**: mengubah posisi atau bentuk data lewat perkalian matriks
- **Eigenvalue / eigenvector**: arah-arah khusus yang tidak berubah arahnya saat ditransformasi
- **SVD**: cara menguraikan matriks menjadi bagian-bagian terpenting; dasar kompresi data

Tidak perlu menghafal istilah di atas sekarang. Kamu akan bertemu tiap istilah dengan contoh nyata di bawah, dan boleh kembali ke daftar ini kapan saja.

---

## 1. 🧱 Hierarki: Skalar → Vektor → Matriks → Tensor

| Objek       | Dimensi | Contoh di ML                        | NumPy shape         |
| ----------- | ------- | ----------------------------------- | ------------------- |
| **Skalar**  | 0D      | learning rate = `0.01`              | `()`                |
| **Vektor**  | 1D      | embedding satu kata                 | `(768,)`            |
| **Matriks** | 2D      | dataset (baris=sampel, kolom=fitur) | `(1000, 20)`        |
| **Tensor**  | 3D+     | batch gambar RGB                    | `(32, 224, 224, 3)` |

Intinya satu: **tensor itu istilah umum buat semuanya** — skalar cuma tensor 0D, vektor tensor 1D, dst. (Detail tensor dibedah di Bab 6.)

**Dua cara baca vektor, dua-duanya berguna:**

- **Titik** di ruang: koordinat $(2, 3)$ di ruang 2D. Embedding kata = titik di ruang 768D.
- **Panah** dari origin: punya arah dan panjang. Berguna buat mikirin operasi.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-hierarki-data.png)

```python
import numpy as np
import matplotlib.pyplot as plt

skalar  = np.array(5.0)
vektor  = np.array([1, 2, 3])
matriks = np.array([[1, 2], [3, 4], [5, 6]])
tensor3 = np.zeros((2, 3, 4))

for nama, arr in [('skalar', skalar), ('vektor', vektor), ('matriks', matriks), ('tensor3', tensor3)]:
    print(f"{nama:8} | ndim={arr.ndim} | shape={arr.shape}")
```

#### Output:

```
skalar   | ndim=0 | shape=()
vektor   | ndim=1 | shape=(3,)
matriks  | ndim=2 | shape=(3, 2)
tensor3  | ndim=3 | shape=(2, 3, 4)
```

---

## 2. ➗ Operasi Vektor

**Penjumlahan & perkalian skalar** — element-wise, gampang:

```math
\begin{bmatrix}1\\2\end{bmatrix} + \begin{bmatrix}3\\1\end{bmatrix} = \begin{bmatrix}4\\3\end{bmatrix}, \qquad 2\begin{bmatrix}1\\2\end{bmatrix} = \begin{bmatrix}2\\4\end{bmatrix}
```

Geometris: penjumlahan = sambung panah ujung-ke-ujung. Perkalian skalar = perpanjang/perpendek panah (negatif = balik arah).

### ✖️ Dot Product — konsep terpenting di bab ini

```math
\vec{a} \cdot \vec{b} = \sum_i a_i b_i = a_1b_1 + a_2b_2 + \dots
```

Hasilnya **satu angka** (skalar). Ada dua cara memaknainya:

1. **Aljabar:** kalikan elemen sejajar, jumlahkan. Simpel.
2. **Geometri:** $\vec{a} \cdot \vec{b} = \|\vec{a}\| \|\vec{b}\| \cos\theta$ — mengukur _seberapa searah_ dua vektor:
   - Searah → dot product besar positif
   - Tegak lurus → **nol**
   - Berlawanan → negatif

**Kenapa kamu harus peduli:** "seberapa mirip dua embedding" di semantic search, recommendation system, dan attention di transformer — semuanya dot product. Attention di GPT itu literally $QK^T$: dot product antara query dan key.

![alt text](./images/illustrations/aljabar-linear-concepts/image-ilustration-dot-product.png)

```python
a = np.array([2, 3])
b = np.array([4, 1])
searah      = np.array([4, 6])    # a dikali 2
tegak_lurus = np.array([-3, 2])   # tegak lurus terhadap a
lawan       = np.array([-2, -3])  # kebalikan a

print("a · b           =", a @ b)             # 2*4 + 3*1 = 11
print("a · searah      =", a @ searah)        # besar positif
print("a · tegak_lurus =", a @ tegak_lurus)   # 0
print("a · lawan       =", a @ lawan)         # negatif
```

#### Output:

```
a · b           = 11
a · searah      = 26
a · tegak_lurus = 0
a · lawan       = -13
```

---

## 3. 📏 Norm dan Cosine Similarity

**Norm** = panjang vektor. Yang paling umum, norm L2 (Euclidean):

```math
\|\vec{a}\|_2 = \sqrt{\sum_i a_i^2} = \sqrt{\vec{a} \cdot \vec{a}}
```

Ada juga **L1** ($\sum |a_i|$) — dipakai di regularisasi Lasso. L2 dipakai di Ridge dan weight decay.

**Cosine similarity** = dot product yang dinormalisasi, hasilnya selalu di $[-1, 1]$:

```math
\text{cos\_sim}(\vec{a}, \vec{b}) = \frac{\vec{a} \cdot \vec{b}}{\|\vec{a}\| \|\vec{b}\|}
```

Kenapa dinormalisasi? Biar yang diukur murni **arah** (makna), bukan panjang. Dua dokumen bisa beda panjang tapi topiknya sama — cosine similarity nangkep itu.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-norm-and-cosine.png)

```python
def cos_sim(a, b):
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))

""" Simulasi mini embedding: [skor_hewan, skor_teknologi, skor_makanan]"""
kucing  = np.array([0.9, 0.1, 0.2])
anjing  = np.array([0.8, 0.2, 0.3])
laptop  = np.array([0.1, 0.9, 0.1])

print("sim(kucing, anjing) =", cos_sim(kucing, anjing).round(3), " ← mirip")
print("sim(kucing, laptop) =", cos_sim(kucing, laptop).round(3), " ← beda topik")
```

#### Output:

```
sim(kucing, anjing) = 0.983  ← mirip
sim(kucing, laptop) = 0.237  ← beda topik
```

---

## 4. 🔢 Perkalian Matriks

**Aturan shape (hafal ini):** $(m \times \underline{n}) \cdot (\underline{n} \times p) = (m \times p)$ — dimensi tengah harus sama, lalu "hilang".

**Cara hitung:** elemen baris $i$ kolom $j$ hasil = **dot product** baris ke-$i$ matriks kiri dengan kolom ke-$j$ matriks kanan. Jadi perkalian matriks = pabrik dot product massal.

```math
\begin{bmatrix}1 & 2\\3 & 4\end{bmatrix}\begin{bmatrix}5 & 6\\7 & 8\end{bmatrix} = \begin{bmatrix}1{\cdot}5+2{\cdot}7 & 1{\cdot}6+2{\cdot}8\\ 3{\cdot}5+4{\cdot}7 & 3{\cdot}6+4{\cdot}8\end{bmatrix} = \begin{bmatrix}19 & 22\\43 & 50\end{bmatrix}
```

**Awas:** TIDAK komutatif — $AB \neq BA$ pada umumnya.

**Di ML:** satu layer neural network = $XW + b$. $X$ = batch data `(batch, fitur_in)`, $W$ = bobot `(fitur_in, fitur_out)`. Error shape mismatch yang bakal sering kamu temui itu ya pelanggaran aturan dimensi tengah ini.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-perkalian-matriks.png)

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print("A @ B =\n", A @ B)
print("B @ A =\n", B @ A, " ← beda! gak komutatif")

""" Simulasi 1 layer NN: 32 sampel, 10 fitur masuk, 4 neuron keluar"""
X = np.random.randn(32, 10)
W = np.random.randn(10, 4)
print("\n(32,10) @ (10,4) →", (X @ W).shape)
```

#### Output:

```
A @ B =
 [[19 22]
 [43 50]]
B @ A =
 [[23 34]
 [31 46]]  ← beda! gak komutatif

(32,10) @ (10,4) → (32, 4)
```

```python
""" Yang ini ERROR — dimensi tengah gak ketemu. Baca pesan errornya, kamu bakal sering lihat ini."""
try:
    np.random.randn(32, 10) @ np.random.randn(4, 10)
except ValueError as e:
    print("ValueError:", e)
```

#### Output:

```
ValueError: matmul: Input operand 1 has a mismatch in its core dimension 0, with gufunc signature (n?,k),(k,m?)->(n?,m?) (size 4 is different from 10)
```

---

## 5. 🔄 Matriks = Transformasi Ruang

Ini insight yang bikin aljabar linear "klik": **matriks bukan sekadar tabel angka — dia adalah fungsi yang menggerakkan ruang**. Kalikan vektor dengan matriks = pindahkan titik itu ke posisi baru.

Beberapa transformasi klasik di 2D:

|                                        Matriks                                        | Efek                            |
| :-----------------------------------------------------------------------------------: | :------------------------------ |
|                   $`\begin{bmatrix} s & 0 \\ 0 & s \end{bmatrix}`$                    | Scaling (zoom) sebesar $s$ kali |
| $`\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}`$ | Rotasi sebesar $\theta$         |
|                   $`\begin{bmatrix} 1 & k \\ 0 & 1 \end{bmatrix}`$                    | Shear (memiringkan)             |

Trik membaca matriks: **kolom pertama = ke mana arah sumbu-x pindah, kolom kedua = ke mana sumbu-y pindah.** Semua titik lain ikut konsisten.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-matriks-transformasi-ruang.png)

```python
# Transformasikan sekumpulan titik (bentuk kotak) biar efeknya kelihatan
kotak = np.array([[0,0],[1,0],[1,1],[0,1],[0,0]]).T   # shape (2,5)

theta = np.pi/6
rotasi  = np.array([[np.cos(theta), -np.sin(theta)],[np.sin(theta), np.cos(theta)]])
scaling = np.array([[1.8, 0],[0, 0.6]])
shear   = np.array([[1, 0.8],[0, 1]])

fig, axes = plt.subplots(1, 3, figsize=(13, 4))
for ax, M, judul in zip(axes, [rotasi, scaling, shear], ['Rotasi 30°', 'Scaling (x:1.8, y:0.6)', 'Shear']):
    hasil = M @ kotak
    ax.plot(kotak[0], kotak[1], 'b-o', label='asli')
    ax.plot(hasil[0], hasil[1], 'r-o', label='hasil')
    ax.set_title(judul); ax.legend(); ax.grid(alpha=0.3)
    ax.set_xlim(-1.5, 2.5); ax.set_ylim(-1, 2); ax.set_aspect('equal')
plt.tight_layout(); plt.show()
```

#### Output:

![alt text](./images/image-matriks-transformasi-ruang.png)

> **Koneksi ML:** neural network itu rangkaian transformasi linear (matriks $W$) diselingi fungsi non-linear (ReLU dll). Modelnya "belajar" = mencari transformasi yang memindahkan data mentah ke ruang di mana kelas-kelasnya gampang dipisahkan.

---

## 6. 🧩 Matriks Spesial

**Identitas $I$** — angka "1"-nya matriks: $AI = IA = A$. Diagonal 1, sisanya 0.

**Transpose $A^T$** — baris jadi kolom. Properti penting: $(AB)^T = B^T A^T$ (urutan kebalik!). Di ML sering muncul buat menyesuaikan shape, misal $X^T X$ di regresi linear.

**Invers $A^{-1}$** — "undo"-nya transformasi: $A^{-1}A = I$. Gak semua matriks punya invers — yang gepeng (determinan = 0, alias _singular_) informasinya hilang, gak bisa di-undo.

**Determinan** — berapa kali lipat transformasi mengubah luas/volume. $\det = 0$ artinya ruang digepengkan ke dimensi lebih rendah → gak bisa dibalikin.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-matriks-spesial.png)

```python
A = np.array([[3., 1.], [2., 4.]])

print("det(A) =", np.linalg.det(A).round(3))
A_inv = np.linalg.inv(A)
print("A @ A_inv =\n", (A @ A_inv).round(6), " ← identitas ✓")

singular = np.array([[2., 4.], [1., 2.]])  # baris 2 = setengah baris 1 → info redundan
print("\ndet(singular) =", np.linalg.det(singular).round(6), "→ gak bisa di-invers")
```

#### Output:

```
det(A) = 10.0
A @ A_inv =
 [[1. 0.]
 [0. 1.]]  ← identitas ✓

det(singular) = 0.0 → gak bisa di-invers
```

---

## 7. 🧭 Eigenvalue & Eigenvector

**Intuisi:** saat matriks mentransformasi ruang, hampir semua vektor berubah arah. Tapi ada vektor spesial yang **arahnya tetap** — cuma memanjang/memendek. Itulah **eigenvector**, dan faktor pemanjangannya adalah **eigenvalue** $\lambda$:

```math
A\vec{v} = \lambda\vec{v}
```

Baca: "dikalikan matriks $A$, si $\vec{v}$ efeknya cuma kayak dikali skalar $\lambda$."

**Kenapa penting di ML:**

- **PCA** (dimensionality reduction): eigenvector dari covariance matrix = arah-arah dengan variasi data terbesar. Ambil beberapa arah teratas → kompres data dari ratusan fitur ke beberapa saja tanpa banyak kehilangan informasi.
- **Stabilitas sistem & PageRank Google** juga urusannya sama eigenvector.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-eigenvalue-and-eigenvector.png)

```python
A = np.array([[3., 1.], [0., 2.]])
eigvals, eigvecs = np.linalg.eig(A)
print("eigenvalues :", eigvals)

for i in range(2):
    v = eigvecs[:, i]
    print(f"\nv{i+1} = {v.round(3)}")
    print(f"  A @ v      = {(A @ v).round(3)}")
    print(f"  lambda * v = {(eigvals[i] * v).round(3)}  ← sama ✓")
```

#### Output:

```
eigenvalues : [3. 2.]

v1 = [1. 0.]
  A @ v      = [3. 0.]
  lambda * v = [3. 0.]  ← sama ✓

v2 = [-0.707  0.707]
  A @ v      = [-1.414  1.414]
  lambda * v = [-1.414  1.414]  ← sama ✓
```

---

## 8. 📦 SVD — Dekomposisi Paling Berguna

**Singular Value Decomposition** membongkar matriks _apa pun_ (gak harus persegi) jadi tiga bagian:

$$A = U \Sigma V^T$$

- $U, V$ = rotasi (matriks ortogonal)
- $\Sigma$ = diagonal berisi _singular values_, terurut dari terbesar

**Intuisinya:** singular value = "seberapa penting" tiap komponen. Buang yang kecil → dapat aproksimasi _low-rank_: versi kompres dari matriks yang mempertahankan struktur utamanya.

**Di ML:** PCA di balik layar pakai SVD, sistem rekomendasi (matrix factorization), kompresi model, dan **LoRA** — teknik fine-tuning LLM hemat memori — intinya asumsi bahwa update bobot itu low-rank.

![alt text](./images/illustrations/aljabar-linear-concepts/image-illustration-svd.png)

```python
# Demo: kompresi "gambar" pakai SVD (gambar sintetis biar gak perlu download)
n = 256
yy, xx = np.mgrid[0:n, 0:n] / n
img = (np.sin(8*np.pi*xx) * np.cos(6*np.pi*yy)          # pola gelombang
       + 2*np.exp(-((xx-0.5)**2 + (yy-0.5)**2) / 0.02)  # "objek" di tengah
       + 0.5*xx)                                        # gradasi

U, S, Vt = np.linalg.svd(img, full_matrices=False)

fig, axes = plt.subplots(1, 4, figsize=(14, 3.5))
for ax, k in zip(axes, [1, 3, 10, len(S)]):
    approx = U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]
    ax.imshow(approx, cmap='gray')
    ax.set_title(f'k={k} ({k*100//len(S)}% komponen)')
    ax.axis('off')
plt.suptitle('Aproksimasi low-rank: dikit komponen udah recognizable')
plt.tight_layout(); plt.show()
```

#### Output:

![alt text](./images/image-svd--Dekomposisi-Paling-Berguna.png)

---

## 📝 Rangkuman + Koneksi ke ML

| Konsep              | Perannya di ML                                         |
| ------------------- | ------------------------------------------------------ |
| Vektor              | Embedding, fitur, gradien                              |
| Dot product         | Similarity, attention ($QK^T$), inti perkalian matriks |
| Cosine similarity   | Semantic search, recommendation                        |
| Perkalian matriks   | Layer neural network ($XW+b$), kerjaan utama GPU       |
| Transformasi linear | Cara mikirin apa yang layer lakukan ke data            |
| Eigenvector         | PCA, PageRank                                          |
| SVD                 | Kompresi, rekomendasi, LoRA                            |

**TL;DR:** data = tensor, model = rangkaian transformasi matriks, similarity = dot product. Tiga kalimat itu udah 80% aljabar linear yang kepake sehari-hari di ML.

**Lanjut ke:** Bab 3 (Probabilitas) — karena output model itu bukan kepastian, tapi distribusi probabilitas.

---

### Jembatan ke bab berikutnya

**Sesudah ini**, kita lanjut ke bab 3: **Probabilitas**.

Kita sudah bisa menghitung dengan angka pasti. Padahal hasil prediksi model jarang berupa kepastian, melainkan peluang: 'kemungkinan hujan 70%'. Maka kita perlu mempelajari peluang.

**Terus**, di bab itu kamu akan memakai hal yang baru saja kamu pelajari sebagai bahan dasarnya.

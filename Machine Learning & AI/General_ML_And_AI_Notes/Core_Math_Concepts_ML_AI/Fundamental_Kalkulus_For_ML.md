# 📘 Bab 1 — Fundamental Kalkulus untuk ML

[![Tonton Video Fundamental Kalkulus For ML](./video/video-thumbnail-calculus-derivative-for-ML.png)](./video/video_core_concept_ml_ai_calculus_derivative.mp4)

**🎯 Kenapa kamu perlu ini:** hampir semua algoritma ML modern dilatih dengan cara yang sama — definisikan *loss function* (seberapa jelek prediksi model), lalu cari parameter yang bikin loss itu sekecil mungkin. Alat buat "mencari yang paling kecil" itu ya kalkulus, spesifiknya **turunan** dan **gradient descent**.

🗺️ Jadi peta babnya:

1. Turunan — intuisi dan definisi
2. Aturan-aturan turunan (yang bakal sering kamu pakai)
3. Chain rule — jantungnya backpropagation
4. Turunan parsial dan gradien
5. Gradient descent 1D — implementasi dari nol
6. Gradient descent 2D + jebakan local minimum
7. Koneksi langsung ke ML

>📌 **Prasyarat:** aljabar SMA + bisa Python. Semua code di sini self-contained, tinggal Run All.

---

## 🔗 Nyambung dari yang dipelajari sebelumnya

Dari yang dipelajari sebelumnya yaitu tentang EDA pada ML yang mana kamu belajar memeriksa dan merapikan data. **Nah**, sebelum membangun model sungguhan, kamu perlu memahami matematika yang bekerja di baliknya. Folder ini mengajarkannya dengan cara yang tidak menakutkan.

**Nah, sekarang** kita mulai dengan persoalan pertama. Model yang bisa memperbaiki diri butuh arah perbaikan, dan arah itu diberikan oleh turunan.

**Makanya** materi pertama ini membahas **Kalkulus**.

---

## 💡 Kenalan dulu: bab ini tentang apa?

Model machine learning belajar dengan cara mencoba, melihat seberapa salah tebakannya, lalu memperbaiki diri sedikit demi sedikit. Pertanyaan pentingnya: ke arah mana harus memperbaiki, dan seberapa jauh? Di sinilah kalkulus berguna.

Bayangkan kamu berdiri di lereng bukit saat kabut tebal dan ingin turun ke lembah. Kamu tidak bisa melihat lembahnya, tapi kakimu bisa merasakan **kemiringan tanah**. Kamu pun melangkah ke arah yang paling menurun, lalu merasakan lagi, lalu melangkah lagi. Itulah ide seluruh bab ini: kemiringan tanah itu disebut **turunan**, dan cara 'turun langkah demi langkah' itu disebut **gradient descent**. Model ML melatih dirinya persis seperti itu.

**📖 Istilah yang akan kamu temui:**

- **Turunan**: seberapa cepat suatu nilai berubah; di grafik, kemiringan garis
- **Gradien**: turunan untuk fungsi dengan banyak masukan; arah tanjakan paling curam
- **Loss (kerugian)**: angka yang menunjukkan seberapa buruk tebakan model; makin kecil makin baik
- **Gradient descent**: cara melatih model: melangkah kecil berulang ke arah yang menurunkan loss
- **Learning rate**: besar langkah tiap kali melangkah; terlalu besar bisa melompati lembah, terlalu kecil lambat sekali
- **Chain rule**: aturan untuk menghitung turunan dari fungsi yang bertumpuk-tumpuk
- **Local minimum**: lembah kecil yang bukan lembah terdalam; jebakan bagi gradient descent

Tidak perlu menghafal istilah di atas sekarang. Kamu akan bertemu tiap istilah dengan contoh nyata di bawah, dan boleh kembali ke daftar ini kapan saja.

---

## 1. 🧠 Turunan — Intuisi Dulu, Rumus Belakangan

**Intuisi:** turunan itu jawaban dari pertanyaan *"kalau input saya geser dikiiit banget, output-nya berubah seberapa cepat?"*

Bayangin kamu lagi nyetir. Posisi kamu = $f(t)$. Turunannya $f'(t)$ = speedometer kamu. Bukan konsep baru — kamu udah paham turunan dari dulu, cuma belum kenal notasinya.

**Secara geometris:** turunan di titik $x$ = kemiringan (slope) garis singgung kurva di titik itu.

- Slope positif → fungsi lagi naik
- Slope negatif → fungsi lagi turun
- Slope nol → datar → kandidat minimum/maksimum ← **ini yang dikejar ML**

**Definisi formalnya** (cukup paham sekali, jarang dipakai langsung):

```math
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
```

Baca: ambil dua titik yang jaraknya $h$, hitung slope garis di antaranya, lalu kecilkan $h$ sampai mendekati nol. Slope-nya konvergen ke satu angka — itulah turunan.

**Contoh cepat:** $f(x) = x^2 \Rightarrow f'(x) = 2x$. Di $x=2$, slope-nya $4$: geser $x$ naik 0.001, maka $y$ naik kira-kira $0.004$.

Kita buktikan definisi limit itu beneran jalan — hitung turunan secara numerik (pakai $h$ kecil) dan bandingkan dengan rumus analitik $2x$:

```python
import numpy as np
import matplotlib.pyplot as plt

f = lambda x: x**2

def numerical_derivative(f, x, h=1e-5):
    # central difference: lebih akurat daripada (f(x+h)-f(x))/h
    return (f(x + h) - f(x - h)) / (2 * h)

for x in [-3, 0, 2, 5]:
    print(f"x={x:>2} | numerik: {numerical_derivative(f, x):8.5f} | analitik 2x: {2*x}")
```

#### Output:
```
x=-3 | numerik: -6.00000 | analitik 2x: -6
x= 0 | numerik:  0.00000 | analitik 2x: 0
x= 2 | numerik:  4.00000 | analitik 2x: 4
x= 5 | numerik: 10.00000 | analitik 2x: 10
```

Numerik dan analitik cocok. Trik `numerical_derivative` ini juga berguna di dunia nyata: buat **ngecek** apakah turunan yang kamu hitung manual (atau implementasi backprop kamu) benar — namanya *gradient checking*.

Sekarang lihat makna geometrisnya — garis singgung di beberapa titik:

```python
x = np.linspace(-3, 3, 100)
plt.figure(figsize=(7, 4.5))
plt.plot(x, f(x), 'b', linewidth=2, label='$f(x)=x^2$')

for x0, c in [(-2, 'r'), (0, 'g'), (1.5, 'orange')]:
    slope = numerical_derivative(f, x0)
    tangent = f(x0) + slope * (x - x0)
    plt.plot(x, tangent, '--', color=c, label=f'singgung di x={x0}, slope={slope:.1f}')
    plt.scatter([x0], [f(x0)], color=c, zorder=5)

plt.ylim(-3, 10); plt.legend(); plt.grid(alpha=0.3)
plt.title('Turunan = slope garis singgung')
plt.show()
```

#### Output:
![alt text](./images/image-turunan-intuisi-sesi.png)

Perhatikan garis hijau di $x=0$: slope-nya nol, dan itu persis titik minimum. **Fakta ini adalah fondasi seluruh optimisasi di ML.**


---

## 2. 📐 Aturan-Aturan Turunan

Gak perlu hafal semua, tapi yang di tabel ini bakal muncul terus:

| Nama | Rumus | Contoh |
|---|---|---|
| Konstanta | $\frac{d}{dx}(c) = 0$ | $\frac{d}{dx}(7) = 0$ |
| Power rule | $\frac{d}{dx}(x^n) = nx^{n-1}$ | $\frac{d}{dx}(x^3) = 3x^2$ |
| Perkalian skalar | $\frac{d}{dx}(c \cdot f) = c \cdot f'$ | $\frac{d}{dx}(5x^2) = 10x$ |
| Penjumlahan | $(f+g)' = f' + g'$ | — |
| Product rule | $(fg)' = f'g + fg'$ | — |
| Quotient rule | $\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}$ | — |

Fungsi-fungsi yang sering nongol di ML:

| $f(x)$ | $f'(x)$ | Catatan |
|---|---|---|
| $e^x$ | $e^x$ | satu-satunya fungsi yang turunannya dirinya sendiri |
| $\ln x$ | $\frac{1}{x}$ | muncul di log-likelihood & cross-entropy |
| $\sin x$ | $\cos x$ | positional encoding, sinyal |
| $\cos x$ | $-\sin x$ | — |
| $\sigma(x) = \frac{1}{1+e^{-x}}$ | $\sigma(x)(1-\sigma(x))$ | sigmoid — activation klasik |
| $\text{ReLU}(x) = \max(0, x)$ | $0$ jika $x<0$, $1$ jika $x>0$ | activation paling populer |

**Latihan mental 10 detik:** turunan $f(x) = 3x^4 - 2x + 9$?
Jawab: $f'(x) = 12x^3 - 2$. (Power rule + penjumlahan + konstanta hilang.)

Verifikasi turunan sigmoid pakai gradient checking — biar kamu percaya tabelnya bukan cuma klaim:

```python 
sigmoid = lambda x: 1 / (1 + np.exp(-x))
sigmoid_deriv = lambda x: sigmoid(x) * (1 - sigmoid(x))  # rumus analitik

for x in [-2.0, 0.0, 1.5]:
    num = numerical_derivative(sigmoid, x)
    ana = sigmoid_deriv(x)
    print(f"x={x:>4} | numerik: {num:.6f} | analitik: {ana:.6f} | selisih: {abs(num-ana):.2e}")
```

#### Output:
```
x=-2.0 | numerik: 0.104994 | analitik: 0.104994 | selisih: 8.00e-13
x= 0.0 | numerik: 0.250000 | analitik: 0.250000 | selisih: 6.69e-12
x= 1.5 | numerik: 0.149146 | analitik: 0.149146 | selisih: 1.65e-12
```

---

## 3. ⛓️ Chain Rule — Jantungnya Backpropagation

Kalau fungsi kamu bersarang (fungsi di dalam fungsi), turunannya adalah **perkalian turunan tiap lapisan**:

```math
\frac{d}{dx} f(g(x)) = f'(g(x)) \cdot g'(x)
```

**Intuisi rantai:** kalau $g$ memperbesar perubahan $x$ sebanyak 3×, lalu $f$ memperbesar perubahan $g$ sebanyak 2×, total perubahannya $2 \times 3 = 6$×. Efeknya dikalikan sepanjang rantai.

**Contoh:** $h(x) = (3x^2 + 1)^5$

- Lapisan luar: $f(u) = u^5 \Rightarrow f'(u) = 5u^4$
- Lapisan dalam: $g(x) = 3x^2+1 \Rightarrow g'(x) = 6x$
- Hasil: $h'(x) = 5(3x^2+1)^4 \cdot 6x = 30x(3x^2+1)^4$

**Kenapa ini penting banget:** neural network itu literally fungsi bersarang raksasa —
$\text{output} = f_3(f_2(f_1(x)))$. **Backpropagation = chain rule yang diaplikasikan berulang dari output ke input.** Kamu paham chain rule = kamu paham 80% cara neural network belajar.

```python
# Bukti chain rule: h(x) = (3x^2+1)^5
h = lambda x: (3*x**2 + 1)**5
h_deriv = lambda x: 30*x * (3*x**2 + 1)**4  # hasil chain rule manual

x0 = 0.7
print("numerik :", numerical_derivative(h, x0))
print("analitik:", h_deriv(x0))
```

#### Output:
```
numerik : 781.6405978353201
analitik: 781.6405970099997
```

---

## 4. ∂ Turunan Parsial dan Gradien

Model ML punya **banyak** parameter (GPT punya miliaran), bukan satu $x$. Fungsi banyak variabel, misal $f(x, y)$, punya **turunan parsial**: turunan terhadap satu variabel sambil pura-pura variabel lain konstanta.

```math
\frac{\partial f}{\partial x}, \quad \frac{\partial f}{\partial y}
```

**Contoh:** $f(x,y) = x^2 y + 3y$

- $\frac{\partial f}{\partial x} = 2xy$  (anggap $y$ angka biasa)
- $\frac{\partial f}{\partial y} = x^2 + 3$  (anggap $x$ angka biasa)

**Gradien** = semua turunan parsial dikumpulin jadi satu vektor:

```math
\nabla f = \begin{bmatrix} \frac{\partial f}{\partial x} \\ \frac{\partial f}{\partial y} \end{bmatrix}
```

**Properti terpenting gradien** (hafal ini): $\nabla f$ menunjuk ke arah **tanjakan paling curam**. Konsekuensinya: $-\nabla f$ menunjuk ke arah **turunan paling curam** — arah tercepat buat mengecilkan $f$. Ini satu-satunya insight yang kamu butuhin buat paham gradient descent.

---

## 5. 📉 Gradient Descent 1D — Dari Nol

Algoritmanya sesimpel ini:

1. Mulai dari tebakan awal $x_0$
2. Update: $x_{baru} = x - \alpha \cdot f'(x)$
3. Ulangi sampai gerakannya kecil banget (konvergen)

$\alpha$ = **learning rate** — seberapa besar langkah kamu tiap iterasi.

**Kenapa rumusnya masuk akal:** kalau slope positif (lagi nanjak), $x$ dikurangi → gerak ke kiri, turun. Kalau slope negatif, $x$ ditambah → gerak ke kanan, turun. Dua-duanya otomatis nurunin $f$. Makin dekat ke minimum, slope makin kecil → langkah otomatis mengecil. Elegan.

```python
def gradient_descent_1d(dfdx, x_init, lr=0.1, n_iters=50):
    # Kembalikan riwayat posisi x tiap iterasi
    x = x_init
    history = [x]
    for _ in range(n_iters):
        x = x - lr * dfdx(x)
        history.append(x)
    return np.array(history)

# Fungsi contoh: f(x) = e^x - ln(x), minimum di x=1 (karena f'(x) = e^x - 1/x = 0 saat x... cek sendiri!)
f1    = lambda x: np.exp(x) - np.log(x)
df1dx = lambda x: np.exp(x) - 1/x

hist = gradient_descent_1d(df1dx, x_init=1.6, lr=0.1, n_iters=25)
print(f"x_min ≈ {hist[-1]:.5f}  |  f(x_min) ≈ {f1(hist[-1]):.5f}")
```

#### Output:
```
x_min ≈ 0.56714  |  f(x_min) ≈ 2.33037
```

```python
# Visualisasi trajectory-nya: bola menggelinding turun bukit
x = np.linspace(0.05, 2.5, 200)
plt.figure(figsize=(7, 4.5))
plt.plot(x, f1(x), 'b', linewidth=2)
plt.scatter(hist, f1(hist), c=range(len(hist)), cmap='autumn', zorder=5, s=50)
plt.scatter(hist[-1], f1(hist[-1]), color='green', s=120, zorder=6, label=f'konvergen di x={hist[-1]:.3f}')
plt.title('Gradient descent: merah=awal, kuning=akhir')
plt.legend(); plt.grid(alpha=0.3)
plt.show()
```

#### Output:
![alt text](./images/image-gradient-descent-konvergen.png)

### ⚙️ Learning rate itu hyperparameter paling sensitif

Eksperimen: fungsi yang sama, learning rate beda-beda.

```python 
f2    = lambda x: x**2
df2dx = lambda x: 2*x

fig, axes = plt.subplots(1, 3, figsize=(14, 4))
x = np.linspace(-2.5, 2.5, 100)

for ax, lr, judul in zip(axes,
                         [0.05, 0.3, 1.01],
                         ['lr=0.05 → lambat tapi selamat',
                          'lr=0.3 → pas',
                          'lr=1.01 → DIVERGE (meledak)']):
    hist = gradient_descent_1d(df2dx, x_init=2.0, lr=lr, n_iters=15)
    hist = np.clip(hist, -2.5, 2.5)  # biar plot gak rusak saat diverge
    ax.plot(x, f2(x), 'b', alpha=0.5)
    ax.plot(hist, f2(hist), 'ro--', markersize=4)
    ax.set_title(judul, fontsize=10)
    ax.grid(alpha=0.3)
plt.tight_layout(); plt.show()
```

#### Output:
![alt text](./images/image-learning-rate-parameter.png)

**Kesimpulan eksperimen:**

- lr **kekecilan** → konvergen tapi butuh iterasi banyak (buang-buang compute)
- lr **pas** → cepat dan mulus
- lr **kegedean** → langkahnya lompat melewati minimum, malah makin jauh tiap iterasi → loss jadi `NaN`. Kalau kamu pernah lihat training loss meledak, sekarang kamu tahu kenapa.

---

## 6. ⚠️ Gradient Descent 2D + Jebakan Local Minimum

Naik dimensi: sekarang parameter kita $(x, y)$, update-nya pakai gradien:

$$\begin{bmatrix} x \\ y \end{bmatrix}_{baru} = \begin{bmatrix} x \\ y \end{bmatrix} - \alpha \nabla f(x,y)$$

Sama persis dengan versi 1D, cuma sekarang "slope"-nya vektor. Kita coba di fungsi yang punya **banyak lembah** — di sinilah drama dimulai.

```python 
# Fungsi dengan beberapa local minimum
f3 = lambda x, y: (np.sin(2*x) + np.cos(3*y)) + 0.2*((x-2)**2 + (y-2)**2)
df3dx = lambda x, y: 2*np.cos(2*x) + 0.4*(x-2)
df3dy = lambda x, y: -3*np.sin(3*y) + 0.4*(y-2)

def gradient_descent_2d(dfdx, dfdy, x, y, lr=0.1, n_iters=100):
    history = [(x, y)]
    for _ in range(n_iters):
        x, y = x - lr*dfdx(x, y), y - lr*dfdy(x, y)
        history.append((x, y))
    return np.array(history)

# Dua titik awal beda → nasib beda
h_a = gradient_descent_2d(df3dx, df3dy, x=0.5, y=0.5, lr=0.05, n_iters=200)
h_b = gradient_descent_2d(df3dx, df3dy, x=3.5, y=3.5, lr=0.05, n_iters=200)

print("Start (0.5, 0.5) → berakhir di", h_a[-1].round(3), "| f =", f3(*h_a[-1]).round(3))
print("Start (3.5, 3.5) → berakhir di", h_b[-1].round(3), "| f =", f3(*h_b[-1]).round(3))
```

#### Output:
```
Start (0.5, 0.5) → berakhir di [-0.521  1.088] | f = -0.418
Start (3.5, 3.5) → berakhir di [2.324 3.093] | f = -1.727
```

```python
# Contour plot + trajectory
gx, gy = np.meshgrid(np.linspace(-0.5, 4.5, 200), np.linspace(-0.5, 4.5, 200))
plt.figure(figsize=(7, 6))
plt.contourf(gx, gy, f3(gx, gy), levels=40, cmap='coolwarm')
plt.colorbar(label='f(x, y)')
plt.plot(h_a[:, 0], h_a[:, 1], 'k.-', markersize=3, label='start (0.5, 0.5)')
plt.plot(h_b[:, 0], h_b[:, 1], 'g.-', markersize=3, label='start (3.5, 3.5)')
plt.scatter(*h_a[0], color='k', s=100, marker='*')
plt.scatter(*h_b[0], color='g', s=100, marker='*')
plt.legend(); plt.title('Titik awal beda → local minimum beda')
plt.show()
```

#### Output:
![alt text](./images/image-local-minimum.png)

---

## 7. 📝 Koneksi ke ML — Rangkuman

| Konsep kalkulus | Perannya di ML |
|---|---|
| Turunan / gradien | Arah update parameter model |
| $f'(x) = 0$ | Kondisi optimal (loss minimum) |
| Chain rule | Backpropagation di neural network |
| Learning rate $\alpha$ | Hyperparameter paling krusial saat training |
| Local vs global minimum | Kenapa training bisa "stuck" & kenapa ada Adam/momentum |
| Gradient checking numerik | Debugging implementasi backprop |

**TL;DR bab ini:** Loss function diturunkan → dapat gradien → parameter digeser melawan arah gradien sedikit demi sedikit → model belajar. Itu inti dari training hampir semua model ML modern, dari regresi linear sampai LLM.

**Lanjut ke:** Bab 2 (Aljabar Linear) — karena gradien dan parameter model itu hidupnya dalam bentuk vektor dan matriks.


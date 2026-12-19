# Panduan Lengkap: Enum, Middleware Authorization, dan Type Guard di TypeScript (Express.js)

> **Ringkasan Konteks:** Catatan ini merangkum cara mengelola `enum` dan `interface` lintas file, penerapannya pada *middleware* pengecekan hak akses (*role-based authorization*), skenario pengujian via *request body* (Apidog/Postman), serta konsep dan praktik terbaik **Type Guard** (`unknown` narrowing & *custom type predicate*) untuk mencegah *runtime crash*.

---

## Daftar Isi
1. [Aturan Export & Import Enum di TypeScript](#1-aturan-export--import-enum-di-typescript)
2. [Penerapan Enum pada Middleware Express](#2-penerapan-enum-pada-middleware-express)
3. [Alur Kerja Middleware & Skenario Testing (Apidog)](#3-alur-kerja-middleware--skenario-testing-apidog)
4. [Mengamankan `req.body` dengan `unknown` (Step-by-Step)](#4-mengamankan-reqbody-dengan-unknown-step-by-step)
5. [Konsep & Pentingnya Type Guard di TypeScript](#5-konsep--pentingnya-type-guard-di-typescript)

---

## 1. Aturan Export & Import Enum di TypeScript

Berbeda dengan `interface` yang hilang saat dikompilasi, `enum` di TypeScript dikompilasi menjadi objek JavaScript nyata saat *runtime*. Keputusan untuk meng-`export` bergantung pada kebutuhan file lain:

| Kondisi | Perlu `export`? | Penjelasan |
| :--- | :---: | :--- |
| Hanya dipakai sebagai tipe internal di 1 file yang sama | ❌ Tidak | File lain tidak bisa mengakses nilai seperti `Role.ADMIN`. |
| Nilainya dipakai file lain untuk logika (`if/else`, validasi) | ✅ **Wajib** | Dibutuhkan oleh *middleware*, *controller*, atau *unit test*. |

### Praktik Terbaik Penulisan Import
Pisahkan `interface` (tipe murni) dengan `enum` (nilai objek) menggunakan kata kunci `type` agar proses kompilasi lebih bersih dan efisien:

```typescript
// 'User' dihapus saat runtime, 'UserRole' tetap dipertahankan sebagai objek
import { type User, UserRole } from '../types/user.types';
```

### Alternatif Ringkas (String Literal Union)
Jika tidak membutuhkan objek `enum` saat *runtime*, gunakan *union type* langsung di dalam `interface`:
```typescript
export interface User {
  id: string;
  role: 'ADMIN' | 'USER'; // Tidak perlu membuat atau meng-export enum terpisah
}
```

---

## 2. Penerapan Enum pada Middleware Express

Struktur pemisahan file yang rapi untuk pengecekan hak akses (*authorization*):

### A. File Tipe (`src/types/user.types.ts`)
```typescript
export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
  GUEST = 'GUEST',
}

export interface User {
  id: string;
  username: string;
  role: UserRole;
}
```

### B. File Middleware (`src/middlewares/auth.middleware.ts`)
```typescript
import { Request, Response, NextFunction } from 'express';
import { type User, UserRole } from '../types/user.types';

export const requireAdmin = (req: Request, res: Response, next: NextFunction) => {
  const user: User = req.body; // Simulasi dari body (di production gunakan JWT/Session)

  if (user.role === UserRole.ADMIN) {
    return next(); // Lanjut ke controller
  }

  return res.status(403).json({
    message: 'Akses ditolak. Halaman ini khusus untuk Administrator.',
  });
};
```

### C. File Route (`src/routes/admin.route.ts`)
```typescript
import { Router, Request, Response } from 'express';
import { requireAdmin } from '../middlewares/auth.middleware';

const router = Router();

// Middleware dipasang sebelum controller utama
router.post('/test-admin', requireAdmin, (req: Request, res: Response) => {
  res.status(200).json({
    message: 'Berhasil masuk! Anda terverifikasi sebagai Admin.',
    dataUser: req.body,
  });
});

export default router;
```

---

## 3. Alur Kerja Middleware & Skenario Testing (Apidog)

### Alur Perjalanan Request
1. **Client mengirim request** (misal lewat Apidog/Postman) ke endpoint.
2. **Middleware mencegat di pintu masuk** sebelum menyentuh *controller* atau *database*:
   * Jika **Tidak Lolos** $\rightarrow$ Langsung diblokir (`400 Bad Request` / `403 Forbidden`).
   * Jika **Lolos** $\rightarrow$ Memanggil `next()` untuk meneruskan eksekusi ke *controller*.

> **Catatan Arsitektur:** Pada aplikasi nyata (*production*), jangan pernah mempercayai `role` yang dikirim dari `req.body` karena mudah dipalsukan oleh pengguna. Ambil data `user` dan `role` dari hasil verifikasi **JWT Token** (header `Authorization`) atau **Session Redis**.

### Skenario Uji Coba di Apidog
* **Endpoint:** `POST http://localhost:3000/test-admin`
* **Body Type:** `JSON` (Pastikan `app.use(express.json())` aktif di Express)

**1. Skenario Berhasil (`200 OK`)**
```json
{
  "id": "123",
  "username": "budi_santoso",
  "role": "ADMIN"
}
```

**2. Skenario Ditolak (`403 Forbidden`)**
```json
{
  "id": "123",
  "username": "budi_santoso",
  "role": "USER"
}
```

---

## 4. Mengamankan `req.body` dengan `unknown` (Step-by-Step)

Menulis `const user: User = req.body` secara langsung berbahaya karena TypeScript dipaksa percaya bahwa input dari luar pasti valid. Gunakan tipe `unknown` dan periksa propertinya secara bertahap (*Type Narrowing*):

```typescript
import { Request, Response, NextFunction } from 'express';
import { UserRole } from '../types/user.types';

export const requireAdmin = (req: Request, res: Response, next: NextFunction) => {
  // 1. Anggap input awal belum diketahui bentuknya
  const body: unknown = req.body;

  // 2. Pastikan body adalah object valid (bukan null, primitif, atau array)
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    return res.status(400).json({
      message: 'Format request body harus berupa JSON object.',
    });
  }

  // 3. Pastikan properti 'role' ada dan bertipe string
  if (!('role' in body) || typeof body.role !== 'string') {
    return res.status(400).json({
      message: 'Properti "role" wajib diisi dan harus berupa teks.',
    });
  }

  // 4. Pastikan nilai 'role' terdaftar di dalam Enum UserRole
  const validRoles = Object.values(UserRole) as string[];
  if (!validRoles.includes(body.role)) {
    return res.status(400).json({
      message: `Role '${body.role}' tidak valid. Gunakan: ${validRoles.join(', ')}.`,
    });
  }

  // 5. Cek hak akses ADMIN
  if (body.role === UserRole.ADMIN) {
    return next();
  }

  return res.status(403).json({
    message: `Akses ditolak. Role '${body.role}' tidak memiliki izin Admin.`,
  });
};
```

---

## 5. Konsep & Pentingnya Type Guard di TypeScript

**Type Guard** adalah pengecekan tipe data pada saat kode berjalan (*runtime*) yang sekaligus memberi kepastian kepada compiler TypeScript (*compile-time*) bahwa suatu variabel memiliki bentuk tertentu.

### Mengapa Sangat Penting?
1. **Menjembatani Compile-Time dan Runtime:** Semua `interface` dan `type` dihapus total saat TypeScript dikompilasi ke JavaScript. Type Guard menjadi pelindung nyata di JavaScript saat menerima data tak terduga dari API/client.
2. **Menghindari Bahaya `any`:** Tipe `any` mematikan seluruh sistem keamanan TypeScript. Kombinasi `unknown` + Type Guard menjaga keamanan tanpa mengorbankan fleksibilitas.
3. **Mengaktifkan *Type Narrowing* & *Autocomplete*:** Setelah variabel lolos Type Guard, editor otomatis mengenali struktur propertinya secara akurat.

### Jenis-Jenis Type Guard
* **`typeof`:** Mengecek tipe data primitif (`typeof x === 'string'`).
* **`in` / `instanceof`:** Mengecek properti objek (`'role' in body`) atau turunan *class* (`err instanceof Error`).
* **Custom Type Predicate (`data is Tipe`):** Fungsi khusus untuk memvalidasi objek kompleks yang bisa dipakai ulang (*reusable*).

### Contoh Reusable Custom Type Guard
```typescript
import { type User, UserRole } from '../types/user.types';

// Fungsi Type Guard dengan return type predicate 'data is User'
export function isUser(data: unknown): data is User {
  if (typeof data !== 'object' || data === null) return false;

  const candidate = data as Record<string, unknown>;

  return (
    typeof candidate.id === 'string' &&
    typeof candidate.username === 'string' &&
    typeof candidate.role === 'string' &&
    Object.values(UserRole).includes(candidate.role as UserRole)
  );
}

// Penggunaan yang bersih di dalam Middleware:
export const requireAdminClean = (req: Request, res: Response, next: NextFunction) => {
  if (!isUser(req.body)) {
    return res.status(400).json({ message: 'Format data user tidak valid.' });
  }

  // TypeScript 100% yakin req.body bertipe User di bawah baris ini
  if (req.body.role === UserRole.ADMIN) {
    return next();
  }

  return res.status(403).json({ message: 'Akses ditolak.' });
};
```

# Assignment 3 - Data Analyzer dengan JavaScript

---

> Catatan dari Mentor - Henry Rivardo
>
> Hallo, Selamat datang di Assignment 3. Pada tantangan ini, kamu akan membuat program yang membaca data penjualan, lalu menyajikan ringkasan statistiknya di console.
>
> Di dunia frontend, kamu akan sangat sering mengolah data dari API sebelum menampilkannya kepada pengguna. Karena itu, mohon luangkan waktu untuk memahami cara kerja setiap method yang kamu gunakan.
>
> Silakan kerjakan secara bertahap, dan jangan sungkan untuk bertanya apabila ada bagian yang belum jelas.
>

---

## Gambaran Umum

|                 |                                   |
| --------------- | --------------------------------- |
| Assignment      | 3                                 |
| Tech Stack      | JavaScript (Node.js)              |
| Bentuk Program  | Aplikasi console                  |
| Library Tambahan | Tidak diperlukan                 |

---

## Tujuan Pembelajaran

Setelah menyelesaikan assignment ini, kamu diharapkan mampu:

1. Mengolah array menggunakan `map`, `filter`, dan `reduce`
2. Memodelkan data menggunakan `class`
3. Menangani input tidak valid menggunakan `try/catch`
4. Menampilkan hasil di console secara rapi dan mudah dibaca

---

## Persiapan

Pastikan Node.js versi 18 atau yang lebih baru sudah terpasang di komputermu. Kamu dapat memeriksanya dengan perintah:

```bash
node -v
```

Kemudian jalankan program:

```bash
npm start
```

Jika persiapanmu benar, akan muncul tulisan `Jumlah data mentah: 12`.

---

## Struktur Folder

```
assignment_3/
├── src/
│   ├── data/
│   │   └── sales.js     # Data penjualan mentah, mohon tidak diubah
│   └── index.js         # Titik awal program
├── .gitignore
├── package.json
└── README.md
```

Kamu dipersilakan menambahkan file baru, misalnya folder `src/models/` untuk menyimpan class, agar kode lebih terorganisir.

---

## Ketentuan Assignment

### 1. Pemodelan Data dengan Class

Buat minimal dua class berikut:

| Class           | Tanggung Jawab                                                                  |
| --------------- | ------------------------------------------------------------------------------- |
| `Sale`          | Mewakili satu transaksi, memvalidasi datanya, dan menghitung subtotal transaksi |
| `SalesAnalyzer` | Menyimpan kumpulan transaksi yang valid dan menghitung statistiknya             |

### 2. Validasi dan Penanganan Error

Sebuah transaksi dianggap valid apabila memenuhi seluruh aturan berikut:

| Properti   | Aturan                        |
| ---------- | ----------------------------- |
| `id`       | String dan tidak kosong       |
| `product`  | String dan tidak kosong       |
| `category` | String dan tidak kosong       |
| `quantity` | Bilangan bulat lebih dari 0   |
| `price`    | Bertipe number dan lebih dari 0 |

Ketentuan penanganannya:

- Data yang tidak valid harus melempar error menggunakan `throw`, lalu ditangkap dengan `try/catch`
- Satu data yang tidak valid tidak boleh menghentikan program
- Setiap data yang ditolak ditampilkan beserta alasannya dengan pesan yang jelas
- Jika input bukan array, program menampilkan pesan error yang mudah dipahami
- Jika tidak ada data valid sama sekali, program tidak boleh menampilkan `NaN`, `Infinity`, atau crash

### 3. Pengolahan Data

- Gunakan `map`, `filter`, dan `reduce` untuk mengolah data
- Mohon tidak menggunakan `for`, `while`, `do...while`, `for...of`, atau `for...in`
- `forEach` hanya boleh digunakan untuk mencetak hasil, bukan untuk menghitung

### 4. Statistik yang Harus Dihasilkan

1. Jumlah transaksi valid dan jumlah transaksi yang ditolak
2. Total pendapatan
3. Rata-rata nilai per transaksi
4. Transaksi dengan nilai tertinggi dan terendah
5. Total pendapatan per kategori
6. Produk terlaris berdasarkan jumlah unit terjual
7. Daftar transaksi yang nilainya di atas rata-rata

Nilai transaksi (subtotal) dihitung dari `quantity` dikali `price`.

### 5. Tampilan di Console

- Pisahkan setiap bagian laporan dengan judul yang jelas
- Tampilkan nilai uang dalam format Rupiah, misalnya dengan `toLocaleString('id-ID')` atau `Intl.NumberFormat`
- Kamu boleh menggunakan `console.table` untuk data berbentuk daftar

---

## Contoh Output

Tata letaknya boleh berbeda sesuai kreativitasmu. Berikut hanya gambaran sebagian hasil:

```
===== DATA DITOLAK =====
- TRX-006: quantity harus bilangan bulat lebih dari 0
- ...

===== RINGKASAN =====
Transaksi valid    : ...
Transaksi ditolak  : ...
Total pendapatan   : Rp ...
Rata-rata          : Rp ...
```

Silakan hitung sebagian hasil secara manual untuk memastikan programmu sudah benar.

---

## Langkah Pengerjaan yang Disarankan

1. Buka `src/data/sales.js` dan temukan data mana saja yang tidak valid beserta alasannya
2. Buat class `Sale` lengkap dengan validasinya
3. Ubah data mentah menjadi objek `Sale` dan tangani error dengan `try/catch`
4. Buat class `SalesAnalyzer`, lalu kerjakan statistik satu per satu
5. Rapikan tampilan laporan di console
6. Uji kasus khusus, misalnya array kosong atau input yang bukan array

---

## Checklist Sebelum Submit

- [ ] Program berjalan dengan `npm start` tanpa crash
- [ ] Data dimodelkan menggunakan class
- [ ] Pengolahan data memakai `map`, `filter`, dan `reduce`
- [ ] Tidak ada perulangan manual
- [ ] Data tidak valid ditangani dengan `try/catch`
- [ ] Ketujuh statistik sudah ditampilkan
- [ ] Output rapi dan mudah dibaca
- [ ] Project sudah di-push ke GitHub

---

## Kriteria Penilaian

| Kriteria                                   | Bobot |
| ------------------------------------------ | ----- |
| Kebenaran hasil statistik                  | 30%   |
| Penggunaan `map`, `filter`, dan `reduce`   | 25%   |
| Pemodelan data dengan class                | 20%   |
| Validasi dan penanganan error              | 15%   |
| Kerapian kode, output, dan riwayat commit  | 10%   |

---

## Tantangan Tambahan (Opsional)

- Mengurutkan kategori dari pendapatan tertinggi ke terendah
- Membuat class error sendiri, misalnya `ValidationError extends Error`
- Menampilkan 3 produk dengan pendapatan terbesar

---

## Referensi

| Topik     | Link                                                                                      |
| --------- | ----------------------------------------------------------------------------------------- |
| map       | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map    |
| filter    | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter |
| reduce    | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce |
| Class     | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes                  |
| try/catch | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch   |

---

Semangat belajar, kamu pasti bisa.

Henry Rivardo - Mentor Software Engineer

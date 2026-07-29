# Laporan Singkat Pertemuan 3

**Nama:** Fazilatun Nisa Muslimah  
**NIM:** 20250140119  
**Kelas:** A  

## 1. Deskripsi Halaman

Halaman yang saya buat bernama **UsahAI**, yaitu prototipe website asisten digital yang ditujukan untuk membantu pelaku UMKM dalam mengembangkan promosi usahanya.

Website ini merupakan pengembangan dari tugas Pertemuan 2 yang sebelumnya berfokus pada struktur HTML semantik dan aksesibilitas form. Pada Pertemuan 3, halaman tersebut dikembangkan menggunakan CSS3 agar memiliki tampilan yang lebih rapi, menarik, dan responsif pada perangkat desktop maupun mobile.

Halaman UsahAI memiliki beberapa bagian, yaitu navigasi, hero section, contoh hasil AI, daftar fitur, cara kerja, form konsultasi, catatan penggunaan AI, dan footer. Fitur yang ditampilkan meliputi ide konten, deskripsi produk, strategi promosi, caption media sosial, target pasar, dan pemeriksaan informasi.

Desain menggunakan kombinasi warna cocoa, rust, noonday blue, dusty taupe, dan topaz orange. Kombinasi warna tersebut digunakan agar website memiliki tampilan yang hangat, kreatif, tetapi tetap terlihat profesional dan mudah dibaca.

## 2. Penerapan CSS

| Konsep CSS | Bagian yang Digunakan | Penjelasan Singkat |
|---|---|---|
| Box model | Seluruh elemen, kartu fitur, form, hero card, tombol, dan catatan | Box model digunakan untuk mengatur margin, padding, border, ukuran, border-radius, dan jarak antarelemen. Selector universal menggunakan `box-sizing: border-box` agar ukuran elemen lebih mudah dikendalikan. |
| Flexbox | Header, navigasi, tombol hero, daftar keunggulan, bagian radio button, kartu cara kerja, dan footer | Flexbox digunakan untuk menyusun elemen dalam satu arah, baik secara horizontal maupun vertikal. Properti yang digunakan antara lain `display: flex`, `align-items`, `justify-content`, `gap`, `flex-wrap`, dan `flex-direction`. |
| CSS Grid | Hero section, daftar fitur, bagian cara kerja, detail contoh hasil, form row, konsultasi, dan catatan | CSS Grid digunakan untuk membuat susunan dua atau tiga kolom pada desktop. Grid juga membantu membuat ukuran kartu lebih konsisten dan mudah diubah menjadi satu kolom pada layar kecil. |
| Media query | Tampilan tablet dan mobile | Media query digunakan pada ukuran maksimal `950px` dan `680px`. Layout beberapa kolom diubah menjadi dua atau satu kolom, sedangkan navigasi, tombol, radio button, dan footer disusun secara vertikal agar tetap rapi pada layar kecil. |

## 3. Screenshot

### Tampilan Desktop

![Screenshot tampilan desktop UsahAI](screenshot-desktop.png)

### Tampilan Mobile

![Screenshot tampilan mobile UsahAI](screenshot-mobile.png)

## 4. Refleksi

### 1. Bagian CSS apa yang paling sulit?

Bagian CSS yang paling sulit menurut saya adalah mengatur perubahan layout dari desktop ke mobile. Saya harus memastikan bagian yang awalnya memiliki dua atau tiga kolom dapat berubah menjadi satu kolom tanpa membuat elemen bertumpuk atau melebar ke samping. Selain itu, saya juga perlu menyesuaikan ukuran teks, padding, jarak antarelemen, tombol, dan form agar tetap nyaman digunakan pada layar ponsel.

### 2. Apa perbedaan penggunaan Flexbox dan Grid pada halaman Anda?

Flexbox saya gunakan untuk menyusun elemen dalam satu arah, misalnya pada header, navigasi, tombol hero, pilihan radio, kartu cara kerja, dan footer. Flexbox memudahkan pengaturan posisi elemen secara horizontal atau vertikal.

Sementara itu, CSS Grid saya gunakan untuk membuat layout yang memiliki baris dan kolom, seperti hero section, daftar kartu fitur, bagian konsultasi, dan detail contoh hasil AI. Grid lebih sesuai untuk menyusun beberapa elemen dalam layout dua dimensi.

### 3. Apa yang Anda ubah agar tampilan mobile lebih rapi?

Agar tampilan mobile lebih rapi, saya mengubah layout dua dan tiga kolom menjadi satu kolom. Navigasi, tombol, pilihan skala usaha, dan footer juga diubah menjadi susunan vertikal. Padding pada section dan kartu dikurangi agar tidak terlalu sempit, sedangkan tombol dibuat memenuhi lebar bagian agar lebih mudah digunakan melalui layar sentuh.

Saya juga memastikan tidak ada elemen yang melebar keluar layar sehingga pengguna tidak perlu menggeser halaman secara horizontal.

### 4. Bagaimana desain responsif membantu pengguna yang memakai perangkat berbeda?

Desain responsif membantu pengguna karena tampilan website dapat menyesuaikan ukuran dan susunan elemen berdasarkan perangkat yang digunakan. Pengguna desktop dapat melihat lebih banyak informasi dalam beberapa kolom, sedangkan pengguna ponsel mendapatkan tampilan satu kolom yang lebih mudah dibaca dan disentuh.

Dengan demikian, informasi, tombol, navigasi, dan form konsultasi tetap dapat digunakan dengan nyaman tanpa bergantung pada satu ukuran layar saja.
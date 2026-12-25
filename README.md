# Modul 4 - Pemrograman Lanjutan

Repositori ini berisi contoh program Python untuk mempelajari modul, paket, library bawaan, dan library pihak ketiga. Materi disusun sederhana supaya mudah diikuti oleh pemula.

## Tentang Project

Beberapa contoh yang ada di project ini antara lain:

- Membuat dan menggunakan modul sendiri.
- Mengimport modul bawaan Python seperti `math` dan `datetime`.
- Menggunakan alias saat mengimport modul.
- Membuat dan menggunakan package sederhana.
- Menggunakan library pihak ketiga `requests`.
- Membuat program kalkulator sederhana.

## Persyaratan

- Python 3
- Library `requests` untuk file yang mengakses internet

Untuk mengecek Python yang terpasang, buka terminal/Command Prompt dan jalankan:

```bash
python --version
```

## Cara Menjalankan Project

1. Unduh atau clone repositori ini.
2. Buka folder project melalui terminal atau Command Prompt.
3. Jalankan file Python yang ingin dipelajari, misalnya:

```bash
python main.py
```

Contoh file lain:

```bash
python AliasingModul.py
python PaketModulBawaan.py
python main_package.py
```

## Instalasi Library Requests

Beberapa file menggunakan library `requests` untuk mengirim permintaan ke internet. Jika library tersebut belum terpasang, jalankan:

```bash
python -m pip install requests
```

## Contoh Kalkulator

File `main.py` menggunakan fungsi yang ada di `matematika.py` untuk melakukan penjumlahan, pengurangan, perkalian, dan pembagian.

Jalankan:

```bash
python main.py
```

Ikuti pilihan dan masukkan angka yang diminta oleh program.

## Struktur Folder

```text
Modul4_M_Rizky_Daemawan/
|-- AliasingModul.py
|-- ContohTipeData.py
|-- ImportModul_BuiltIn.py
|-- ImportModul_math.py
|-- InstalPaketPIP.py
|-- LatihanImportDateTime.py
|-- LatihanImportMath.py
|-- PaketModulBawaan.py
|-- TestRequest.py
|-- expl.py
|-- main.py
|-- main_package.py
|-- matematika.py
`-- my_package/
    |-- __init__.py
    `-- modul1.py
```

## Penjelasan Singkat

- **Modul** adalah file Python yang berisi fungsi atau kode yang dapat dipanggil dari file lain.
- **Package** adalah kumpulan modul yang biasanya berada dalam satu folder dan memiliki file `__init__.py`.
- **Library bawaan** adalah modul yang sudah disediakan Python, contohnya `math` dan `datetime`.
- **Library pihak ketiga** adalah library buatan pihak lain yang perlu diinstal terlebih dahulu, contohnya `requests`.

## Catatan

Beberapa file yang menggunakan internet membutuhkan koneksi internet aktif. Jika program menampilkan pesan gagal, periksa koneksi internet dan pastikan library `requests` sudah terpasang.

## Lisensi

Belum ada lisensi yang ditentukan untuk project ini.

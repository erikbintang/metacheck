# metacheck

Pemeriksa metadata sensitif di foto, PDF, dan dokumen Office. Ditulis dengan Python, untuk Linux.

File yang kamu bagikan bisa menyimpan lokasi GPS, nama penulis, atau tipe perangkat. `metacheck` menampilkan data tersebut dan bisa membuat salinan yang sudah dibersihkan.

## Fitur

- Memindai satu file atau satu folder beserta subfoldernya
- Memberi tingkat risiko: `TINGGI`, `SEDANG`, `RENDAH`
- Menyimpan laporan ke CSV
- Membuat salinan bersih tanpa mengubah file asli

**Format:** JPG, PNG, TIFF, WEBP, PDF, DOCX, XLSX, PPTX

## Instalasi

```bash
git clone https://github.com/erikbintang/metacheck.git
cd metacheck
```

Debian, Ubuntu, atau Kali:

```bash
sudo apt install python3-pil python3-pypdf
```

Atau pakai virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pillow pypdf
```

## Tutorial

### 1. Periksa file

```bash
python3 metacheck.py foto.jpg
python3 metacheck.py ~/Pictures
```

Contoh hasil:

```
liburan.jpg
  [TINGGI] GPS: -8.65000, 115.21000
  [RENDAH] Perangkat: Samsung A54

Diperiksa: 1 file | Temuan: 2 | Risiko tinggi: 1
```

### 2. Simpan laporan

```bash
python3 metacheck.py ~/Pictures --csv laporan.csv
```

### 3. Bersihkan metadata

```bash
python3 metacheck.py ~/Pictures --bersihkan ~/bersih
```

Gunakan folder baru yang terpisah dari folder asli. Salinan hanya dibuat untuk file yang berhasil dibaca.

### 4. Pastikan hasilnya

```bash
python3 metacheck.py ~/bersih
```

## Arti tingkat risiko

| Tingkat | Contoh data | Dampak |
|---|---|---|
| TINGGI | Koordinat GPS | Lokasi rumah atau aktivitas bisa diketahui |
| SEDANG | Nama penulis, organisasi, nomor seri, waktu foto | Bisa dipakai untuk profiling dan phishing |
| RENDAH | Software, tipe perangkat, judul | Memberi petunjuk tentang sistem yang dipakai |

## Keterbatasan

- HEIC dan format Office lama (`.doc`, `.xls`, `.ppt`) belum didukung.
- Hanya kolom metadata utama yang diperiksa. Hasil kosong tidak menjamin file bersih total.
- Pembersihan Office hanya menghapus properti dokumen. Komentar, *track changes*, dan metadata gambar di dalam dokumen masih ada.
- JPG dan WEBP disimpan ulang sehingga kualitasnya bisa sedikit turun.

## Etika penggunaan

Gunakan hanya pada file milik sendiri atau yang sudah mendapat izin untuk diperiksa.

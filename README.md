# Koneksi Database — Praktikum Pemrograman Mobile (Pertemuan 8)

Aplikasi Android sederhana untuk menyimpan **biodata** ke database lokal **SQLite**, lengkap dengan
empat layar: daftar biodata, tambah, lihat detail, dan update. Dibuat mengikuti modul praktikum
Pemrograman Mobile Pertemuan 8 (Koneksi Database).

## Konsep yang dipakai

| Konsep | Penjelasan singkat |
|---|---|
| `SQLiteOpenHelper` | Kelas bantu untuk membuat (`onCreate`) dan memutakhirkan (`onUpgrade`) database. |
| `SQLiteDatabase` | Obyek database yang memberi akses baca/tulis. |
| `execSQL()` | Menjalankan perintah SQL langsung (INSERT, UPDATE, DELETE, CREATE TABLE). |
| `rawQuery()` | Menjalankan SELECT dan mengembalikan `Cursor`. |
| `Cursor` | Penunjuk baris hasil query; dibaca dengan `getString(index)`. |
| `ListView` + `ArrayAdapter` | Menampilkan daftar biodata. |
| `AlertDialog` | Menu pilihan saat sebuah item biodata diketuk. |

## Struktur project

```
app/src/main/
├── java/com/example/koneksidatabase/
│   ├── DataHelper.java     # SQLiteOpenHelper: buat tabel + data awal
│   ├── MainActivity.java   # daftar biodata + dialog pilihan
│   ├── Buat.java           # form tambah biodata
│   ├── Lihat_Bio.java      # menampilkan satu biodata
│   └── Update.java         # form ubah biodata
└── res/
    ├── layout/
    │   ├── activity_main.xml
    │   ├── activity_buat.xml
    │   ├── activity_update.xml
    │   └── activity_lihat_bio.xml
    └── menu/main.xml
    └── drawable/ic_baseline_add_circle_24.xml
```

## Skema database

Nama database: `biodatadiri.db`, versi 1, nama tabel `biodata`.

```sql
create table biodata(
  no integer primary key,
  nama text null,
  tgl text null,
  jk text null,
  alamat text null
);
```

Data awal yang diisikan otomatis:

| no | nama | tgl | jk | alamat |
|---|---|---|---|---|
| 1001 | Fathur | 1994-02-03 | Laki-laki | Jakarta |

## Cara kerja tiap file

**`DataHelper.java`** — membuat tabel dan mengisi satu baris contoh saat database pertama kali dibuat.
Database bisa minta baca (`getReadableDatabase()`) atau tulis (`getWritableDatabase()`).

**`MainActivity.java`** — menyimpan referensi statis `ma` supaya activity lain bisa meminta daftar
di-*refresh*. `RefreshList()` menjalankan `select * from biodata`, menaruh `cursor.getString(1)` (nama)
ke `ArrayAdapter`, lalu dipasang ke `ListView`. Mengetuk item memunculkan `AlertDialog` "Pilihan"
berisi **Lihat Biodata**, **Update Biodata**, dan **Hapus Biodata**; nama biodata dikirim ke activity
tujuan lewat `putExtra("nama", ...)`. Tombol **Buat Biodata Baru** membuka `Buat`.

**`Buat.java`** — lima `EditText` (`editText1..5`). Tombol **Simpan** menjalankan
`insert into biodata (...) values (...)`, memanggil `MainActivity.ma.RefreshList()`, lalu `finish()`.

**`Lihat_Bio.java`** — `select * from biodata where nama='...'`, lalu lima `TextView`
(`textViewliat1..5`) diisi dengan `cursor.getString(0..4)`.

**`Update.java`** — field terisi dari data lama, tombol **Update** menjalankan
`update biodata set ... where no='...'` lalu me-refresh daftar.

## Cara menjalankan

1. Buka folder ini di Android Studio.
2. Tunggu Gradle sync selesai.
3. Jalankan `app` (tombol **Run** atau `Shift+F10`) pada emulator/HP.

Atau lewat terminal:

```bash
./gradlew installDebug
```

## Hasil yang diharapkan

1. Layar awal menampilkan satu data contoh: **Fathur**.
2. Ketuk **Buat Biodata Baru** → isi nomor, nama, tanggal, jenis kelamin, alamat → **Simpan** →
   nama baru muncul di daftar.
3. Ketuk salah satu nama → **Lihat Biodata** menampilkan semua field.
4. **Update Biodata** mengubah data, **Hapus Biodata** menghilangkannya dari daftar.

## Catatan versi

Modul menulis konfigurasi lama (Groovy `build.gradle`, `compileSdk 32`, library `com.android.support`).
Project ini memakai perkakas yang lebih baru agar bisa di-build di Android Studio sekarang, tanpa
mengubah logika program:

| Modul | Project ini |
|---|---|
| `build.gradle` (Groovy) | `build.gradle.kts` (Kotlin DSL) |
| `compileSdk 32` | `compileSdk 37` |
| Java 8 | Java 17 |
| `com.android.support:appcompat-v7:28.0.0` | `androidx.appcompat` |
| `Theme.AppCompat.Light.DarkActionBar` | sama (dipertahankan) |
| `minSdk 21`, `targetSdk 32` | sama |
| applicationId `com.praktikum.myprofile` | sama |

Semua id resource (`editText1..5`, `listView1`, `textViewliat1..5`, `button1/2`) dan alur antar
activity dibuat identik dengan modul.

## Lisensi

Dibuat untuk keperluan praktikum mata kuliah Pemrograman Mobile.

# Bedah kode alat

| File | Isinya |
|---|---|
| `include/jadwal.h` | menyimpan dan menghitung jadwal |
| `include/perintah.h` | memeriksa jawaban dari server |
| `src/main.cpp` | Wi-Fi, relay, tombol, dan jam |

Dua yang pertama tidak menyentuh pin atau jam. Karena itu keduanya bisa diuji di laptop, tanpa papan.

## 1. Satu jadwal, tiga angka

```cpp
struct Rentang {
  uint8_t hari;     // satu bit per hari, bit 0 = Senin
  int16_t mulai;    // menit sejak pukul 00.00
  int16_t selesai;  // lebih kecil dari mulai berarti besoknya
};
```

**Jam disimpan sebagai menit.** Jam 22.00 menjadi 22 x 60 = 1320, dan jam 04.30 menjadi 4 x 60 + 30 = 270. Satu angka lebih gampang dihitung daripada jam dan menit yang terpisah.

**Hari disimpan sebagai tujuh saklar.** Satu `uint8_t` punya 8 bit, dan tiap bit bisa 1 atau 0:

| Bit | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| Hari | Minggu | Sabtu | Jumat | Kamis | Rabu | Selasa | Senin |
| Semua kecuali Sabtu | 1 | 0 | 1 | 1 | 1 | 1 | 1 |

Dua baris ini yang memakainya:

```cpp
      r.hari |= 1 << (h.as<int>() - 1);
```

Artinya: nyalakan saklar untuk hari itu. Dikurangi 1 karena AI menghitung dari 1, sedangkan bit dari 0.

```cpp
        if (!(r.hari >> h & 1)) continue;
```

Artinya: saklar hari itu mati? Lewati.

## 2. Jangan percaya jawaban AI

"22:00" harus diubah menjadi 1320, tapi bagaimana kalau isinya "25:99" atau "malam"?

```cpp
inline int bacaJam(const char *s) {
  if (strlen(s) != 5 || s[2] != ':') return -1;
  for (int i : {0, 1, 3, 4}) if (s[i] < '0' || s[i] > '9') return -1;
  int jam = (s[0] - '0') * 10 + s[1] - '0', menit = (s[3] - '0') * 10 + s[4] - '0';
  return jam < 24 && menit < 60 ? jam * 60 + menit : -1;
}
```

- Baris pertama: harus 5 huruf, dan yang ketiga titik dua.
- Baris kedua: sisanya harus angka.
- Baris ketiga: `'2' - '0'` mengubah huruf "2" menjadi angka 2.
- Baris terakhir: jam harus di bawah 24, dan menit di bawah 60.

Ada yang salah? Hasilnya -1, dan **seluruh** jadwalnya ditolak. Setengah jadwal lebih membingungkan daripada tidak ada jadwal.

Server sudah menyaring, kenapa diperiksa lagi? Karena yang menggerakkan relay itu alat. Pemeriksaan terakhir harus ada di tempat yang bertindak.

## 3. Sisa berapa menit?

Inilah inti programnya, `sisaJadwal`:

```cpp
      int lama = r.selesai - r.mulai;
      if (lama <= 0) lama += SEHARI;  // lewat tengah malam
```

Jadwal 22.00 sampai 04.30: 270 - 1320 = -1050. Hasilnya minus, berarti selesainya besok, jadi ditambah sehari (1440). Lamanya 390 menit, atau 6 jam 30 menit.

```cpp
        int lewat = (kini + total - (h * SEHARI + r.mulai) + 2 * SEMINGGU) % SEMINGGU;
        if (lewat < lama) { total += lama - lewat; ketemu = true; }
```

`kini` adalah menit sejak Senin pukul 00.00. `lewat` adalah sudah berapa menit sejak jadwal itu mulai.

Contohnya Selasa jam 01.00, untuk jadwal Senin malam:

1. `kini` = 1 hari + 1 jam = 1440 + 60 = 1500
2. Mulainya Senin 22.00 = 0 + 1320 = 1320
3. `lewat` = 1500 - 1320 = 180 menit
4. 180 lebih kecil dari 390, jadi masih di dalam jadwal
5. Sisanya 390 - 180 = **210 menit**

**Untuk apa `% SEMINGGU`?** Supaya Minggu malam bisa menyambung ke Senin pagi. Seminggu itu 10080 menit, dan setelah habis hitungannya kembali ke 0, seperti jarum jam. Ditambah `2 * SEMINGGU` supaya angkanya tidak minus sebelum dibagi.

**Untuk apa `total`?** Dua jadwal yang bersambung, misalnya 20.00 sampai 22.00 dan 22.00 sampai 23.00, dihitung menjadi satu. Jadi kipasnya tidak mati lalu menyala lagi.

## 4. Menyalakan sekali saja

```cpp
void ikutiJadwal() {
  struct tm t;
  if (!getLocalTime(&t, 0)) return;  // jamnya belum diketahui
  int hari = (t.tm_wday + 6) % 7;    // Senin = 0
  int kini = hari * SEHARI + t.tm_hour * 60 + t.tm_min;
  int sisa = sisaJadwal(jadwal, kini);
  if (sisa && !sedangJadwal) {
    nyalakan(max(1, sisa * 60 - t.tm_sec));
    Serial.printf("jadwal: nyala %d menit\n", sisa);
  }
  sedangJadwal = sisa > 0;
}
```

- **Jamnya belum diketahui?** Berhenti di sini. Lebih baik diam daripada menebak.
- **`tm_wday` menghitung dari Minggu = 0**, sedangkan kita dari Senin = 0. Ditambah 6 lalu sisa bagi 7 menggesernya.
- **`!sedangJadwal`** berarti rentangnya baru saja dimasuki. Tanpa ini, kipasnya dinyalakan lagi setiap detik, dan tombol BOOT tidak ada gunanya.
- **`- t.tm_sec`** mengurangi detik yang sudah lewat, supaya matinya tepat di pergantian menit.

`nyalakan` sekaligus memasang batas waktu di relay. Jadi matinya tidak menunggu perintah lagi.

## 5. Tidak hilang waktu listrik mati

Variabel biasa hilang waktu listrik mati. `Preferences` menyimpannya di flash:

```cpp
void pakaiJadwal(const Jadwal &baru) {
  jadwal = baru;
  simpanan.putBytes("jadwal", &jadwal, sizeof jadwal);
  sedangJadwal = false;
  ikutiJadwal();
}
```

Waktu alat menyala, `setup` membacanya lagi, dan **memeriksanya lagi**:

```cpp
  bool utuh = simpanan.isKey("jadwal") && simpanan.getBytes("jadwal", &lama, sizeof lama) == sizeof lama;
  if (utuh && lama.jumlah >= 0 && lama.jumlah <= JADWAL_TERBANYAK && !jadwalKelamaan(lama)) jadwal = lama;
```

Ukurannya beda, misalnya karena kalian mengubah `struct`-nya? Dianggap tidak ada jadwal.

## 6. Mengambil jam

```cpp
    if (tersambung) configTzTime(ZONA, "time.google.com", "pool.ntp.org");  // jam dari internet
```

Dipanggil setiap Wi-Fi tersambung. Yang kedua cadangan. Awalnya kami memakai `id.pool.ntp.org`, tapi sering tidak menjawab, jadi alatnya terlambat tahu jam.

## 7. Bertanya, lalu menunggu "ya"

```cpp
  Jadwal menunggu = draf;
  draf = Jadwal();  // "ya" cuma berlaku untuk pertanyaan yang baru saja
```

Setiap pesan masuk, drafnya langsung dikosongkan. Jadi kalau kalian membuat jadwal, lalu mengirim pesan lain, `ya` sesudahnya tidak lagi memasang jadwal yang sudah terlupakan.

```cpp
    case YA:
      if (!menunggu.jumlah) return "Tidak ada jadwal yang menunggu jawaban.";
      pakaiJadwal(menunggu);
      return "Jadwal dipakai. " + keadaan();
```

## 8. Dua tugas yang terpisah

Menunggu pesan bisa sampai 20 detik. Kalau jadwalnya dihitung di tempat yang sama, kipasnya bisa terlambat. Jadi ada `tungguPesan` untuk bertanya ke server, dan `loop` untuk relay, tombol, dan jadwal.

Yang boleh menggerakkan relay cuma `loop`. Penjelasan lengkapnya ada di [episode 4](https://hendrieepis.github.io/esp32-kipas-dari-kampus/cara-kerja/#kenapa-ada-dua-tugas-di-alat).

## Menguji hitungannya di laptop

Setelah program pernah di-build, jalankan ini di Linux:

```bash
g++ -std=c++17 -Wall -I include -I .pio/libdeps/c6/ArduinoJson/src uji/uji.cpp -o /tmp/uji && /tmp/uji
```

Menunggu seminggu untuk melihat jadwal hari Minggu itu lama. Di laptop, selesai dalam sekejap.

[Coba tantangannya](tantangan.md){ .tombol }

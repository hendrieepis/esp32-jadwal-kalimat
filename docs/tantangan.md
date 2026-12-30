# Tantangan

Dari yang paling mudah. Ketiganya sudah dicoba, dan cara membuktikannya ada di tiap bagian.

## 1. Kata buatan kalian sendiri

AI tahu "subuh" itu 04:30 karena ditulis di `ATURAN`. Tambahkan kebiasaan kalian, misalnya jam belajar. Di `server/Kode.gs`, cari baris yang diakhiri `magrib 18:00.`, lalu tambahkan di belakangnya:

```text
Jam belajar 19:00 sampai 21:00.
```

Terbitkan **New version**. Alatnya tidak perlu di-upload.

**Coba buktikan:** kirim `hari kerja nyalain pas jam belajar`. Alatnya harus bertanya: Senin sampai Jumat, 19.00 sampai 21.00.

## 2. Batas yang lebih pendek

Sekarang kipas boleh menyala paling lama 12 jam sekali jalan. Ubah `JADWAL_TERLAMA` di `include/jadwal.h` menjadi 300, atau 5 jam, lalu upload.

**Coba buktikan:** jadwal jam 10 malam sampai jam setengah lima pagi ditolak, tapi sampai jam 3 pagi diterima.

Balasannya masih bilang "Paling lama 12 jam". Cari di `src/main.cpp`, lalu perbaiki.

## 3. "Besok jam 7 nyalain"

Ini tantangan dari videonya. Sekarang alatnya menolak, karena cuma mengenal jadwal yang berulang. Coba pikirkan dulu sendiri: **apa saja yang kurang?**

<details markdown="1">
<summary>Lihat jawabannya</summary>

Ada tiga yang kurang:

- AI tidak tahu sekarang hari apa, jadi tidak tahu "besok" itu hari apa,
- jawaban `sekali` belum membawa jam,
- alat belum punya tempat untuk jadwal yang dibuang setelah dipakai.

</details>

### Di server

Beri tahu AI waktu sekarang. Di `layani`, ganti baris `return tanyaAI(pesan.text);` dengan:

```js
  const kini = Utilities.formatDate(new Date(), "Asia/Jakarta", "u HH:mm").split(" ");  // u: 1 Senin sampai 7 Minggu
  return tanyaAI("(Sekarang hari " + kini[0] + " jam " + kini[1] + ") " + pesan.text);
```

Di `ATURAN`, ganti baris `{"kipas":"sekali"}` dengan:

```text
{"kipas":"sekali","isi":[{"hari":[3],"mulai":"07:00","selesai":"08:00"}]} kalau waktunya nanti tapi cuma sekali, misalnya besok jam 7 atau nanti malam. Harinya satu saja, dihitung dari waktu sekarang di awal kalimat. Kalau selesainya tidak disebut, satu jam setelah mulai.
```

Di `rapikan`, `sekali` sekarang membawa isi seperti `jadwal`:

```js
  if (["mati", "cek", "lihat", "hapus"].includes(j.kipas)) return { kipas: j.kipas };
  if (["jadwal", "sekali"].includes(j.kipas) && Array.isArray(j.isi) && j.isi.length <= 6)
    return { kipas: j.kipas, isi: j.isi.map((r) => ({ hari: r.hari.map(Number), mulai: jam(r.mulai), selesai: jam(r.selesai) })) };
```

### Di `include/perintah.h`

Hapus `{"sekali", SEKALI}, ` dari daftar `POLOS`, lalu ganti bagian `jadwal` menjadi:

```cpp
  bool sekali = !strcmp(kipas, "sekali");
  if (sekali || !strcmp(kipas, "jadwal")) {
    if (bacaJadwal(j["isi"], p.jadwal)) p.aksi = jadwalKelamaan(p.jadwal) ? KELAMAAN : sekali ? SEKALI : JADWAL;
    return p;
  }
```

### Di `src/main.cpp`

Tambahkan tempatnya, di atas `Jadwal jadwal, draf;`:

```cpp
Jadwal sekali;              // dipakai satu kali, lalu dibuang
bool drafSekali = false, sedangSekali = false;
```

Di akhir `ikutiJadwal`, setelah `sedangJadwal = sisa > 0;`:

```cpp
  int sisaSekali = sisaJadwal(sekali, kini);
  if (sisaSekali && !sedangSekali) nyalakan(max(1, sisaSekali * 60 - t.tm_sec));
  if (!sisaSekali && sedangSekali) {  // sudah lewat, jangan diulang minggu depan
    sekali = Jadwal();
    simpanan.putBytes("sekali", &sekali, sizeof sekali);
  }
  sedangSekali = sisaSekali > 0;
```

Di `jalankan`, hapus baris `case SEKALI` yang lama, lalu ganti awal `case JADWAL`:

```cpp
    case SEKALI:
    case JADWAL:
      drafSekali = p.aksi == SEKALI;
      draf = p.jadwal;
```

Di `case YA`, ganti `pakaiJadwal(menunggu);` dengan:

```cpp
      if (drafSekali) {
        sekali = menunggu;
        simpanan.putBytes("sekali", &sekali, sizeof sekali);
        sedangSekali = false;
        ikutiJadwal();
      } else pakaiJadwal(menunggu);
```

Ganti `case HAPUS`, supaya yang sekali jalan ikut terhapus:

```cpp
    case HAPUS:
      sekali = Jadwal();
      simpanan.putBytes("sekali", &sekali, sizeof sekali);
      pakaiJadwal(Jadwal());
      return "Jadwal dihapus. " + keadaan();
```

Terakhir, di `setup`, sebelum `WiFi.begin`:

```cpp
  if (simpanan.isKey("sekali")) simpanan.getBytes("sekali", &sekali, sizeof sekali);
```

Upload alatnya, lalu terbitkan **New version** di server. Kalau cuma salah satu, "besok" belum dimengerti.

**Coba buktikan:** kirim `besok jam 7 pagi nyalain`. Alatnya harus bertanya dengan nama hari besok, 07.00 sampai 08.00.

### Masih ada celahnya

Alatnya mencatat **hari**, bukan tanggal. Kalau listriknya mati sepanjang jam 7 sampai jam 8, jadwalnya tidak sempat dibuang, lalu kipasnya menyala **minggu depan**.

Bisa memperbaikinya? Petunjuk: simpan juga kapan jadwal itu harus kedaluwarsa, memakai `time(NULL)`.

Satu lagi: karena AI sekarang tahu jam, "aku pulang sejam lagi, gerah banget" kadang dibaca sebagai perintah untuk nanti, bukan sekarang. Menurut kalian, mana yang lebih masuk akal? Tulis pilihan kalian di `ATURAN`.

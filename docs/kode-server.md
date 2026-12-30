# Bedah kode server

Semuanya ada di satu file, `server/Kode.gs`. Bahasanya JavaScript. Halaman ini mengikuti perjalanan satu pesan, dari masuk sampai keluar.

## 1. Pintu masuk

Setiap alat mengetuk alamat server, Google menjalankan `doPost`. Pekerjaan sebenarnya ada di `layani`:

```js
function layani(isi) {
  let p;
  try { p = JSON.parse(isi) || {}; } catch (_) { return { galat: "bentuk" }; }
  if (!kartuCocok(p.alat, p.kartu)) return { galat: "kartu" };
  if (!rahasia("ID_PEMILIK")) return { galat: "pemilik" };
  if (typeof p.balas === "string" && p.balas) kirimBalasan(p.balas.slice(0, 600));
  const pesan = ambilPesan();
  if (!pesan) return { kosong: true };
  if (pesan.text.length > 200) return { kipas: "tolak" };
  const jawab = pesan.text.trim().toLowerCase().replace(/[.!]+$/, "");
  for (const kipas in JAWABAN) if (JAWABAN[kipas].includes(jawab)) return { kipas };
  if (!ambilJatah(p.alat)) return { galat: "jatah" };
  return tanyaAI(pesan.text);
}
```

Bacanya dari atas ke bawah, seperti satpam yang memeriksa berurutan:

1. Kirimannya bisa dibaca? Kalau tidak, berhenti.
2. Kartunya cocok? Kalau tidak, berhenti. Telegram dan AI belum disentuh sama sekali.
3. Alat membawa balasan untuk kalian? Kirimkan dulu.
4. Ada pesan baru? Kalau kosong, bilang kosong.
5. Pesannya lebih dari 200 huruf? Tolak, supaya saldo tidak habis untuk satu pesan.
6. Isinya cuma "ya" atau "tidak"? Jawab langsung, tanpa AI.
7. Jatah hari ini masih ada? Baru bertanya ke AI.

**Kenapa AI paling akhir?** Karena cuma langkah itu yang berbayar.

## 2. Mengenali "ya" tanpa AI

```js
const JAWABAN = {                  // dijawab tanpa AI, jadi tidak memakai saldo
  ya: ["ya", "iya", "y", "ok", "oke", "betul", "benar"],
  batal: ["tidak", "nggak", "gak", "enggak", "batal", "salah", "jangan"],
};
```

Sebelum dicocokkan, pesannya dirapikan: spasi di ujung dibuang, huruf besar dikecilkan, lalu titik dan tanda seru di belakang dihapus. Jadi `Ya.` dan `OKE!` juga dikenali.

Yang dicocokkan **seluruh pesannya**. "gak usah nyala malam ini" tidak dianggap "gak", jadi tetap dibaca AI.

## 3. Aturan untuk AI

Ini bagian terpenting. `ATURAN` dikirim bersama setiap kalimat kalian. Isi pokoknya:

```text
{"kipas":"jadwal","isi":[{"hari":[1,2,3,4,5,6,7],"mulai":"22:00","selesai":"04:30"}]}
- hari: 1 Senin, 2 Selasa, 3 Rabu, 4 Kamis, 5 Jumat, 6 Sabtu, 7 Minggu. Yang dipakai hari waktu kipas MULAI menyala.
- Malam Minggu berarti Sabtu malam, jadi 6. Malam Senin berarti Minggu malam, jadi 7. Malam Jumat berarti Kamis malam, jadi 4.
- "Kecuali" atau "gak usah" berarti hari itu tidak ditulis.
- Jam memakai bentuk 24 jam. Jam 10 malam 22:00, tengah malam 00:00, subuh 04:30, magrib 18:00.
```

Ada tiga hal yang bisa kalian tiru untuk proyek lain:

- **Beri contoh jawabannya, bukan cuma penjelasannya.** AI meniru bentuk contoh itu.
- **Tulis yang gampang salah.** "Malam Minggu" gampang dikira hari Minggu, padahal Sabtu malam.
- **Beri jalan keluar.** Ada `tolak` untuk kalimat yang tidak ada hubungannya, supaya AI tidak menebak.

Subuh dan magrib di sini jam tetap, bukan jadwal salat di kota kalian. Ubah saja angkanya kalau perlu.

## 4. Bertanya ke AI

```js
      response_format: { type: "json_object" },
      temperature: 0,
      max_tokens: 400,
      messages: [{ role: "system", content: ATURAN }, { role: "user", content: kalimat }],
```

| Baris | Gunanya |
|---|---|
| `response_format` | jawabannya harus JSON, bukan kalimat |
| `temperature: 0` | jawabannya sebisa mungkin sama untuk kalimat yang sama |
| `max_tokens` | jawabannya dibatasi, jadi biayanya juga |
| `messages` | aturan dari kita, lalu kalimat dari kalian |

## 5. Disaring sebelum keluar

```js
function rapikan(j) {
  if (["mati", "cek", "sekali", "lihat", "hapus"].includes(j.kipas)) return { kipas: j.kipas };
  if (j.kipas === "jadwal" && Array.isArray(j.isi) && j.isi.length <= 6)
    return { kipas: "jadwal", isi: j.isi.map((r) => ({ hari: r.hari.map(Number), mulai: jam(r.mulai), selesai: jam(r.selesai) })) };
  if (j.kipas === "nyala" && Number.isInteger(j.menit)) return { kipas: "nyala", menit: j.menit };
  return { kipas: "tolak" };
}
```

Jawaban AI tidak diteruskan begitu saja. Yang disalin cuma bagian yang kita kenal, dan sisanya dibuang. Tidak ada yang cocok? `tolak`.

## Mengubah server

Setelah mengubah `Kode.gs`: **Deploy**, **Manage deployments**, ikon pensil, **New version**, lalu **Deploy**. Alatnya tidak perlu disentuh.

Sebelum itu, uji dulu di laptop. Perlu Node.js, tapi tidak perlu internet atau kunci:

```bash
node uji/uji_server.mjs
```

[Lanjut ke kode alatnya](kode-alat.md){ .tombol }

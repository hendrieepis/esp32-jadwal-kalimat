# Cara kerjanya

Ada dua pekerjaan yang terpisah: **membuat** jadwal dan **menjalankan** jadwal. AI cuma ikut di yang pertama.

## Membuat jadwal

1. Kalian mengirim kalimat ke bot.
2. Alat bertanya ke server, "ada pesan untukku?", sambil menunjukkan kartunya.
3. Server mengambil pesan dari Telegram, memeriksa siapa pengirimnya, lalu meminta AI menerjemahkan.
4. AI menjawab dengan jadwal yang rapi:

        {"kipas":"jadwal","isi":[{"hari":[1,2,3,4,5,7],"mulai":"22:00","selesai":"04:30"}]}

5. Alat memeriksanya, menyimpannya sebagai **draf**, lalu bertanya: "Jadwalnya begini?"
6. Kalian menjawab `ya`. Baru sekarang jadwalnya disimpan dan dipakai.

Angka harinya: 1 Senin, 2 Selasa, sampai 7 Minggu. Di contoh tadi angka 6 tidak ada, karena malam Minggu itu Sabtu malam.

## Kenapa harus dijawab "ya"?

Perintah biasa langsung kelihatan hasilnya. Kipasnya salah menyala? Tinggal dimatikan. Jadwal yang salah baru ketahuan nanti malam, waktu kalian tidur.

Yang ditampilkan itu bukan kalimat dari AI, tapi **isi jadwal yang akan dipakai alat**. Jadi yang kalian baca pasti sama dengan yang dijalankan.

Kata `ya` dan `tidak` dikenali di server tanpa AI, jadi tidak memakai saldo.

## Menjalankan jadwal

Tiap detik, alat bertanya ke dirinya sendiri: **jadwalnya sisa berapa menit?**

| Sekarang | Jadwal 22.00 sampai 04.30 | Jawabannya |
|---|---|---|
| Senin 21.59 | belum mulai | 0 |
| Senin 22.00 | baru mulai | 390 |
| Selasa 01.00 | di tengah | 210 |
| Selasa 04.30 | sudah selesai | 0 |

Jawabannya 0 berarti di luar jadwal. Lebih dari 0, dan jadwalnya baru dimasuki? Nyalakan kipas selama sisa itu.

Tidak ada server, Telegram, atau AI di bagian ini.

## Kenapa rentang, bukan cuma jam mulai?

Cara yang paling gampang: "kalau jam 22.00, nyalakan. Kalau jam 04.30, matikan." Tapi coba bayangkan listriknya mati jam 21.50 dan menyala lagi jam 23.00. Jam 22.00-nya sudah lewat, jadi kipasnya tidak menyala semalaman.

Dengan rentang, pertanyaannya berbeda: "**sekarang** ada di dalam jadwal atau tidak?" Jam 23.00 ada di dalam, jadi kipasnya langsung menyala untuk sisa waktunya.

## Dari mana alat tahu jam?

ESP32-C6 di papan ini tidak punya baterai jam. Setiap baru menyala, dia bertanya lewat internet dengan NTP. Selama listriknya tidak mati, dia menghitung sendiri.

| Yang mati | Jadwalnya |
|---|---|
| Internet saja | tetap jalan |
| Listrik, lalu menyala lagi, internet ada | jalan lagi setelah tahu jam |
| Listrik, lalu menyala lagi, internet tidak ada | **menunggu**, karena jamnya belum diketahui |

Di percobaan kami, jamnya diketahui 0,6 sampai 4,5 detik setelah Wi-Fi tersambung, dari 5 kali mencoba.

## Dimatikan di tengah jadwal

Tengah malam kedinginan, lalu kalian menekan tombol BOOT. Kipasnya mati, dan **tetap mati** sampai jadwal berikutnya. Alat ingat bahwa rentang yang ini sudah pernah dimulai, jadi tidak dinyalakan lagi.

Kecuali listriknya mati lalu menyala lagi di tengah rentang itu. Ingatan yang ini tidak disimpan, jadi kipasnya menyala lagi.

[Bedah kode servernya](kode-server.md){ .tombol }

# Sekali ngomong, kipas nurut seminggu

![Adit cukup menulis jadwal kipasnya sekali](gambar/jadwal-kalimat.png)

Jam sebelas malam kipasnya mati sendiri. Bangun, ketik "nyalain", tidur lagi. Besok malamnya begitu lagi. Padahal cukup ngomong sekali:

> **Kalian:** tiap malam jam 10 nyalain, matiin pas subuh, tapi malam Minggu gak usah<br>
> **Kipas:** Jadwalnya begini?<br>
> \- Senin, Selasa, Rabu, Kamis, Jumat, Minggu: 22.00 sampai 04.30 besoknya<br>
> Balas ya atau tidak.<br>
> **Kalian:** ya<br>
> **Kipas:** Jadwal dipakai. Kipas mati.

Setelah itu alatnya jalan sendiri tiap minggu, **walaupun internetnya sedang mati**.

## Masalahnya: harus disuruh terus

Di [episode 4](https://hendrieepis.github.io/esp32-kipas-dari-kampus/), kipasnya sudah bisa disuruh dari mana saja. Tapi tetap harus ada yang menyuruh, setiap malam.

## Cara yang sering dicoba

| Cara | Kurangnya |
|---|---|
| Colokan dengan pengatur waktu | jamnya sama setiap hari, dan mengubahnya harus jongkok di dekat colokan |
| Membuat halaman pengaturan | harus membuat pilihan hari, jam mulai, jam selesai, dan pengecualiannya |
| Jam ditulis di kode program | ganti jadwal berarti upload lagi |
| AI ditanya terus, "sekarang harus nyala?" | saldo terpakai terus, dan internet mati berarti kipas ikut bingung |
| **AI menulis jadwalnya sekali, alat yang menjalankan** | AI cuma dipakai waktu jadwalnya dibuat |

## Idenya: seperti jadwal ronda

Pak RT menulis jadwal ronda **sekali**, lalu ditempel di pos. Malamnya, peronda jalan sendiri. Pak RT tidak perlu dibangunkan.

- **AI** itu Pak RT: mengubah kalimat bebas menjadi jadwal yang rapi.
- **ESP32-C6** itu peronda: menyimpan jadwalnya, melihat jam, lalu menyalakan kipas.

![Blok diagram: membuat jadwal memakai AI, menjalankannya tidak](gambar/alur.svg)

Sebelum jadwalnya ditempel, alatnya **bertanya dulu**. AI bisa salah paham, dan lebih enak ketahuan sekarang daripada jam dua malam.

## Yang akan kalian pelajari

- menyuruh AI menjawab dalam bentuk yang bisa dibaca program,
- memeriksa jawaban AI sebelum dituruti,
- menyimpan data yang tidak hilang waktu listrik mati,
- mengambil jam dari internet, lalu menghitung jadwal yang melewati tengah malam.

!!! note "Kapan tidak perlu?"

    Jamnya sama setiap hari dan tidak pernah berubah? Colokan dengan pengatur waktu sudah cukup, dan tidak perlu belajar apa-apa.

[Mulai dari yang disiapkan](persiapan.md){ .tombol }

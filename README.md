# Jadwal kipas dengan kalimat bebas: ESP32-C6 + Telegram + AI

![Sekali ngomong, kipas nurut seminggu](docs/gambar/jadwal-kalimat.png)

Tulis jadwalnya sekali di Telegram, misalnya "tiap malam jam 10 nyalain, matiin pas subuh, tapi malam Minggu gak usah". Alatnya mengulang jadwal yang dia pahami, menunggu jawaban "ya", lalu menjalankannya sendiri tiap minggu. AI cuma dipakai waktu jadwalnya dibuat, jadi internet boleh mati setelahnya.

**Tutorial lengkap: https://hendrieepis.github.io/esp32-jadwal-kalimat/**

![Blok diagram cara kerja](docs/gambar/alur.svg)

## Cara singkat

1. Siapkan bot, server, dan kartu. Baru pertama kali? Ikuti [langkah demi langkah](https://hendrieepis.github.io/esp32-jadwal-kalimat/langkah/).
2. Sudah punya servernya? Ganti isi `Code.gs`, lalu **Deploy**, **Manage deployments**, pensil, **New version**. Alamat dan kartunya tetap.
3. Salin `include/secrets.example.h` menjadi `include/secrets.h`, isi Wi-Fi, alamat server, dan kartunya.
4. Bukan di WIB? Ubah `ZONA` di `src/main.cpp`.
5. Jalankan `pio run -t upload`, lalu kirim jadwal kalian ke bot.

**Jangan dipakai untuk kompor, pemanas, atau kunci pintu.** AI bisa salah.

## Uji di laptop

```bash
node uji/uji_server.mjs                              # tanpa internet, tanpa kunci
DEEPSEEK_API_KEY=... node uji/uji_kalimat.mjs        # 39 kalimat, masing-masing 5 kali
```

Video: [episode 4 seri ESP32 + AI](https://youtu.be/bnk99pAUzaA). Lanjutan dari [esp32-kipas-dari-kampus](https://github.com/hendrieepis/esp32-kipas-dari-kampus). Lisensi: [MIT](LICENSE).

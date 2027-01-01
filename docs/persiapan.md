# Yang disiapkan

| Barang | Keterangan |
|---|---|
| Papan relay ESP32-C6 | relay di pin 19 dan tombol BOOT di pin 9, sama seperti episode 1, 3, dan 4 |
| Kabel USB data | kabel yang cuma untuk mengisi daya tidak bisa dipakai |
| Akun Telegram | untuk membuat bot, gratis |
| Akun Google | untuk servernya, gratis |
| Kunci DeepSeek dan sedikit saldo | kalau belum punya, ikuti [langkah 2 di episode 1](https://hendrieepis.github.io/esp32-remote-kalimat/langkah/#2-buat-kunci-deepseek) |
| VS Code dan PlatformIO | kalau belum ada, ikuti [langkah 0 di episode 1](https://hendrieepis.github.io/esp32-remote-kalimat/langkah/#0-pasang-alatnya-sekali-saja) |
| Wi-Fi 2,4 GHz | dipakai waktu membuat jadwal, dan sebentar setelah listrik mati untuk mengambil jam |

Tipe ESP32 lain juga bisa, tapi `PIN_RELAY`, `PIN_TOMBOL`, dan isi `platformio.ini` harus disesuaikan.

## Pilih jalan kalian

| Keadaan kalian | Mulai dari |
|---|---|
| Baru mulai di episode ini | [langkah 1](langkah.md#1-ambil-programnya), kerjakan semuanya |
| Alat episode 4 sudah jalan | [jalan pintas](langkah.md#jalan-pintas-dari-episode-4), bot dan kartunya tidak perlu dibuat lagi |

## Istilah yang akan muncul

| Istilah | Artinya di sini |
|---|---|
| **Server** | program kecil di Google yang memegang rahasia dan berbicara dengan AI |
| **Kartu** | kode panjang yang dibawa alat, supaya server tahu itu alat kalian |
| **JSON** | cara menulis data yang gampang dibaca program, misalnya `{"kipas":"mati"}` |
| **Rentang** | waktu dari jam mulai sampai jam selesai |
| **NTP** | cara alat bertanya jam yang tepat lewat internet |

!!! warning "Hati-hati"

    - **Jangan dipakai untuk kompor, pemanas, atau kunci pintu.** AI bisa salah, dan jadwalnya jalan waktu kalian tidur.
    - **Kipas listrik PLN?** Jangan menyentuh papannya waktu tersambung. Untuk belajar, pakai kipas USB.

[Lanjut ke langkah demi langkah](langkah.md){ .tombol }

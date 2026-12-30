# Catatan

## Yang masih harus dijaga

- **Setelah listrik mati, alat perlu internet sebentar.** Tanpa itu dia tidak tahu jam, jadi jadwalnya belum jalan.
- **Paling lama 12 jam sekali menyala**, dan paling banyak 6 rentang.
- **Alat cuma tahu relay-nya, bukan kipasnya.** Kabel kipasnya dicabut orang, dia tetap bilang nyala.
- **Baca pertanyaannya sebelum menjawab "ya".** Itu satu-satunya kesempatan menangkap salah paham AI.
- **Password Wi-Fi dan kartu ikut di firmware.** Kartunya bisa dicabut dengan `cabutKartu`, password Wi-Fi tidak.
- **Proyek Apps Script jangan dibagikan.** Yang bisa mengeditnya bisa membaca kunci dan tokennya.

## Sudah dicoba?

| Yang dicoba | Hasilnya |
|---|---|
| Papan relay ESP32-C6, lewat Telegram dan server Google asli | jadwal 14.38 sampai 14.43 menyala dan mati sendiri |
| Listrik dicabut di tengah jadwal, lalu dipasang lagi | menyala lagi, dan tetap mati jam 14.43 |
| Server dimatikan setelah jadwal dipasang | jadwalnya tetap jalan (server tiruan di laptop) |
| Lama sampai alat tahu jam, setelah Wi-Fi tersambung | 0,6 sampai 4,5 detik, 5 kali |
| 39 kalimat ke DeepSeek, masing-masing 5 kali | selalu benar |
| `Kode.gs` dan hitungan jadwal di laptop | lolos semua |
| Tantangan 1 dan 2 | kalimatnya dicoba ke DeepSeek, batasnya diuji di laptop |
| Tantangan 3 | kalimatnya dicoba ke DeepSeek, alatnya disimulasikan di laptop dengan jam tiruan. Belum di papan |
| Wi-Fi dimatikan (langkah 11), jadwal semalaman, dan seminggu penuh | belum dicatat |

## Rujukan

- [Jam dari internet di ESP32-C6](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/system/system_time.html)
- [Preferences](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html)
- [Mode JSON DeepSeek](https://api-docs.deepseek.com/guides/json_mode)
- [Bot API Telegram, getUpdates](https://core.telegram.org/bots/api#getupdates)
- [Web app di Apps Script](https://developers.google.com/apps-script/guides/web)
- [RelayAman](https://github.com/hendrieepis/RelayAman)

Videonya: [episode 4 seri ESP32 + AI](https://youtu.be/bnk99pAUzaA).

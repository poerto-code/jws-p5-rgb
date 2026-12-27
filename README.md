# JWS P5 RGB: Jam Jadwal Sholat Digital

![JWS P5 RGB 3x7](gambar/3x7.jpg)

Demo firmware JWS P5 RGB dari NindyaSoft untuk ESP32-WROOM dan panel P5 RGB HUB75 64x32. Pengaturan dilakukan dari browser HP lewat WiFi JWS, tanpa aplikasi.

- Produk, video, dan susunan panel: https://nindyasoft.my.id/jws/p5-rgb/
- WhatsApp: [0897-5001-365](https://wa.me/628975001365)

## Demo bin

| Ukuran (baris x kolom) | Versi | File |
|---|---|---|
| 1x2 sampai 1x6, model ringkas | v1.16 | [JWS_P5_RGB_1x2-6_v1.16_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_1x2-6_v1.16_demo.bin) |
| 1x2 | v1.21 | [JWS_P5_RGB_1x2_v1.21_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_1x2_v1.21_demo.bin) |
| 1x3 sampai 1x6, dengan lafadz | v1.22 | [JWS_P5_RGB_1x3-6_v1.22_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_1x3-6_v1.22_demo.bin) |
| 1x4 dan 1x5, model pigura | v2.18 | [JWS_P5_RGB_1x4_pigura_v2.18_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_1x4_pigura_v2.18_demo.bin) |
| 1x7 dan 1x8 | v1.19 | [JWS_P5_RGB_1x7-8_v1.19_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_1x7-8_v1.19_demo.bin) |
| 2x2 | v1.20 | [JWS_P5_RGB_2x2_v1.20_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x2_v1.20_demo.bin) |
| 2x3 | v2.10 | [JWS_P5_RGB_2x3_v2.10_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x3_v2.10_demo.bin) |
| 2x4 | v2.10 | [JWS_P5_RGB_2x4_v2.10_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x4_v2.10_demo.bin) |
| 2x5 | v2.6 | [JWS_P5_RGB_2x5_v2.6_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x5_v2.6_demo.bin) |
| 2x6 | v2.6 | [JWS_P5_RGB_2x6_v2.6_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x6_v2.6_demo.bin) |
| 2x7 | v1.5 | [JWS_P5_RGB_2x7_v1.5_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x7_v1.5_demo.bin) |
| 2x8 | v1.5 | [JWS_P5_RGB_2x8_v1.5_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_2x8_v1.5_demo.bin) |
| 3x2 | v1.13 | [JWS_P5_RGB_3x2_v1.13_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x2_v1.13_demo.bin) |
| 3x3 | v1.28 | [JWS_P5_RGB_3x3_v1.28_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x3_v1.28_demo.bin) |
| 3x4 | v1.19 | [JWS_P5_RGB_3x4_v1.19_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x4_v1.19_demo.bin) |
| 3x5 | v1.14 | [JWS_P5_RGB_3x5_v1.14_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x5_v1.14_demo.bin) |
| 3x6 | v1.30 | [JWS_P5_RGB_3x6_v1.30_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x6_v1.30_demo.bin) |
| 3x7 | v2.91 | [JWS_P5_RGB_3x7_v2.91_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_3x7_v2.91_demo.bin) |
| 4x4 | v1.12 | [JWS_P5_RGB_4x4_v1.12_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_4x4_v1.12_demo.bin) |
| 4x5 | v1.12 | [JWS_P5_RGB_4x5_v1.12_demo.bin](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_4x5_v1.12_demo.bin) |

Demo menampilkan semua slide dan bisa diatur dari HP, diselingi tulisan DEMO VERSION. Tulisan itu hilang setelah license diisi. Untuk license dan password WiFi awal, hubungi WhatsApp di atas.

## Cara memasang

1. Sambungkan ESP32 ke komputer dengan kabel USB.
2. Pasang file di alamat **0x0**: `esptool.py --chip esp32 --baud 460800 write_flash 0x0 NAMA_FILE.bin`. Flash ESP32 minimal 4 MB.
3. Sambungkan HP ke WiFi **JWS-Masjid**, lalu buka http://192.168.4.1

**Perhatian:** file ini menulis seluruh flash 4 MB. Semua setelan dan license yang sudah ada di ESP32 itu akan terhapus.

## Sambungan panel

Semua sinyal lewat 74HCT245 (3,3 V ke 5 V).

| HUB75 | Pin konektor | GPIO ESP32 |
|---|---|---|
| R1 | 1 | 19 |
| G1 | 2 | 13 |
| B1 | 3 | 18 |
| R2 | 5 | 5 |
| G2 | 6 | 12 |
| B2 | 7 | 17 |
| A | 9 | 16 |
| B | 10 | 14 |
| C | 11 | 4 |
| D | 12 | 27 |
| CLK | 13 | 2 |
| LAT | 14 | 26 |
| OE | 15 | 15 |

Pin 4 dan 16 = GND. Pin 8 (E) tidak dipakai panel P5 64x32. RTC DS3231: SDA GPIO21, SCL GPIO22. Buzzer: GPIO32 lewat transistor. MP3 (DFPlayer RX): GPIO1 lewat 1K. Reset WiFi: GPIO33 ke GND selama 3 detik.

Kabel data masuk ke panel **kanan atas** (dilihat dari depan), berjalan ke kiri, turun, lalu berbalik ke kanan. Panel di baris genap dipasang terbalik (diputar 180 derajat). Daya 5 V disambungkan langsung ke tiap panel, tidak lewat board kontrol.

## Skematik dan PCB full SMD

Board 52 x 56 mm: ESP32-WROOM-32E, dua 74HCT245, RTC DS3231SN dengan baterai CR2032, konektor HUB75, konektor MP3, dan buzzer. Komponen kecil memakai ukuran 0805.

| Berkas | Isi |
|---|---|
| [Proyek KiCad 10 (zip)](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_PCB_fullsmd_KiCad.zip) | Skematik dan PCB yang bisa diedit |
| [Gerber JLCPCB (zip)](https://github.com/poerto-code/jws-p5-rgb/releases/latest/download/JWS_P5_RGB_PCB_fullsmd_gerber_JLCPCB.zip) | Langsung diunggah ke JLCPCB |
| [BOM](pcb-fullsmd/jlcpcb/p5rgb_dma_fullsmd_BOM_JLCPCB.csv), [CPL](pcb-fullsmd/jlcpcb/p5rgb_dma_fullsmd_CPL_JLCPCB.csv) | Untuk layanan perakitan. Nomor part LCSC belum diisi, pilih saat memesan |
| [Skematik PDF](gambar/JWS_P5_RGB_skematik.pdf) | Untuk dilihat atau dicetak |

Untuk memprogram, sambungkan USB-TTL yang punya pin DTR dan RTS ke header USB-TTL. Jangan sambungkan pin 5V-nya bila terminal 5V IN sudah diberi daya.

![Skematik](gambar/skematik.png)

| Depan | Belakang |
|---|---|
| ![PCB depan](gambar/pcb-top.jpg) | ![PCB belakang](gambar/pcb-bottom.jpg) |

---

**English:** demo firmware for the JWS P5 RGB mosque prayer clock (ESP32-WROOM, P5 RGB HUB75 64x32 panels). Flash the file for your panel size at address 0x0; this erases everything already on the ESP32. Details: https://nindyasoft.my.id/en/jws/p5-rgb/

(c) NindyaSoft. Demo bin dan berkas PCB dibagikan oleh NindyaSoft.

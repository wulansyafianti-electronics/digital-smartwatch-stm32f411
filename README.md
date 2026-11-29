# Digital SmartWatch dengan Scheduler Multi-Task pada STM32F411

## Deskripsi
Project ini merupakan implementasi Digital SmartWatch berbasis mikrokontroler STM32F411 (Black Pill). Sistem menggunakan scheduler berbasis timer untuk menjalankan beberapa task dengan periode berbeda.

## Tujuan
Merancang dan mengimplementasikan smartwatch sederhana yang dapat menampilkan waktu, mengatur jam/menit/detik, menjalankan alarm, dan mengendalikan lampu dengan arsitektur scheduler multi-task.

## Mikrokontroler
- STM32F411CEU6 (Black Pill)

## Komponen Perangkat Keras
- Board Black Pill STM32F411
- OLED 0,96 inci I2C, resolusi 128 x 64
- Empat push button
- Buzzer aktif
- Enam LED untuk fitur LIGHT
- LED indikator alarm
- LED onboard PC13
- ST-Link untuk pemrograman melalui SWD

## Fitur
1. Display jam: menampilkan jam, menit, dan detik pada OLED.
2. Ubah jam: penambahan +1 atau +10.
3. Ubah menit: penambahan +1 atau +10.
4. Ubah detik: penambahan +1 atau +10.
5. Alarm: mengatur jam dan menit alarm; buzzer berbunyi ketika waktu sesuai.
6. Light: menyalakan enam LED selama 3 detik, kemudian mati otomatis.

## Arsitektur Scheduler
Scheduler menggunakan TIM2 dengan tick 1 ms dan enam task:
| Task | Periode | Fungsi |
|---|---:|---|
| Task_Button | 10 ms | Scan dan debounce tombol |
| Task_FSM | 20 ms | Memproses event dan state machine |
| Task_Buzzer | 50 ms | Mengatur pola buzzer |
| Task_Display | 100 ms | Refresh tampilan |
| Task_Light | 100 ms | Mengatur durasi lampu |
| Task_Clock | 1000 ms | Memperbarui waktu dan memeriksa alarm |

Sistem juga menggunakan event queue dan state machine untuk memisahkan input, logika, dan output.

## Struktur Project
- `Core/Inc/`: header program.
- `Core/Src/`: source code aplikasi, scheduler, task, dan driver.
- `Core/Startup/`: file startup mikrokontroler.
- `Drivers/`: library HAL dan CMSIS.
- `SmartWatch.ioc`: konfigurasi STM32CubeMX/STM32CubeIDE.
- `.project` dan `.cproject`: konfigurasi project Eclipse/STM32CubeIDE.
- `STM32F411CEUX_FLASH.ld` dan `STM32F411CEUX_RAM.ld`: linker script.

## Cara Membuka Project
1. Ekstrak repository ke komputer.
2. Buka STM32CubeIDE.
3. Pilih **File > Open Projects from File System...**.
4. Pilih folder project `SmartWatch`.
5. Klik **Finish**.
6. Periksa konfigurasi dan build project sebelum memprogram board.

## Hasil Pengujian
Berdasarkan dokumentasi pengujian project, sembilan skenario pengujian fungsional pada board dinyatakan berhasil: startup dan heartbeat, pengaturan waktu, pengaturan alarm, alarm berbunyi, penghentian alarm, fitur LIGHT, dan timeout mode pengaturan. Simulasi logika pada PC juga melaporkan sembilan skenario lulus dan scheduler overrun 0.

## Video Demonstrasi
Tambahkan tautan video YouTube Unlisted di sini: `[youtube.com/watch?si=7Toq7zHc5uuO0wsH&v=TXnpAySi_wo&feature=youtu.be]`

## Anggota Kelompok
- Citra Wardani Ardiati (2125640032)
- Trimuna Tsuroya (2125640037)
- Wulan Banafsaj Syafiyanti (2126640006)
- Sesi Sumiani Miscelina Z (2126640018)

## Mata Kuliah
Sistem Embedded 

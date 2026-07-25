# Laporan Pemeriksaan Statis Modpack GTA SA Android

Tanggal pemeriksaan: 25 Juli 2026  
Metode: ekstraksi tanpa menjalankan file, inventaris format, pencarian string/URL/indikator keylogger, pemeriksaan simbol ELF, checksum SHA-256, dan pengecekan hash publik VirusTotal.

> **Batasan:** hasil ini berarti *tidak ditemukan indikator malware/keylogger pada pemeriksaan statis*. Ini bukan jaminan absolut. Native library `.so` dan script biner hanya dapat dipastikan sepenuhnya melalui source code tepercaya serta pengujian sandbox/perangkat terisolasi.

## 1. File sumber

### SAADOX REALISTIC NETXD.7z
- Ukuran: 4,159,454 byte
- SHA-256: `4170133ebc0983dff777602f5e978e617cc0a87db6218d3d0571b2eb36b73c4f`
- Password/enkripsi: tidak ada
- Isi: 92 entri / sekitar 4.7 MB setelah diekstrak
- VirusTotal berdasarkan hash: **0/63**, tidak ada vendor yang menandai malware

### MP FRESH HD LEKKU.7z
- Ukuran: 186,014,500 byte
- SHA-256: `44588f2ba07aa0cb2e1cd90f8c53ad05d6e1e32c9e7ae0e8b070817fd031495a`
- Password/enkripsi: tidak ada
- Isi: 449 entri / 642,445,757 byte setelah diekstrak
- VirusTotal untuk hash arsip: belum memiliki hasil publik (`Item not found`)

## 2. Temuan malware/keylogger

### Tidak ditemukan indikator langsung
- Tidak ada APK, DEX, JAR, EXE, DLL, atau shell script.
- Tidak ditemukan string `keylog`, password harvesting, clipboard stealing, SMS, contacts, IMEI collection, atau Android ID collection pada file kode yang diperiksa.
- Tidak ditemukan endpoint upload, webhook, panel, alamat IP, atau domain command-and-control.
- Ke-14 native library tidak mengimpor simbol jaringan yang jelas seperti `socket`, `connect`, `send`, `recv`, `getaddrinfo`, atau libcurl.
- URL yang ditemukan hanya berupa URL compiler Android, kredit pengembang, kanal YouTube, `dev-c.com`, dan tautan kredit `bit.ly/SAAdox`.
- `libCLEOMod.so` memiliki fungsi `AND_KeyboardEvent`; ini sesuai fungsi input CLEO, tetapi secara teori library native tetap mampu membaca input game.

### Hasil VirusTotal native library
Hash publik 14 file `.so` diperiksa. Semuanya menunjukkan **0 deteksi** dari sekitar 53–64 engine, termasuk:
- `libSDX.so`
- `libCLEOMod.so`
- `libCLEOPlus.so`
- `libCLEO_IniFiles.so`
- `libCarReflection.so`
- `libFullscreenSplash.so`
- `libGPS.so`
- `libSAUtils.so`
- `libBlipWorks.so`
- `libUVAnim.so`
- `libViewModelsInfo.SA.so`
- `libVisualSirenLights.so`
- `libcrosshairfix.so`
- `libmoresettings.so`

VirusTotal 0 deteksi **tidak membuktikan source code aman**, khususnya karena library bersifat stripped dan memakai hooking/dynamic loading.

## 3. Risiko penting: bukan paket visual murni

Arsip modpack mengandung kode yang dapat mengubah gameplay:

- 14 native library ARM `.so`
- 6 script `.csa`
- 4 script `.csi`
- 9 script SA_DOX `.x`
- CLEO runtime dan CLEO Plus
- `menyoo.csa`
- `teleport.csi`
- `Modifikasi kendaraan.csi`
- script 60/90 FPS yang menulis langsung ke alamat memori game
- camera scripts dan widget toggler

`menyoo`, teleport, dan modifikasi kendaraan bukan bukti malware/keylogger, tetapi merupakan fitur **cheat-capable/gameplay modification** dan dapat melanggar aturan server atau menyebabkan akun diblokir.

## 4. Risiko kompatibilitas

- Struktur arsip memakai package `com.rockstargames.gtasa`, sedangkan launcher saat ini memakai `com.newgamersrp.game`.
- Arsip membawa hampir seluruh data game dan dapat menimpa data client/SA-MP yang sudah ada.
- Terdapat save file (`GTASAsf1.b`, `GTASAsf10.b`), pengaturan game, log, map, mission script, weapon data, dan file lain yang tidak perlu untuk mod visual.
- Perangkat target adalah Mali/ETC, tetapi folder `player` dan `menu` di arsip memakai PVR. Ini berisiko black texture atau crash.
- `gta_int.etc.dat` hanya 141,674 byte dan berukuran sama dengan `.tmb`; ukuran ini tidak normal dibanding database interior client yang seharusnya jauh lebih besar. Jangan dipasang sebelum diuji.
- Paket SA_DOX terpisah hampir identik dengan salinan di dalam modpack: 79 dari 80 file sama; hanya `shaderUniform.ini` yang berbeda.

## 5. Tentang catatan rename folder

Nama tujuan yang benar bersifat case-sensitive dan sebaiknya:

- `gta3`
- `gta_int`
- `mobile`
- `txd`

Jangan hanya mengganti nama folder lalu menyalin semuanya. Format texture harus tetap ETC dan file `.dat/.tmb/.toc/.txt` harus berasal dari satu set yang konsisten.

## 6. Perbandingan texture dengan client saat ini

- Set `txd.etc.dat/.tmb/.toc/.txt` identik 100% dengan client saat ini. Jadi water/particle texture pada folder `txd` bukan perubahan baru.
- Set `mobile.etc.dat` dan `.toc` berbeda, sedangkan `.tmb` dan `mobile.txt` sama. Ini menunjukkan ada modifikasi texture mobile/HUD.
- Set `gta3.etc.dat/.tmb/.toc` berbeda, sedangkan `gta3.txt` sama. Ini merupakan bagian texture lingkungan yang benar-benar dimodifikasi.
- Efek air realistis kemungkinan besar berasal dari SA_DOX + `libSDX.so`, bukan dari database `txd`.
- SA_DOX tanpa `libSDX.so` dan script `.x` kemungkinan tidak berfungsi; memasukkan komponen tersebut berarti menjalankan native shader engine pihak ketiga.

## 7. Kesimpulan

### Keylogger/malware
**Tidak ditemukan bukti langsung keylogger atau malware** dalam pemeriksaan statis dan hash yang tersedia. Namun paket tidak dapat dinyatakan 100% aman karena membawa banyak native library dan script biner tanpa source code.

### Kelayakan instalasi
**Jangan auto-install arsip lengkap apa adanya.** Paket berisi mod gameplay/cheat-capable, file native, script, save data, dan beberapa texture format yang tidak cocok dengan Mali/ETC.

### Rekomendasi sanitasi
Untuk membuat paket visual yang lebih aman, keluarkan:

- seluruh `.csa` dan `.csi`
- `menyoo`, teleport, camera, vehicle modification, widget toggler
- seluruh library `.so` kecuali komponen yang benar-benar diperlukan dan disetujui terpisah
- save file, setting, log, script mission, handling/weapon/map data
- folder player/menu PVR
- `gta_int` sampai set ETC yang valid tersedia

Tahap awal yang lebih aman adalah menguji hanya texture ETC yang konsisten (`gta3`, `mobile`, `txd`) dengan backup dan Restore Original. SA_DOX/libSDX harus menjadi opsi Advanced terpisah karena menjalankan native shader engine.

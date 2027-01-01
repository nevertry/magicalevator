Amati, Tiru, Modifikasi lisa https://lastelevator.com/ yang embed gamenya di https://lastelevator.com/embed/the-last-elevator (bisa cek source codenya)

Buat playable prototype dengan perbedaan bayangan human diganti dengan magical girl ala fan service.

bangun repository (.gitignore, docs/, commit, push).
struktur folder preferensi saya untuk project:
```
- apps/: parent directory source code utama (disiapkan untuk mendukung git-submodule)
  - <nama-app> : folder nama app
  - game/ : (contoh) source code aplikasi/game
  - ../ : folder aplikasi pendukung lain (jika ada)
- build/ : git ignored (tempat 'binary' aplikasi/game yang tercompile (jika bukan dalam ./apps/<nama-app>/dist)
- data/ : mounted volume docker untuk menyimpan data, seperti database, dll.
- docs/ : kumpulan markdown terstruktur, memiliki sub-folder di dalamnya. Setiap folder termasuk root, akan memiliki README.md berisi penjelasan apa maksud foldernya.
  - 00-overview/ : berisi background/ideasi project. bahasa paling sederhana untuk dipahami 'user'.
  - 01-plan/ : berisi rencana, rancangan dan fitur yang akan dikembangkan. lebih teknis termasuk pembagian roadmap atau phase.
  - 99-todo/ : penting untuk keep-track apa yang sedang dikerjakan, berupa kumpulan checlist todo. mostly digunakan oleh AI agar keep tracked progress. setiap kali ada perubahan/commit, maka ada checklist yang terupdate.
- secret/ : ignored, kumpulan variable secret yang digunakan untuk testing, seperti password (jika ada)
- .env.example
- docker.compose.yaml
- CHANGELOG.md : mengikuti standard changelog setiap kali rilis.
```
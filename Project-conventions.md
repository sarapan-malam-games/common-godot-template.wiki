## Name Convention
- `snake_case` digunakan untuk nama file dan folder.
- `PascalCase` digunakan untuk nama node.

## Project structure

* `asset_sources/` Folder ini berisi sumber daya asli yang digunakan dalam proyek Anda sebelum diedit atau diubah menjadi format yang dapat digunakan oleh Godot Engine. Ini membantu memisahkan sumber daya yang akan diedit dari file yang siap untuk digunakan dalam permainan.

    <details>
    <summary>sub-folder</summary>

    * `brand_assets/` Folder ini berisi aset merek untuk platform yang berbeda, seperti logo dan grafis lainnya yang terkait dengan merek permainan Anda.
        > Contoh `itch/`, `googleplay/`
    * `master_files/` Folder ini berisi file asli yang digunakan untuk menghasilkan sumber daya permainan, seperti file gambar, file audio, dan file lainnya.
        > Contoh `inkscape/`, `fonts/`, `audacity/`
    * `exported_files/` Folder ini berisi file yang diekspor dari proyek Anda untuk berbagai platform atau tujuan tertentu.
    * `screenshots/` Folder ini berisi tangkapan layar permainan yang diambil untuk dokumentasi atau tujuan promosi.

    </details>

* `builds/` Folder ini berisi hasil kompilasi atau pembuatan permainan yang telah dikonfigurasi untuk berbagai platform atau sistem operasi.
    > Contoh, `win/`, `linux/`, `mobile/android/`
* `game/` Folder ini ada``lah inti dari proyek permainan Anda dan berisi semua file dan folder terkait permainan yang sedang dikembangkan.
    <details>
    <summary>sub-folder</summary>

    * `.templates/` Folder ini berisi template atau kerangka dasar untuk membuat berbagai jenis node dalam permainan.

    * `scenes/` Folder ini berisi template atau kerangka dasar untuk membuat scene baru.
    * `assets/` Folder ini berisi sumber daya spesifik untuk scene, seperti efek suara, musik latar, font, dan tekstur.
        * `sfx/` Folder ini berisi file efek suara yang berkaitan dengan scene.
        * `bgm/` Folder ini berisi file musik latar yang berkaitan dengan scene.
        * `fonts/` Folder ini berisi file font yang berkaitan dengan scene.
        * `textures/` Folder ini berisi file tekstur yang berkaitan dengan scene.
        * `resources/` Folder ini berisi sumber daya umum yang dapat digunakan oleh scene, seperti file konfigurasi atau file teks.
        * `scripts/` Folder ini berisi skrip khusus untuk scene tertentu.
        * `shaders/` Folder ini berisi shader yang akan digunakan dalam scene.
        * `addons/` Folder ini berisi plugin atau ekstensi yang ditambahkan ke proyek Godot Engine.

    * `autoloads/` Folder ini berisi skrip yang akan diotomatisasi (autoloaded) saat permainan dimulai.

    * `common/` Folder ini berisi file dan folder umum yang digunakan di banyak bagian proyek.

    * `components/` Folder ini berisi komponen yang dapat digunakan ulang dalam scene atau node lain.

    * `scenes/` Folder ini berisi scene utama yang merupakan bagian dari proyek permainan.

    * `ui_scenes/` Folder ini berisi scene antarmuka pengguna (UI) yang akan digunakan dalam permainan.

    * `project.godot` File proyek Godot Engine yang berisi konfigurasi utama untuk proyek permainan.

    * `icon.svg` File ikon permainan dalam format SVG.

    * `export_presets.cfg` File konfigurasi yang berisi pengaturan ekspor proyek untuk berbagai platform atau tujuan.

    </details>


Untuk struktur direktori sub-folder `scenes/`, `ui_scenes/` dan folder `common/` sama seperti yang terdapat di folder `.templates/`.

Catatan khusus untuk name convention pada folder `ui_scenes/`. Dalam folder `ui_scenes/`, semua sub-folder dan nama file scene (.tscn) harus diawali dengan awalan `ui_` untuk sub-folder dan nama file scene (.tscn). Selain itu, nama node yang digunakan dalam folder `ui_scenes/` harus diawali dengan awalan "UI".

> Contoh, jika terdapat sebuah sub-folder di dalam `ui_scenes/` yang ingin diberi nama `main_menu/`, maka nama sub-folder tersebut harus menjadi `ui_main_menu`/. Begitu juga dengan nama file scene (.tscn), misalnya `menu_scene.tscn` harus menjadi `ui_menu_scene.tscn`. Selain itu, jika Anda menggunakan node dalam file scene tersebut, pastikan untuk menggunakan nama node yang diawali dengan `UI`, misalnya `UIButton` atau `UILabel`.
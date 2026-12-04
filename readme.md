# CSS Latest New Features

Kumpulan **32 fitur CSS modern** yang dikelompokkan rapi ke dalam **9 kategori**. Setiap fitur dilengkapi contoh file CSS, demo HTML interaktif, serta panel **Show Code (CSS & HTML)** yang bisa langsung disalin.

<img src="https://github.com/user-attachments/assets/11566dfd-32bc-4541-a0b3-1d7b7bd210b7" alt="HTML & CSS Mastery Banner" width="100%" />

## Cara Menjalankan Preview Lokal

Jalankan static server dari root repository lalu buka `index.html`:

```bash
python3 -m http.server 8000
# Buka http://localhost:8000/
```

---

## Daftar Fitur & Fungsinya

### 1. Architecture

| Fitur           | Fungsi / Kegunaan                                                                                                                | Sintaks Utama                                                                  | Demo                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **`@layer`**    | Mengatur urutan prioritas cascade CSS secara eksplisit berdasarkan layer, bukan sekadar specificity selector.                    | `@layer reset, theme, components, utils;`                                      | [HTML](./architecture/layer/index.html) · [CSS](./architecture/layer/index.css)       |
| **CSS Nesting** | Menulis selector anak, pseudo-class (`&:hover`), dan `@media`/`@container` langsung di dalam rule induk tanpa Sass/preprocessor. | `.parent { &:hover { ... } @media (...) { ... } }`                             | [HTML](./architecture/nesting/index.html) · [CSS](./architecture/nesting/index.css)   |
| **`@property`** | Mendaftarkan variabel CSS bertipe data ketat agar custom property bisa ditransisikan dan dianimasikan dengan mulus.              | `@property --name { syntax: "<color>"; inherits: false; initial-value: red; }` | [HTML](./architecture/property/index.html) · [CSS](./architecture/property/index.css) |

---

### 2. Colors

| Fitur                            | Fungsi / Kegunaan                                                                                                                                         | Sintaks Utama                                                | Demo                                                                                        |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **`alpha()`**                    | Mengubah transparansi (alpha channel) dari warna atau token desain apa pun tanpa mengubah color space aslinya (`oklch`, `display-p3`, hex, dll).          | `alpha(from var(--brand) / 50%)`                             | [HTML](./colors/alpha/index.html) · [CSS](./colors/alpha/index.css)                         |
| **`contrast-color()`**           | Otomatis memilih teks hitam atau putih yang paling kontras dan aksesibel terhadap warna latar belakang tertentu (cocok untuk warna dinamis pilihan user). | `color: contrast-color(var(--bg));`                          | [HTML](./colors/contrast-color/index.html) · [CSS](./colors/contrast-color/index.css)       |
| **`light-dark()` dengan Gambar** | Otomatis mengganti gambar latar (`url()`) dan gradien CSS mengikuti mode tema aktif (`light` atau `dark`) lewat `color-scheme`.                           | `background-image: light-dark(url(sun.svg), url(moon.svg));` | [HTML](./colors/light-dark-images/index.html) · [CSS](./colors/light-dark-images/index.css) |
| **Relative Color Syntax**        | Membuat turunan warna lebih terang, gelap, atau transparan (untuk border, hover, shadow) langsung dari satu variabel warna dasar.                         | `oklch(from var(--bg) calc(l - 0.15) c h)`                   | [HTML](./colors/relative-color/index.html) · [CSS](./colors/relative-color/index.css)       |

---

### 3. Functions

| Fitur                                     | Fungsi / Kegunaan                                                                                                                                        | Sintaks Utama                                                | Demo                                                                                          |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| **`@function`**                           | Membuat fungsi CSS kustom berparameter yang bisa dipakai ulang dan memuat logika `@container` atau `@media`.                                             | `@function --narrow-wide(--a, --b) { result: var(--b); }`    | [HTML](./functions/custom-function/index.html) · [CSS](./functions/custom-function/index.css) |
| **`if()`**                                | Mengevaluasi kondisi inline langsung di dalam properti CSS menggunakan query `style()`, `media()`, atau `supports()`.                                    | `background: if(style(--theme: dark): #161b22; else: #fff);` | [HTML](./functions/if-function/index.html) · [CSS](./functions/if-function/index.css)         |
| **`progress()`**                          | Mengonversi nilai di antara batas minimum dan maksimum menjadi rasio `0`–`1` untuk progress bar, threshold kondisi tanpa JS, dan ukuran responsif mulus. | `progress(var(--val), 0, 100)`                               | [HTML](./functions/progress/index.html) · [CSS](./functions/progress/index.css)               |
| **`random()`**                            | Menghasilkan nilai acak (ukuran, sudut, hue warna, durasi animasi) langsung di CSS tanpa JavaScript, termasuk opsi kelipatan (`step`).                   | `random(0, 240, 60)`                                         | [HTML](./functions/random/index.html) · [CSS](./functions/random/index.css)                   |
| **`sibling-index()` & `sibling-count()`** | Mengambil urutan elemen (mulai dari 1) dan total sibling-nya untuk animasi bertahap, gradasi warna otomatis, dan urutan `z-index` terbalik.              | `calc((sibling-index() - 1) * 60ms)`                         | [HTML](./functions/sibling-index/index.html) · [CSS](./functions/sibling-index/index.css)     |

---

### 4. Layout

| Fitur                  | Fungsi / Kegunaan                                                                                                                                                | Sintaks Utama                                                                          | Demo                                                                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Anchor Positioning** | Menambatkan tooltip, menu, dan popover langsung ke elemen pemicunya lengkap dengan fallback otomatis saat mentok layar tanpa library JS.                         | `anchor-name`, `position-anchor`, `anchor(bottom)`, `position-try-fallbacks`           | [HTML](./layout/anchor-positioning/index.html) · [CSS](./layout/anchor-positioning/index.css) |
| **Container Queries**  | Menata komponen berdasarkan ukuran container induknya, bukan ukuran layar viewport, agar komponen modular di layout apa pun.                                     | `container: card / inline-size; @container card (width <= 450px) { ... }`              | [HTML](./layout/container-queries/index.html) · [CSS](./layout/container-queries/index.css)   |
| **Gap Decorations**    | Menggambar garis pemisah langsung di dalam celah `gap` Grid dan Flexbox dengan pola berulang, kontrol perpotongan, inset, dan penyembunyian garis di sel kosong. | `rule`, `column-rule`, `row-rule`, `rule-inset: overlap-join`, `rule-visibility-items` | [HTML](./layout/gap-decorations/index.html) · [CSS](./layout/gap-decorations/index.css)       |
| **`margin-trim`**      | Menghapus margin berlebih di anak pertama dan/atau terakhir container secara otomatis tanpa perlu override `:first-child` / `:last-child`.                       | `margin-trim: block \| block-start \| block-end \| inline;`                            | [HTML](./layout/margin-trim/index.html) · [CSS](./layout/margin-trim/index.css)               |
| **`stretch`**          | Membuat elemen memenuhi ruang container sambil tetap menghitung margin-nya sendiri (mencegah overflow seperti `width: 100%` + `margin`).                         | `width: stretch; height: stretch;`                                                     | [HTML](./layout/stretch/index.html) · [CSS](./layout/stretch/index.css)                       |

---

### 5. Scrolling

| Fitur                        | Fungsi / Kegunaan                                                                                                                              | Sintaks Utama                                                               | Demo                                                                                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **CSS Carousel**             | Membuat indikator titik navigasi dan tombol geser kiri/kanan untuk carousel murni dengan pseudo-element CSS tanpa JavaScript.                  | `::scroll-marker`, `::scroll-marker-group`, `::scroll-button(left)`         | [HTML](./scrolling/carousel/index.html) · [CSS](./scrolling/carousel/index.css)                                                               |
| **`scroll-snap-type: pair`** | Memaksa scroll 2D langsung menempel ke pasangan koordinat X/Y target (misalnya titik peta), bukan snap sumbu X dan Y terpisah ke ruang kosong. | `scroll-snap-type: pair mandatory;`                                         | [HTML](./scrolling/scroll-snap/index.html) · [CSS](./scrolling/scroll-snap/index.css)                                                         |
| **`scroll-state()` Queries** | Mendeteksi kapan elemen `sticky` sedang menempel (`stuck`) atau item sedang `snapped` tanpa JavaScript `IntersectionObserver`.                 | `container-type: scroll-state; @container scroll-state(stuck: top) { ... }` | [HTML](./scrolling/scroll-state/index.html) · [stuck.css](./scrolling/scroll-state/stuck.css) · [snap.css](./scrolling/scroll-state/snap.css) |

---

### 6. Selectors

| Fitur                        | Fungsi / Kegunaan                                                                                                                 | Sintaks Utama                                             | Demo                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **`:has()` Parent Selector** | Memilih dan menata elemen induk berdasarkan keberadaan atau status elemen di dalamnya (misalnya status validasi form).            | `.input-group:has(.input:user-valid)`                     | [HTML](./selectors/has/index.html) · [CSS](./selectors/has/index.css)                                   |
| **Video Pseudo-Classes**     | Menata elemen `<video>` dan layout sekitarnya (via `:has()`) langsung berdasarkan status pemutaran media tanpa event listener JS. | `:playing`, `:paused`, `:seeking`, `:buffering`, `:muted` | [HTML](./selectors/video-pseudo-classes/index.html) · [CSS](./selectors/video-pseudo-classes/index.css) |

---

### 7. Shapes

| Fitur                  | Fungsi / Kegunaan                                                                                                                                                               | Sintaks Utama                                        | Demo                                                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **`corner-shape`**     | Mengubah bentuk sudut kotak melampaui `border-radius` melingkar standar (mendukung `squircle`, `bevel`, `scoop`, `notch`, dan `superellipse`).                                  | `corner-shape: squircle \| bevel \| scoop \| notch;` | [HTML](./shapes/corner-shape/index.html) · [CSS](./shapes/corner-shape/index.css)                                                               |
| **`shape()` Function** | Membuat path potongan (`clip-path`) dan jalur animasi (`offset-path`) layaknya SVG yang responsif langsung di CSS dengan perintah `line to`, `arc to`, `curve to`, dan `close`. | `clip-path: shape(from 50% 0%, line to ..., close);` | [HTML](./shapes/shape/index.html) · [shape-function.css](./shapes/shape/shape-function.css) · [offset-path.css](./shapes/shape/offset-path.css) |

---

### 8. Typography

| Fitur                       | Fungsi / Kegunaan                                                                                                                                             | Sintaks Utama                                           | Demo                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **`symbols()`**             | Mengganti bullet/nomor list bawaan dengan urutan simbol atau emoji kustom menggunakan algoritma `cyclic`, `fixed`, `symbolic`, `alphabetic`, atau `numeric`.  | `list-style-type: symbols(symbolic "*" "†");`           | [HTML](./typography/symbols/index.html) · [CSS](./typography/symbols/index.css)                             |
| **`text-box`**              | Memangkas ruang vertikal kosong (half-leading) di atas dan bawah teks agar perataan judul, badge, dan tombol presisi secara optik.                            | `text-box: trim-both cap alphabetic;`                   | [HTML](./typography/text-box/index.html) · [CSS](./typography/text-box/index.css)                           |
| **`text-decoration-inset`** | Memperpendek, memperpanjang, memisahkan garis bawah tautan berdekatan, atau menganimasikan garis bawah hover tanpa pseudo-element.                            | `text-decoration-inset: 0.5em \| -0.25em \| auto;`      | [HTML](./typography/text-decoration-inset/index.html) · [CSS](./typography/text-decoration-inset/index.css) |
| **`text-overflow`**         | Memotong teks yang meluber dengan string kustom apa pun selain ellipsis, serta mendukung dua nilai (`<start> <end>`) untuk penanda di kedua sisi saat scroll. | `text-overflow: " [more]";` / `text-overflow: "…" "…";` | [HTML](./typography/text-overflow/index.html) · [CSS](./typography/text-overflow/index.css)                 |
| **`text-wrap: balance`**    | Menyeimbangkan panjang baris pada judul multi-baris secara otomatis agar baris terakhir tidak menyisakan satu kata gantung.                                   | `text-wrap: balance;`                                   | [HTML](./typography/text-wrap/index.html) · [CSS](./typography/text-wrap/index.css)                         |

---

### 9. UI Controls

| Fitur                                | Fungsi / Kegunaan                                                                                                                          | Sintaks Utama                                                  | Demo                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **`::backdrop` & `@starting-style`** | Menganimasikan elemen `<dialog>` bawaan dan overlay `::backdrop`-nya secara mulus dari/ke `display: none` dengan transisi diskrit.         | `transition-behavior: allow-discrete; @starting-style { ... }` | [HTML](./ui-controls/backdrop/index.html) · [CSS](./ui-controls/backdrop/index.css)                 |
| **Custom Select (`base-select`)**    | Membuka kustomisasi CSS penuh untuk dropdown `<select>` bawaan, popover `::picker(select)`, ikon panah, dan tanda centang tanpa widget JS. | `appearance: base-select; select::picker(select) { ... }`      | [HTML](./ui-controls/custom-select/index.html) · [CSS](./ui-controls/custom-select/base-select.css) |
| **`field-sizing: content`**          | Membuat `<textarea>` dan `<input>` otomatis membesar atau mengecil mengikuti isi teksnya dengan nol JavaScript.                            | `field-sizing: content;`                                       | [HTML](./ui-controls/field-sizing/index.html) · [CSS](./ui-controls/field-sizing/index.css)         |

# UniformCheck - Sistem Deteksi Kelengkapan Atribut Sekolah

[Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

---

# Bahasa Indonesia

---
## Apa itu UniformCheck? 

UniformCheck adalah proyek berbasis **Artificial Intelligence (AI)** dan **Computer Vision** yang dikembangkan untuk mendeteksi atribut seragam sekolah, khususnya dasi dan topi, menggunakan algoritma YOLO.

Proyek ini bertujuan membantu pemeriksaan kelengkapan atribut sekolah melalui teknologi deteksi objek secara otomatis. Seluruh proses deteksi berjalan **di browser pengguna**, tanpa server inferensi, sehingga gambar tidak pernah dikirim ke mana pun.

**Demo:** `https://fadil128.github.io/Deteksi_Atribut/`

---
## Fitur Utama

* **Deteksi Atribut Otomatis:** Mengenali keberadaan **topi** dan **dasi** pada siswa.
* **Model Dimuat Otomatis:** Begitu halaman dibuka, model (`best.onnx`) langsung dimuat tanpa tombol manual. Jika gagal, tersedia tombol **Coba lagi**.
* **Pemantauan Real-Time:** Pemeriksaan langsung lewat *webcam* atau kamera perangkat (kamera depan atau belakang).
* **Pemeriksaan Foto:** Unggah satu foto dari perangkat untuk diperiksa.
* **Status Kelengkapan Atribut:** Panel status menampilkan hasil dengan logika bercabang:

  | Yang terdeteksi | Hasil | Warna panel |
  |---|---|---|
  | Dasi dan topi | **Atribut lengkap** | Hijau |
  | Hanya dasi | **Atribut kurang lengkap** (topi belum dipakai) | Oranye |
  | Hanya topi | **Atribut kurang lengkap** (dasi belum dipakai) | Oranye |
  | Tidak ada | **Atribut belum terdeteksi** | Netral |

* **Kotak Deteksi dan Indikator Akurasi (*Confidence Score*):** Setiap objek yang terdeteksi diberi kotak dan label, dan daftar **Hasil** menampilkan persentase keyakinan untuk memastikan hasil identifikasi valid.
* **Metrik Kinerja:** Jumlah deteksi, waktu inferensi (ms), dan kecepatan frame (FPS).
* **Pengaturan:** Ambang kepercayaan (*confidence threshold*) dan pilihan kamera depan atau belakang.
* **Dua Bahasa:** Antarmuka bisa diganti antara **Indonesia** dan **Inggris** (tombol ID | EN), dan pilihan terakhir diingat browser.
* **Responsif:** Nyaman dipakai di desktop, tablet, dan HP.
* **Privasi:** Gambar diproses lokal dan tidak diunggah.

---
## Teknologi yang di gunakan

| Teknologi | Peran dalam proyek |
|---|---|
| [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/) | Keluarga model computer vision untuk inferensi |
| [`@ultralytics/yolo`](https://github.com/ultralytics/inference/tree/main/web) | API browser untuk memuat model, menjalankan prediksi, dan menggambar anotasi |
| [ONNX](https://onnx.ai/) | Format model yang dimuat oleh runtime inferensi browser |
| WebGPU | Akselerasi perangkat keras jika didukung browser dan perangkat |
| WebAssembly (WASM) / CPU | Jalur fallback jika WebGPU tidak tersedia |
| HTML, CSS, JavaScript | Struktur aplikasi, styling, dan interaksi (tanpa framework dan tanpa proses build) |
| Google Fonts | Bricolage Grotesque, IBM Plex Sans, dan IBM Plex Mono (punya font cadangan) |
| GitHub Pages + GitHub Actions | Hosting statis dan deployment otomatis |

---
## Struktur proyek

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # Workflow deployment GitHub Pages
├── models/
│   ├── .gitkeep            # Menjaga folder ini tetap ada di Git
│   └── best.onnx           # Letakkan model di sini
├── app.js                  # Pemuatan model, inferensi, logika atribut, dan bahasa
├── index.html              # Markup aplikasi, ilustrasi SVG, dan import map
├── style.css               # Layout responsif dan gaya visual
├── LICENSE                 # GNU Affero General Public License v3.0
└── README.md               # Dokumentasi bilingual (English + Bahasa Indonesia)
```

Model dicari otomatis di dua lokasi, berurutan: `best.onnx` (sejajar dengan `index.html`), lalu `models/best.onnx`.

---
## Prasyarat

* Browser modern: Chrome atau Edge terbaru (disarankan, mendukung WebGPU). Firefox dan Safari memakai jalur WASM/CPU yang lebih lambat.
* Koneksi internet saat pertama kali membuka halaman, untuk mengunduh pustaka `@ultralytics/yolo` dari `esm.sh` dan font.
* Model YOLO berformat **ONNX** yang dilatih untuk mengenali **dasi** dan **topi**.
* Untuk kamera: alamat harus `http://localhost` atau `https://`.

---
## Instalasi

Pilih salah satu cara. **Cara 1 paling mudah** karena tidak perlu memasang apa pun.

### Cara 1 - Langsung pakai lewat internet (tanpa instalasi)

Jika proyek sudah di-deploy ke GitHub Pages, cukup buka alamat demo di browser, baik di HP maupun komputer. Alamat HTTPS membuat kamera bisa dipakai. Langkah deployment ada di bagian [Deployment ke GitHub Pages](#deployment-ke-github-pages).

### Cara 2 - Jalankan di komputer sendiri

1. **Unduh proyek.** Clone repositori, atau unduh ZIP lalu ekstrak:

   ```bash
   git clone https://github.com/fadil128/Deteksi_Atribut.git
   cd Deteksi_Atribut
   ```

2. **Siapkan model.** Letakkan model Anda di `models/best.onnx`. Cara membuat dan memeriksa model ada di bagian [Menyiapkan model](#menyiapkan-model). Pastikan isi foldernya seperti ini:

   ```text
   index.html
   style.css
   app.js
   models/best.onnx
   ```

3. **Jalankan server lokal** di dalam folder proyek (pilih salah satu):

   ```bash
   python -m http.server 8000     # Windows bisa memakai: py -m http.server 8000
   npx serve .                    # alternatif jika memakai Node.js (alamatnya tampil di terminal)
   ```

   Pengguna VS Code juga bisa memakai ekstensi **Live Server** lalu klik **Go Live**.

4. **Buka di browser:** `http://localhost:8000`

5. **Pastikan berhasil.** Baris status akan berubah dari *"Memuat model AI secara otomatis..."* menjadi *"Model siap. Nyalakan kamera atau periksa foto."*, dan lencana di kanan menampilkan **Model siap** serta perangkat yang dipakai (**WEBGPU** atau **CPU**). Jika muncul pesan gagal, lihat [Pemecahan masalah](#pemecahan-masalah).

> Halaman memakai JavaScript module, jadi **tidak bisa dibuka dengan klik dua kali** (`file://`). Selalu jalankan lewat server seperti di atas.

### Memakai di HP

Kamera di HP hanya bisa dipakai pada alamat **HTTPS** atau `localhost`. Alamat jaringan lokal seperti `http://192.168.1.5:8000` **tidak** mengizinkan akses kamera, meskipun pemeriksaan foto tetap berjalan. Untuk memakai kamera HP, buka versi GitHub Pages (Cara 1).

---
## Cara Penggunaan

1. **Pilih bahasa.** Tekan **ID** atau **EN** di pojok kanan atas. Pilihan diingat oleh browser.
2. **Tunggu model siap.** Tombol **Nyalakan kamera** dan **Pilih foto** baru aktif setelah status menunjukkan **Model siap**.
3. **Atur pengaturan** (opsional) pada panel **Pengaturan**:
   * **Ambang kepercayaan** (0,05 sampai 0,95, bawaan 0,25). Nilai lebih rendah menampilkan lebih banyak deteksi tetapi lebih mudah salah. Nilai lebih tinggi hanya menampilkan deteksi yang lebih meyakinkan.
   * **Kamera:** pilih **Kamera belakang (ponsel)** atau **Kamera depan**. Di laptop, kamera yang tersedia biasanya dipakai otomatis.
4. **Pilih cara pemeriksaan:**

   **A. Pemeriksaan langsung (kamera)**
   1. Tekan **Nyalakan kamera**, lalu izinkan akses kamera saat browser meminta.
   2. Arahkan kamera ke siswa. Pastikan dasi dan topi terlihat jelas dan pencahayaan cukup.
   3. Hasil diperbarui terus-menerus. Tekan **Matikan kamera** untuk berhenti.

   **B. Pemeriksaan foto**
   1. Tekan **Pilih foto**, lalu pilih gambar dari perangkat.
   2. Foto ditampilkan lengkap dengan kotak deteksi, dan hasilnya langsung muncul.

5. **Baca hasilnya:**

   | Bagian | Isi |
   |---|---|
   | Panel status atribut | Kesimpulan: **Atribut lengkap**, **kurang lengkap**, atau **belum terdeteksi** |
   | Kartu **Dasi** dan **Topi** | Masing-masing menunjukkan **Terdeteksi** atau **Belum terdeteksi** |
   | Daftar **Hasil** | Nama kelas dan persentase keyakinan tiap objek |
   | Statistik | Jumlah deteksi, waktu inferensi (ms), dan FPS |

6. **Bersihkan tampilan.** Tekan ikon tempat sampah (**Hapus pratinjau**) di pojok kartu pemeriksaan untuk mengosongkan gambar dan hasil.

**Arti status dan tindak lanjut:**

| Status | Arti | Tindak lanjut |
|---|---|---|
| Atribut lengkap | Dasi dan topi terdeteksi | Tidak perlu tindakan |
| Atribut kurang lengkap, topi belum dipakai | Hanya dasi yang terdeteksi | Minta siswa memakai topi |
| Atribut kurang lengkap, dasi belum dipakai | Hanya topi yang terdeteksi | Minta siswa memakai dasi |
| Atribut belum terdeteksi | Tidak ada dasi maupun topi yang terlihat | Pastikan siswa terlihat jelas, atau turunkan ambang kepercayaan |

**Tips agar hasil akurat:** gunakan cahaya yang cukup, hindari posisi membelakangi cahaya, pastikan dasi dan topi tidak tertutup, dan jaga jarak agar bagian atas tubuh dan kepala masuk ke dalam gambar.

---
## Batasan

* Akurasi sepenuhnya bergantung pada kualitas dan data latih model.
* Aplikasi hanya memeriksa **dasi dan topi**, bukan atribut seragam lain.
* Input yang didukung: kamera langsung dan foto. File video dan aliran CCTV (RTSP) belum didukung.
* Hasil deteksi bersifat bantuan, bukan keputusan akhir, dan sebaiknya tetap diverifikasi oleh petugas.

---
---

# English

---
## What is UniformCheck? 

UniformCheck is a project based on **Artificial Intelligence (AI)** and **Computer Vision**, built to detect school uniform attributes, specifically ties and hats, using the YOLO algorithm.

It helps check the completeness of school attributes automatically through object detection. The whole detection process runs **in the user's browser** with no inference server, so images are never sent anywhere.

**Demo:** `https://fadil128.github.io/Deteksi_Atribut/`

---
## Key Features

* **Automatic attribute detection:** Recognizes whether a student is wearing a **hat** and a **tie**.
* **Model loads automatically:** As soon as the page opens, the model (`best.onnx`) loads with no manual button. If loading fails, a **Try again** button is available.
* **Real-time monitoring:** Live checks through a *webcam* or the device camera (front or back).
* **Photo check:** Pick one photo from your device to check.
* **Attribute completeness status:** The status panel shows the result using branching logic:

  | Detected | Result | Panel color |
  |---|---|---|
  | Tie and hat | **Attributes complete** | Green |
  | Tie only | **Attributes incomplete** (hat missing) | Orange |
  | Hat only | **Attributes incomplete** (tie missing) | Orange |
  | Neither | **No attributes detected** | Neutral |

* **Detection boxes and confidence score:** Every detected object gets a box and a label, and the **Results** list shows the confidence percentage so you can judge whether a detection is reliable.
* **Performance metrics:** Number of detections, inference time (ms), and frame rate (FPS).
* **Settings:** Confidence threshold and a choice of front or back camera.
* **Two languages:** The interface switches between **Indonesian** and **English** (ID | EN toggle), and the browser remembers the last choice.
* **Responsive:** Comfortable on desktop, tablet, and phone.
* **Privacy:** Images are processed locally and never uploaded.

---
## Technologies Used

| Technology | Role in the project |
|---|---|
| [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/) | Computer vision model family used for inference |
| [`@ultralytics/yolo`](https://github.com/ultralytics/inference/tree/main/web) | Browser API to load the model, run predictions, and draw annotations |
| [ONNX](https://onnx.ai/) | Model format loaded by the browser inference runtime |
| WebGPU | Hardware acceleration when the browser and device support it |
| WebAssembly (WASM) / CPU | Fallback path when WebGPU is unavailable |
| HTML, CSS, JavaScript | App structure, styling, and interaction (no framework, no build step) |
| Google Fonts | Bricolage Grotesque, IBM Plex Sans, and IBM Plex Mono (with fallback fonts) |
| GitHub Pages + GitHub Actions | Static hosting and automatic deployment |

---
## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Pages deployment workflow
├── models/
│   ├── .gitkeep            # Keeps this folder in Git
│   └── best.onnx           # Put the model here
├── app.js                  # Model loading, inference, attribute logic, and language
├── index.html              # App markup, SVG illustrations, and import map
├── style.css               # Responsive layout and visual styling
├── LICENSE                 # GNU Affero General Public License v3.0
└── README.md               # Bilingual documentation (English + Bahasa Indonesia)
```

The model is looked up automatically in two places, in order: `best.onnx` (next to `index.html`), then `models/best.onnx`.

---
## Requirements

* A modern browser: the latest Chrome or Edge is recommended (supports WebGPU). Firefox and Safari use the slower WASM/CPU path.
* An internet connection the first time the page opens, to download the `@ultralytics/yolo` library from `esm.sh` and the fonts.
* A YOLO model in **ONNX** format trained to recognize **ties** and **hats**.
* For the camera: the address must be `http://localhost` or `https://`.

---
## Installation

Pick one option. **Option 1 is the easiest** because there is nothing to install.

### Option 1 - Use it online (no installation)

If the project is already deployed to GitHub Pages, just open the demo address in a browser, on a phone or a computer. An HTTPS address lets the camera work.

### Option 2 - Run it on your own computer

1. **Get the project.** Clone the repository, or download the ZIP and extract it:

   ```bash
   git clone https://github.com/fadil128/Deteksi_Atribut.git
   cd Deteksi_Atribut
   ```

2. **Prepare the model.** Put your model at `models/best.onnx`. Make sure the folder looks like this:

   ```text
   index.html
   style.css
   app.js
   models/best.onnx
   ```

3. **Start a local server** inside the project folder (pick one):

   ```bash
   python -m http.server 8000     # on Windows you can use: py -m http.server 8000
   npx serve .                    # alternative with Node.js (the address is printed in the terminal)
   ```

   VS Code users can also install the **Live Server** extension and click **Go Live**.

4. **Open it in the browser:** `http://localhost:8000`

5. **Check that it works.** The status bar changes from *"Loading the AI model automatically..."* to *"Model ready. Start a camera session or check a photo."*, and the badges on the right show **Model ready** and the device in use (**WEBGPU** or **CPU**). If a failure message appears, open the address shown in the message directly in the browser. If no file downloads, `best.onnx` is not in the right place, so move it to `models/` (or next to `index.html`) and press **Try again**.

> The page uses JavaScript modules, so it **cannot be opened by double-clicking** (`file://`). Always run it through a server as shown above.

### Using it on a phone

A phone camera only works on an **HTTPS** address or `localhost`. A local-network address such as `http://192.168.1.5:8000` does **not** allow camera access, although photo checking still works. To use the phone camera, open the GitHub Pages version (Option 1).

---
## Usage

1. **Choose a language.** Tap **ID** or **EN** at the top right. The browser remembers your choice.
2. **Wait for the model.** The **Start camera** and **Choose photo** buttons only become active once the status shows **Model ready**.
3. **Adjust the settings** (optional) in the **Settings** panel:
   * **Confidence threshold** (0.05 to 0.95, default 0.25). A lower value shows more detections but is more error-prone. A higher value only shows the more certain detections.
   * **Camera:** choose **Back camera (mobile)** or **Front camera**. On a laptop, the available camera is usually picked automatically.
4. **Choose how to check:**

   **A. Live check (camera)**
   1. Tap **Start camera** and allow camera access when the browser asks.
   2. Point the camera at the student. Make sure the tie and hat are clearly visible and the lighting is good.
   3. Results update continuously. Tap **Stop camera** to stop.

   **B. Photo check**
   1. Tap **Choose photo** and pick an image from your device.
   2. The photo is shown with detection boxes, and the result appears right away.

5. **Read the result:**

   | Part | What it shows |
   |---|---|
   | Attribute status panel | The conclusion: **Attributes complete**, **incomplete**, or **not detected** |
   | **Tie** and **Hat** cards | Each shows **Detected** or **Not detected** |
   | **Results** list | Class name and confidence percentage of each object |
   | Statistics | Number of detections, inference time (ms), and FPS |

6. **Clear the view.** Tap the trash icon (**Clear preview**) in the corner of the check card to empty the image and results.

**What each status means and what to do:**

| Status | Meaning | What to do |
|---|---|---|
| Attributes complete | Tie and hat detected | Nothing to do |
| Attributes incomplete, hat missing | Only the tie was detected | Ask the student to wear a hat |
| Attributes incomplete, tie missing | Only the hat was detected | Ask the student to wear a tie |
| No attributes detected | Neither a tie nor a hat is visible | Make sure the student is clearly in view, or lower the confidence threshold |

**Tips for accurate results:** use enough light, avoid standing with the light behind the student, keep the tie and hat unobstructed, and stay far enough back that the upper body and head are in the frame.

---
## Limitations

* Accuracy depends entirely on the quality and training data of the model.
* The app only checks **ties and hats**, not other uniform items.
* Supported inputs: live camera and photos. Video files and CCTV (RTSP) streams are not supported yet.
* Detection results are an aid, not a final decision, and should still be verified by staff.

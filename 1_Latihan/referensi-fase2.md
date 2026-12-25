# Referensi Latihan Fase 2 — Bagian yang Belum Selesai

Panduan ini dibuat khusus untuk melengkapi sisa **Fase 2** di [roadmap-belajar-blender.md](../roadmap-belajar-blender.md) pada file [Donut_Project.blend](Donut_Project.blend).

> **Target akhir:** Donat dengan icing mengkilap + **sprinkles (Geometry Nodes)** + **Mug halus** + **Depth of Field** di kamera + minimal **3 sentuhan anti-nyontek**.

---

## 0. Persiapan Cepat (5–10 Menit)

Sebelum masuk ke Geometry Nodes, rapikan dulu 3 hal kecil ini di `Donut_Project.blend`:

1. **Rename objek di Outliner** biar tidak bingung:
   - `Torus` → `Donut`
   - `Torus.001` → `Icing`
   - `Cylinder` → `Mug`
   - `Plane` → `Coaster`
   - `Plane.001` → `Backdrop`
2. **Apply Scale (`Ctrl + A` → `Scale`)** di Object Mode pada:
   - `Mug`, `Coaster`, `Plate`, `Icing`, dan `Backdrop`
   - *Kenapa penting?* Supaya modifier, Bevel, dan ukuran sprinkles di Geometry Nodes tidak melar atau gepeng.
3. **Haluskan shading (Smooth):**
   - Pilih `Mug` → klik kanan → **Shade Smooth** (kalau sudut gagang masih patah, tambah modifier **Subdivision Surface** level `1–2` atau **Smooth by Angle**).
   - Pilih `Plate` → klik kanan → **Shade Smooth**.
   - Pilih `Coaster` → opsional tambah modifier **Bevel** (`Amount: 0.005–0.01`, `Segments: 2–3`) supaya tepi bintang menangkap cahaya tipis.

---

## 1. Upgrade Material Icing (Biar Tidak Flat)

Pilih objek `Icing`, buka tab **Shading**, lalu atur node **Principled BSDF**:

| Parameter | Nilai Awal yang Direkomendasikan | Efek Visual |
| :--- | :--- | :--- |
| `Base Color` | Pink strawberry hangat / cokelat / matcha | Warna dasar icing |
| `Roughness` | `0.18 – 0.30` | Icing terlihat lembut mengkilap (bukan plastik doff) |
| `Subsurface Weight` | `0.15 – 0.25` | Cahaya sedikit menembus tipis seperti gula asli |
| `Coat Weight` | `0.25 – 0.40` | Lapisan kilap halus di permukaan atas icing |
| `Coat Roughness` | `0.08 – 0.15` | Pantulan highlight terasa lebih segar & menggugah selera |

> **Tips:** Setelah sprinkles jadi, jangan lupa beri **Subsurface** tipis juga pada material roti (`Donut`) kalau mau terasa makin empuk.

---

## 2. Geometry Nodes Pemula — Sprinkles / Meses

Ini materi inti Fase 2 yang belum selesai.

### Langkah A — Buat Objek Sprinkle
1. `Shift + A` → **Mesh → Cylinder** (di *Object Mode*, rename jadi `Sprinkle_Long`).
2. Kecilkan ukurannya sampai seukuran meses asli dibanding donat (pakai `S`, lalu `S + Z` untuk memanjangkan).
3. Klik kanan → **Shade Smooth**.
4. Masuk *Edit Mode* (`Tab`), pilih loop tengah atau bevel ujungnya (`Ctrl + B`) biar ujungnya agak membulat.
5. `Ctrl + A` → **Scale** (wajib!).
6. Buat beberapa duplikat (`Shift + D`) dengan sedikit beda panjang/lekukan & warna (misal: putih, kuning, biru pastel, cokelat, merah) lalu masukkan semua ke satu **Collection** bernama `Sprinkles`.
   - Sembunyikan collection `Sprinkles` dari render (ikon kamera & mata) setelah nanti dipakai sebagai instance.

### Langkah B — Batasi Area Tumbuh dengan Weight Paint
Supaya meses tidak tumbuh di bagian **bawah** atau **tetesan pinggir** icing:
1. Pilih objek `Icing`, masuk **Weight Paint** mode (`Ctrl + Tab`).
2. Lukis warna **merah** di bagian atas donat (tempat meses seharusnya menempel).
3. Biarkan **biru** di bagian pinggir bawah & dalam lubang donat.
4. Di *Properties → Data (segitiga hijau) → Vertex Groups*, rename grupnya menjadi `Sprinkle_Mask`.

### Langkah C — Susun Node Graph Geometry Nodes
Pilih objek `Icing` → buka workspace **Geometry Nodes** → klik **New**.

Susun alur node sederhana berikut:

```mermaid
flowchart LR
    A["Group Input (Icing)"] --> B["Distribute Points on Faces (Poisson Disk)"]
    A --> G["Join Geometry"]
    B --> C["Instance on Points"]
    D["Collection Info (Sprinkles)"] --> C
    E["Random Value (Vector) - Rotation"] --> C
    F["Random Value (Float) - Scale"] --> C
    C --> G
    G --> H["Group Output"]
```

Pengaturan penting di masing-masing node:
- **Distribute Points on Faces:**
  - Ubah metode dari `Random` → **`Poisson Disk`** (supaya meses tidak saling bertumpuk).
  - `Distance Min`: mulai dari `0.03 – 0.05` (sesuaikan skala donatmu).
  - `Density Max`: `500 – 1500` (atur sesuai selera ramai/sepinya meses).
  - Hubungkan slot **`Selection`** ke socket kosong di **Group Input**, lalu di panel *Modifier* pilih atribut **`Sprinkle_Mask`** agar meses hanya muncul di area merah Weight Paint!
- **Collection Info (`Sprinkles`):**
  - Centang **`Separate Children`** dan **`Reset Children`**.
  - Hubungkan `Instances` → `Instance` pada **Instance on Points**.
  - Centang **`Pick Instance`** di **Instance on Points** (supaya tiap titik memilih 1 variasi sprinkle secara acak, bukan seluruh collection sekaligus).
- **Rotasi acak biar natural:**
  - Ambil socket **`Rotation`** dari **Distribute Points on Faces**, gabungkan atau tambah `Random Value (Float)` pada sumbu **Z** (atau `Rotate Instances` dengan `Local Space` aktif, sumbu Z `-3.14` sampai `3.14`) supaya meses tetap rebah mengikuti permukaan icing.
- **Skala acak:**
  - Hubungkan `Random Value (Float)` (`Min: 0.75`, `Max: 1.25`) ke slot **`Scale`** pada **Instance on Points**.

> **Bonus Cepat (Material Acak 1 Objek):** Kalau hanya ingin pakai 1 objek `Sprinkle_Long` dengan banyak warna, di **Shader Editor** pakai node **`Object Info (Random)`** → **`Color Ramp`** (ubah mode ke `Constant`, isi 4–5 warna pastel) → **`Base Color`** di Principled BSDF.

---

## 3. Kamera, Komposisi & Depth of Field (DOF)

Lighting kamu sekarang sudah pakai **Three-Point Lighting** (`Key_Light`, `Fill_Light`, `Rim_Light`). Tinggal sempurnakan kameranya:

1. **Focal Length (Lensa):**
   - Pilih `Camera` → *Properties → Camera (ikon kamera hijau)*.
   - Coba ubah dari `50 mm` ke **`65 mm – 85 mm`** (lalu mundurkan kamera sedikit jika terlalu dekat). Perspektif produk makanan akan terlihat lebih proporsional & estetik.
2. **Panduan Komposisi (Rule of Thirds):**
   - Di tab Camera → **Viewport Display → Composition Guides** → centang **`Thirds`**.
   - Posisikan donat dan mug agar berada di dekat perpotongan garis 1/3, tidak terlalu mepet tepi frame.
3. **Depth of Field (Blur Background Halus):**
   - Di tab Camera → centang **`Depth of Field`**.
   - **`Focus Object`:** pilih `Donut`.
   - **`F-Stop`:** coba **`2.8 – 4.0`** (makin kecil angka = background & mug makin blur; jangan terlalu kecil biar donat tetap tajam seluruhnya).
4. **Coba Bandingkan Render Eevee vs Cycles:**
   - Simpan hasil Eevee dulu di `D:\Project_Blender\1_Latihan\Img\`.
   - Coba switch *Render Engine* ke **Cycles** → aktifkan **Denoising** → **`Max Samples: 128`** (jangan 4096).
   - Render dan simpan sebagai pembanding (`Donut_Cycles.png`) di `D:\Project_Blender\1_Latihan\Img\`.

---

## 4. Tantangan Anti-Nyontek (Pilih Minimal 3)

Kamu sudah punya **2 variasi original** (menambahkan **Mug** + **Coaster bintang**). Pilih minimal **1–2 lagi** di bawah ini supaya Fase 2 tuntas 100%:

- [ ] Ganti rasa/warna icing (misal: **Matcha**, **Cokelat Gelap**, **Caramel**, atau **Strawberry** dengan drizzle garis tipis).
- [ ] Buat **variasi topping** selain meses standar (misal: bola-bola gula bulat / *nonpareils*, serpihan cokelat, atau potongan kacang).
- [ ] Isi **Mug** dengan kopi/matcha latte (silinder tipis di dalam mug dengan material gelap mengkilap + buih sederhana).
- [ ] Ganti **mood cahaya** (misal: suasana pagi hangat keemasan vs studio gelap kontras tinggi).
- [ ] Coba **sudut kamera** berbeda (misal: *low angle* sedikit lebih rendah biar donat tampak besar & dramatis).

---

## 5. Referensi Belajar & Aset Gratis

- **Playlist Donut Tutorial v5 (Blender Guru):** [YouTube Playlist](https://www.youtube.com/playlist?list=PLjEaoINr3zgEPv5y--4MKpciLaoQYZB1Z) — fokus tonton bagian *Geometry Nodes (Sprinkles)*, *Camera/DOF*, dan *Final Render*.
- **Poly Haven (HDRI Gratis untuk Lighting Alami):** [polyhaven.com/hdris](https://polyhaven.com/hdris) — kalau mau coba pencahayaan studio/jendela asli selain Area Light.
- **Blender Cheat Sheet / Dokumentasi Geometry Nodes:** [docs.blender.org](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html).

---

## Checklist Penyelesaian Fase 2

- [ ] Rename objek + `Apply Scale` + `Shade Smooth` pada `Mug` dan `Plate`
- [ ] Material `Icing` sudah di-upgrade (`Roughness`, `Subsurface`, `Coat`)
- [ ] `Sprinkles` berhasil ditabur otomatis pakai **Geometry Nodes** + **Weight Paint**
- [ ] `Camera` sudah pakai **Depth of Field** (fokus ke `Donut`)
- [ ] Minimal **3 variasi anti-nyontek** selesai
- [ ] Render final tersimpan di `D:\Project_Blender\1_Latihan\Img\` (Eevee dan/atau Cycles 128 samples)

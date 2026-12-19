# Gudang Blok

Website statis untuk berbagi tautan shader dan mod Minecraft.

## Publikasikan gratis dengan GitHub Pages

1. Buat repository baru di GitHub dan pilih **Public**.
2. Unggah seluruh isi folder ini ke direktori utama repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
6. Tunggu proses selesai. GitHub akan menampilkan alamat website di halaman Pages.

Website dapat dibuka tanpa login GitHub atau Claude setelah dipublikasikan. Login GitHub hanya diperlukan oleh pemilik untuk mengelola repository.

## Mengisi daftar karya

Edit `index.html`, cari `const KARYA=[` lalu masukkan data karya sebagai objek JSON. Contoh:

```js
const KARYA=[
  {"name":"Contoh Shader","type":"shader","loader":"Iris","mc":"1.21.4","author":"Nama Pembuat","desc":"Deskripsi singkat.","url":"https://example.com/file.zip","img":"","t":"2026-12-19"}
];
```

Gunakan tautan HTTPS dan bagikan hanya karya yang memang boleh dibagikan. Tombol **Tambah karya** pada halaman admin hanya membuat baris untuk disalin; perubahan daftar tetap perlu dimasukkan ke `index.html` dan diunggah ulang.

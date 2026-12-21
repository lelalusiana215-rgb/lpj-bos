# LPJ BOS

Aplikasi web statis untuk menyiapkan dokumen LPJ BOS. Tidak perlu instalasi atau proses build.

## Publikasi di GitHub Pages

1. Ekstrak ZIP di komputer. Masuk ke GitHub dan buat repositori khusus bernama `lpj-bos`. Pada GitHub Free, gunakan repositori publik. Kode dan konten yang diunggah akan terbuka untuk umum.
2. Pilih **Add file → Upload files**. Unggah hanya `index.html` dan `README.md` langsung di tingkat teratas repositori. Pilih **Commit changes** pada cabang `main`.
3. Buka **Settings → Pages → Build and deployment**. Pilih **Deploy from a branch**, cabang **main**, folder **/(root)**, lalu **Save**.
4. Setelah proses selesai, klik **Visit site**. Alamat umumnya `https://NAMA-AKUN.github.io/lpj-bos/`. Ganti NAMA-AKUN dengan nama pengguna atau organisasi. Jika situs belum tersedia, periksa tab **Actions**.

## Menghubungkan subdomain sekolah

Contoh di bawah memakai alamat ilustrasi `lpj.sekolah.example`. Anda memerlukan akses pengelolaan DNS untuk domain sebenarnya.

1. Verifikasi domain induk pada pengaturan akun atau organisasi GitHub di **Settings → Pages → Add a domain**. Ikuti petunjuk penambahan TXT di pengelola DNS dan pertahankan TXT setelah verifikasi.
2. Di repositori, buka **Settings → Pages → Custom domain**, isi subdomain tanpa https atau garis miring, lalu simpan. GitHub membuat berkas CNAME untuk publikasi dari cabang. Pertahankan berkas tersebut saat memperbarui aplikasi.
3. Di panel DNS, buat CNAME untuk host `lpj` dengan tujuan `NAMA-AKUN.github.io` tanpa https dan tanpa nama repositori. Pastikan host belum digunakan layanan lain. Hindari wildcard.
4. Setelah pemeriksaan DNS berhasil dan sertifikat tersedia, aktifkan **Enforce HTTPS**. Perubahan DNS dapat memerlukan hingga 24 jam. Uji alamat HTTPS sebelum memasukkan data.
5. Untuk domain utama tanpa subdomain, ikuti [panduan DNS GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Pengaturannya berbeda.

## Menjaga data sekolah

- Situs ini tidak menyediakan login, basis data server, atau sinkronisasi antarperangkat. Data tersimpan di browser dan bisa dibaca oleh pengguna profil browser yang sama. Gunakan perangkat dan profil browser khusus yang tepercaya.
- Semua situs pada host yang sama dapat berbagi penyimpanan lokal. Gunakan subdomain khusus yang hanya melayani aplikasi ini. Batasi hak mengubah kode repositori kepada pihak tepercaya.
- Jangan unggah cadangan JSON, dokumen sekolah, NIP, kata sandi, atau data transaksi ke GitHub.
- Sebelum pindah dari file HTML lokal atau dari alamat GitHub ke domain khusus, buka **Rekap LPJ → Unduh cadangan** di alamat lama. Di alamat baru pilih **Rekap LPJ → Pulihkan cadangan**. Pemulihan mengganti seluruh riwayat di tujuan. Cadangkan tujuan lebih dahulu jika berisi transaksi. Isi kembali Profil Sekolah karena cadangan transaksi tidak menyertakan pengaturan profil terpisah.
- Saat memperbarui aplikasi, ganti hanya index.html. Simpan cadangan secara aman dan periksa ketentuan BOS terkini sebelum memakai dokumen resmi.

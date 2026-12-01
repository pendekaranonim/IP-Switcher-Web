# IP Switcher Web
Dashboard statis untuk profil WireGuard, Android dan iOS.

## Batasan penting
- IP yang dimasukkan harus merupakan endpoint server WireGuard yang kamu miliki/kelola. Menulis IP saja tidak mengubah IP public smartphone.
- Browser tidak dapat mengaktifkan atau mematikan VPN sistem. Impor file client `.conf` ke aplikasi WireGuard lalu aktifkan/nonaktifkan tunnel di aplikasi.
- File `.conf` berisi private key. Jangan unggah file tersebut ke GitHub atau bagikan kepada orang lain.
- Dashboard meminta IP public dari api.ipify.org dan menyimpan profil di localStorage browser.

## Deploy GitHub Pages
1. Buat repository `IP-Switcher-Web`.
2. Upload `index.html`, `style.css`, `app.js`, dan `README.md` ke root repository.
3. Repository → Settings → Pages.
4. Pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
5. Buka URL Pages dari browser Android/iPhone.

## Pakai WireGuard
1. Siapkan server WireGuard dengan IP public milik kamu dan buat konfigurasi client khusus smartphone.
2. Di website, simpan informasi endpoint dan pilih file `.conf` client.
3. Impor file ke aplikasi WireGuard resmi (Android/iOS) melalui opsi tambah tunnel dari file.
4. Aktifkan tunnel di aplikasi, lalu tekan Periksa IP di dashboard.
5. Untuk kembali normal, matikan tunnel di aplikasi WireGuard.

Website ini adalah dashboard awal; belum memiliki kontrol VPN ON/OFF otomatis karena OS membatasi kontrol VPN dari browser.

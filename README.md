# TMEP Instances Registry

Daftar komunitas yang menggunakan platform 
The Mother Earth Project (TMEP).

## Cara mendaftarkan komunitas baru

1. Fork repo ini
2. Edit `instances.json` — tambahkan entry baru:
   {
     "url": "https://your-community.vercel.app",
     "name": "Nama Komunitas",
     "version": "2.3",
     "admin": "github_username",
     "region": "Kota, Negara",
     "registered_at": "YYYY-MM-DD",
     "description": "Deskripsi singkat komunitas"
   }
3. Buat Pull Request
4. Komunitas Anda akan muncul di halaman /instances
   setelah PR di-merge

## Syarat pendaftaran

- Menggunakan kode TMEP tanpa modifikasi
- Version harus sama dengan versi resmi terbaru
- URL harus aktif dan bisa diakses publik
- Admin bertanggung jawab atas komunitas yang didaftarkan

## Open Source

Platform ini open source. Fork repo utama di:
https://github.com/wahana108/earth-protector-migration

# The Mother Earth Project (TMEP)

Platform komunitas NFT charity berbasis konsensus — mengabadikan tindakan nyata charity melalui sistem NFT yang transparan dan terdesentralisasi.

🌐 **Demo:** https://earth-protector-migration.vercel.app

---

## Tentang platform ini

TMEP bukan marketplace NFT biasa. Ini adalah **lapisan media sosial** yang mengindex tindakan charity agar mudah ditemukan dan diapresiasi komunitas. Semua nilai di sistem adalah simbolik — tidak ada transfer dana langsung.

- Developer mendaftarkan project charity nyata sebagai NFT
- Komunitas membeli NFT sebagai bentuk dukungan
- Validator memberikan jaminan keaslian project
- Pool rekomendasi menjamin antrian likuiditas

---

## Stack teknologi

- **Frontend:** Next.js 15 + React
- **Backend:** Firebase (Firestore, Auth)
- **Hosting:** Vercel (recommended)
- **Styling:** Tailwind CSS + shadcn/ui

---

## Cara fork dan deploy komunitas sendiri

### Prasyarat
- Node.js 18+
- Akun Firebase (free tier cukup)
- Akun Vercel (free tier cukup)
- Akun GitHub

### Langkah 1 — Fork repo ini
```bash
# Fork via GitHub UI, lalu clone
git clone https://github.com/YOUR_USERNAME/earth-protector-migration.git
cd earth-protector-migration
npm install
```

### Langkah 2 — Buat Firebase project baru
1. Buka [console.firebase.google.com](https://console.firebase.google.com)
2. Buat project baru
3. Aktifkan **Firestore Database** (production mode)
4. Aktifkan **Authentication** → Email/Password + Google
5. Catat konfigurasi Firebase (Project Settings → Your apps)

### Langkah 3 — Setup environment variables
```bash
# Copy template
cp .env.example .env.local

# Edit .env.local dengan nilai dari Firebase project Anda
```

Isi `.env.local`:
```env
# Email administrator utama komunitas Anda
NEXT_PUBLIC_SUPER_ADMIN_EMAIL=your-admin@email.com

# Firebase Config (dari Firebase Console → Project Settings)
NEXT_PUBLIC_FIREBASE_API_KEY=your-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
```

### Langkah 4 — Deploy Firestore rules dan indexes
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Pilih project Anda
firebase use your-project-id

# Deploy rules dan indexes
firebase deploy --only firestore:rules,firestore:indexes
```

### Langkah 5 — Deploy ke Vercel
1. Push ke GitHub
2. Import project di [vercel.com](https://vercel.com)
3. Tambahkan semua environment variables yang sama dengan `.env.local`
4. Deploy

### Langkah 6 — Inisialisasi komunitas
1. Login ke website dengan email yang sama dengan `NEXT_PUBLIC_SUPER_ADMIN_EMAIL`
2. Buka `/parameters`
3. Klik **"Inisialisasi Konfigurasi"**
4. Komunitas Anda siap digunakan!

---

## Daftarkan komunitas Anda

Setelah komunitas berjalan, daftarkan ke jaringan TMEP agar bisa ditemukan komunitas lain:

1. Fork repo [earth-nft-instances](https://github.com/wahana108/earth-nft-instances)
2. Edit `instances.json` — tambahkan entry komunitas Anda
3. Buat Pull Request
4. Komunitas Anda akan muncul di halaman `/instances` semua platform TMEP

---

## Dokumentasi

- [MANIFESTO.md](./MANIFESTO.md) — Penjelasan untuk komunitas umum
- [TECHNICAL_MANIFESTO.md](./TECHNICAL_MANIFESTO.md) — Spesifikasi teknis lengkap
- [CLAUDE.md](./CLAUDE.md) — Konteks untuk AI development assistant

---

## Kontribusi

Project ini open source. Kontribusi sangat disambut:
- Bug fixes
- Feature improvements
- Dokumentasi
- Terjemahan

Buka issue atau pull request di GitHub.

---

## Lisensi

Open source — bebas digunakan, dimodifikasi, dan didistribusikan untuk kepentingan komunitas.

---

> "Platform ini adalah sekedar lapisan media sosial yang mengindex NFT dan developer terbaik untuk dijadikan referensi mana project yang layak untuk diberikan apresiasi."

# AGENTS.md: lemma

## Proyek

Catatan hasil belajar dengan timer opsional. Aplikasi statis yang tersinkron lewat Supabase. Arsitektur modul ada di `README.md`.

- `src/template.html`: sumber aplikasi, **sunting di sini**
- `src/keystone.js`, `src/icons.js`, `src/assets/`: logo dan ikon
- `build.py`: menggabungkan `src/` menjadi `index.html`
- `index.html`: hasil build, **jangan disunting langsung**
- `supabase/notes.sql`: tabel `notes`
- `tests/`: skrip Playwright dengan Supabase tiruan

## Perintah

Node 22 dan Python 3 (skrip memanggil `python3`).

```bash
npm install
npx playwright install chromium
npm run build          # src/ -> index.html
npm test               # build lalu semua tes
node tests/sync.js     # satu file tes (build dulu)
npm run icons          # buat ulang ikon, lalu build
```

Tes menulis hasil `PASS`/`FAIL`; screenshot masuk `tests/out/`. `npm install` membuat `package-lock.json`; jangan ikut di-commit.

**Tes yang diketahui gagal pada hari Senin:** `tests/deleted-category.js`, "total Git 3j tetap dihitung minggu ini". Data uji "kemarin" jatuh di minggu sebelumnya. Jangan mengubah aplikasi untuk mengakali tes ini.

## Aturan mengubah

- Setelah menyunting `src/`, bangun ulang dan sertakan `index.html` dalam commit yang sama. CI gagal bila keduanya tidak sama.
- Tampilan hanya membaca keadaan; perubahan keadaan lewat modul (`Hari`, `Catatan`, `Kategori`, `Timer`, `Sync`).
- Perhitungan hari memakai zona Asia/Bangkok dan jam pergantian hari.
- Nama lama sengaja dipertahankan: paket `studyo`, `window.StudyO`, kunci `localStorage` `study_break_v2`.
- Antarmuka dan komentar berbahasa Indonesia.

## Deploy dan keamanan

GitHub Pages membuka `index.html`. Bila skema berubah, minta pengguna menjalankan SQL di Supabase **sebelum** push. Publishable key Supabase boleh ada di kode selama RLS aktif. Jangan pernah memasukkan `service_role`/secret key, kata sandi, atau token.

## Git: commit & push (wajib)

Berlaku untuk semua agent dan semua perubahan, sekecil apa pun.

1. **Sebelum commit & push, tanya dulu** ke pengguna: mau commit & push sendiri, atau agent yang melakukannya? Tunggu jawabannya.
2. Bila pengguna memilih sendiri: jangan jalankan `git commit` atau `git push`. Cukup sebutkan file yang berubah.
3. Bila agent yang melakukannya: **tanya lagi mau diisi apa pesan commit-nya**, lalu pakai pesan itu persis. Jangan mengarang pesan, dan jangan commit sebelum dijawab.
4. Persetujuan hanya berlaku untuk commit & push saat itu. Untuk perubahan berikutnya, tanya lagi.

### Identitas (bila agent yang commit & push)

Author **dan** committer harus `cassieorcasey <sheishirorakki@gmail.com>`. Atur di repo ini (tanpa `--global`):

```bash
git config user.name "cassieorcasey"
git config user.email "sheishirorakki@gmail.com"
git commit -m "<pesan dari pengguna>"
git log -1 --format='%an <%ae> | %cn <%ce>'
```

Variabel lingkungan `GIT_AUTHOR_*` dan `GIT_COMMITTER_*` mengalahkan `git config`. Bila `git log` menampilkan identitas lain, hapus variabel itu, jalankan `git commit --amend --reset-author --no-edit` pada commit yang belum di-push, lalu periksa lagi sebelum push.

### Verifikasi lewat API GitHub (wajib, setelah push)

Jalankan untuk setiap commit yang baru di-push (ganti `HEAD` dengan SHA lain bila lebih dari satu):

```bash
gh api "repos/cassieorcasey/lemma/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/lemma/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.

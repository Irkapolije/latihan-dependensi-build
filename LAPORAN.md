# Laporan: Standar Pengelolaan Dependensi dan Build (Pertemuan 13)

## 1. Tujuan
Menerapkan manifest/lockfile, reproducible install (`npm ci`), pin versi vs range, audit keamanan (`npm audit`), multi-stage Dockerfile, dan CI GitHub Actions.

## 2. Environment
- OS: [Isi output uname -a]
- Node: [Isi output node -v]
- npm: [Isi output npm -v]
- Git: [Isi output git --version]
- Docker: [Isi output docker --version]

## 3. Langkah & Perintah
- Latihan 1 (Manifest & Lockfile): `grep -A3 "node_modules/express" package-lock.json`, `npm ls -all --parseable | wc -l`
- Latihan 2 (Reproducible Install): `npm ci` 2x + `sha256sum` + `diff` vs `npm install`
- Latihan 3 (Pin Versi vs Range): uji `^4.18.2` vs `4.18.2`
- Latihan 4 (Audit Keamanan): `npm audit`, uji `lodash@4.17.15`, `npm audit fix`
- Latihan 5 (Docker Multi-Stage): `docker build` 2 tag + cek `npm ci`
- Latihan 6 (CI/CD): push `.github/workflows/ci.yml` + uji syntax error di `index.js`

## 4. Hasil
- Total dependensi (`npm ls -all --parseable | wc -l`): [Isi angka]
- Diff checksum `npm ci`: [IDENTIK / output]
- Hasil `npm audit`: [Isi ringkasan]
- Ukuran image Docker: [Isi output docker images latihan-app]
- Status GitHub Actions: [Success / link run]

## 5. Analisis & Jawaban Refleksi
- **Manifest vs lockfile:** `package.json` hanya menyimpan rentang/aturan direct dependency; `package-lock.json` mengunci versi eksak dan pohon transitive dependency. Hapus lockfile lalu `npm install` bisa menghasilkan tree berbeda.
- **`npm ci` vs `npm install`:** `npm ci` memakai lockfile secara ketat dan lebih cepat di CI; `npm install` cocok saat menambah/mengubah dependensi lokal.
- **Range vs exact:** Library memakai range (`^`) agar kompatibel dengan host; aplikasi memakai versi exact + lockfile. `latest` berisiko mematahkan build secara diam-diam.
- **High vs critical:** `critical` berdampak eksploitasi paling parah/segera; `npm audit fix --force` berisiko karena bisa membawa breaking change.
- **Multi-stage & layer cache:** Memisahkan build/dependency dari runtime image mengecilkan ukuran; `COPY package*.json` sebelum `COPY .` memanfaatkan layer cache saat kode berubah.
- **CI:** `security-audit` bergantung pada `build` agar audit tidak membuang waktu jika build dasar gagal; `concurrency` membatalkan run lama pada branch yang sama.

## 6. Kesimpulan & Refleksi
- [Isi ringkasan pembelajaran & kendala selama praktik]

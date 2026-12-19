# Laporan: Standar Pengelolaan Dependensi dan Build (Pertemuan 13)

- **Nama:** Irsyad
- **NIM:** [Isi NIM Anda]
- **Repository:** https://github.com/Irkapolije/latihan-dependensi-build
- **Dokumentasi Pendukung:** `docs/dependencies.md`

## 1. Tujuan
Menerapkan standar pengelolaan dependensi dan build yang reproducible: pemisahan manifest (`package.json`) dan lockfile (`package-lock.json`), instalasi deterministik (`npm ci`), strategi pin versi vs range, audit keamanan (`npm audit`), konfigurasi `Dockerfile` multi-stage, serta otomasi pipeline CI di GitHub Actions.

## 2. Environment
- **OS:** Fedora Linux 44 (Xfce) x86_64 (`Linux 192.168.1.38 7.3.8-200.fc44.x86_64 #1 SMP PREEMPT_DYNAMIC Sun Dec  6 18:00:04 UTC 2026 x86_64 GNU/Linux`)
- **Node.js:** `v22.23.4`
- **npm:** `10.9.9`
- **Git:** `git version 2.56.1`
- **Docker:** Tidak terpasang di lingkungan lokal (pengembangan dilakukan pada laptop RAM 3.20 GiB tanpa daemon container). `Dockerfile` multi-stage tetap disiapkan sebagai artefak konfigurasi.

## 3. Langkah & Perintah yang Dijalankan
1. **Latihan 1 — Manifest & Lockfile**
   ```bash
   npm install
   grep -A3 "node_modules/express" package-lock.json
   npm ls -all --parseable | wc -l
   ```
2. **Latihan 2 — Reproducible Install (`npm ci` vs `npm install`)**
   ```bash
   rm -rf node_modules && npm ci && find node_modules -type f -exec sha256sum {} + | sort > /tmp/hash1.txt
   rm -rf node_modules && npm ci && find node_modules -type f -exec sha256sum {} + | sort > /tmp/hash2.txt
   diff /tmp/hash1.txt /tmp/hash2.txt && echo "IDENTIK"
   ```
3. **Latihan 3 — Pin Versi vs Range**
   - Menguji deklarasi `"express": "4.18.2"` (exact) agar versi terkunci bersama `package-lock.json`.
4. **Latihan 4 — Audit Keamanan**
   ```bash
   npm audit
   npm install lodash@4.17.15 --save-exact
   npm audit
   npm audit fix
   git checkout -- package.json package-lock.json
   npm ci
   ```
5. **Latihan 5 — Build Docker Multi-Stage**
   - Menyusun `Dockerfile` multi-stage berbasis `node:20.11.1-alpine` dengan `npm ci --omit=dev`. Pengujian `docker build` lokal tidak dijalankan karena Docker tidak terpasang.
6. **Latihan 6 — CI/CD GitHub Actions (Uji Gagal lalu Pulih)**
   - Menambahkan `.github/workflows/ci.yml` dengan job `build` dan `security-audit` (`needs: build`).
   - Membuat branch `uji-gagal-ci` dengan syntax error pada `index.js` (`const app = ;`), membuka Pull Request ke `main`, lalu memulihkan `index.js` dari `main`.

## 4. Hasil Pengujian
| Pengujian | Hasil Aktual |
|---|---|
| Total dependensi (`npm ls -all --parseable \| wc -l`) | **69** paket (1 direct dependency: `express@4.18.2`, sisanya transitive dependency) |
| Checksum 2x `npm ci` | **IDENTIK** (`diff` tidak menghasilkan perbedaan) |
| `npm audit` baseline (`express@4.18.2`) | **7 vulnerabilities** (3 low, 1 moderate, 3 high) — `body-parser`, `cookie`, `path-to-regexp`, `qs`, `send`, `serve-static`, `express` |
| `npm audit` setelah tambah `lodash@4.17.15` | **8 vulnerabilities** (3 low, 1 moderate, 4 high) — tambahan `high` pada `lodash` |
| `npm audit fix` (non-breaking) | Tetap 8 vulnerabilities karena perbaikan `express@4.22.3` dan `lodash@4.18.1` berada di luar rentang versi exact (memerlukan `--force`) |
| Setelah restore `package.json` & `package-lock.json` + `npm ci` | Kembali ke **7 vulnerabilities** (3 low, 1 moderate, 3 high) |
| Docker multi-stage build | Tidak dijalankan lokal (Docker tidak terpasang); file `Dockerfile` tersedia di repository |
| GitHub Actions — job `build` (PR `uji-gagal-ci`) | **Merah (Failed)** saat `index.js` diberi syntax error; **Hijau (Passed)** setelah `index.js` dipulihkan |
| GitHub Actions — job `security-audit` | Dilewati (skipped) saat `build` gagal karena `needs: build`; gagal/terhenti pada ambang `--audit-level=high` selama `express@4.18.2` belum di-upgrade |

## 5. Analisis & Jawaban Refleksi
1. **Manifest vs Lockfile:** `package.json` hanya mendeklarasikan 1 direct dependency (`express`), sedangkan `package-lock.json` mengunci versi eksak dan seluruh pohon transitive dependency (69 paket). Jika lockfile dihapus lalu `npm install` dijalankan ulang, versi transitive dependency bisa berubah.
2. **`npm ci` vs `npm install`:** Dua kali `npm ci` menghasilkan checksum `node_modules` yang `IDENTIK`, membuktikan instalasi deterministik dan lebih cepat di CI. `npm install` tetap digunakan saat menambah/memperbarui dependensi di lingkungan lokal.
3. **Pin Versi vs Range:** Library sebaiknya memakai range (`^`) agar kompatibel dengan host, sedangkan aplikasi produksi wajib memakai versi exact + lockfile. Penggunaan `latest` berisiko mematahkan build secara diam-diam.
4. **Audit Keamanan (`high` vs `critical`):** Severity `critical` memiliki dampak eksploitasi paling parah/segera. `npm audit fix --force` berisiko karena dapat menginstal versi di luar rentang yang ditetapkan (contoh: `express@4.22.3` atau `lodash@4.18.1`) dan membawa *breaking change*.
5. **Dockerfile Multi-Stage:** Pemisahan stage builder dan runtime mengecilkan ukuran image akhir; `COPY package*.json ./` sebelum `COPY index.js ./` memanfaatkan layer cache agar dependensi tidak diinstal ulang ketika hanya kode sumber yang berubah.
6. **Workflow CI:** Job `security-audit` bergantung pada `build` (`needs: build`) agar audit tidak membuang resource jika syntax/build dasar gagal. `concurrency` membatalkan run lama pada branch yang sama untuk menghemat menit CI.

## 6. Kesimpulan & Refleksi
Pengelolaan dependensi yang baik membutuhkan kombinasi manifest dengan versi exact, lockfile yang di-commit, `npm ci` di CI, serta audit keamanan berkala. Pada pengujian ini, kendala ketiadaan Docker di laptop disiasati dengan tetap menyediakan konfigurasi `Dockerfile` multi-stage dan memfokuskan validasi CI pada lockfile, syntax check (`node --check index.js`), serta `npm audit`.

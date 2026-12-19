# Keputusan Dependensi & Studi Kasus

## Studi Kasus 1: Dependency Hell (Service A libx@1.x vs Service B libx@2.x)
- **Strategi terpilih:** Isolasi container (masing-masing service punya `Dockerfile` dan image sendiri).
- **Trade-off:** Penggunaan memori/disk sedikit lebih besar dibanding monorepo shared runtime, tetapi menghindari konflik breaking change antar service.

## Studi Kasus 2: Build Tidak Reproducible
1. Cek lockfile (`git ls-files | grep lock`)
2. Pastikan CI memakai `npm ci` (bukan `npm install`)
3. Pin versi runtime via `.nvmrc` & `node-version-file`
4. Samakan cache key dengan lockfile
5. Kontrol variabel environment

## Studi Kasus 3: Dependensi Usang & Rentan
- Klasifikasi severity & cek direct vs transitive
- Prioritas critical/high di branch terpisah
- Jalankan `npm audit fix` dulu sebelum `--force`
- Aktifkan Dependabot/Renovate & catat di PR/CHANGELOG

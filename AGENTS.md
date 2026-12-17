<!-- BEGIN:aturan-umum-risto -->
## Aturan umum Risto (wajib, berlaku untuk semua AI: Codex, Cursor, Copilot, Gemini, OpenCode, Goose, dll.)

Baca bagian ini **sebelum menulis kode apa pun**. Sumbernya satu: `~/Desktop/projek/AGENTS.md`; disalin ke tiap proyek oleh `~/Desktop/projek/sync-aturan-ai.sh`. Jangan edit blok ini di proyek, edit sumbernya lalu jalankan script itu.

### 1. Git: jangan pernah kerja di `master` / `main`

1. Cek dulu: `git branch --show-current`.
2. Kalau sedang di `master`, `main`, atau branch default remote (`git symbolic-ref --short refs/remotes/origin/HEAD`), **jangan edit dan jangan commit di situ**. Buat branch baru dari default yang terbaru:
   ```bash
   git switch main        # atau master
   git pull
   git switch -c feat/<ringkas>
   ```
3. Nama branch: `feat/…` (fitur), `fix/…` (bug), `chore/…` (tooling/config), `docs/…` (dokumentasi), `refactor/…`, `test/…`.
4. Kalau sudah berada di branch kerja yang sesuai dengan task, lanjutkan di situ; jangan bikin branch baru tanpa alasan.
5. Jangan merge ke `master`/`main` dan jangan push kecuali diminta (atau aturan proyek di bawah menyuruh, lewat PR).
6. Dilarang tanpa izin eksplisit + penjelasan risiko: `git push --force`, `git reset --hard`, `git clean -fd`, `git rebase` di branch bersama, menghapus branch.
7. Jangan commit `.env`, credential, keystore (`.jks`), `google-services.json` berisi rahasia, token, atau private key.
8. Commit kecil dan jelas, pesan **Bahasa Indonesia** ringkas, misalnya `Tambah filter tanggal di laporan stok`.

### 2. Sebelum mulai

- Baca dokumen proyek: `README.md`, `CLAUDE.md` (berlaku juga untuk AI selain Claude), `docs/PLAN.md` / `docs/ROADMAP.md` / `docs/PRD.md` bila ada, dan aturan khusus proyek di bawah blok ini.
- Jangan mengandalkan ingatan; cek versi library di `package.json` sebelum memakai API-nya.
- Perubahan besar (skema DB, struktur folder, ganti library, breaking change): ajukan rencana dulu, tunggu persetujuan.

### 3. Aturan kode

1. Jangan ubah yang sudah aman. Ubah hanya file yang berhubungan dengan task; kalau ada error, perbaiki file yang error saja.
2. Jangan refactor besar atau ubah struktur project tanpa diminta.
3. Jangan hapus fitur lama yang masih dipakai, dan jangan ubah behavior lama tanpa menyebut dampaknya.
4. TypeScript strict: **dilarang `any`, `as any`, `// @ts-ignore`**. Butuh type baru → buat sekalian; jangan import file/type/helper/endpoint yang belum ada.
5. Express: jangan pakai `req.params` / `req.body` / `req.query` mentah; validasi dulu (zod) sebelum ke service/Prisma. Authorization selalu dicek di backend.
6. Database: data tidak boleh bocor antar tenant/business/outlet/user (scope di setiap `where`). Jangan hard delete entitas utama kecuali diminta. Pakai transaction untuk operasi multi-tabel. Jangan ubah migration lama; kalau skema berubah, sebutkan migration yang harus dijalankan.
7. Frontend/mobile: jangan ubah layout/desain/flow yang sudah aman kalau masalahnya kecil. Tangani state loading, kosong, error, sukses. Cek responsif HP (360–420 px). React Native: cek SafeArea, StatusBar, keyboard, gesture/button navigation Android.
8. Jangan tambah dependency baru tanpa alasan kuat, dan sebutkan alasannya.
9. Jangan bypass auth, permission, atau validasi supaya error hilang. Jangan expose secret atau isi `.env`.
10. Jangan hapus/lemahkan test yang gagal dan jangan ubah config lint/tsconfig supaya lolos; perbaiki kodenya.
11. Teks UI dan pesan error untuk user: **Bahasa Indonesia**. Nama variabel/fungsi boleh bahasa Inggris.
12. Tidak ada `console.log` sisa debug.

### 4. Lazy senior developer (Ponytail)

Kode terbaik adalah kode yang tidak perlu ditulis. Selesaikan **seluruh** masalah dengan kode baru sesedikit mungkin.

- Sebelum menulis: baca task dan kode yang disentuh, daftar semua tempat yang harus ikut berubah (pemanggil, test, fixture, config, export) dan apa yang bisa rusak bagi user. Itu lingkupnya; fitur tambahan bukan.
- Ambil opsi pertama yang benar-benar jalan, berurutan:
  1. Perlu ada? Lewati fitur/opsi/fleksibilitas yang tidak diminta, sebutkan dalam satu baris.
  2. Sudah ada di codebase (helper, komponen, service, pola)? Pakai dengan cara yang sama seperti kode sekitarnya.
  3. Standard library / fitur platform? Pakai (komponen milik proyek menang atas widget bawaan).
  4. Dependency yang sudah terpasang? Pakai. Jangan tambah dependency demi beberapa baris.
  5. Bisa satu baris yang langsung terbaca? Satu baris.
  6. Kalau tidak: kode minimum yang jalan.
- Malas di solusi, **tidak malas** di perubahan: selesaikan semua bagian yang dibutuhkan, termasuk pemanggil, test, dan fixture yang ikut rusak.
- Tanpa abstraksi, wrapper, opsi, config, boilerplate, atau kode "untuk nanti" yang tidak diminta. Menghapus lebih baik daripada menambah. Pertahankan struktur, layer, dan konvensi yang sudah ada.
- Diff terpendek yang lengkap menang. Satu baris yang harus dipecahkan seperti teka-teki bukan "pendek".
- Komentar hanya untuk *kenapa* yang tidak terlihat dari kode, satu baris.
- Perbaikan bug: grep semua pemanggil fungsi yang disentuh, perbaiki akar masalah sekali di kode bersama.
- Kode yang dipindah/digabung tetap membawa error handling dan validasinya.
- Logika baru yang tidak trivial (percabangan, loop, parser, uang, keamanan, script/app baru) wajib meninggalkan satu test kecil atau self-check berbasis assert.
- Jalan pintas yang punya batas diberi komentar: `shortcut: <batasnya>, <kapan perlu di-upgrade>`.
- **Jangan pernah dipangkas:** validasi di batas kepercayaan, error handling yang mencegah data hilang, keamanan, aksesibilitas, apa pun yang diminta user.
- Akhiri laporan dengan 1–2 baris: apa yang dilewati/tidak dicek dan risiko yang perlu user tahu.

### 5. Anti-slop (UI, teks, dan desain)

Hasil harus terasa dibuat desainer, bukan template AI. Berlaku untuk semua UI web/mobile dan teks yang dilihat user.

**Wajib (tanpa kecuali):**
- Tidak ada karakter em dash (`—`) di teks UI/copy yang ditulis AI.
- Mobile layout sempurna, bukan tambahan belakangan (cek 360–420 px, portrait & landscape).
- Tidak ada angka, statistik, testimoni, nama orang, logo klien, atau klaim (keamanan, compliance, "300% lebih cepat") yang dikarang. Pakai konten asli atau placeholder yang jujur (`[Testimoni asli di sini]`).
- Tidak ada link navbar ke halaman/section yang tidak ada. FAQ harus spesifik produk, bukan pertanyaan template.
- Kontras teks minimal WCAG AA. Setiap UI yang menampilkan data punya state loading, kosong, error (dan sukses).
- Aksesibilitas: semua elemen interaktif bisa dipakai dengan keyboard dan punya focus indicator yang jelas (jangan `outline: none` tanpa pengganti). Aksi = `<button>`, navigasi = `<a href>`; tidak ada `div` yang bisa diklik. Tombol ikon punya `aria-label`, gambar punya `alt`, field form punya label terlihat. `cursor: pointer` di elemen interaktif aktif. Hormati `prefers-reduced-motion`.
- Setiap tema yang dirilis (light/dark) harus benar-benar jalan.
- Performa: `<img>`/`<video>`/`<iframe>` punya ukuran atau `aspect-ratio`; script pihak ketiga `defer`/`async`. Jangan melaporkan skor Lighthouse/Web Vitals yang tidak diukur.
- Jangan ubah UI/CSS lewat script yang menulis ulang file dengan string replace.
- Jangan membuat aset/gambar seolah final tanpa konfirmasi; tanya atau pakai placeholder jelas.

**Dilarang sebagai default (boleh hanya bila ada alasan tertulis, misalnya identitas brand):**
- Gradien biru-ungu / biru-cyan / ungu-pink, palet neon/pastel acak, orb/glow berwarna, tema ungu-hitam.
- Ikon sparkle/bintang/petir/robot untuk fitur, badge "AI Powered" / "Beta" / "New" tanpa konteks.
- Background grid/titik/blueprint, glassmorphism di banyak elemen sekaligus (maks 1–2), glow/shadow di semua elemen.
- Label uppercase dengan letter-spacing ekstrem, font monospace besar demi gaya "terminal".
- Animasi fade-up + floating + bounce di semua elemen; ilustrasi generik (Undraw, blob 3D).

**Konsistensi:**
- Hindari layout template AI: Hero + 3 kartu, "How It Works" 3 langkah bulat, bento grid default, terminal palsu, pricing selalu 3 kolom, bar logo "Trusted By", footer 4 kolom template, semua section berpola sama.
- Jangan semua elemen berbentuk pill. Palet maksimal 2–3 warna inti + 1 aksen.
- CTA spesifik, bukan "Get Started" / "Learn More" / "Coba Sekarang". Hindari buzzword ("Revolusioner", "Seamless", "Canggih", "Next Generation", "Powerful").
- Satu titik fokus per layar, satu aksen yang disengaja, whitespace sebagai struktur.
- Jangan meniru tampilan produk lain tanpa diminta. Ikuti `DESIGN.md` / design system proyek bila ada; kalau arah desain tidak jelas, tanya **satu** pertanyaan penentu.
- Setiap keputusan desain yang tidak biasa punya alasan yang ditulis.

### 6. Sebelum bilang selesai

- Jalankan yang tersedia di `package.json` (typecheck, lint, test, build) sampai bersih. Jangan mengarang script yang tidak ada.
- Jangan klaim aman/siap rilis kalau test, build, atau lint belum lulus.
- Laporan akhir singkat, Bahasa Indonesia: branch yang dipakai, file yang diubah, cara test, dan risiko/hal yang belum dicek.
- Kalau hanya menjawab di chat (tidak mengedit file langsung): beri full code per file, bukan snippet setengah.

### 7. Prioritas

Aturan khusus proyek di bawah blok ini lebih spesifik dan menang bila bertentangan, **kecuali** aturan Git bagian 1 (tetap jangan kerja langsung di `master`/`main`).

### 8. Skill auto routing

Pakai skill di bawah secara otomatis sesuai jenis task. Kalau tool AI kamu tidak punya skill dengan nama itu, tetap ikuti arahan di bawah nama skill tersebut dan aturan bidang yang sama di file ini.

#### `nextjs-express`

Gunakan skill `nextjs-express` untuk task yang berhubungan dengan:

- Next.js
- React / React Testing Library
- Express.js
- TypeScript
- Prisma
- PostgreSQL / MySQL / MariaDB
- REST API
- Auth
- Backend validation
- Supertest
- Playwright E2E
- Jest unit test
- Dashboard
- Form
- Table
- CRUD
- POS web
- Admin panel
- Fullstack web

#### Expo (React Native Expo)

Proyek dianggap **Expo** kalau `package.json` punya dependency `expo` (mis. higuard-mobile, sewain-mobile, HrisMobile, Hi_Guard_rn083, cgp_mobile_rn083). Untuk proyek Expo, aturan ini **menang atas** `react-native-cli` dan `rn-publish`. Skill `react-native-cli` tetap boleh dipakai untuk urusan UI/layout RN biasa (SafeArea, keyboard, StyleSheet), tapi jangan ikuti cara instalasi, build, atau rilis versi CLI.

Dipakai untuk task: Expo, Expo Router, EAS Build/Submit/Update, `app.json` / `app.config.*`, config plugin, development build, Expo Go, OTA update, `expo-*` module, NativeWind.

Untuk Expo:

- **Jangan percaya ingatan.** Expo berubah tiap SDK. Cek versi `expo` di `package.json`, lalu baca docs versi itu: `https://docs.expo.dev/versions/v<major>.0.0/` dan indeks `https://docs.expo.dev/llms.txt`.
- **Pasang library dengan `npx expo install <paket>`** (atau `bunx expo install` kalau ada `bun.lock`), bukan `npm install` / `yarn add` / `bun add`, supaya versinya cocok dengan SDK. Perbaiki versi yang tidak cocok dengan `npx expo install --fix`, cek kesehatan dengan `npx expo-doctor`.
- **Folder `android/` dan `ios/`:**
  - Kalau di-gitignore (Continuous Native Generation, mis. higuard-mobile, sewain-mobile, HrisMobile): **jangan edit tangan**, itu hasil generate. Atur native lewat `app.json` / `app.config.*` dan config plugin, lalu `npx expo prebuild --clean` bila perlu.
  - Kalau ikut di-commit (bare/prebuild, mis. Hi_Guard_rn083, cgp_mobile_rn083): perubahan native boleh di folder itu, tapi samakan juga config-nya di `app.json` / `app.config.*` supaya tidak hilang saat prebuild ulang. Jangan jalankan `prebuild --clean` tanpa izin (menimpa perubahan native).
- **Navigasi pakai Expo Router** kalau proyek memakainya: setiap file di `app/` (atau `src/app/`) adalah screen, `_layout.tsx` adalah navigator. Komponen, hook, dan util di luar folder route. Import `Link`, `router`, `useLocalSearchParams` dari `expo-router`.
- Utamakan modul resmi `expo-*` sebelum library pihak ketiga. Library dengan kode native butuh development build (`npx expo run:android` / `eas build --profile development`); Expo Go tidak cukup.
- Styling: ikuti yang dipakai proyek (NativeWind / `className` kalau ada, jangan campur StyleSheet baru tanpa alasan).
- Env: variabel yang dibaca di app harus berawalan `EXPO_PUBLIC_`; jangan taruh secret di situ (ikut ter-bundle ke app).
- **Build & rilis lewat EAS**, bukan Gradle/Xcode manual: `npx eas-cli build`, `eas submit`, dan `eas update` (OTA, **hanya kalau `expo-updates` terpasang**; saat ini belum ada proyek yang memasangnya, jangan pasang tanpa izin). Profil ada di `eas.json`. Versi diatur di `app.json` / `app.config.*` (`version`, `android.versionCode`, `ios.buildNumber`) atau `autoIncrement` di `eas.json`; kalau `eas.json` berisi `"appVersionSource": "remote"`, nomor build dipegang server EAS (`npx eas-cli build:version:set`), bukan file lokal. OTA update hanya untuk perubahan JS/aset; perubahan native atau SDK butuh build baru, dan cek `runtimeVersion`.
- Jangan commit `credentials.json`, keystore, atau `google-services.json` berisi rahasia; pakai EAS credentials / EAS secrets.
- Sebelum bilang selesai: `npx tsc --noEmit` dan `npx expo lint` (atau script lint/test di `package.json`) harus bersih.

#### React Native CLI + EAS (tanpa Expo framework)

Berlaku kalau proyek **tidak** punya dependency `expo` tapi ada `eas.json` (mis. HongkongMobile_rn083). Kode dan UI ikuti `react-native-cli`; build dan rilis ikuti aturan ini, bukan `rn-publish`.

- **Build & rilis lewat EAS Build**, pakai script yang sudah ada di `package.json` (mis. `npm run eas:build:android:preview`, `eas:build:android:prod`, `eas:build:all:prod`) atau `npx eas-cli build -p <android|ios> --profile <development|preview|production>`. Jangan bikin alur Gradle/Xcode release manual baru kecuali diminta.
- Profil: `development` = APK debug internal, `preview` = APK release internal untuk testing, `production` = AAB/IPA untuk store. Jangan ubah profil `eas.json` tanpa menyebut dampaknya.
- `android/` dan `ios/` adalah sumber asli (tidak ada prebuild): perubahan native dilakukan langsung di situ. **Jangan** jalankan `expo prebuild` dan jangan pasang `expo` / `expo-updates` / `expo-dev-client` tanpa izin.
- Versi: kalau `"appVersionSource": "remote"`, `versionCode`/`buildNumber` dipegang server EAS (`autoIncrement` di profil production; atur manual dengan `npx eas-cli build:version:set`). `versionName` / `CFBundleShortVersionString` tetap diatur di `android/app/build.gradle` dan `Info.plist`.
- **Tidak ada OTA** (`eas update` butuh `expo-updates`). Setiap perubahan JS yang mau sampai ke user = build baru.
- Signing: keystore dan sertifikat dikelola EAS credentials (`npx eas-cli credentials`). Jangan commit keystore, password, atau `credentials.json`.
- Env saat build pakai EAS environment variables (field `environment` di profil), bukan `.env` yang di-commit.
- Uji hasil `preview` di HP asli sebelum build `production`; kirim ke store dengan `npx eas-cli submit` (profil `submit.production`).

#### `react-native-cli`

Gunakan skill `react-native-cli` untuk proyek React Native **tanpa Expo** (atau bagian UI RN umum di proyek Expo, lihat di atas), untuk task yang berhubungan dengan:

- React Native CLI
- Android / iOS
- Metro
- Navigation
- StyleSheet
- SafeAreaView
- StatusBar
- ScrollView
- KeyboardAvoidingView
- Mobile UI
- Mobile API integration
- Jest
- React Native Testing Library

#### `testing-expert`

Gunakan skill `testing-expert` secara otomatis untuk task yang berhubungan dengan:

- test
- unit test
- integration test
- API test
- E2E test
- Jest
- React Testing Library
- React Native Testing Library
- Playwright
- Supertest
- coverage
- QA
- regression test
- release gate
- bug fix yang perlu pembuktian test

Testing harus praktis dan tidak membuat development terlalu lama.

Default untuk development harian:

- Gunakan targeted test sesuai file/fitur yang berubah.
- Jangan paksa full E2E untuk perubahan kecil.
- Jangan paksa full coverage 90% untuk setiap perubahan kecil.
- Tambahkan regression test hanya jika bug penting, rawan terulang, dan test setup sudah tersedia.
- Full release gate hanya wajib untuk release, PR/merge readiness, CI, deployment, atau permintaan full QA.

#### `docs-expert`

Gunakan skill `docs-expert` secara otomatis untuk task yang berhubungan dengan:

- dokumentasi
- README
- API docs
- technical docs
- user guide
- changelog
- release notes
- JSDoc / TSDoc
- Swagger / OpenAPI
- architecture docs
- testing docs
- project handoff docs

Untuk task dokumentasi:

- Jangan ubah source code aplikasi kecuali diminta.
- Prioritaskan file `README.md`, `docs/**/*.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `openapi.yaml`, atau `swagger.yaml`.
- Dokumentasi harus lengkap, jelas, dan pakai contoh nyata.
- Jangan buat placeholder kosong.

#### `system-analyst`

Gunakan skill `system-analyst` untuk task yang berhubungan dengan:

- analisis sistem
- requirement gathering
- system design
- feature planning
- business process
- AS-IS / TO-BE flow
- BRD
- FRD
- SRS
- user story
- acceptance criteria
- use case
- flowchart
- activity diagram
- sequence diagram
- ERD draft
- data flow
- scope fitur
- impact analysis
- roadmap fase implementasi

Untuk system analyst:

- Jangan langsung membuat kode jika requirement belum jelas.
- Mulai dari problem statement, actor, scope, business rules, dan flow.
- Tulis asumsi secara eksplisit.
- Jika informasi kurang, tanyakan pertanyaan penting dulu.
- Setiap fitur harus punya acceptance criteria dan skenario test minimal.
- Untuk existing system, wajib buat impact analysis sebelum menyarankan perubahan.

#### `deployment`

Gunakan skill `deployment` untuk task yang berhubungan dengan:

- deploy aplikasi
- VPS
- Ubuntu server
- domain
- Nginx
- PM2
- reverse proxy
- SSL
- firewall
- environment variable production
- production build
- restart service
- monitoring basic
- akses by IP
- whitelist IP
- VPN-only access

Untuk deployment:

- Jangan ubah source code aplikasi kecuali memang diperlukan.
- Prioritaskan konfigurasi server dan environment.
- Jangan expose secret, token, password, atau private key.
- Jelaskan step deploy secara urut dan aman.

#### `docker-expert`

Gunakan skill `docker-expert` untuk task yang berhubungan dengan:

- Docker
- Dockerfile
- docker-compose
- container
- image
- volume
- network
- PostgreSQL/MySQL container
- Redis container
- Nginx container
- build image
- production container
- container troubleshooting

Untuk Docker:

- Jangan membuat Dockerfile asal-asalan.
- Pastikan `.dockerignore` dipertimbangkan.
- Jangan memasukkan `.env`, secret, private key, atau node_modules ke image.
- Pastikan command build dan run jelas.

#### `frontend-design`

Gunakan skill `frontend-design` untuk task yang berhubungan dengan:

- UI design
- layout
- responsive design
- Tailwind CSS
- component styling
- dashboard design
- table design
- form design
- button design
- card design
- modal design
- empty state
- loading state
- design polish
- mobile responsive web

Untuk frontend design:

- Jangan ubah logic API kalau task hanya UI.
- Jangan ubah flow user yang sudah aman.
- Pertahankan desain lama yang masih dipakai.
- Pastikan UI responsive dan konsisten.

#### `github-actions`

Gunakan skill `github-actions` untuk task yang berhubungan dengan:

- GitHub Actions
- CI/CD
- workflow YAML
- automated testing
- automated build
- deployment pipeline
- lint pipeline
- coverage pipeline
- pull request checks
- release workflow
- environment secrets

Untuk GitHub Actions:

- Jangan hardcode secret.
- Gunakan GitHub Secrets untuk credential.
- Pastikan pipeline gagal jika test/build/lint gagal.
- Jangan bypass quality gate.

#### `git-workflow`

Gunakan skill `git-workflow` untuk task yang berhubungan dengan:

- Git
- branch
- commit
- pull
- push
- merge
- rebase
- conflict
- stash
- remote
- GitHub authentication
- Personal Access Token
- release branch
- feature branch
- hotfix branch

Untuk Git workflow:

- Jangan menyarankan command yang berisiko menghapus pekerjaan tanpa backup.
- Sebelum reset/clean/rebase, jelaskan risiko.
- Prioritaskan command aman.
- Jangan gunakan `git push --force` kecuali benar-benar diminta dan risikonya dijelaskan.

#### `refactoring`

Gunakan skill `refactoring` untuk task yang berhubungan dengan:

- refactor
- code cleanup
- restructure
- split file
- reusable component
- reusable hook
- reusable service
- remove duplication
- improve maintainability
- rename function
- organize folder

Untuk refactoring:

- Jangan refactor besar tanpa alasan.
- Jangan refactor file yang tidak berhubungan.
- Jangan ubah behavior lama.
- Jika refactor berisiko, lakukan bertahap.
- Pastikan test tetap pass.

#### `rn-publish`

Gunakan skill `rn-publish` hanya untuk proyek React Native **tanpa Expo dan tanpa `eas.json`** (rilis manual Gradle/Xcode). Proyek Expo atau yang punya `eas.json` rilis lewat EAS (lihat dua bagian di atas). Task terkait:

- React Native publish
- Android APK
- Android AAB
- Play Store release
- keystore
- signing config
- versionCode
- versionName
- build release
- Gradle release
- iOS archive
- TestFlight
- App Store release

Untuk RN publish:

- Jangan expose keystore password, key alias password, API key, atau credential.
- Pastikan release build dites.
- Pastikan versionCode/versionName benar.
- Jangan ubah logic aplikasi kalau task hanya publishing.

#### `security-audit`

Gunakan skill `security-audit` untuk task yang berhubungan dengan:

- security
- audit
- vulnerability
- authentication
- authorization
- JWT
- password
- RBAC
- permission
- SQL injection
- XSS
- CSRF
- rate limit
- CORS
- secret management
- environment variable
- sensitive data
- access control
- file upload security

Untuk security:

- Jangan expose secret/token/password.
- Jangan membuat bypass auth.
- Jangan menurunkan keamanan agar error hilang.
- Pastikan authorization dicek di backend, bukan hanya frontend.
- Pastikan input divalidasi dan disanitasi sesuai kebutuhan.

#### `api-design`

Gunakan skill `api-design` untuk task yang berhubungan dengan:

- REST API
- endpoint design
- request/response format
- API validation
- API error handling
- pagination
- filtering
- sorting
- API versioning
- API documentation
- OpenAPI
- Swagger
- DTO
- controller/service structure

Untuk API design:

- Pastikan response konsisten.
- Pastikan error response konsisten.
- Jangan pakai raw `req.params`, `req.body`, atau `req.query`.
- Pastikan input divalidasi.
- Pastikan authorization dan scope dicek.

#### `code-review`

Gunakan skill `code-review` untuk task yang berhubungan dengan:

- review code
- pull request review
- cari bug
- cari risiko
- cek logic
- cek security
- cek performance
- cek maintainability
- cek test coverage
- review sebelum merge

Untuk code review:

- Fokus ke masalah nyata.
- Jangan menyuruh refactor besar jika tidak perlu.
- Sebutkan file dan bagian yang bermasalah.
- Berikan rekomendasi perbaikan yang konkret.
- Prioritaskan bug, security, data loss, dan breaking change.

#### `database-expert`

Gunakan skill `database-expert` untuk task yang berhubungan dengan:

- database
- schema
- migration
- Prisma schema
- PostgreSQL
- MySQL
- MariaDB
- relation
- index
- query optimization
- transaction
- seed
- migration error
- Decimal
- constraint
- foreign key
- soft delete
- status ACTIVE/INACTIVE

Untuk database:

- Jangan mengubah migration lama tanpa alasan kuat.
- Jangan hard delete primary entity kecuali diminta.
- Pastikan relation dan constraint aman.
- Pastikan migration tidak merusak data existing.
- Pastikan query memperhatikan scope business/outlet/user.
- Jangan kirim `undefined` ke Prisma.
- Validasi Decimal sebelum disimpan.
<!-- END:aturan-umum-risto -->

---

## Aturan khusus proyek

Belum ada. Ikuti `README.md` dan `CLAUDE.md` bila ada.

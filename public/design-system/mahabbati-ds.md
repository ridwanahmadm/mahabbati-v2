# Mahabbati Design System: referensi lengkap (untuk agen dan pengembang)

Versi 1.2.0, 2026-12-17. Dibuat otomatis oleh `_agent/build.py` dari `data/ds.json`. Jangan diedit langsung.

Sumber utama: file Figma `KzR9FD2AfuhXQ0FszaMwiN`, halaman "Design System" (`4:2`). Stack: Expo 53 / React Native 0.79 (aplikasi), Laravel (API dan backoffice), situs web statis.

## Warna

Tiga kelompok: primitives (ramp mentah), semantic (dipakai layar) dan state. Layar hanya memakai semantic.

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `color/background/primary` | #FFFFFF (neutral/0) | Latar layar utama. |
| `color/background/secondary` | #FAFAFC (neutral/50) | Latar bagian yang ingin sedikit terpisah. |
| `color/background/tertiary` | #F5F5F7 (neutral/100) | Latar kolom, chip dan area bertingkat. |
| `color/surface/card` | #FFFFFF (neutral/0) | Kartu. |
| `color/surface/elevated` | #FAFAFC (neutral/50) | Permukaan yang terangkat (sheet, menu). |
| `color/text/primary` | #17171F (neutral/900) | Teks utama, judul. |
| `color/text/secondary` | #545461 (neutral/600) | Teks pendukung, deskripsi, label tab tidak aktif. |
| `color/text/tertiary` | #737380 (neutral/500) | Petunjuk dan placeholder. Hanya di atas putih murni. Di latar berwarna atau gradasi pakai text/secondary. Direvisi 16 Des 2026 dari neutral/400 (#A3A3AD, 2,4:1). |
| `color/text/on-brand` | #FFFFFF (neutral/0) | Teks di atas brand/primary, error, success. |
| `color/text/disabled` | #A3A3AD (neutral/400) | Teks dan ikon nonaktif. Dikecualikan dari WCAG 1.4.3. Jangan untuk konten aktif. Baru 16 Des 2026. |
| `color/brand/primary` | #45445E (purple/700) | Warna merek: tombol utama, tautan, ikon aktif. |
| `color/brand/secondary` | #C9CFF2 (purple/200) | Isian lembut merek (latar chip terpilih, banner). |
| `color/brand/accent` | #69699E (purple/500) | Aksen: ikon dan garis dekoratif. |
| `color/border/default` | #E8E8ED (neutral/200) | Pemisah dekoratif dan tepi kartu. Bukan untuk tepi input. |
| `color/border/subtle` | #F5F5F7 (neutral/100) | Pemisah sangat halus. |
| `color/border/strong` | #737380 (neutral/500) | Tepi input dan kontrol (WCAG 1.4.11, minimal 3:1). Baru 16 Des 2026. Dipasang di Form / Text, Dropdown dan File (24 variasi). |
| `color/focus/ring` | #45445E (purple/700) | Warna cincin fokus. Dipasangkan dengan cincin putih 2px (style Focus/Ring). Baru 16 Des 2026. |
| `color/overlay/scrim` | #141325 50% | Lapisan gelap di belakang bottom sheet, dialog dan drawer. Baru 16 Des 2026. |
| `color/interactive/hover` | #33324A (purple/800) | Hover tombol utama. |
| `color/interactive/pressed` | #222136 (purple/900) | Pressed tombol utama. |
| `color/state/error` | #D32F2F | Teks, ikon, tepi dan isian tombol error (teks putih 5,0:1). Direvisi 16 Des 2026 dari #FF3737 (3,6:1 di atas putih). |
| `color/state/error-pressed` | #B71C1C | Pressed kontrol error. Direvisi 16 Des 2026 dari #E22D2D, yang lebih terang daripada default. |
| `color/state/error-light` | #FEF6F7 | Latar infobox negatif. |
| `color/state/warning` | #DDAE16 | Hanya isian (tombol, badge) dengan teks text/primary di atasnya. Jangan untuk teks. |
| `color/state/warning-text` | #7A5C00 | Teks dan ikon peringatan di atas permukaan terang. Baru 16 Des 2026. |
| `color/state/warning-pressed` | #C19504 | Pressed kontrol peringatan. |
| `color/state/warning-light` | #FFF8E0 | Latar infobox peringatan. |
| `color/state/success` | #3F7D20 | Teks, ikon dan isian sukses. Direvisi 16 Des 2026 dari #88C154 (2,0:1). |
| `color/state/success-light` | #F1FCE7 | Latar infobox positif. |
| `color/state/informative` | #E2F9FF | Latar infobox informatif. |
| `color/state/hover` | #F5F5F5 | Hover baris dan item daftar. |
| `color/state/selected` | #D9D9D9 | Latar item terpilih. |
| `color/state/off` | #6B7275 | Teks dan ikon tidak aktif, isian switch mati. Direvisi 16 Des 2026 dari #949B9E (2,7:1). |

### Primitives

| Ramp | Nilai |
|---|---|
| purple | 50 #F1F2FA, 100 #E2E5F4, 200 #C9CFF2, 300 #A8ACDB, 400 #8789BD, 500 #69699E, 600 #555483, 700 #45445E, 800 #33324A, 900 #222136, 950 #141325 |
| neutral | 0 #FFFFFF, 50 #FAFAFC, 100 #F5F5F7, 200 #E8E8ED, 300 #D1D1D9, 400 #A3A3AD, 500 #737380, 600 #545461, 700 #40404D, 800 #292933, 900 #17171F, 950 #0A0A0F |

## Kontras (WCAG 2.2 AA)

Dihitung dari nilai di atas setiap build. Teks 4,5:1, non-teks 3:1.

| Pasangan | Rasio | Syarat | Hasil | Konteks |
|---|---|---|---|---|
| `text/primary` di atas `background/primary` | 17,82 | 4,50 | Lolos | Teks utama di atas layar |
| `text/primary` di atas `background/tertiary` | 16,36 | 4,50 | Lolos | Teks utama di atas chip dan kolom |
| `text/secondary` di atas `background/primary` | 7,45 | 4,50 | Lolos | Teks pendukung di atas layar |
| `text/secondary` di atas `background/tertiary` | 6,84 | 4,50 | Lolos | Teks pendukung di atas latar bertingkat |
| `text/tertiary` di atas `background/primary` | 4,67 | 4,50 | Lolos | Placeholder di atas putih |
| `text/tertiary` di atas `background/secondary` | 4,48 | 4,50 | Gagal (batas diketahui) | Placeholder di atas background/secondary Gagal tipis. Karena itu text/tertiary hanya untuk putih murni. |
| `text/on-brand` di atas `brand/primary` | 9,37 | 4,50 | Lolos | Teks tombol utama |
| `text/on-brand` di atas `interactive/hover` | 12,38 | 4,50 | Lolos | Teks tombol utama saat hover |
| `text/on-brand` di atas `state/error` | 4,98 | 4,50 | Lolos | Teks tombol error |
| `text/on-brand` di atas `state/success` | 5,04 | 4,50 | Lolos | Teks di atas isian sukses |
| `text/primary` di atas `state/warning` | 8,60 | 4,50 | Lolos | Teks tombol peringatan |
| `brand/primary` di atas `background/primary` | 9,37 | 4,50 | Lolos | Tautan dan ikon merek |
| `brand/accent` di atas `background/primary` | 5,10 | 4,50 | Lolos | Teks aksen |
| `state/error` di atas `background/primary` | 4,98 | 4,50 | Lolos | Teks error di atas putih |
| `state/error` di atas `state/error-light` | 4,68 | 4,50 | Lolos | Teks error di infobox negatif |
| `state/success` di atas `state/success-light` | 4,76 | 4,50 | Lolos | Teks sukses di infobox positif |
| `state/warning-text` di atas `background/primary` | 6,25 | 4,50 | Lolos | Teks peringatan di atas putih |
| `state/warning-text` di atas `state/warning-light` | 5,88 | 4,50 | Lolos | Teks peringatan di infobox |
| `state/off` di atas `background/primary` | 4,90 | 4,50 | Lolos | Label tidak aktif |
| `border/strong` di atas `background/primary` | 4,67 | 3,00 | Lolos | Tepi input (non-teks) |
| `focus/ring` di atas `background/primary` | 9,37 | 3,00 | Lolos | Cincin fokus (non-teks) |
| `text/disabled` di atas `background/primary` | 2,50 | - | Dikecualikan | Teks nonaktif |

## Tipografi

Headline: Libre Baskerville. Teks: Helvetica Neue.

| Style teks | Font | Ukuran / tinggi baris | Jarak huruf |
|---|---|---|---|
| `Headline/H1/Light` | Libre Baskerville Regular | 105 / 126 | -1.5 |
| `Headline/H1/Bold` | Libre Baskerville Bold | 105 / 126 | -1.5 |
| `Headline/H2/Light` | Libre Baskerville Regular | 66 / 79 | -0.5 |
| `Headline/H2/Bold` | Libre Baskerville Bold | 66 / 79 | -0.5 |
| `Headline/H3/Regular` | Libre Baskerville Regular | 52 / 62 | 0 |
| `Headline/H3/Bold` | Libre Baskerville Bold | 52 / 62 | 0 |
| `Headline/H4/Regular` | Libre Baskerville Regular | 37 / 48 | 0.25 |
| `Headline/H4/Bold` | Libre Baskerville Bold | 37 / 48 | 0.25 |
| `Headline/H5/Regular` | Libre Baskerville Regular | 26 / 36 | 0 |
| `Headline/H5/Bold` | Libre Baskerville Bold | 26 / 36 | 0 |
| `Headline/H6/SemiBold` | Libre Baskerville SemiBold | 22 / 31 | 0.15 |
| `Headline/H6/Regular` | Libre Baskerville Regular | 22 / 31 | 0.15 |
| `Heading/Regular` | Libre Baskerville Regular | 16 / 22 | 0.5 |
| `Heading/Bold` | Libre Baskerville Bold | 16 / 22 | 0.5 |
| `Body/Body 1/Regular` | Helvetica Neue Regular | 16 / 22 | 0.5 |
| `Body/Body 1/Bold` | Helvetica Neue Bold | 16 / 22 | 0.5 |
| `Body/Body 2/Regular` | Helvetica Neue Regular | 14 / 20 | 0.25 |
| `Body/Body 2/SemiBold` | Helvetica Neue Medium | 14 / 20 | 0.25 |
| `Body/Body 2/Bold` | Helvetica Neue Bold | 14 / 20 | 0.25 |
| `Caption/Regular` | Helvetica Neue Regular | 12 / 16 | 0.4 |
| `Caption/Semibold` | Helvetica Neue Medium | 12 / 16 | 0.4 |
| `Caption/Bold` | Helvetica Neue Bold | 12 / 16 | 0.4 |
| `Button/Button` | Helvetica Neue Bold | 14 / 17 | 0 |
| `Button/Button 2` | Helvetica Neue Bold | 13 / 16 | 0 |
| `System/Navigation Bar/Regular` | Libre Baskerville Regular | 11 / 14 | 0 |
| `System/Navigation Bar/Bold` | Libre Baskerville Bold | 11 / 14 | 0 |

## Spasi

### padding

| Token | Nilai (px) |
|---|---|
| `padding/none` | 0 |
| `padding/xxs` | 2 |
| `padding/xs` | 4 |
| `padding/sm` | 8 |
| `padding/md` | 12 |
| `padding/lg` | 16 |
| `padding/xl` | 20 |
| `padding/2xl` | 24 |
| `padding/3xl` | 32 |
| `padding/4xl` | 40 |
| `padding/5xl` | 64 |
| `padding/6xl` | 72 |

### gap

| Token | Nilai (px) |
|---|---|
| `gap/none` | 0 |
| `gap/xxs` | 2 |
| `gap/xs` | 4 |
| `gap/sm` | 8 |
| `gap/md` | 12 |
| `gap/lg` | 16 |
| `gap/xl` | 20 |
| `gap/2xl` | 24 |
| `gap/3xl` | 32 |
| `gap/4xl` | 40 |
| `gap/section` | 48 |
| `gap/5xl` | 64 |
| `gap/6xl` | 80 |
| `gap/7xl` | 96 |

### screen

| Token | Nilai (px) |
|---|---|
| `screen/screen-h` | 16 |
| `screen/screen-v` | 24 |

### component

| Token | Nilai (px) |
|---|---|
| `component/button-padding-h-default` | 20 |
| `component/button-padding-h-small` | 14 |
| `component/button-padding-v-default` | 12 |
| `component/button-padding-v-small` | 6 |
| `component/button-gap` | 8 |
| `component/card-padding` | 16 |
| `component/input-padding-h` | 16 |
| `component/input-padding-v` | 12 |
| `component/badge-padding-h` | 10 |
| `component/badge-padding-v` | 4 |
| `component/nav-height` | 56 |
| `component/accordion-padding-v` | 16 |
| `component/accordion-padding-h` | 16 |
| `component/snackbar-padding` | 16 |
| `component/infobox-padding` | 16 |

### layout

| Token | Nilai (px) |
|---|---|
| `layout/safe-area-top` | 44 |
| `layout/safe-area-bottom` | 34 |
| `layout/status-bar` | 44 |
| `layout/bottom-nav-height` | 64 |

### space

| Token | Nilai (px) |
|---|---|
| `space/0` | 0 |
| `space/2` | 2 |
| `space/4` | 4 |
| `space/8` | 8 |
| `space/12` | 12 |
| `space/16` | 16 |
| `space/20` | 20 |
| `space/24` | 24 |
| `space/32` | 32 |
| `space/40` | 40 |
| `space/48` | 48 |
| `space/64` | 64 |
| `space/72` | 72 |
| `space/80` | 80 |
| `space/96` | 96 |

## Motion, ukuran, dan lapisan

Motion: hormati pengaturan reduce motion pengguna, ganti gerak dengan perubahan instan atau fade. Ukuran: target sentuh minimum 24 px (WCAG 2.5.8), nyaman 44 px.

### motion

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `duration/fast` | 150 | Umpan balik kecil: tekan tombol, ganti centang. |
| `duration/base` | 250 | Transisi umum: pindah layar, buka kartu. |
| `duration/slow` | 350 | Perubahan besar yang perlu diikuti mata. |
| `duration/sheet` | 300 | Bottom sheet naik dan turun. |
| `easing/standard` | cubic-bezier(0.2, 0, 0, 1) | Gerak di dalam layar. |
| `easing/enter` | cubic-bezier(0, 0, 0, 1) | Elemen masuk. |
| `easing/exit` | cubic-bezier(0.3, 0, 1, 1) | Elemen keluar. |

### size

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `icon/sm` | 16 | Ikon kecil di dalam teks dan chip. |
| `icon/md` | 20 | Ikon standar di tombol dan kolom. |
| `icon/lg` | 24 | Ikon navigasi dan top app bar. |
| `target/min` | 24 | WCAG 2.5.8 (AA): target sentuh minimum. |
| `target/comfort` | 44 | Praktik terbaik untuk aksi utama. |

### layer

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `z/base` | 0 | Konten biasa. |
| `z/navbar` | 100 | Bottom Navbar dan top app bar. |
| `z/sheet` | 200 | Bottom sheet, scrim di bawahnya. |
| `z/dialog` | 300 | Dialog di atas sheet. |
| `z/snackbar` | 400 | Snackbar paling atas. |

## Radius

| Token | Nilai (px) |
|---|---|
| `radius/none` | 0 |
| `radius/sm` | 4 |
| `radius/md` | 8 |
| `radius/lg` | 12 |
| `radius/xl` | 16 |
| `radius/2xl` | 24 |
| `radius/full` | 9999 |

## Bayangan dan efek

| Style | CSS | Dipakai untuk |
|---|---|---|
| `Shadow/XS` | `0 1px 2px 0 rgb(15 5 51 / 0.05)` | Pemisah tipis. |
| `Shadow/SM` | `0 2px 4px -1px rgb(15 5 51 / 0.06)` | Kartu diam. |
| `Shadow/MD` | `0 4px 8px -2px rgb(15 5 51 / 0.08)` | Kartu opsi (menu card), kartu yang bisa diketuk. |
| `Shadow/LG` | `0 8px 16px -4px rgb(15 5 51 / 0.10)` | Menu dan popover. |
| `Shadow/XL` | `0 16px 32px -6px rgb(15 5 51 / 0.12)` | Bottom sheet dan dialog. |
| `Shadow/2XL` | `0 24px 48px -8px rgb(15 5 51 / 0.18)` | Lapisan tertinggi. |
| `Glow/Purple` | `0 4px 24px 0 rgb(69 68 94 / 0.30)` | Penekanan tombol utama. |
| `Glass` | `backdrop-filter: blur(10px)` | Latar kaca. |
| `Glass/Navbar` | `backdrop-filter: blur(10px); box-shadow: 0 8px 20px -2px rgb(20 5 50 / 0.16)` | Pill Bottom Navbar. Blur plus bayangan agar terpisah dari konten di belakangnya. Baru 16 Des 2026. |
| `Focus/Ring` | `0 0 0 2px #FFFFFF, 0 0 0 4px #45445E` | Indikator fokus semua kontrol. Baru 16 Des 2026. |

## Komponen

| Komponen | Node Figma | Varian | Frame | Aturan |
|---|---|---|---|---|
| Button | `12:1984` | 200 | 02 - Button | Tinggi 41 (Normal) dan 32 (Small). Disabled dikecualikan dari kontras. Fokus memakai Focus/Ring. |
| Main CTA | `12:3329` | 2 | 02 - Button | Satu tombol utama penuh lebar di dasar layar. |
| Main Button | `12:3319` | 3 | 02 - Button | Grup tombol dasar. Properti Button 2 (↳ Button 2#11887:16) mematikan tombol kedua. Matikan bila tombol kedua membuat jalan buntu (D-40: W01 WNA). |
| Switch Button | `12:2558` | 4 | 02 - Button | Selalu dengan label terlihat. Posisi mati memakai state/off. |
| Checkbox | `12:2576` | 10 | 02 - Button | Hanya untuk pilih banyak. Area sentuh 24 x 24 (glyph 20 + 2 px ruang). |
| Radio button | `12:2612` | 10 | 02 - Button | Satu jawaban per grup. |
| Sliding Button | `12:3151` | 2 | 02 - Button | Alternatif gestur. Selalu sediakan alternatif ketuk. |
| Home Indicator | `12:3180` | 4 | 02 - Button | Bagian dari safe area bawah (34). |
| Floating Action Button | `12:1598` | 6 | 06 - Floating Action Button | Satu per layar, kanan bawah, di atas navbar. |
| Accordion | `12:1665` | 2 | 08 - Accordion | Header adalah tombol. Kabarkan status terbuka ke pembaca layar. |
| Badge | `12:9806` | 30 | 03 - Badge | Teks minimal 4,5:1 terhadap isiannya. |
| Chips | `12:9925` | 12 | 04 - Chips | Chip terpilih butuh penanda selain warna. |
| infoBox | `12:10910` | 15 | 01 - Infobox | status = neutral, informative, warning, negative, positive. CTA = nothing, bottom, right. Status selalu dibawa oleh ikon dan teks. Judul menyebut keadaan, isi menyebut apa yang terjadi berikutnya. |
| Bottom Sheet | `12:10126` | 4 | 05 - Sheet | Pesan singkat atau pilihan. Latar belakang memakai overlay/scrim. Selalu ada tombol tutup yang terlihat. |
| Snackbars | `12:10197` | 14 | 06 - Snackbar | Konfirmasi atau galat singkat. Hilang otomatis hanya untuk pesan yang tidak kritis. |
| Dialogs | `12:10345` | 10 | 08 - Dialog | Memblokir layar. Hanya untuk tindakan merusak atau tak bisa dibatalkan. |
| Top App Bar | `12:10484` | 4 | 10 - Top App Bar | Kembali, judul, aksi opsional. Judul adalah nama layar. |
| progress-bar | `12194:8068` | 1 | 10 - Top App Bar | Satu segmen per pertanyaan (maksimal 10). Untuk mengubah jumlah terisi, buat instance baru. |
| Bottom Navbar | `12027:2534` | 1 | 11 - Navbar | Empat tab: Explore, Find a match, My ta'aruf, My benefits. Pill memakai Glass/Navbar. Tab aktif: label tebal dan ikon terisi, bukan warna saja. Label Caption 12. Komponen kembar 12027:2534 diganti nama Deprecated / Bottom Navbar (0 instance), belum dihapus. |
| Navbar Menu | `12:10801` | 2 | 11 - Navbar | Satu item tab. |
| Form / Text | `12:11233` | 54 | 20 - Text Input | Tepi memakai border/strong. Placeholder memakai text/tertiary (hanya di atas putih). Label selalu terlihat. |
| Form / Dropdown | `12:10845` | 6 | 07 - Dropdown | Tepi memakai border/strong. Di ponsel, opsi terbuka sebagai sheet. |
| Form / File | `12:12819` | 39 | 09 - File Field | Tepi memakai border/strong. Tampilkan jenis dan batas ukuran file sebelum unggah. |
| logo | `53:2376` | 7 | 01 - Logo | Varian untuk latar terang dan gelap. |
| Option Card | `14724:72614` | 4 | Custom Component | State: Default, Selected, Focus, Disabled. Tepi border/strong 4,67:1. Terpilih: tepi 2 px, isian brand/secondary dan ikon centang (tidak hanya warna). Tinggi minimum 64. Menggantikan frame "menu" bertepi #E9D5FF. |
| Banner / Complete profile | `14724:72641` | 1 | Custom Component | Tepi putih, teks putih di atas gradasi purple/600 ke purple/500 (minimum 5,10:1). |

## Pola status dan copy

Selama review identitas atau profil, carousel "You might be a match" dan menu Find a match tetap bisa dipakai. Yang terkunci hanya detail calon: mengetuk kartu calon membuka bottom sheet.

Prioritas banner di Beranda (satu saja, ambil yang paling atas):

1. Offline
2. Gagal memuat
3. IDV rejected
4. IDV support_needed / needs_action (action)
5. PRF changes_requested (changes)
6. IDV in_review dan terlambat (late)
7. PRF in_review (profile_review)
8. IDV in_review (review)
9. PRF approved dan IDV verified (live, sekali)

| Kunci | Kapan | Komponen | EN | ID | Node |
|---|---|---|---|---|---|
| `review` | Identitas (IDV) sedang ditinjau | infoBox warning / nothing | We're checking your identity / In sha Allah, it takes up to {review_hours} hours. Meanwhile, you can fill in your profile. | Kami sedang memeriksa identitasmu / Insyaa Allah selesai dalam {review_hours} jam. Sambil menunggu, kamu bisa mengisi profilmu. | `14710:75162` |
| `profile_review` | Profil sedang ditinjau (otomatis setelah layar sukses biodata) | infoBox warning / nothing | We're reviewing your profile / In sha Allah, it takes up to {review_hours} hours. After that, you can view candidate details. | Kami sedang meninjau profilmu / Insyaa Allah selesai dalam {review_hours} jam. Setelah itu, kamu bisa melihat detail calon. | `14710:75992` |
| `late` | Review melewati batas waktu | infoBox warning / nothing | Your review is taking longer / Thank you for waiting. You don't need to do anything. We'll email you once it's done. | Peninjauanmu butuh waktu lebih lama / Terima kasih sudah menunggu. Kamu tidak perlu melakukan apa pun. Kami akan mengirim email begitu selesai. | `14713:9625` |
| `action` | Identitas butuh tindakan pengguna | infoBox warning / right | One more step to verify you / We need a little more from you. It only takes a few minutes. / Continue | Satu langkah lagi untuk verifikasi / Kami butuh sedikit lagi darimu. Hanya butuh beberapa menit. / Lanjutkan | `14713:10455` |
| `changes` | Tim meminta perubahan pada profil | infoBox warning / right | Your profile needs a few edits / Our team left notes on some answers. Update them and we'll review again. / See notes | Profilmu perlu beberapa perbaikan / Tim kami memberi catatan pada beberapa jawaban. Perbarui, lalu kami tinjau lagi. / Lihat catatan | `14713:11297` |
| `live` | Profil disetujui dan identitas terverifikasi (tampil sekali, bisa ditutup) | infoBox positive / nothing | Alhamdulillah, your profile is live / Candidates who are open to someone from abroad can now find you. | Alhamdulillah, profilmu sudah tampil / Calon yang terbuka dengan pasangan dari luar negeri kini bisa menemukanmu. | `14713:12137` |
| `rejected` | Identitas tidak dapat diverifikasi | infoBox negative / right | We couldn't verify your identity / Please contact our team. We'll explain why and what you can do next. / Contact support | Kami belum bisa memverifikasi identitasmu / Hubungi tim kami. Kami akan menjelaskan alasannya dan langkah selanjutnya. / Hubungi tim | `14713:12977` |

Bottom sheet detail calon terkunci (`14710:76822`): EN Candidate details open soon / We're still reviewing your profile. In sha Allah, it takes up to {review_hours} hours. You can keep browsing meanwhile. / Got it. ID Detail calon segera terbuka / Kami masih meninjau profilmu. Insyaa Allah selesai dalam {review_hours} jam. Sambil menunggu, kamu tetap bisa menjelajah. / Mengerti.

Gaya bahasa:

- Judul menyebut keadaan, bukan slogan. Maksimal tujuh kata.
- Isi menjawab dua hal: apa artinya bagi kamu, dan apa yang terjadi berikutnya. Maksimal dua kalimat pendek.
- Janji waktu selalu jujur dan dalam jam: "selesai dalam {review_hours} jam", bukan "segera".
- Jangan menyalahkan pengguna. Pakai "belum bisa" bukan "gagal" bila masih bisa diperbaiki.
- Tombol: kata kerja, satu sampai tiga kata. "Lanjutkan", "Lihat catatan", "Hubungi tim".
- Syukur dan doa dipakai di tempat yang memang menyampaikan kabar baik atau janji waktu ("Alhamdulillah", "Insyaa Allah"), tidak di setiap kalimat.
- Kata ganti "kamu". Jangan pakai tanda seru berderet. Satu istilah untuk satu hal: "detail calon", "profil", "identitas".

## Audit dan saran

### Sudah dikerjakan (v1.2.0)

- Mode gelap dihapus dari Figma, docs dan token. Mahabbati hanya punya satu mode (Default).
- H1 sampai H4 diberi catatan khusus web. Judul layar ponsel terbesar: Headline/H5.
- Label Navbar Menu 11 px naik ke Caption 12 px.
- Skala `space/*` tunggal. `padding/*` dan `gap/*` kini alias ke `space/*`.
- Primitives disembunyikan dari penerbitan. Layar memakai Semantic.
- Token Motion, Size dan Layer ditambahkan.
- Komponen baru: Option Card, Banner / Complete profile. Scrim ditambahkan di taaruf-card.
- Checkbox diperbesar ke area sentuh 24 x 24.
- State biodata EN-M: BIO E1 gagal simpan, E2 offline, E3 kosong.
- Nama style Body 2/Medium dan Caption/Medium cocok dengan font. Section Foundation dibenahi.

### Masih terbuka

- Sekitar 1.600 frame `menu` di V2.0 masih bertepi #E9D5FF (kontras 1,4:1 dengan putih) dan belum memakai Option Card. Layar V2.0 tidak diubah. Ganti ke instance Option Card saat layar V2.1 dibuat.
- State Focus baru ada di Button dan Option Card. Form / Text, Dropdown, File, Chips, Checkbox dan Radio belum punya varian Focus. Pakai style Focus/Ring.
- Komponen Bottom Navbar kembar `12027:2534` (Deprecated) menunggu izin untuk dihapus.
- Frame `member-card` biasa (13913:84030) masih terpisah dari komponen member-card.
- Scope Primitives belum dikosongkan. Cukup disembunyikan dari penerbitan.
- Kontras teks di atas foto asli kartu calon harus diukur ulang saat foto dipasang.

### Temuan kontras turunan warna merek (warna tidak diubah)

- `purple/200` #C9CFF2 di atas putih 1,53:1: hanya untuk isian dan latar, jangan untuk teks atau tepi kontrol.
- `purple/300` #A8ACDB di atas putih 2,19:1: hanya dekoratif.
- `purple/400` #8789BD di atas putih 3,31:1: boleh untuk ikon dan teks besar (3:1), bukan teks biasa.
- `purple/500` #69699E 5,10:1, `purple/600` 7,04:1, `purple/700` 9,37:1: lolos untuk teks dan kontrol.
- Teks putih hanya boleh di atas purple/500 atau lebih gelap (5,10:1 ke atas).

## Perubahan

| Tanggal | Di mana | Apa | Rincian |
|---|---|---|---|
| 2026-12-17 | Figma | Tindak lanjut audit, WCAG 2.2 (v1.2.0) | Mode gelap dihapus. Token baru: space/*, Motion, Size, Layer. Komponen baru: Option Card, Banner / Complete profile. Scrim di taaruf-card. Checkbox 24 x 24. Label navbar 12 px. State biodata E1 sampai E3 di EN-M. Titik pulih 2433738924413420130. |
| 2026-12-16 | Figma | Revisi token WCAG 2.2 | text/tertiary neutral/400 → neutral/500 (2,4 → 4,7:1). state/off #949B9E → #6B7275 (2,7 → 4,9:1). state/error #FF3737 → #D32F2F (3,6 → 5,0:1). state/error-pressed #E22D2D → #B71C1C. state/success #88C154 → #3F7D20 (2,0 → 5,1:1). |
| 2026-12-16 | Figma | Token baru | state/warning-text, text/disabled, border/strong, focus/ring, overlay/scrim . |
| 2026-12-16 | Figma | Scope variabel | 127 variabel di Semantic, Radius, Spacing dan Typography diberi scope sesuai fungsi (sebelumnya ALL_SCOPES). |
| 2026-12-16 | Figma | Style efek | Glass/Navbar (blur plus bayangan) dipasang di pill Bottom Navbar. Focus/Ring ditambahkan. |
| 2026-12-16 | Figma | Tepi input | 24 variasi Field di Form / Text, Dropdown dan File berpindah dari border/default ke border/strong (kecuali Disabled dan Error). |
| 2026-12-16 | Figma | Komponen | Deskripsi 21 komponen untuk pengembang. Frame "10 - Dialog" dan "11 - Dialog" diganti nama menjadi "10 - Top App Bar" dan "11 - Navbar". Style teks Body 2/Bold ikut terikat ke token line-height. Dokumentasi warna di Figma memuat token baru. |
| 2026-12-16 | Docs | Dokumentasi DS Mahabbati dibuat | Folder mahabbati-ds-docs: satu file data, skrip build, halaman docs, token CSS, JSON dan TS. |

Versi Figma: sebelum revisi `2433738924413420130`, sesudah `2433545633712764154`.

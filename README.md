# App Legal & Privacy Hub (`freeworkspacenizar.github.io`)

Pusat hosting gratis (GitHub Pages) untuk dokumen legal aplikasi & game (**Privacy Policy**, **Account Deletion**, dan **AdMob `app-ads.txt`**).

> Repo ini dinamai `freeworkspacenizar.github.io` agar file `app-ads.txt` otomatis berada di root domain (`https://freeworkspacenizar.github.io/app-ads.txt`), sesuai syarat verifikasi crawler Google AdMob.

## Struktur Folder
```text
.
├── index.html                         # Beranda daftar aplikasi
├── app-ads.txt                        # Verifikasi publisher Google AdMob (root)
└── warung-rasa-nusantara/
    ├── index.html
    ├── privacy-policy.html
    └── account-deletion.html
```

## Cara Menambah Aplikasi Baru di Masa Depan
1. Buat folder baru dengan nama aplikasi (mis. `nama-aplikasi-baru/`).
2. Tambahkan `privacy-policy.html` (dan `account-deletion.html` jika aplikasi memakai akun/login).
3. Tambahkan kartu tautan aplikasi baru di `index.html` root.
4. Commit & push ke branch `main` — GitHub Pages otomatis memperbarui situs dalam ~1 menit.

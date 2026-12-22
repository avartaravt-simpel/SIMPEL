# SIMPEL STB - Frontend Pilot (Vercel)

Frontend statis dari file `SIMPEL_STB_Pilot_v3_Menu_Per_Aspek.html` untuk uji coba internal.

## Deploy ke Vercel
1. Ekstrak ZIP ini; `index.html` dan `vercel.json` harus berada di root proyek.
2. Masuk ke Vercel, buat **New Project**, lalu impor repository Git yang berisi file-file ini; pilih **Framework Preset: Other**.
3. Tidak perlu perintah build atau environment variable. Klik **Deploy**.
4. Uji navigasi aspek, submenu, input data, dashboard, ekspor JSON/CSV, dan impor JSON.
5. Batasi akses deployment pilot melalui pengaturan Vercel Deployment Protection jika tersedia.

Alternatif: unggah folder proyek melalui Vercel Drop (lihat dokumentasi Vercel).

## Fitur
- Navigasi 12 aspek SIMPEL, halaman submenu dan formulir kontekstual.
- Dropdown 21 akun PT/lokasi dengan PROPER UMUM/GAMBUT berdasarkan referensi 2024.
- Dashboard, riwayat, ekspor CSV/JSON, impor backup JSON.
- Validasi jam operasi terhadap jumlah jam kalender pada bulan dan tahun terpilih.

## Batasan kritis
- **Frontend-only**, bukan sistem pelaporan SIMPEL pemerintah.
- Semua catatan disimpan di `localStorage` browser pengguna; tidak ada database terpusat, sinkronisasi, login, kontrol peran, upload file, audit trail, atau backup server.
- Tombol verifikasi hanya simulasi lokal; bukan persetujuan resmi.
- Jangan masukkan username/password SIMPEL, dokumen rahasia, atau data operasional sensitif pada deployment publik.
- Daftar PT dan jenis PROPER dari referensi 2024 perlu dikonfirmasi sebelum produksi.
- Baku mutu dan kewajiban setiap unit harus diverifikasi terhadap izin/persetujuan teknis sebelum validasi otomatis.

## Untuk produksi
Tambahkan SSO Microsoft Entra ID, API/backend, database terpusat (mis. Azure SQL/SharePoint Lists), role PIC/Reviewer/Admin, object storage untuk SHU, audit log, backup dan kebijakan retensi, serta approval keamanan IT perusahaan.

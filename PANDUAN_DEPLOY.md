# Cara Membuat Link Publik (Streamlit Community Cloud, gratis)

1. Buat akun di https://github.com lalu klik **New repository** (nama bebas, mis. `kacang-panjang`, pilih Public).
2. Klik **uploading an existing file**, lalu seret SELURUH isi folder ini
   (app.py, pages/, utils/, requirements.txt, data_proyek.db, .streamlit/) -> **Commit changes**.
   Pastikan folder `pages` dan `utils` ikut terunggah.
3. Buka https://share.streamlit.io dan login dengan GitHub.
4. Klik **Create app** -> pilih repository tadi -> Branch `main` -> Main file path: `app.py`.
5. Klik **Deploy**. Tunggu 2-5 menit sampai muncul link seperti
   `https://namaanda-kacang-panjang.streamlit.app`.

Catatan:
- Data di server bersifat sementara (file .db bisa kembali ke kondisi awal saat app restart).
  Unduh hasil lewat menu Laporan (Excel/CSV) sebagai cadangan.
- Setiap perubahan kode di GitHub akan otomatis memperbarui aplikasi.

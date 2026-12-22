# Riwayat Versi Kas Kelas

Satu bagian per versi, judul `## X.Y.Z`. Isi bagian ini otomatis dipakai sebagai catatan GitHub Release
dan dikirim ke situs ApkSwift saat APK dibangun. Tulis singkat saja.

## 6.4
Perbaikan: login Google untuk Drive dan server (backup otomatis, Telegram) kini cukup satu tombol dan satu kali login; tombol masuk dan keluar berdampingan.

## 6.3
Fitur baru: animasi lebih halus dan ringan (tab Checklist/Total meluncur, toast halus), kerangka pemuatan, ilustrasi keadaan kosong. Perbaikan: header tanggal tabel centang kini solid, tidak transparan saat tabel digulir.

## 6.2
Fitur baru: kotak cari di riwayat pemasukan dan pengeluaran (nama, keterangan, tanggal, nominal), grafik kas 6 bulan dan tunggakan terbesar di Rekap Total.

## 6.1
Perbaikan: hapus bulan sekarang juga menghapus opsi bulannya dari pilihan (termasuk bulan berjalan), bulan kosong langsung hilang tanpa konfirmasi.

## 6.0
Fitur baru: titik rupiah otomatis di semua kolom nominal, unggah bukti di belakang layar (foto dan video, sampai 5 lampiran), ID dan nama berkas bukti di Drive (0001_cashout_21/06/2026), tahan lama tarif untuk keterangan, tahan lama bulan untuk hapus, tunggakan per semester dan kelas (kelas custom), tanggal libur merah. Perbaikan: teks tidak ikut terblok, daftar tunggakan tanpa baris Rp0, cek update tanpa GitHub API.

## 5.9
Perbaikan: impor Excel dari Google Sheets (angka 1.0 terbaca salah, baris UANG MASUK dianggap siswa).

## 5.8
Perbaikan: popup "Data server berubah" tidak lagi muncul salah saat HP mengirim perubahannya sendiri (gema tulisan lokal dianggap admin lain).

## 5.7
Fitur baru: antrean simpan aman saat server penuh (data tidak hilang, otomatis terkirim ulang), semua foto dan logo kelas disimpan di Google Drive, cek update tetap jalan walau DNS memblokir GitHub, tunda simpan 5 detik. Perbaikan: impor siswa dan tunggakan lama, urutan popup bertumpuk, hemat kuota Firebase.

## 5.6
Fitur baru: impor tabel bulanan dari Excel (nominal per kotak, kelas, semester), kelompok bulan, popup identitas NISN, log keuangan lengkap dengan Edit dan Tolak. Perbaikan: warna hari ini, libur, dan nominal berbeda di data demo.

## 5.5
Fitur baru: tab Total (tunggakan semua siswa dengan rincian dan bayar), kas kegiatan jadi satu dompet (tombol Bayar), perubahan website otomatis masuk, riwayat perubahan permanen dengan nama, NISN, edit, dan tolak, popup perubahan website saat aplikasi dibuka.

## 5.4
Fitur baru: halaman Kata Terlarang (bukan popup) dengan daftar berkelompok dan pencarian, kata bawaan bisa dinonaktifkan/dipulihkan, daftar kata bawaan diperluas.

## 5.3
Fitur baru: menu Data > Kata Terlarang (filter) untuk menambah atau menghapus kata kasar dari aplikasi, sinkron dengan website.

## 5.2
Fitur baru: tema default pink terang, notifikasi pengumuman ke HP (anggota & guru wali), daftar kata terlarang bisa ditambah admin, sampul album hanya admin, tombol unduh foto galeri lebih jelas. Perbaikan: umur siswa di profil, NISN/NIS/tanggal lahir tampil asli untuk admin saja, hapus komentar hanya lewat akun sendiri.

## 5.1
Fitur baru: kolom Tahun Lahir di data siswa (input manual, impor, ekspor) untuk umur di profil. Website: profil lengkap (umur, hitung mundur ulang tahun, hobi, peran, pencapaian), lapor bio/foto, filter kata kasar, pengumuman ulang tahun, notifikasi pengingat ke HP. Perbaikan: anggota hanya bisa menghapus komentar sendiri.

## 5.0
Fitur guru wali: menu Data > Data Wali (sampai 5 guru, pilihan sapaan Ibu/Bapak). Wali login di website lewat NISN/NIS dengan NIP + token lihat saja: ringkasan kas, daftar tunggakan yang bisa disalin, pengumuman wali, komentar bertanda khusus. Popup panjang kini bisa digulir.

## 4.1.10
Perbaikan: popup panjang (mis. Tunggakan Lama) kini bisa digulir dengan sentuhan.

## 4.1.9
Fitur guru wali: menu Data > Data Wali (nama, panggilan, NIP, mapel). Wali login di website lewat NISN/NIS dengan NIP + token lihat saja, melihat ringkasan kas, daftar tunggakan (bisa disalin), membuat pengumuman, komentar bertanda khusus. Website: popup kini mengunci gulir halaman di belakangnya.

## 4.1.8
Halaman Tentang kini berguna: cek pembaruan langsung, catatan versi, info kelas, salin info untuk developer. Titik merah menu Aplikasi tidak lagi menggeser panah. Versi terbaru di aplikasi, website, dan bot kini otomatis dari GitHub Release.

## 4.1.7
Keamanan: NISN, NIS, dan tanggal lahir siswa dipisah dari data yang bisa dibaca anggota, login diverifikasi server, token baru lebih kuat. Pantauan kesehatan server untuk bot developer.

## 4.1.6
Fitur baru: tombol undo/redo dengan konfirmasi, laporan PDF (pilih bulan atau semua bulan), kolom kembalian dan warna per nominal di file backup, nama siswa merah kalau punya tagihan bulan lalu, menu hamburger dirapikan jadi dropdown. Perbaikan: popup tidak lagi meneruskan klik dan gulir ke halaman di bawahnya.

## 4.1.5
Fitur baru: menu Cek Pembaruan Aplikasi (update otomatis dari GitHub, izin pasang dicek dulu), pilihan dropdown bergaya aplikasi, bulan merah kalau ada tunggakan dan hijau kalau lunas, kolom NIS siswa. Perbaikan: scroll lebih ringan.

## 4.1.4
Tampilan baru sama dengan website, semua emoji dihapus, keamanan diperkuat, perbaikan bot Telegram dan sinkron Tugas.

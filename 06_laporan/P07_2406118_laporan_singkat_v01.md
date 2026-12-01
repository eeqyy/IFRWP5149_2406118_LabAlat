## A. Temuan dan perbaikan

## Deskripsi hasil model analisis P07

Model analisis P07 menghasilkan delapan sequence diagram untuk memperlihatkan pertukaran pesan antara aktor dan objek sistem. Diagram LAB mencakup Lihat Ketersediaan Peralatan (LAB-UC01), Peminjaman Peralatan (LAB-UC02), Proses Keputusan Peminjaman (LAB-UC06), dan Catat Pengembalian Peralatan. Diagram SIA mencakup Input Nilai Mata Kuliah (SIA-UC08) dan Lihat KHS (SIA-UC09). Setiap diagram memakai lifeline aktor serta objek yang diturunkan dari kandidat class Pertemuan 7; urutan pesan mengikuti skenario use case dan fragmen interaksi menunjukkan alur bersyarat maupun use case yang disertakan.

Pada proses LAB, peminjam dapat memeriksa daftar peralatan beserta status ketersediaannya. Saat mengajukan peminjaman, alur menyertakan pemeriksaan ketersediaan, lalu sistem memeriksa kelengkapan isian dan menyimpan pengajuan dengan status Menunggu Keputusan jika syarat terpenuhi. Petugas laboratorium melihat daftar pengajuan tersebut dan menetapkan keputusan; sistem mengubah status menjadi Disetujui atau Ditolak, sedangkan pengajuan yang tidak ditemukan atau statusnya telah berubah tidak diproses. Dalam pengembalian, petugas memeriksa pengajuan dan kondisi peralatan, mencatat data pengembalian, kemudian sistem mengubah status peminjaman menjadi Selesai dan menampilkan konfirmasi. Cabang kondisi juga menangani pengajuan yang tidak dapat diproses dan kondisi peralatan yang memerlukan tindak lanjut.

Pada proses SIA, dosen memasukkan nilai untuk mata kuliah yang diampu. Sistem memvalidasi rentang nilai: nilai yang sah disimpan dengan status Belum Terpublikasi, sedangkan nilai di luar rentang ditolak dan menghasilkan pesan kesalahan. Setelah nilai diperiksa dan disahkan, sistem memublikasikan nilai dan mengirim pemberitahuan hasil studi. Mahasiswa memilih semester untuk melihat KHS; sistem menampilkan daftar mata kuliah, nilai, dan indeks prestasi semester jika hasil telah dipublikasikan, atau pesan bahwa KHS belum tersedia jika semester belum dipublikasikan.

Secara keseluruhan, diagram menerjemahkan skenario use case menjadi urutan interaksi yang lebih rinci, termasuk pemanggilan operasi objek, data atau status yang dikembalikan, serta respons sistem pada kondisi alternatif. Hasil ini menghubungkan kebutuhan fungsional P05 dan activity diagram P06 dengan kandidat class P07.

| No. | Temuan | Perbaikan yang dilakukan | Alasan |
|---|---|---|---|
| 1 | Activity Pengembalian pada jobsheet memuat action "Menyerahkan peralatan yang dipinjam" (Mahasiswa), padahal Tabel 5.12 (LAB-UC11) hanya memuat langkah Petugas Laboratorium dan Sistem | Mengikuti urutan Langkah 5 jobsheet; asal action ini dicatat pada metadata | Jobsheet menetapkan urutan ini; pada tabel skenario P05 langkah tersebut tidak ada, sehingga keterlacakannya perlu dicatat |
| 2 | Nama action "Mencatat hasil keputusan pengajuan" (Langkah 2) dan "Mencatat hasil akhir pengajuan" (Langkah 3) berbeda | Memakai "Mencatat hasil akhir pengajuan" pada diagram final | Diagram final mengikuti Langkah 3 dan Gambar 6.1 agar satu action tidak punya dua nama |
| 3 | Swimlane Activity Lihat Ketersediaan memakai "Peminjam", sedangkan Activity Peminjaman memakai "Mahasiswa" | Tiap diagram mengikuti jobsheet | Tabel 5.3 dan 5.1 menulis aktor Peminjam (berlaku untuk Mahasiswa dan Dosen); jobsheet menyebut lane Mahasiswa untuk Peminjaman |
| 4 | Action SIA "Memeriksa dan mengesahkan nilai", "Menyiapkan publikasi hasil studi", dan "Mengirim pemberitahuan hasil studi" tidak ada pada tabel SIA-UC08 dan SIA-UC09 Pertemuan 5 | Digambar sesuai Bagian C.3 dan ditandai sebagai unsur dari jobsheet pada metadata; tabel P05 tidak diubah | Tugas SIA menetapkan unsur ini untuk melatih empat swimlane serta fork dan join |
| 5 | Guard Pengembalian berubah dari [baik] dan [rusak] (Tahap 4) menjadi [baik dan lengkap] dan [rusak atau tidak lengkap] (Tahap 5) | Diagram final memakai guard Tahap 5 | Setelah fork dan join, keputusan bergantung pada dua pemeriksaan |
| 6 | Decision "Peralatan tersedia?" pada Activity Lihat Ketersediaan terjadi setelah daftar ditampilkan | Mengikuti Langkah 7 jobsheet | Cabang [tidak tersedia] merepresentasikan skenario Alternative "tidak ada peralatan yang tersedia" |
| 7 | Activity Kelola Data Peralatan memuat satu persilangan garis (jalur [tidak ditemukan] dan jalur [hapus]) | Dipertahankan; hanya ada satu activity final node | Memisahkan activity final node akan melanggar "tepat satu activity final node" pada Tujuan 1 |

## B. Catatan perbandingan tugas mandiri (Activity Proses Keputusan Peminjaman, LAB-UC06)

Diagram digambar dari Tabel 5.10 lalu diperiksa dengan checklist C.4, kemudian dibandingkan dengan Gambar 6.6.

| No. | Pembanding (Gambar 6.6) | Diagram saya | Perbedaan dan perbaikan |
|---|---|---|---|
| 1 | Action Disetujui dan Ditolak diletakkan bertumpuk di lane Sistem | Diletakkan berdampingan sehingga lebih ringkas | Hanya tata letak; alur dan guard sama |
| 2 | Jalur [tidak dapat diproses] bermuara ke activity final node dari sisi kanan | Sama | Tidak ada perbedaan |
| 3 | Memilih pengajuan dan menetapkan keputusan digabung dalam satu action | Digabung mengikuti Tabel 5.10 langkah 3 | Sesuai temuan T1 pada Pertemuan 5, action ini sebaiknya dipecah bila Tabel 5.10 direvisi |

Kesimpulan: tidak ada perbedaan unsur atau alur dengan pembanding; satu perbedaan tata letak dan satu catatan tindak lanjut terhadap tabel skenario.

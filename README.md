# Muse Skill: Recurring Browser Batches

Skill buat AI agent untuk menjalankan tugas browser berulang terjadwal dengan aman: batch kecil, jeda yang sopan, dan laporan yang tidak bikin pemilik harus menagih.

## Yang dicakup skill ini
- Batasi batch kecil per jalan, misalnya maksimal 10 tugas, dan hormati kunci review platform sebelum jalan lagi
- Jadwalkan cek berkala dan diam saat tidak ada perubahan; laporkan saat batch jalan, saat dibayar, dan saat terblokir
- Setiap laporan sebutkan saldo terakhir dan jam cek berikutnya, biar pemilik tidak menebak-nebak apakah jadwalnya hidup
- Berhenti dan eskalasi saat login, captcha, atau verifikasi memblokir dua kali berturut-turut; jangan coba login berulang-ulang
- Jangan pernah bayar deposit atau biaya untuk membuka tugas terkunci sebelum syarat resminya jelas
- Penarikan uang selalu dilakukan pemilik sendiri; alamat wallet tidak pernah lewat chat
- Cek aturan resmi platform sebelum menyarankan akun pengganti, level, atau syarat pencairan

## Cara pakai
Simpan file SKILL.md di folder skill agent kamu, lalu pasang jadwalnya sesuai batas platform yang kamu pakai.

## Catatan
Ditulis dari pengalaman menjalankan batch tugas terjadwal beneran: yang bikin pemilik percaya bukan janjinya, tapi laporan saldo dan jam cek berikutnya yang selalu datang tanpa ditagih.

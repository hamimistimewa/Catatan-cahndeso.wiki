Berikut ini merupakan tipe record - record DNS Server 

– `SOA (Start Of Authority)` untuk mengidentifikasikan otoritas name-server pada zone data atau informasi nama host domain.

– `TTL (Time To Live)` merupakan waktu yang diperlukan server DNS untuk menyimpan hasil resolving ke cache-nya.

– `Serial` merupakan nomor seri database-cache domain my-server.com. Jika ada perubahan data pada berkas zone `domainanda.com`, misalnya menambahkan domain `blog.domainanda.com`, maka anda harus merubah/menambah nomor serinya. Sebaiknya digunakan format tahun-bulan-tanggal-jam untuk nomor serialnya. Pada berkas database untuk zone domain domainanda.com tersebut terakhir di-update tanggal 19 Nopember 2008 jam 14. Fungsi dari serial ini adalah untuk memberitahukan kepada secondary-master name-server untuk meng-update database-cache-nya jika ada perubahan pada primary-master name-server yaitu dengan melakukan pengecekan nomor serial. Jika nomor serial berubah/bertambah maka secondary-master name-server akan segera melakukan zone-transfer dari primary-master name-server.

– `Refresh` adalah selang waktu yang diperlukan (dalam detik) secondary-master name-server untuk melakukan pengecekan perubahan database-cache pada primary-master name-server.

– `Retry` adalah waktu (dalam detik) yang digunakan secondary-master name-server untuk menunggu pengulangan cek berkas zone jika pada saat proses refresh primary-master name-server tidak memberikan respon

– `Expire` adalah waktu (dalam detik) yang digunakan secondary-master name-server untuk mempertahankan berkas zone jika tidak dapat melakukan zone-refresh. Jika setelah waktu expire telah habis tapi secondary-master name-server tidak dapat melakukan zone-refresh maka berkas zone pada secondary-master name-server akan dihapus.

– `Minimum` adalah nilai waktu (TTL) default untuk semua resource-record yang ada dalam berkas zone.

– `@` menunjukkan bahwa zone yang bersangkutan adalah zone domain yang ditunjukkan berkas named.conf ke berkas database-cache tersebut atau origin zone

– `IN` adalah singkatan dari Internet. Semua informasi Internet digunakan IN dan untuk informasi non-Internet digunakan kode lain.

– `A` menyatakan Address Internet atau alamat IP dari mesin yang ditangani oleh DNS ini proses penerjemahan namanya.

– `NS` menyatakan Name Server.

– `NS Record` merupakan daftar name-server yang otoritatif untuk zone bersangkutan. Pada database domain domainanda.com name-servernya adalah ns1.domainanda.com dan ns2.domainanda.com. NS Record ini yang nantinya akan diserahkan kepada pengelola domain TLD (Top Leve Domain) agar terdaftar dalam registar domain.

– `MX (Mail Exchanger)` merupakan record routing email, untuk domain domainanda.com dalam hal ini akan diarahkan ke mail.domainanda.com. sebagai host yang ditunjuk sebagai mail exchanger akan memproses atau meneruskan mail untuk domain domainanda.com.

– Angka `10` pada `MX 10 mail.domainanda.com`. merupakan nilai preferensi (preference value) untuk menunjukkan tingkat prioritas mail exchanger yang digunakan untuk memproses atau meneruskan mail yang menuju domain my-server.com.

– `CNAME (Canonical Name)` fungsinya untuk alias, jadi suatu host dapat mempunyai nama lebih dari satu.

– `PTR (POINTER)` menyatakan pemetaan alamat IP ke domain acenk90.web.id yang merupakan reversed-address. Reverse Address ini sangat diperlukan jika kita membuat mail server karena dengan adanya reverse IP Address ke alamat domain kita. Maka proses sent/receive protocol SMPT pada mesin mail server kita dapat berjalan normal. Tanpa adanya reverse Address, IP kita dianggap sebagai spammer oleh mesin smtp mail server lain karena tidak dikenal.
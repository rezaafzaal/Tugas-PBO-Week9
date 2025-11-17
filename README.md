Nama: Reza Afzaal Faizullah Taqy <br>
NRP: 5025241051 <br>
Kelas: A <br>

<img width="485" height="493" alt="image" src="https://github.com/user-attachments/assets/ea7ea209-dfcd-4592-96e5-9ed41e7b08f1" />
<img width="832" height="747" alt="image" src="https://github.com/user-attachments/assets/6146511b-e449-4646-bdac-c77824cf411c" />


1. Pendahuluan

Pada tugas ini dilakukan analisis desain kelas pada program permainan World of Zuul. Fokus utama analisis adalah dua prinsip fundamental dalam pemrograman berorientasi objek, yaitu cohesion (kohesi) dan coupling (kopling). Kedua konsep ini sangat berpengaruh terhadap kualitas arsitektur perangkat lunak, terutama dalam hal pemeliharaan, pengembangan, dan fleksibilitas sistem.

Program World of Zuul sendiri merupakan permainan berbasis teks sederhana, di mana pemain dapat berpindah ruangan menggunakan perintah tertentu.

2. Konsep Teori
2.1 Kohesi

Kohesi menggambarkan seberapa kuat keterkaitan fungsi-fungsi dalam suatu kelas.

High cohesion → Kelas melakukan satu tugas spesifik dan seluruh metodenya mendukung tugas itu.

Low cohesion → Kelas mengerjakan banyak hal tidak berhubungan sehingga sulit dikelola.

Semakin tinggi kohesi, semakin mudah kelas tersebut dipelihara dan diperluas di kemudian hari.

2.2 Kopling

Kopling menggambarkan tingkat ketergantungan antara kelas satu dengan kelas lainnya:

Low coupling → Kelas tidak terlalu bergantung, perubahan pada satu kelas tidak merusak kelas lain.

High coupling → Kelas saling bergantung erat; perubahan di satu bagian langsung berdampak ke bagian lain.

Desain OOP yang ideal adalah high cohesion + low coupling, sehingga kelas fokus pada satu fungsi dan hubungan antar kelas tidak saling mengikat terlalu kuat.

3. Analisis Program World of Zuul

Berikut adalah analisis tiap kelas berdasarkan kohesi dan kopling.

3.1 Class Game
Peran Utama:

Mengatur alur permainan

Mengelola interaksi pemain

Menentukan ruangan saat ini

Kohesi:

Termasuk cukup tinggi, karena seluruh metode berhubungan dengan menjalankan permainan (memproses perintah, menampilkan pesan, memindahkan ruangan).

Kopling:

Kelas Game terhubung dengan:

Parser

Room

Command

Walaupun koplingnya terlihat tinggi karena banyak interaksi, hal ini masih wajar karena Game memang pusat kontrol sistem. Namun dependensi langsung terhadap struktur internal Room (seperti northExit, eastExit) termasuk tight coupling.

3.2 Class Command
Peran Utama:

Menyimpan kata perintah yang diberikan pemain.

Kohesi:

Sangat tinggi, karena kelas ini hanya menyimpan dua string: commandWord dan secondWord, dan seluruh metodenya berfokus pada data tersebut.

Kopling:

Longgar, hanya digunakan oleh kelas Game dan Parser. Tidak mengakses struktur internal kelas lain.

3.3 Class CommandWords
Peran Utama:

Berisi daftar perintah yang valid.

Kohesi:

Kohesi tinggi, karena kelas hanya berisi fungsi verifikasi command.

Kopling:

Cukup rendah karena hanya dipanggil Parser. Tidak memiliki ketergantungan pada kelas lain.

3.4 Class Room
Peran Utama:

Merepresentasikan ruangan dan arah keluar (exit).

Kohesi:

Kohesi cukup baik karena tugasnya fokus pada pendefinisian ruangan. Tetapi penggunaan variabel publik northExit, eastExit, dll menyebabkan tanggung jawab kelas menjadi lebih terbuka dibanding seharusnya.

Kopling:

Kopling agak tinggi, karena Game mengambil dan mengakses langsung atribut publik Room tanpa getter/setter. Hal ini membuat perubahan struktur Room dapat merusak flow dalam Game.

3.5 Class Parser
Peran Utama:

Mengambil input dari pengguna dan mengubahnya menjadi objek Command.

Kohesi:

Tinggi, karena Parser hanya menjalankan satu tanggung jawab yaitu memproses input pemain.

Kopling:

Memiliki kopling dengan:

CommandWords

Command

Koplingnya tergolong longgar, masih baik, karena Parser tidak tergantung pada hal lain kecuali fungsi validasi command.

4. Dokumentasi Program

Program World of Zuul bekerja dengan alur sebagai berikut:

Player menjalankan game → objek Game dibuat.

Game membuat ruangan (Room) dan menyiapkan Parser.

Game menampilkan intro permainan.

Parser membaca input player → mengonversi menjadi Command.

Game memproses Command (go, help, quit).

Jika pemain memilih arah yang valid → Game berpindah ruangan.

Jika pemain mengetik “quit” tanpa second word → game selesai.

Diagram sederhana:

Parser --> Command --> Game --> Room

5. Kesimpulan

Berdasarkan analisis terhadap struktur kelas pada program World of Zuul, dapat disimpulkan bahwa:

Kohesi antar kelas sudah cukup baik, terutama pada kelas Command, Parser, dan CommandWords yang memiliki fokus jelas.

Kopling pada program masih dapat diperbaiki, khususnya pada penggunaan atribut publik pada kelas Room yang menyebabkan keterikatan kuat dengan Game.

Secara keseluruhan, desain program sudah mencerminkan prinsip OOP dasar, namun masih bisa ditingkatkan menuju arsitektur lebih modular dengan:

Menggunakan getter/setter

Menghindari akses atribut publik

Memisahkan logika game dan logika rendering

Dengan memperbaiki aspek coupling sambil mempertahankan kohesi tinggi, program ini bisa menjadi lebih fleksibel, mudah dikembangkan, dan lebih sesuai dengan praktik rekayasa perangkat lunak modern.

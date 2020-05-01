**1.	Pengantar**

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Kita akan membuat :

Manfaat dari visualisasi data diantaranya adalah:
-	Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
-	Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
-	Membantu pengguna untuk menentukan keputusan.

**2.	Menyiapkan Framework Pengembangan**

**Framework yang digunakan** :
1. Codeigniter v3.x.x (PHP Framework)
2. Uikit v3.x.x (UI Framework)
3. Google Charts (Visualization Framework

**Syarat Pengembangan** :
Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
PHP (otomatis tersedia jika menggunakan Xampp).
Mysql (otomatis tersedia jika menggunakan Xampp)


* **Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. 

* **Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Tampilan pada browser jika uikit telah berhasil dipasang :

* **Instalasi Google Charts**

Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. 


**3. Tahapan visualisasi**

Tahapan-tahapan Visualisasi :

-Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi.

-Menyusun problem statement.

a)Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

b)	Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

c)	Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

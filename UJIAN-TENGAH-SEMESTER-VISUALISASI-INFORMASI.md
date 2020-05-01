
**1.	Pengantar**

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Kita akan membuat :

![1](https://user-images.githubusercontent.com/63991520/80789072-1e2f9e00-8bb5-11ea-8190-44d35b897bc3.png)



Manfaat dari visualisasi data diantaranya adalah:
-	Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
-	Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
-	Membantu pengguna untuk menentukan keputusan.

**2.	Menyiapkan Framework Pengembangan**

Framework yang digunakan :
-	Codeigniter v3.x.x (PHP Framework)
-	Uikit v3.x.x (UI Framework)
-	Google Charts (Visualization Framework

Syarat Pengembangan :
-	Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
-	PHP (otomatis tersedia jika menggunakan Xampp).
-	Mysql (otomatis tersedia jika menggunakan Xampp)

•	Instalasi Codeigniter

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP.

•	Instalasi Uikit

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter.
Tampilan pada browser jika uikit telah berhasil dipasang :

![2](https://user-images.githubusercontent.com/63991520/80789213-80889e80-8bb5-11ea-84b9-b0cba6349f4b.png)


•	Instalasi Google Charts

Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter

**3.	Tahapan visualisasi** 

Tahapan-tahapan Visualisasi :

- Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi.
- Menyusun problem statement:

a) Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

b) Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

c) Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi

**4.	Menentukan Data Row**

- Menyiapkan Data dalam File JSON dan meletakkan pada visin-gcharts/assets
- Membaca File JSON. Tampilan pada browser jika file Json telah terbaca:

![3](https://user-images.githubusercontent.com/63991520/80789814-5637e080-8bb7-11ea-9bbb-74d8be027bcb.png)



- Memahami Struktur Data JSON

![4](https://user-images.githubusercontent.com/63991520/80789971-c9415700-8bb7-11ea-8998-5fdf43ed64e5.PNG)




Kita asumsikan bahwa file json tersebut didefinisika sebagai varibell data. Maka untuk mengakses data row pada data json tersebut adalah data[2]['data']. Bilangan 2 merupakan index dari data dimana lokasi data row berada.

- Mengkonversi data JSON menjadi Array PHP

Setelah memahami struktur data json yang akan diolah, tahap berikutnya adalah mengkonversi data json tersebut dalam format Array PHP. Update kode pada Visin.php menjadi seperti berikut ini:

![5](https://user-images.githubusercontent.com/63991520/80790098-22a98600-8bb8-11ea-8f50-b61f88d0fdb2.PNG)


Kode diatas memiliki tiga tahapan untuk dapat memperoleh data row. Tahapan tersebut adalah:
1.	Memaca file json dalam bentuk string dengan variabel $dataStringJson.
2.	Mengkonversi data string json menjadi Array Json menggunakan json_decode().
3.	Mengakses data row yang diperlukan. Dalam kasus ini data row berada pada index 2 dan variabel data.
Variabel $data=$dataJson[2]->data; merupakan variabel yang akan kita olah lebih lanjut.

**5.	Menyusun Problem Statement**

Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:

1.	Bagaimana data penjualan berdasarkan region.
2.	Bagaimana data penjualan berdasdarkan sales.
3.	Bagaimana data penjualan berdasarkan produk.
4.	Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

Problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.
Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.

**6.	Menentukan layout visualisasi** 

Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi.

![6 (2)](https://user-images.githubusercontent.com/63991520/80790378-df9be280-8bb8-11ea-96a2-d6dfd8c31824.png)



Nomor pada layout tersebut mendandakan nomer visualisasi untuk problem statemen terkait. Kita perlu menyusun layout dalam Codeigniter yang kita buat.

![7](https://user-images.githubusercontent.com/63991520/80790556-6486fc00-8bb9-11ea-952a-07cb9979f93a.PNG)


- Mengupdate visin.php/views untuk membuat layout yang diinginkan

![8](https://user-images.githubusercontent.com/63991520/80790712-cc3d4700-8bb9-11ea-917f-f80cba136458.PNG)




![9](https://user-images.githubusercontent.com/63991520/80790835-0c9cc500-8bba-11ea-8483-6eba5744180b.PNG)





- Maka akan menghasilkan layout seperti pada gambar :

![10](https://user-images.githubusercontent.com/63991520/80791002-8a60d080-8bba-11ea-9533-4a79d4614d42.PNG)



- Selanjutnya layout tersebut akan diisi dengan gravik visualisasi data berdasarkan :

1)	Data penjualan berdasarkan Region
2)	Data penjualan oleh Sales
3)	Data penjualan berdasarkan Produk
4)	Data penjualan berdasarkan bulan di tahun tertentu.

- Langkah pertama, menggunakan Google charts memastikan bahwa kode pada file Visin.php/controllers seperti pada gambar dibawah:

![g1](https://user-images.githubusercontent.com/63991520/80804594-d4a87880-8bdf-11ea-987d-c42c6385ad72.PNG)
![g2](https://user-images.githubusercontent.com/63991520/80804602-d83bff80-8bdf-11ea-843d-b07f31a2de15.PNG)
![g3](https://user-images.githubusercontent.com/63991520/80804604-db36f000-8bdf-11ea-82a3-7ba8ddaf34d3.PNG)
![g4](https://user-images.githubusercontent.com/63991520/80804612-de31e080-8bdf-11ea-9160-dc5cdfe848fa.PNG)
![g5](https://user-images.githubusercontent.com/63991520/80804623-e9850c00-8bdf-11ea-9879-405485942a95.PNG)
![g6](https://user-images.githubusercontent.com/63991520/80804629-edb12980-8bdf-11ea-81ca-39846e901949.PNG)
![g7](https://user-images.githubusercontent.com/63991520/80804637-f275dd80-8bdf-11ea-9d4a-520d366f8d02.PNG)
![g8](https://user-images.githubusercontent.com/63991520/80804650-f6a1fb00-8bdf-11ea-862c-5675c6a9ac7f.PNG)

- Kode file visin.php/views

![f1](https://user-images.githubusercontent.com/63991520/80804958-e8a0aa00-8be0-11ea-87d7-98c3b3b75869.PNG)
![f2](https://user-images.githubusercontent.com/63991520/80804965-ecccc780-8be0-11ea-9248-9410a541d805.PNG)
![f3](https://user-images.githubusercontent.com/63991520/80804978-f48c6c00-8be0-11ea-8b9c-1ab97e85e684.PNG)
![f4](https://user-images.githubusercontent.com/63991520/80805009-0968ff80-8be1-11ea-81a6-a6ddd8b3d800.PNG)
![f5](https://user-images.githubusercontent.com/63991520/80805019-0ec64a00-8be1-11ea-9a69-61677fc5e2e2.PNG)



- Maka, akan menghasilkan tampilan :

![visin](https://user-images.githubusercontent.com/63991520/80792426-a8303480-8bbe-11ea-81fa-9a8a52aa3d39.png)



**7.	Membuat problem Statement tambahan**

- Mengupdate pada file Visin.php/Controllers

Melakukan pemanggilan fungsi index

![15](https://user-images.githubusercontent.com/63991520/80792447-b1b99c80-8bbe-11ea-8e25-97c4a71f790d.PNG)

![16](https://user-images.githubusercontent.com/63991520/80792457-b716e700-8bbe-11ea-9d2e-8df38fab91e5.PNG)


- Mengupdate pada file visin.php/views

![17](https://user-images.githubusercontent.com/63991520/80792471-bed68b80-8bbe-11ea-8b65-d8ebcae9c56e.PNG)

Untuk menampilkan jenis-jenis chart yang diinginkan 

![18](https://user-images.githubusercontent.com/63991520/80792481-c433d600-8bbe-11ea-93a4-db5a7978e533.PNG)

- Menghasilkan tambahan tampilan chart sebagai berikut:

![19](https://user-images.githubusercontent.com/63991520/80792498-cb5ae400-8bbe-11ea-8db1-f96ebd8d4f74.PNG)

![20](https://user-images.githubusercontent.com/63991520/80792518-d281f200-8bbe-11ea-9bec-2af36ff77379.PNG)




Disusun oleh 

Nama : Rizin Kartika

NIM  : 1700016095

Visualisasi Informasi (A)


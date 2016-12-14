# Website Profil Jilbab Afra Sidoarjo
# Software Design Document














Anggota Kelompok :

Dina Nandika	
(5215100016)

Dea Ayu Oktaviani	
(5215100040)

Nisrina Fadhilah Fano	
(5215100057)

Eka Putri Harianti	
(5215100066)

Almira Filiazsanti	
(5215100075)

Kelas: DDPL D
 
# 1.	INTRODUCTION
	Purpose
Dokumen ini dibuat untuk mendeskripsikan desain konsep dari website Jilbab Afra Surabaya Sidoarjo. Pada Software Design Document (SDD) ini akan digambarkan bagaimana membentuk website secara terstruktur guna memenuhi kebutuhan yang sudah didefinisikan dalam dokumen Software Requirement Specification yang sudah dibuat sebelumnya. Dengan pembuatan SDD ini diharpakan user dan administrator dapat dengan mudah mengerti bagaimana nantinya menjalankan website tersebut.
	Scope
Proyek untuk membuat website ini nantinya dibuat menggunakaan PHP, JavaScript, dan mySQL sebagai database, serta CSS dan HTML untuk design interface. Apabila sudah menjadi website, website ini bisa digunakan di wilayah manapun oleh siapapun.
	Overview
Tujuan dari dokumen ini adalah untuk membantu user dalam membaca tata cara untuk mengolah website yang telah dibuat. Dokumen ini memverifikasi apakah desain tersebut memenuhi persyaratan yang ditetapkan dalam dokumen SRS melalui sudut pandang desain. Sudut pandang desain akan mencakup semua elemen-elemen desain yang disajikan sebelumnya.
	Reference Material
IEEE, IEEE 1016 Software Design Document (SDD) Template for CENG491 1.5 Definitions and Abbreviation.

# 2.	SYSTEM OVERVIEW
	Technologies used
Web ini dibuat dengan menggunakan MySQL sebagai database serta menggunakan bahasa pemrogaman Javascript, PHP serta HTML dan CSS untuk design interface.
	System Overview
Tujuan utama dari website ditujukkan terutama kepada client utama yang beroperasi sebagai admin yang bisa mengubah informasi ataupun gambar katalog di dalam website yang nantinya ditujukan untuk mempromosikan jilbab di Surabaya-Sidoarjo atau bahkan Jawa Timur agar meningkatkan value bagi sang distributor. Di dalam website tersebut terdapat 5 menu utama yaitu Home, About, Catalog, Payment, dan Login.
# 3.	SYSTEM ARCHITECTURE
	Architectural Design
 
 
Ketika user masuk maka akan langsung muncul homepage dari website. Pada homepage tersebut terdapat fitur-fitur, antara lain Home, About us, Calatog, Login (sebagai anggota atau tamu) dan Payment (yang berisi info rekening dan metode pembayaran).
Untuk Login hanya dapat dilakukan oleh administrator atau member, sedangkan guest/user hanya dapat mengunjungi halaman website saja. Dengan masuk sebagai member, pengguna  tidak perlu lagi mengisi lembar pengisian apabila ingin membeli barang melalui website Jilbab Afra ini. Setelah admin login selanjutnya admin dapat mengedit ataupun meng- update website, misalnya informasi jumlah stock produk.
Akses dalam website ini memiliki perbedaan antara admin dan guest (user) seperti yang telah dijelaskan sebelumnya. User dapat mengakses semua menu yang ada pada website namun hanya sebagai viewer.
Sedangkan admin dapat mengedit dan update data setelah melakukan login. Admin dapat mengupload gambar dan juga keterangannya yang akan disimpan di dalam database.
	Decomposition Description
Admin diminta untuk login terlebih dahulu, dikarenakan yang memiliki hak akses untuk mengedit dan mengupdate data hanya admin saja. Selanjutnya admin dapat mengupload data, kemudian data tersebut akan langsung masuk ke database. Setelah diupload maka akan dilakukan checking untuk memastikan apa yang diupload sudah benar apa tidak untuk ditamilkan ke dalam website.
Berikut adalah Use Case diagram dari website yang akan dibuat
 
 
Dari use case di atas dapat dilihat bahwa user/guest dapat mengakses semua menu yang ada pada website. Sedangkan admin harus login terlebih dahulu baru kemudian dapat mengedit menu-menu yang ada pada website, setelah itu admin dapat melakukan logout.
Berikut ini Sequence Diagram dari website yang akan dibuat
1.	Sequence Diagram Login
 
 
2.	Sequence Diagram View Home

 
3.	Sequence Diagram View About Us


4.	Sequence Diagram View Catalog

5.	Sequence Diagram Order
 
 
6.	Sequence Diagram Payment
 

	Design Rationale
Kami menggunakan program dan fitur yang mudah dipahami oleh client dan juga developer. Kami juga menghindari terjadinya bug atau hal- hal lainnya yang tidak diinginkan dan menggangu kenyaman user. Dan mengenai biaya kami akan meminimalisir sedikit mungkin, seperti misalnya biaya untuk domain.
# 4.	DATA DESIGN
Data yang akan ditambahkan atau di upload oleh admin akan masuk ke dalam Database, di dalam database berisi semua informasi yang dapat diakses oleh user. Berikut catalog database yang akan dibuat :
Tabel Data Produk
Field	                    Type	Max Length	Description
Nama Produk	          Character	100 character	Berisi nama produk
Kode Produk	           VarChar	5 character	Berisi kode produk
Gambar Produk	            Blob	    -	        Berisi gambar produk
Warna Produk	         Character	16 character	Berisi keterangan warna produk
Ukuran Produk	          Varchar	4 character	Berisi ukuran produk (XS, S, M, L, XL, 2XL, 3XL)
Berat Produk	            Int 	8 character	Berisi keterangan berat produk
Harga Produk                Int	        8 character	Berisi keterangan harga produk
Stok Produk	            Int	        8 character	Berisi jumlah produk yang tersedia
Deskripsi Produk	    Text	250 character	Berisi deskripsi tentang produk
Status produk (optional)   Character	10 character	Berisi status keseterdiaan produk (tersedia, restock, kosong)
Jumlah pembelian	     Int	12 character	Berisi jumlah total produk yang pernah terjual
Tags	                   Varchar	20 character	Berisi tentang kata kunci yang berhubungan dengan produk

Tabel Data Customer
Field	                    Type	      Max Length	Description
Username	           VarChar	      16 character	Berisi username customer
Password	           Varchar	      12 character	Berisi password akun customer
Email	                   Character          50 character	Berisi email customer
Role	                    Varchar	      16 character	Berisi role customer (distributor, reseller)
Data penjualan customer	     Table	           -	        Berisi riwayat pembelian customer

Tabel Data Penjualan Customer
Field	                Type	       Max Length	Description
Username Customer	VarChar	        16 character	Berisi username customer
Nama Produk	       Character	100 character	Berisi nama produk yang dibeli customer
Jumlah Produk	          Int	        12 character	Berisi jumlah produk yang dibeli customer
Ukuran Produk	         VarChar	4 character	Berisi ukuran produk (XS, S, M, L, XL, 2XL, 3XL)
Status Pesanan	          Char	       100 character	Berisi tentang status pesanan
Total Harga	          Int	        15 character	Berisi total harga yang harus dibayar customer
Alamat Pengiriman	  Text	       150 character	Berisi alamat yang dituju
Tanggal Pesanan	          Date	            -	        Berisi tanggal saat customer memesan
Nomor Pesanan	           Int	        12 character	Berisi nomor pemesanan customer
Kode Produk	         VarChar	5 character	Berisi kode produk

Tabel Penjualan (Rangkuman)
Field	                 Type	         Max Length	  Description
Nama Produk	       Character	100 character	Berisi nama produk
Ukuran Produk	        Varchar	         4 character	Berisi ukuran produk (XS, S, M, L, XL, 2XL, 3XL)
Jumlah yang terjual	 Int	        12 character	Berisi jumlah total produk yang pernah terjual
Kode produk	        VarChar	         5 character	Berisi kode produk
Tanggal Pembelian	 Date	               -	Berisi tanggal pembelian produk- produk

# 5.	HUMAN INTERFACE DESIGN
	Overview of User Interface
Pada saat user membuka website, yang pertama kali muncul adalah Home page dari website.
Dalam home page tersebut berisi halaman login. Dalam laman yang pertama muncul tersebut terdapat menu yang dapat diakses oleh user yaitu, about, contact us. User hanya dapat melihat isi dari website, tanpa bisa login ke dalamnya.
About berisi informasi umum perusahaan. Contact us berisi nomor, email, fax, dan alamat perusahaan yang disertai dengan maps.
	Screen Images
Berikut ini gambar screenshot prototype yang akan kita kerjakan nantinya, terdapat 5 menu utama yaitu Home, About, Portofolio, Contact Us.
 
 
## 5.1 Screen Objects and Actions
Di dalam portal utama (Home) kita dapat melihat 5 menu utama yaitu home, about us, payment, dan katalog. Selain itu di dalam Home juga terdapat menu Login untuk admin dan user. Apabila memasuki menu About, maka akan ditunjukkan profil Jilbab Afra serta Contact Person yang dapat dihubungi serta alamat dari Jilbab Afra Sidoarjo-Surabaya. Di dalam menu katalog akan menampilkan semua produk dari jilbab afra mulai dari harga terendah, tertinggi, dan terlaris.

# 6.	REQUIREMENT MATRIX

No.	System Component	Description

1. Login --> Login ini dapat di lakukan oleh user ataupun admin. Admin dapat menambah gambar atau menambah informasi di Home, Katalog, About, dan widget lainnya.

2. Edit katalog	--> Admin dapat menghapus informasi atau foto di halaman katalog. Selain itu juga bisa menambah atau mengedit informasi dan foto di halaman katalog.

3. Edit database --> Admin dapat mengedit informasi di mySQL, baik itu merubah status, harga, ready/out of stock yang akan terhubung di katalog. Selain itu, admin juga dapat merekap hasil penjualannya selama (tiap periode) satu minggu.Admin juga dapat merekap, barang apa saja yang harus di Pre-Order kan ke pusat dalam periode satu minggu.

4. User	--> Pengguna halaman hanya bisa melihat isi dari keseluruhan Home, About, Catalog dan widget lainnya. User tidak memiliki akses/hak untuk mengedit informasi atau foto di website


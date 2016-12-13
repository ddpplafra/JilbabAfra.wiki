# Software Requirements
# Specification
# for
# Jilbab Afra’s Web






Prepared by:
Dina Nandika             	5215100016
Dea Ayu Oktaviani            	5215100040
Nisrina Fadhilah Fano 		5215100057
Eka Putri Harianti		5215100066
Almira Filiaszanti        	5215100075



Revision History
Name	Date	Reason	Version
+Product Backlog	04-Oktober-2016		
			
			


# 1. 	Introduction
     	
## 1.1 Purpose
     	Membuat aplikasi berbasis web service untuk membantu mengelola penjualan (melalui web) dalam peningkatan pelayanan customer secara lebih cepat dan efisien. Software ini akan mencakup beberapa fitur yang bisa digunakan oleh user (calon customer pembeli jilbab) antara lain : koleksi katalog jilbab, layanan pemesanan jilbab yang semuanya dapat dilakukan secara online. Beberapa bagian web bebas diakses publik, sedangkan bagian lainnya hanya dapat diakses oleh distributor Jilbab Afra, yaitu Hana Amatillah.

## 1.2 Intended Audience and Reading Suggestions
Dokumen kebutuhan pengembangan perangkat lunak ini ditujukan kepada product owner, software developer, client, dan sebagai dokumentasi dari penulis. Software Requirements Specification menjelaskan mengenai kebutuhan apa saja yang diperlukan dalam pengembangan web Jilbab Afra.
     	Dokumen ini sebagai sarana recording data dan kebutuhan serta informasi yang kelak akan digunakan untuk desain dan implementasi dari perangkat lunak. Apabila terjadi kendala saat pengerjaan perangkat lunak dan progress nya, dokumen ini lah sebagai guide untuk membantu tim pengembang, client, dan product owner.

## 1.3 Product Scope
Dengan adanya Afra Web ini diharapkan distributor Jilbab Afra dapat memasarkan produk nya dengan lebih massive. Dengan sasaran kepada pengguna jilbab, diharapkan web ini dapat menjadi opsi pengguna jilbab untuk pembelian jilbab yang trendy, high-quality, serta less expensive. Website ini juga akan mempermudah client kita (Hana Amatillah) untuk merekap data dan barang melalui web ini serta memudahkan untuk koordinasi dengan reseller.

## 1.4 Product Backlog

No	Title	Priority	Definition of Done	Estimated
1	Membeli hosting	High	Hosting sudah terbeli	DONE
2	Membeli domain	High	Domain tersedia (belum dipakai di web manampun) dan terbeli	DONE
3	Membuat desain & template web	2High	Desain web selesai, koding selesai	DONE
4	Membuat database SQL	High	Input data sesuai kebutuhan selesai	DONE
5	Membuat dokumen persetujuan	High	Dokumen selesai	DONE
6	Mengintegrasikan SQL dengan web	High	Antara web dengan SQL berhasil terhubung	DONE
7	Sebagai user baru, dapat melakukan sign up menggunakan email	High	Sign up dengan email berhasil. Notifikasi muncul di email berhasil	DONE
				
8	Sebagai user, dapat melakukan Log In	High	Log in berhasil	DONE
9	Membuat dashboard untuk User	Medium	Dashboard berhasil di tampilkan	DONE
10	Membuat fitur history pembelian pada dashboard user	Low	History pembelian dapat di tampilkan	DONE
				
11	Menampilkan 10 produk terlaris di HOME 	Medium	Isi home berhasil memunculkan 10 produk terlaris	DONE
12	Pembuatan web untuk mobile view	Medium	Membuka web via mobile berhasil	DONE
13	Pembuatan informasi ongkir	Medium	Informasi ongkir berhasil ditampilkan	DONE
14	Dapat menampilkan katalog barang	High	Katalog dapat di tampilkan	DONE
15	Dapat menampilkan fitur About Us	High	Pengguna dapat melihat contact person di fitur About Us yang sudah bisa ditampilkan	DONE
16	Administrator dapat melihat pemesanan yang Pre Order di SQL	High	List pemesan yang Pre-Order dapat di sorting	DONE
				
17	Administrator dapat melihat Ready Buy di SQL	High	List pemesan yang Order/ready buy dapat di sorting	DONE
				
18	List Pre Order dapat di rekap per minggu	High	List Pre-Order per item dapat di rekap per minggu berhasil di sorting	DONE
19	Administrator dapat memberi status di katalog (Ready Stock / Out Of Stock) (manual)	High	Admin berhasil menambah status di katalog	DONE
				
20	Administrator dapat memantau pembelian per hari	Medium	Admin berhasil merekap pembelian jilbab per hari	DONE
				
21	Pada fitur katalog, barang dapat teridentifikasi quantity dan berat nya	Medium	Quantity dan berat barang berhasil ditampilkan di bagian keterangan barang di fitur katalog	DONE
				
22	Pembeli dapat memilih jasa ekspedisi	Low	Pembeli berhasil menambah komen berupa pemilihan ekspedisi	DONE
23	Terdapat feedback email untuk pembeli	Low	Pembeli berhasil menerima email feedback	DONE
24	Ongkir dan tabel harga di tampilkan di fitur Payment	High	Ongkir harga berhasil ditampilkan di fitur payment	DONE
				
25	Pengguna dapat melihat ketersediaan barang	Low	Ketersediaan barang berhasil di tampilkan di keterangan barang	DONE
				


# 2. Overall Description

     	## 2.1 Product Description
     	Perangkat lunak yang dikembangkan ialah perangkat lunak Website untuk Distributor Jilbab Afra, yaitu perangkat lunak yang menghubungkan antara distributor, customer, dan reseller untuk mempermudah proses bisnis. Website ini dapat melakukan hal-hal sebagai berikut:

            a. Dapat melihat barang - barang yang di jual oleh distributor jilbab Afra
            b. Dapat melihat harga barang yang di jual
            c. Dapat melakukan pembelian barang
            d. Dapat melakukan pemesanan barang
            e. Dapat melihat keterangan ketersediaan barang
            f. Pengguna dapat log in sebagai tamu atau pun anggota
            g. Pengguna dapat mengetahui informasi untuk menjadi reseller
            h. Pengguna dapat mengetahui metode pembayaran sesuai SOP Jilbab Afra.

	## 2.2 Product Functions
           Sistem Website memiliki beberapa fungsi:
            a. Melakukan pendaftaran login
            b. Melakukan login
            c. Melakukan pembelian barang
            d. Melakukan pemesanan barang

## 2.3 User Classes and Characteristics
     	Perangkat lunak Website  ini merupakan perangkat lunak yang digunakan untuk bisnis. Sistem ini  berkaitan dengan   beberapa entitas luar, yaitu admin, pembeli/pelanggan/user  Hal – hal yang dilakukan oleh entitas – entitas tersebut adalah :
            1. User Pelanggan
                o   Dapat menampilkan katalog
	        o   Dapat melakukan pemesanan barang apabila barang out of stock
       	        o   Dapat melakukan pembelian barang apabila barang ready stock
                o   Dapat melakukan pembayaran sesuai SOP Jilbab Afra
                o   Dapat mencari informasi-informasi di google.
                o   Dapat melakukan login sebagai anggota atau tamu
           2. Administrator :
                o   Melakukan pengawasan terhadap seluruh sistem
                o   Mengatur konfigurasi sistem.
                o   Maintenance sistem.

##  2.4 Design and Implementation Constraints
Database yang di gunakan untuk website Jilbab Afra ini ialah MySQL, serta semua HTML yang digunakan didalam website ini menggunakan standar HTML 4.0. Selain menggunakan standar HTML, dalam pembuatan website ini juga menggunakan CSS untuk mengendalikan tampilan website. Agar tampilan website lebih dinamis dan interaktif, dalam pembuatannya juga menggunakan bahasa pemrograman Javascript.
Kebutuhan hardware untuk dapat membuka website ini dengan baik adalah komputer dengan os Windows, Linux, ataupun iOS.  


## 2.5 Assumptions and Dependencies
AS-1:       	Pelanggan dapat membeli dan memesan produk dari Jilbab Afra melalui website ini.
AS-2:            Pelanggan mempunyai device dan akses internet untuk membuka website Jilbab Afra.
DE-1:      	Pemesanan dan pembelian barang tergantung kepada ketersediaan barang.
DE-2:      	Ketersediaan barang tergantung kepada distributor yang bergantung pada list data


# 3. External Interface Requirements
     	
	## 3.1 User Interfaces
     	Dalam pembuatan web untuk Jilbab Afra ini, terdapat beberapa fitur. Terdapat dua fitur login, login sebagai member (regular buyer) (mengisi form nama, tempat tanggal lahir, alamat, nomor telepon, daan lainnya) dan login as guest. Terdapat juga fitur Katalog yang berisi list produk dan tampilan produk serta harga produk dan keterangan produk apakah produk itu Out of Stock atau Ready Stock. Fitur Payment yang tercantum di website berisi tentang info rekening dan metode pembayaran.
Apabila customer ingin menjadi reseller dari Jilbab Afra ini, fitur About Us akan menerangkan tentang info reseller. Selain itu di fitur ini terdapat contact person dari seller Jilbab Afra ini. Terdapat pula fitur Home untuk pelengkap website ini. Logo Jilbab Afra akan juga ditampilan sebagai header dari website.

     	## 3.2 Hardware Interfaces
     	Website Jilbab Afra dapat di akses melalui PC / Laptop dan Smartphone.

     	## 3.3 Software Interfaces
Sistem Website Jilbab Afra adalah program yang dibangun menggunakan bahasa HTML, CSS, JavaScript / PHP, DBMS Access dan akan berjalan pada sistem operasi Windows, Linux, dan iOS.

        ## 3.4 Communications Interfaces
Sistem Website Jilbab Afra merupakan sistem yang terhubung ke jaringan komputer dengan menggunakan desktop, dan pihak yang bertugas (admin) bisa memonitor sistem lewat jaringan komputer. Dengan demikian aliran informasi menjadi lebih lancar.

# 4. System Features
     	## 4.1 Functional Requirements
A.        Log in Feauture (as Member / as Guest)
Pengguna dapat masuk sebagai anggota atau tamu untuk mengakses website Jilbab Afra. Dengan atau tanpa masuk sebagai member pun, pengguna dapat menampilkan katalog yang berisi tentang data barang yang habis maupun tersedia. Dengan masuk sebagai anggota, pengguna  tidak perlu lagi mengisi lembar pengisian apabila ingin membeli barang melalui website Jilbab Afra ini.

B.	Pemesanan Barang
Pengguna dapat memesan barang yang sudah habis (pre order) dan dapat membeli barang yang masih tersedia (order / buy). Pengguna juga dapat mengetahui ketersediaan barang (out of stock dan ready stock). Pengguna yang telah masuk sebagai anggota, tidak perlu mengisi form saat membeli barang. Pengguna yang masuk sebagai tamu, di haruskan mengisi form saat membeli barang. Pengguna yang telah masuk sebagai tamu dan anggota akan dialihkan ke validasi data untuk verifikasi berkelanjutan ketika barang akan di kirim.


C.	Payment
Pengguna dapat mengetahui harga barang melalui fitur Katalog di website. Pengguna dapat mengetahui bagaimana cara pembayaran yang sesuai SOP Jilbab Afra melalui fitur Payment. Pengguna dapat melakukan konfirmasi ke contact person yang terdapat di fitur About Us. 

D.   List Pre Order / Buy
Administrator dapat melihat data pemesan yang pre order dan order. Selain itu administrator dapat melihat data barang yang pre order tiap minggu.


## 4.2 Non Functional Requirements
       ### 4.2.1  Performance Requirements
Website Jilbab Afra wilayah Surabaya dan Sidoarjo dapat diakses melalui web browser dengan waktu tanggap maksimal 10 detik.
Kapasitas penyimpanan data penjualan dan data stok barang harus mampu menampung data selama minimal satu tahun terakhir.
Website Jilbab Afra wilayah Surabaya dan Sidoarjo dapat diakses secara bersamaan (multi user) dalam waktu bersamaan.

     	### 4.2.2  Safety Requirements
Kegagalan sistem dapat mengakibatkan terganggunya penjualan, hilangnya data penjualan maupun data pelanggan, dan sebagainya. Untuk mengantisipasi, sistem mempunyai kemampuan untuk melakukan backup data sesering mungkin yang dilakukan secara otomatis, agar jika terjadi kehilangan data, administrator yang mengeksekusi bagian rekap dan back up data.

     	### 4.2.3  Security Requirements
Sistem hanya memberikan akses sebagai administrator atau user dengan username dan password yang hanya bisa diakses oleh administrator atau user. Sistem juga memberikan syarat minimal dari keamanan password seperti campuran huruf dan karakter. Diperlukan sistem yang akan melindungi website dari malware.

     	 ### 4.2.4  Operational Requirement
Website Jilbab Afra dapat di akses baik melalui PC. Laptop, maupun Smartphone. Sistem operasi yang dapat mengakses website ini ialah Windows, Linux dan iOS. Bahasa program yang di gunakan untuk pembuatan website ini ialah HTML, CSS, JavaScript atau PHP.


# 8. Cost Estimated

No.	Jenis Kebutuhan	          Harga	        Estimasi	Total Harga
1.	Domain + hosting	Rp990.000,00	1 tahun	       Rp99.000,00
Total	Rp990.000
	


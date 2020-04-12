Welcome to the buku-alamat wiki!
### Persiapan
1. Pembuatan projek baru Angular menggunakan command line (cmd) NodeJs dengan menuliskan perintah berikut : <br>
**ng new buku-alamat** <br>
Perintah tersebut akan menampilkan output **Would you like to add Angular routing? (y/N)**, ketikkan **y** untuk memproses Angular Routing untuk mengatur navigasi halaman. <br> Selanjutnya akan muncul pertanyaan **Which stylesheet format would you like to use?**, pilihlah **CSS** untuk sebagai pengaturan style desain menggunakan CSS. <br>
Proses pembuatan proyek baru seperti gambar berikut : <br>
![1](https://user-images.githubusercontent.com/62321779/78898735-7c79cd00-7a9e-11ea-8546-c089fc48ce67.PNG)

2. Memasang Template,template yang akan digunakan adalah Material Desain sebagai framework UI yang dibangun oleh Google. Untuk mengintegrasikan MD ke dalam project Angular dengan mengetikan perintah berikut : <br>
**ng add @angular/material** <br>
Perintah tersebut kan memunculkan pertanyaan **Choose a prebuilt theme name, or "custom" for a custom theme:**. Pilih tema yang akan digunakan sesuai dengan keinginan. <br>
Proses pengintegrasian MD akan seperti gambar berikut : <br>
![2](https://user-images.githubusercontent.com/62321779/78898774-8996bc00-7a9e-11ea-9656-4e17893a6d10.PNG)

3. Menerapkan template dalam aplikasi, untuk memasukan modul komponen Material Desain kedalam modul **app.module.ts** import module material kedalam file tersebut seperti kode program dibawah ini : <br>
![3](https://user-images.githubusercontent.com/62321779/78898835-a501c700-7a9e-11ea-9a27-b944760e70a8.PNG)

### Membuat Desain UI
4. Memasukan komponen desain pada **app.component.html**, menambahkan modul Toolbar yang sudah dimasukan pada tahap sebelumnya dengan menghapus semua isi yang ada pada file tersebut dan menggantinya dengan komponen toolbar seperti gambar berikut : <br>
![4](https://user-images.githubusercontent.com/62321779/78898893-c06cd200-7a9e-11ea-98d6-c8fe75fc30b8.PNG) <br>
Kode progrm diatas akan menghasilkan toolbar yang terdapat tombol Tambah Alamat, Card Daftar Alamat.

5. Menambahkan CSS pada **app.component.css** dengan kode berikut : <br>
![5](https://user-images.githubusercontent.com/62321779/78899167-2fe2c180-7a9f-11ea-8b9b-65e6377eb723.PNG)

6. Membuat List Menu, list menu digunakan untuk menampilkan daftar menu dalam tampilan pop up. Daftar menu yang akan ditambahkan adalah tampilan DETAIL, EDIT, DELETE. untuk menambahkan list menu tersebut tambahkan komponen berikut pada **app.module.ts** <br>
![6](https://user-images.githubusercontent.com/62321779/78899302-615b8d00-7a9f-11ea-8e14-79385e8bade7.PNG)<br>
Pada **app.component.html** <br>
![7](https://user-images.githubusercontent.com/62321779/78899311-6587aa80-7a9f-11ea-8c28-ac8ffc4c6e37.PNG)

7. Dialog penambahan alamat, aplikasi ini menggunakan MatDialog untuk menambahkan data baru, form mepambahan data baru akan ditampilkan secara pop up. Untuk menambahkan dialog tersebut tambahkan modul **MatDialog**, **MatFormField**, **MatInput** pada **app.module.ts** seperti gambar berikut : <br>
![8](https://user-images.githubusercontent.com/62321779/78899328-6f111280-7a9f-11ea-8fea-79af487ca0df.PNG)

8. Menambahkan Component baru untuk desain dialog, untuk menambahkan component baru ketikkan perintah **ng generate component tambah-alamat** pada terminal/command line NodeJs. Perintah tersebut akan seperti gambar berikut : <br>
![9](https://user-images.githubusercontent.com/62321779/78899495-b7303500-7a9f-11ea-9314-ba2a998b87fb.PNG)

9. Pada saat component baru dibuat, sistem akan secara otomatis akan menambahkan kode baru pada **app.module.ts** seperti gambar berikut : <br>
![10](https://user-images.githubusercontent.com/62321779/78899503-b9928f00-7a9f-11ea-9deb-6f4f02de3674.PNG)

10. Karena komponen tersebut akan ditampilkan sebagai dialog maka kita perlu untuk menambahkan komponen tersebut pada atribut **entryComponent** yang ada pada **app.module.ts** seperti gambar berikut : <br>
![image](https://user-images.githubusercontent.com/62321779/78899879-3cb3e500-7aa0-11ea-8e5f-29732cd7058d.png)

11. Membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah--alamat.component.html** dengan menambahkan kode program seperti gambar berikut : <br>
![11](https://user-images.githubusercontent.com/62321779/78900062-80a6ea00-7aa0-11ea-8475-97004965183e.PNG)

12. Menambahkan perintah untuk menampilkan dialog dengan menambahkan kde program pada file **app.component.ts** dengan kode program sebagai berikut : <br>
![12](https://user-images.githubusercontent.com/62321779/78900143-9d432200-7aa0-11ea-8547-cfb2c64eb904.PNG)

13. Menambahkan trigger pada tombol Tambah Alamat yang berada pada toolbar dengan menambahkan fungsi **tambahAlamat()** dengan kode program seperti gambar berikut : <br>
![13](https://user-images.githubusercontent.com/62321779/78900151-a03e1280-7aa0-11ea-83b7-8916dafb808a.PNG)

14. Sekarang kita dapat memeriksa apakah kode program yang telah dibuat tadi telah berhasil dengan menjalankan program tersebut, untuk menjalankan program Angular ketikan perintah **ng serve** pada command line seperti gambar berikut: <br>
![20](https://user-images.githubusercontent.com/62321779/78898611-48061100-7a9e-11ea-94d0-eb3f62fadf08.PNG) <br>
Maka pada tampilan web untuk fungsi tombol tambah alamat akan seperti gambar berikut: <br>
![21](https://user-images.githubusercontent.com/62321779/78900340-e7c49e80-7aa0-11ea-8ae2-7a60bf24f523.PNG)

15. Pembuatan dialog detail alamat, untuk pembuatan detail alamat kita harus membuat component baru untuk menambahan component baru kita dapat mengetikkan perintah berikut **ng generate component detail-alamat**. Proses pembuatan component tersebut akan seperti gambar berikut: <br>
![14](https://user-images.githubusercontent.com/62321779/78900687-66b9d700-7aa1-11ea-9b00-8649a05f82e0.PNG)

16. Membuat isi dialog detail alamat yang akan ditampilkan dengan menambahkan kode seperti gambar berikut pada detail-alamat.component.html <br>
![15](https://user-images.githubusercontent.com/62321779/78900696-691c3100-7aa1-11ea-8c84-9192feb06179.PNG)

17. Memapilkan dialog detail alamat, untuk dapat menampilkan dialog detail alamat yang telah dibuat sebelumnya kita harus menambahkan komponen detail alamat pada entry componen yang berada pada file **app.module.ts** seperti gambar berikut: <br>
![16](https://user-images.githubusercontent.com/62321779/78900710-6d484e80-7aa1-11ea-846d-0ae9bfac4f5d.PNG) <br>
Tambahkan juga komponen **DetailAlamatComponent** pada **app.component.ts** yang berfungsi untuk membuka dialog <br>
![18](https://user-images.githubusercontent.com/62321779/78901691-ea27f800-7aa2-11ea-9e14-006b3016c7c3.PNG)

18. Membuat fungsi pemanggil untuk menampilkan dialog detail alamat dengan menambahkan perintah seperti gambar berikut pada file **app.component.html** <br> ![19](https://user-images.githubusercontent.com/62321779/78901698-ebf1bb80-7aa2-11ea-876b-694905bbb55a.PNG) <br> Penampakan dari dialog detail alamat akan seperti gambar berikut: <br> ![22](https://user-images.githubusercontent.com/62321779/78902944-b0f08780-7aa4-11ea-80ed-bb820d5441c0.PNG)

19. Membuat dialog konfirmasi hapus data, pembuatan konfirmasi diperlukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan. Sebelum membuat dialog hapus data hal yang harus dilakukan terlebih dahulu adalah membuat komponen **dialog-konfirmas** dengan menggunakan perintah **ng g c dialog-konfirmasi** seperti gambar berikut: <br> ![23](https://user-images.githubusercontent.com/62321779/78903552-80f5b400-7aa5-11ea-9675-b8ed189f8a4d.PNG)

20. Menambahkan komponen dialog konfirmasi pada **entryComponent** dan mengimport komponen **DialogKonfirmasiComponent** pada **app.component.ts** seperti gambar berikut: <br> ![24](https://user-images.githubusercontent.com/62321779/78903559-8521d180-7aa5-11ea-8bbc-4e02d004b8a0.PNG) <br> ![25](https://user-images.githubusercontent.com/62321779/78903592-8f43d000-7aa5-11ea-8aae-1118082bc676.PNG)

22. Membuat fungsi untuk menampilkan dialog konfirmasi pada **app.component.ts** seperti gambar berikut: <br> ![26](https://user-images.githubusercontent.com/62321779/78903601-92d75700-7aa5-11ea-8ac6-624119824152.PNG)

23. Membuat dialog yang akan ditampilkan sebagai dialog konfirmasi pada file **dialog-konfirmasi/dialog-konfirmasi.html** seperti gambar dibawah ini: <br> ![27](https://user-images.githubusercontent.com/62321779/78904685-1fcee000-7aa7-11ea-8d50-d3eea823c4aa.PNG)

24. Menambahkan fungsi konfirmasi pada dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya,Hapus! seperti gambar berikut: <br> ![28](https://user-images.githubusercontent.com/62321779/78904692-22313a00-7aa7-11ea-80b4-cd631226b337.PNG)<br> jika kondisi **if(result == 'true')** pada tahap tersebut untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan.

25. Menambahkan trigger untuk memanggil dialog konfirmasi pada file **app.component.html** seperti gambar berikut: <br> ![29](https://user-images.githubusercontent.com/62321779/78904701-23fafd80-7aa7-11ea-96b3-a84c48d3f925.PNG)

### Komunikai Angular dengan Server
> Walaupun Angular dapat berjalan tanpa server akan tetapi jika aplikasi yang dibuat memerlukan kemampuan untuk menympan data secara online maka data tersebut harus tersedia pada server. Koneksi Angular dengan server melalui HTTP akan menggunakan koneksi sederhana dengan menggunakan PHP

### Membuat API menggunakan Codeigniter
Pada tahap ini diperlukan Apache web service. API (Application Programming Interfece) digunakan untuk media komunikasi antara Angular dengan database, hal ini dikarenakan Angular tidak dapat langsung berkomunikasi dengan SQl database pada serve.

### Instalasi Codeigniter
26. Codeigniter dipilih untuk memangkas proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Pada proses ini codeigniter yang digunakan telah dikonfigurasi untuk keperluan pembuatan API yang diperoleh dari repositori github https://github.com/faridsurya/restapi_codeigniter3.

27. Extract data yang telah diunduh kemudian pindahkan pada folder `htdocs` pada XAMPP dan ubah nama folder menjadi `rest-api` dan pastikan isi folder tersebut seperti gambar berikut <br> ![30](https://user-images.githubusercontent.com/62321779/79069590-9236fe80-7cf9-11ea-9080-f2a4e620f749.PNG)

28. Mengatur koneksi HTTP, untuk mengatur koneksi HTTP pada angular tambahkan modul HTTP pada **app.module.ts** seperti gambar berikut <br> ![31](https://user-images.githubusercontent.com/62321779/79069697-7718be80-7cfa-11ea-90f4-3bbc3c8525cf.PNG)

29. Membuat **api.service.ts** dengan menjalankan perintah `ng g service api` melalui terminal seperti gambar dibawah ini. <br> ![32](https://user-images.githubusercontent.com/62321779/79069701-80099000-7cfa-11ea-8190-cc5255ae8f12.PNG)
Perintah tersebut akan menciptakan 2 file **api.service.spec.ts** dan **api.service.ts**

30. Modifikasi file **api.service.ts** dan buat fungsi **api.service.ts** seperti gambar dibawah ini <br> ![33](https://user-images.githubusercontent.com/62321779/79069788-3ff6dd00-7cfb-11ea-92fa-fa275d78667f.PNG)

31. Selanjutnya memanggil data pada server melalui **app.component.ts** dan tambahkan kode seperti gambar berikut <br> ![34](https://user-images.githubusercontent.com/62321779/79069789-41c0a080-7cfb-11ea-92b7-b58a8d60083c.PNG)
>  Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

32. Pastikan bahwa Apache web service telah dinyalakan <br> ![35](https://user-images.githubusercontent.com/62321779/79070031-feffc800-7cfc-11ea-80f6-9e9295f8f161.PNG)
Kemudian jalankan aplikasi Angular dan periksa halaman console dan fokuskan pada bagian **Network** seperti gambar berikut <br> ![36](https://user-images.githubusercontent.com/62321779/79070068-54d47000-7cfd-11ea-9334-fb5ad1cbba81.PNG)
Ketika preview status tampak tulisan "OK" artinya aplikasi sudah berjalan dan memperoleh response dari server.

### Menampilkan Data Server
Menyediakan data pada API dengan membuat Mysql database dan membuat data dummy.

33. Membuat data dummy pada Mysql database melalui aplikasi **phpmyadmin** yang diakses melalui browser dengan alamat `localhost/phpmyadmin`.Database baru dibuat dengan nama buku_alamat <br> ![image](https://user-images.githubusercontent.com/62321779/79070233-aaf5e300-7cfe-11ea-9a4c-6f7c84157e78.png)
Tambahkan data sample dengan mengeksekusi kode seperti gambar dibawah ini <br> ![40](https://user-images.githubusercontent.com/62321779/79070438-0bd1eb00-7d00-11ea-90c1-ffff50c84a06.PNG)

34. Selanjutnya melakukan pengaturan koneksi database pada codeigniter agar API dapat membaca data yang tersimpan dalam Mysql database. Buka file pada application/config/database.php dan tambahkan `buku_alamat` pada atribut `database` seperti gambar berikut <br> ![41](https://user-images.githubusercontent.com/62321779/79070536-c530c080-7d00-11ea-98a7-e4b1a965dc2f.PNG)
Berikutnya buka file application/controllers/Api.php dan pastkan file tersebut berisi seperti gambar dibawah nini <br> ![image](https://user-images.githubusercontent.com/62321779/79070607-307a9280-7d01-11ea-8f4b-d47448256554.png)
![image](https://user-images.githubusercontent.com/62321779/79070618-41c39f00-7d01-11ea-9f34-22d75af2f401.png)

35. Menampilkan data pada aplkasi dengan mengupdate file **api.service.ts** dengan kode seperti gambar dibawah ini <br> ![42](https://user-images.githubusercontent.com/62321779/79070680-9ebf5500-7d01-11ea-8a79-3ea42b23263b.PNG) <br>
Selanjutnya update file **app.component.ts** menjadi seperti gambar berikut <br> ![43](https://user-images.githubusercontent.com/62321779/79070683-9ff08200-7d01-11ea-91e8-556bf0016914.PNG) <br>
Jalankan aplikasi Angular dan cek **Network** pada browser, apabila server dapat merespon data yang ditampilkan oleh fungsi `getData()` akan seperti gambar dibawah ini <br> ![44](https://user-images.githubusercontent.com/62321779/79070877-9b789900-7d02-11ea-938f-70d2216a01e7.PNG)

36. Memapilkan data pada halaman utama dengan mengupdate file **app.component.html** seperti gambar dibawah ini <br> ![45](https://user-images.githubusercontent.com/62321779/79070932-e692ac00-7d02-11ea-9d5f-2b2d22a8935d.PNG)
> Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.

37. Menambahkan data baru, memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database dengan menambahkan kode pada file **api.sevice.ts** seperti gamba dibawah ini <br> ![46](https://user-images.githubusercontent.com/62321779/79071282-265a9300-7d05-11ea-9fb7-bdcbc9186bcf.PNG) Kemudian tambahkan fungsi simpan pada file **tambah-alamat.component.ts** seperti langkah sebelumnya dan sesuaikan terhadap fungsi tersebut.

38. Modifikasi file **tambah-alamat.component.html** menjadi seperti gambar berikut <br> ![47](https://user-images.githubusercontent.com/62321779/79071328-56099b00-7d05-11ea-95b7-ea590083984c.PNG) Selanjutnya adalah menambahkan module form pada **app.module.ts** dengan kode seperti gambar berikut <br> ![48](https://user-images.githubusercontent.com/62321779/79071452-0081be00-7d06-11ea-93c8-98aa815d276b.PNG)
![49](https://user-images.githubusercontent.com/62321779/79071454-024b8180-7d06-11ea-8eba-870db62d5683.PNG)

39. Membuat list daftar alamat otomatis diperbarui setelah dialog penambahan data ditampilkan dan pengguna menyimpan input data dengan memperbarui file **app.component.ts** menjadi seperti gambar dibawah ini: <br> ![50](https://user-images.githubusercontent.com/62321779/79071605-daa8e900-7d06-11ea-9d8d-37eaff7e85f0.PNG) Pada proses ini sempat terjadi kendala karena salah penulisan fungsi pada **api.service.ts** <br> ![51](https://user-images.githubusercontent.com/62321779/79071629-f9a77b00-7d06-11ea-8867-069d451af561.PNG)

40. Menampilkan detail data yang tersimpan pada database dengan memodifikasi **app.component.html** menjadi seperti gambar dibawah ini <br> ![52](https://user-images.githubusercontent.com/62321779/79071818-ed6fed80-7d07-11ea-8260-163f6b65cddb.PNG) `Pada poin ini mungkin terjadi kesalahan karena belum terdapat fungsi "editAlamat(item)" pada api service` <br> Perintah "detailAlamat(item)" merupakan parameter obejek yang terdapat data-data alamat didalamnya.

41. Memodifikasi file **app.component.ts** seperti gambar dibawah ini <br> ![53](https://user-images.githubusercontent.com/62321779/79071821-f1037480-7d07-11ea-8f39-f0d4382737c8.PNG) `Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.` <br> Selanjutnya adalah memodifikasi file **detail-alamat.component.ts** seperti gambar berikut <br> ![54](https://user-images.githubusercontent.com/62321779/79071826-f496fb80-7d07-11ea-9133-b4e6603839fc.PNG)

42. Modifikasi file **detail-alamat.component.thml** seperti gambar berikut <br> ![55](https://user-images.githubusercontent.com/62321779/79071830-f82a8280-7d07-11ea-98e8-87b9a76b4175.PNG) Untuk menampilkan data item yang diperoleh dari list data.

43. Memperbarui data dengan langkah yang sama seperti sebelumnya. Pertama modifikasi file **tambah-alamat.component.ts** untuk menampilkan dialog formulir seperti gambar berikut <br> ![58](https://user-images.githubusercontent.com/62321779/79072191-db8f4a00-7d09-11ea-878e-10c371515f86.PNG)

44. Modifikasi file **tambah-alamat.component.ts** sepeti gambar berikut <br> ![59](https://user-images.githubusercontent.com/62321779/79072192-dd590d80-7d09-11ea-9334-95bd3e21dc16.PNG) Selanjutnya kembali ke file **app.component.ts** dan modifikasi kode untuk fungsi `buatAlamat()` agar fungsi `simpan(data)` memiliki fungsi menambahkan data baru atau memperbarui data yang sudah ada. Seperti gambar dibawah ini: <br> ![60](https://user-images.githubusercontent.com/62321779/79072194-dfbb6780-7d09-11ea-9f88-52aff164db9a.PNG)

45. Menambahkan fungsi ubah pada file **api.service.ts** seperti gambar berikut <br> ![61](https://user-images.githubusercontent.com/62321779/79072350-d088e980-7d0a-11ea-83bc-a89fe613c20f.PNG)

46. Membuat fungsi hapus data dengan menambahkan kode pada **app.component.ts** seperti gambar berikut ![62](https://user-images.githubusercontent.com/62321779/79072352-d41c7080-7d0a-11ea-94d7-7102d2b63de2.PNG) Sempat terjadi kesalahan program pada poin ini karena kesalahan dalam pengetikan parameter id

47. Menambahkan fungsi hapus pada file **api.service.ts** seperti gambar berikut <br> ![63](https://user-images.githubusercontent.com/62321779/79072357-d67eca80-7d0a-11ea-88d9-8003edfa6fbf.PNG) <br> Langkah berikutnya adalah memodifikasi perintah hapus pada tombol yang dilengkapi dengan parameter id data seperti gambar dibawah ini <br> ![64](https://user-images.githubusercontent.com/62321779/79072360-d979bb00-7d0a-11ea-837d-5298d65a5857.PNG)

48. Berikut adalah contoh running program Angular <br> Tambah Alamat Baru <br> ![65](https://user-images.githubusercontent.com/62321779/79072665-6a04cb00-7d0c-11ea-959f-30bf68e8aaf3.PNG) <br> ![66](https://user-images.githubusercontent.com/62321779/79072666-6b35f800-7d0c-11ea-9d05-3692813a0e75.PNG) <br> Edit Data <br> ![67](https://user-images.githubusercontent.com/62321779/79072667-6c672500-7d0c-11ea-8eaf-167258650d23.PNG)

### Mendistribusikan Aplikasi ke Website
49. Jalankan perintah `ng build --base-href ,/` pada command line <br> ![68](https://user-images.githubusercontent.com/62321779/79072801-32e2e980-7d0d-11ea-8979-eba41b39e197.PNG) <br> perintah tersebut akan menghasilkan folder **dist** pada project angular.<br> ![69](https://user-images.githubusercontent.com/62321779/79072804-370f0700-7d0d-11ea-89a3-a825a2b6f620.PNG) 

50. Pindahkan isi folder **dist** ke folder **htdocs** pada XAMPP, pastikan bahwa nama folder tersebut adalah **buku-alamat** seperti gambar dibawah ini: <br> ![image](https://user-images.githubusercontent.com/62321779/79072846-81908380-7d0d-11ea-8722-d222475ffe1b.png)


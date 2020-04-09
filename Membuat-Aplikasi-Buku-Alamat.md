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
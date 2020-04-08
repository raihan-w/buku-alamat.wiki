Welcome to the buku-alamat wiki!
### Persiapan
1. Pembuatan projek baru Angular menggunakan command line (cmd) NodeJs dengan menuliskan perintah berikut : <br>
**ng new buku-alamat** <br>
Perintah tersebut akan menampilkan output **Would you like to add Angular routing? (y/N)**, ketikkan **y** untuk memproses Angular Routing untuk mengatur navigasi halaman. <br> Selanjutnya akan muncul pertanyaan **Which stylesheet format would you like to use?**, pilihlah **CSS** untuk sebagai pengaturan style desain menggunakan CSS. <br>
Proses pembuatan proyek baru seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78749822-2e2ed600-7999-11ea-971a-9bcb1dad5cb2.PNG

2. Memasang Template,template yang akan digunakan adalah Material Desain sebagai framework UI yang dibangun oleh Google. Untuk mengintegrasikan MD ke dalam project Angular dengan mengetikan perintah berikut : <br>
**ng add @angular/material** <br>
Perintah tersebut kan memunculkan pertanyaan **Choose a prebuilt theme name, or "custom" for a custom theme:**. Pilih tema yang akan digunakan sesuai dengan keinginan. <br>
Proses pengintegrasian MD akan seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78753541-2292dd80-79a0-11ea-8771-1aa868597978.PNG

3. Menerapkan template dalam aplikasi, untuk memasukan modul komponen Material Desain kedalam modul **app.module.ts** import module material kedalam file tersebut seperti kode program dibawah ini : <br>
https://user-images.githubusercontent.com/62321779/78753780-9e8d2580-79a0-11ea-82e5-f520bfb571f0.PNG

### Membuat Desain UI
4. Memasukan komponen desain pada **app.component.html**, menambahkan modul Toolbar yang sudah dimasukan pada tahap sebelumnya dengan menghapus semua isi yang ada pada file tersebut dan menggantinya dengan komponen toolbar seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78754125-2a06b680-79a1-11ea-8c56-a9adc039c20f.PNG <br>
Kode progrm diatas akan menghasilkan toolbar yang terdapat tombol Tambah Alamat, Card Daftar Alamat.

5. Menambahkan CSS pada **app.component.css** dengan kode berikut : <br>
https://user-images.githubusercontent.com/62321779/78755377-3ab82c00-79a3-11ea-909b-02ce42160cd0.PNG

6. Membuat List Menu, list menu digunakan untuk menampilkan daftar menu dalam tampilan pop up. Daftar menu yang akan ditambahkan adalah tampilan DETAIL, EDIT, DELETE. untuk menambahkan list menu tersebut tambahkan komponen berikut pada **app.module.ts** <br>
https://user-images.githubusercontent.com/62321779/78755728-d5186f80-79a3-11ea-918f-3fb46421fe3b.PNG <br>
Pada **app.component.html** <br>
https://user-images.githubusercontent.com/62321779/78755875-19a40b00-79a4-11ea-9b77-88e5ea1213fb.PNG

7. Dialog penambahan alamat, aplikasi ini menggunakan MatDialog untuk menambahkan data baru, form mepambahan data baru akan ditampilkan secara pop up. Untuk menambahkan dialog tersebut tambahkan modul **MatDialog**, **MatFormField**, **MatInput** pada **app.module.ts** seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78756355-dbf3b200-79a4-11ea-848c-9f63d0e14854.PNG

8. Menambahkan Component baru untuk desain dialog, untuk menambahkan component baru ketikkan perintah **ng generate component tambah-alamat** pada terminal/command line NodeJs. Perintah tersebut akan seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78756760-87046b80-79a5-11ea-9fa0-91d731a741fd.PNG

9. Pada saat component baru dibuat, sistem akan secara otomatis akan menambahkan kode baru pada **app.module.ts** seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78756963-e498b800-79a5-11ea-8efd-eaa7bed06f25.PNG

10. Karena komponen tersebut akan ditampilkan sebagai dialog maka kita perlu untuk menambahkan komponen tersebut pada atribut **entryComponent** yang ada pada **app.module.ts** seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78757330-88826380-79a6-11ea-9412-403c9fedc20e.png

11. Membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah--alamat.component.html** dengan menambahkan kode program seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78757531-d8612a80-79a6-11ea-8b36-ae05aedc7ae1.PNG

12. Menambahkan perintah untuk menampilkan dialog dengan menambahkan kde program pada file **app.component.ts** dengan kode program sebagai berikut : <br>
https://user-images.githubusercontent.com/62321779/78757834-4f96be80-79a7-11ea-9590-95af82ff0fbb.png

13. Menambahkan trigger pada tombol Tambah Alamat yang berada pada toolbar dengan menambahkan fungsi **tambahAlamat()** dengan kode program seperti gambar berikut : <br>
https://user-images.githubusercontent.com/62321779/78758037-ac927480-79a7-11ea-8c39-7ed0ee504b49.PNG


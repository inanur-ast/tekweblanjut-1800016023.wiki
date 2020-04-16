### MEMASANG ANGULAR
1. Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs j dan tulislah perintah berikut: 
   **ng new buku-alamat**. kemudian akan ada pilihan ketik y lalu saat muncul pertanyaan _Which stylesheet format would you like to use?_. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. Perintah ng new buku-alamat akan menghasilkan folder baru bernama buku-alamat. 
2. kemudian masuk pada folder buku-alamat dengan perintah _cd buku-alamat_. setelah itu ketikan perintah **ng serve** digunakan untuk membuka browser localhost:4200

### MEMASANG TEMPLATE
1. Ketikkan perintah **ng add @angular/material** pada cmd node.js, pastikan posisi cmd masuk pada folder buku-alamat.MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi. disini saya memilih template_**_ pink/purple/grey_**_. kemudian klik template yang dipilih lalu tunggu prosesnya.
  **Menerapkan Template dalam Aplikasi**
1. Buka file app.module.ts dan import modul material desain 
 **import{MatToolbarModule} from '@angular/material/toolbar';** //tambahan baru 
dan

![1](https://user-images.githubusercontent.com/62318055/78798479-3e6ba300-79e3-11ea-8c17-a083d0cc432a.PNG)

2. Kemudian, memasukkan komponen desain pada app.component.html

![2](https://user-images.githubusercontent.com/62318055/78799099-ee411080-79e3-11ea-9207-2a771b1a82c7.PNG)

**MEMBUAT DESAIN UI **
### MEMBUAT TOOLBAR
1. Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![3](https://user-images.githubusercontent.com/62318055/78799990-18470280-79e5-11ea-8884-82d39cfe45b0.PNG)

2. Tambahkan modul komponen Button pada app.module.ts
**import{MatButtonModule} from '@angular/material/button';**
dan pada bagian import bawah tambahkan **MatButtonModule,**
3. Tambahkan button pada app.component.html didalam Toolbar
**<mat-toolbar color="primary">**
**<span>**
**Aplikasi Buku Alamat**
**</span>**
**<span class="spacer"></span>**
**<button mat-button>Tambah Alamat</button>**
**</mat-toolbar>**

### MEMBUAT CARD DAFTAR ALAMAT
1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![4](https://user-images.githubusercontent.com/62318055/78800821-19c4fa80-79e6-11ea-8d81-2ca11c0bddfd.PNG)

![5](https://user-images.githubusercontent.com/62318055/78800888-32351500-79e6-11ea-8fe7-de6e136ddc1c.PNG)

2. Kemudian pada app.component.html pada matListAvatar mengarah pada folder src/assets maka, masukkan gambar pada src/assets dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
3. lalu, tambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

### MEMBUAT LIST MENU
untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. 
1. buka app.module.ts kemudian tambahkan 
**import{MatMenuModule} from '@angular/material/menu';**
dan juga import bawah tambahkan **MatMenuModule,**
2. Pada app.component.html tambahkan 

![6](https://user-images.githubusercontent.com/62318055/78802770-64477680-79e8-11ea-96f5-8b5111ef0169.PNG)

### DIALOG PENAMBAHAN ALAMAT
1. Membahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts , seperti sebelumnya.
2. kemudian membuat desain dialog baru melalui CMD, ketikkan perintah **ng generate component tambah-alamat**. lalu Perintah tersebut akan membuat beberapa file secara otomatis dapat di cek di src/app dan sistem Angular juga menambahkan kode baru pada app.module.ts
3. selanjutnya tambahkan pada atribut EntryComponents yang ada pada app.module.ts.

![7](https://user-images.githubusercontent.com/62318055/78803989-d66c8b00-79e9-11ea-90e7-46c1735ac9a7.PNG)

4. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html 
untuk membuat data dengan kode seperti dibawah ini yaitu Nama, alamat, kota, provinsi, kodepos, nomer hp, dan email 

![8](https://user-images.githubusercontent.com/62318055/78804632-96f26e80-79ea-11ea-81fd-17932ab1e98a.PNG)

5. perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts

![9](https://user-images.githubusercontent.com/62318055/78804979-0a947b80-79eb-11ea-887d-742820da8ae3.PNG)

6. kemudian tambahkan perintah** (click)="tambahAlamat()"** pada file app.component.html.

sehingga dialog penambahan alamat jika dicek hasilnya seperti dibawah ini.

![hasil1](https://user-images.githubusercontent.com/62318055/78805264-665f0480-79eb-11ea-97b2-d009460d88ae.PNG)

### DIALOG DETAIL ALAMAT
1. Ketikan perintah **ng generate component detail-alamat** , Perintah tersebut akan membuat beberapa file secara otomatis dapat di cek di src/app dan sistem Angular juga menambahkan kode baru pada app.module.ts
2. Tambahkan kode HTML pada detail-alamat-component.html 

![10](https://user-images.githubusercontent.com/62318055/78806053-66abcf80-79ec-11ea-98be-41f6d4464f39.PNG)

3. kemudian tambahkan komponen **DetailAlamatComponent** pada **EntryComponents** dalam file app.module.ts. 
4. selanjutnya, tambahkan detailAtlamat() pada file app.component.ts dan buat juga fungsi untuk membuka dialog.

![11](https://user-images.githubusercontent.com/62318055/78806899-87c0f000-79ed-11ea-9e77-f1fc885fa729.PNG)

5. kemudian panggil fungsi detaiAlamat() melalui tombol DETAIL pada list menu yang berada di app.component.html

sehingga dialog Detail Alamat jika dicek hasilnya seperti dibawah ini.

![12](https://user-images.githubusercontent.com/62318055/78807305-103f9080-79ee-11ea-9ac5-5b5e8d4625fd.PNG)

### DIALOG KONFIRMASI HAPUS
1. Ketikan perintah **ng g c dialog-konfirmasi**.
2. Kemudian, tambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file app.module.ts. Lalu, Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![13](https://user-images.githubusercontent.com/62318055/78808684-061e9180-79f0-11ea-8e8b-37c0345bc1e8.PNG)

3. Selanjutnya, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![14](https://user-images.githubusercontent.com/62318055/78809028-81804300-79f0-11ea-8357-2aa7295fa626.PNG)

4. Lalu, tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. result true tersebut berarti pengguna menyetujui untuk menghapus datanya tanpa disengaja.

![16](https://user-images.githubusercontent.com/62318055/78809465-28fd7580-79f1-11ea-82d5-f81a6a6e6301.PNG)

kemudian cek hasilnya pada browser (ctr+shift+i) untuk masuk pada console, jika ada keterangan **Menghapus data** maka sudah berhasil. Jika dicek hasilnya seperti dibawah ini.

![17](https://user-images.githubusercontent.com/62318055/78810189-39622000-79f2-11ea-9c8c-10f37759e367.PNG)


![18](https://user-images.githubusercontent.com/62318055/78810179-36672f80-79f2-11ea-8226-a02d24eb9fb7.PNG)
waktu ingin menampilkan menghapus data diconsole ada kesalahan, keterangan menghapus data diconsole tidak muncul karena pada bagian app.component.html pada bagian **delete** tidak ada dialog konfirmasiHapus() sehingga  perlu ditambahkan. 
**<button mat-menu-item (click)="konfirmasiHapus()">Delete</button>**

### MEMBUAT API DENGAN MENGGUNAKAN CODEIGNITER
1. Instalasi Code Igniter dengan download pada repositori github "https://github.com/faridsurya/restapi_codeigniter3" kemudain, Extract folder tersebut. Pastikan isi folder sesuai dengan di materinya.
 
![19](https://user-images.githubusercontent.com/62318055/78901041-f1023b00-7aa1-11ea-9df3-f10350f28341.PNG)

2. pindahkan isi dari folder tersebut ke folder xampp/htdocs dan ubah namanya menjadi rest-api.

3. Kemudian, **MENGATUR KONEKSI HTTP**, aplikasi Angular agar terhubung dengan API Codeigniter. Langkah pertama dengan memasang modul HTTP pada app.module.ts dengan meng **'import HTTPCLIENTMODULE'**.
4. Setelah itu membuat api service dengan ketikkan perintah pada cmd node.js **"ng g service api"** perintah tersebut akan menghasilkan 2 file. Buka api.service.ts kemudian buat kode seperti dibawah ini.

![20](https://user-images.githubusercontent.com/62318055/78902119-87832c00-7aa3-11ea-8f2d-26bb20190aea.PNG)

5. Selanjutnya, memanggil data pada server melalui komponen app.component.ts dengan menambahkan kode Import ApiService dan tambahkan kode berikut.

  ![21](https://user-images.githubusercontent.com/62318055/78902720-5ce5a300-7aa4-11ea-87df-7a3cc30911af.PNG)

6. Jalankan aplikasi angular, lalu cek pada console browser "ctrl+shift+i" jika pada status ada keterangan "Ok" berarti sudah berhasil. 
sebelumnya saya ada masalah karena pada saat check ada keterangan failed to reponse "http://localhost/rest-api/index.php/api/status." karena belum menghidupkan apache pada xampp.

![22](https://user-images.githubusercontent.com/62318055/78903322-278d8500-7aa5-11ea-9b7e-09b3c67b815c.PNG)

### MENAMPILKAN DATA SERVER
1. Buka aplikasi phpmyadmin pada browser dengan alamat web **localhost/phpmyadmin**. 
2. Kemudian, buatlah database baru dengan nama buku_alamat  jika sudah lalu buat table **alamat** dan isikan datanya.

![23](https://user-images.githubusercontent.com/62318055/78903921-024d4680-7aa6-11ea-9870-5ff206d289ce.PNG)

3. Setelah itu, masukkan data pada table dengan perintah 
**INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');**

![24](https://user-images.githubusercontent.com/62318055/78904453-bea70c80-7aa6-11ea-9811-4f2be625827a.PNG)
![25](https://user-images.githubusercontent.com/62318055/78904459-c070d000-7aa6-11ea-9dd1-c816b320c40c.PNG)

4. Melakukan pengaturan koneksi database pada Codeigniter dengan membuka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah di buat.

![26](https://user-images.githubusercontent.com/62318055/78904998-8d7b0c00-7aa7-11ea-98bb-3ba793835fae.PNG)

5. Selanjutnya, **menampilkan data pada aplikasi angular**  langkah pertama dengan mengupdate file api.service.ts seperti dibawah ini.

![27](https://user-images.githubusercontent.com/62318055/78905804-bb148500-7aa8-11ea-93dd-2da2964554ba.PNG)

dan update juga pada file app.component.ts

![28](https://user-images.githubusercontent.com/62318055/78906447-8ce37500-7aa9-11ea-8059-2e3ad52d89e9.PNG)

6. Jalankan aplikasi angular, lalu cek pada console browser "ctrl+shift+i". 
saat menjalankan ini terdapat error karena seharusnya **insert into alamat** tapi malah **insert into table alamat** (nama table berbeda saat insert into pada sql nya). jika sudah berhasil maka hasilnya seperti ini.

![29](https://user-images.githubusercontent.com/62318055/78907014-4fcbb280-7aaa-11ea-8460-a1aabc868ff7.PNG)

7. Lalu, update file app.component.html

![30](https://user-images.githubusercontent.com/62318055/78907481-f57f2180-7aaa-11ea-9354-0e8ac31dec77.PNG)

8. Selanjutnya, saya mencoba menambahkan data baru pada database di phpmyadmin dengan nama "Ina Nur Astuti".

![61](https://user-images.githubusercontent.com/62318055/79406516-88dfb780-7fc1-11ea-99a9-c31406af5c92.PNG)

9. Sehingga secara otomatis database yang telah dibuat di phpmyadmin akan tampil pada list Daftar Alamat, jika kita membuat 2(dua) database maka juga akan muncul 2(dua) data di daftar alamat tersebut. Pada tampilan dibawah ini terdapat 2 (dua) data karena saya membuat 2 database yaitu Hasanudin dan Ina Nur Astuti.

![31](https://user-images.githubusercontent.com/62318055/78907824-6b838880-7aab-11ea-8a5a-c2efe2ecf5d3.PNG)

### MENAMBAHKAN DATA BARU
1. Pertama, membuka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini.

![32](https://user-images.githubusercontent.com/62318055/79043607-5c771480-7c2a-11ea-9587-6f4f42df17fd.PNG)

2. Kemudian, membuka file tambah-alamat.component.ts dan tambahkan kode dibawah ini.

![33](https://user-images.githubusercontent.com/62318055/79043681-d5766c00-7c2a-11ea-92ea-9d54d9c4970b.PNG)

3. Setelah itu, membuka file tambah-alamat.component.html dan tambahkan kode pada **<input matInput  [(ngModel)]="data.nama">** data.nama,alamat,nomer hp,kota,provinsi,kodepos,email. Tetapi, dalam penulisan tersebut harus disamakan dengan yang kita buat di php juga agar tidak ada error.

![34](https://user-images.githubusercontent.com/62318055/79045897-d95cbb00-7c37-11ea-9027-ffdec68c668b.PNG)

4. Selanjutnya, tambahkan modul Form pada app.module.ts dan tambahkan kode berikut ini.

![35](https://user-images.githubusercontent.com/62318055/79045973-30629000-7c38-11ea-8137-aceb003db5d6.PNG)

5. **Membuat List Daftar Alamat Otomatis**, Setelah memperbaharui kode diatas dan mencoba untuk tambah alamat pada web saat disimpan  data baru tersebut belum masuk ke daftar alamat. Maka Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan perbaharui kode tersebut.

![36](https://user-images.githubusercontent.com/62318055/79046095-eaf29280-7c38-11ea-969f-0e57eda966dd.PNG)

hasilnya browser akan refresh dengan otomatis dan data yang telah dibuat akan muncul sebelumya hanya ada 2 data kemudian saya menambahkan data baru dengan nama "Novika", kota "Gunungkidul", dsb. Setelah klik simpan maka data yang baru akan ditambahkan di list** Daftar Alamat**, sehingga hasilnya seperti dibawah ini.

![37](https://user-images.githubusercontent.com/62318055/79046584-1034d000-7c3c-11ea-8918-d590a66f244a.PNG)

### MENAMPILKAN DATA
   Tahap ini akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya sudah membuat dialog untuk menampilkan data. Kemudian ditahap ini kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya.

1. Tahap pertama, modifikasi kode pada tombol yang membuka dialog detail data pada file app.component.html. Dalam tanda kurung ditambahkan (item).Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

![38](https://user-images.githubusercontent.com/62318055/79069836-8fd5a400-7cfb-11ea-9e14-ddfed15a79c1.PNG)

2. Kemudian, modifikasi kode DetailAlamat() pada file app.component.ts. 

 ![39](https://user-images.githubusercontent.com/62318055/79069915-1ee2bc00-7cfc-11ea-9539-8fe921004f0d.PNG)

3. Setelah itu, modifikasi kode pada file detail-alamat.component.ts.

![40](https://user-images.githubusercontent.com/62318055/79070018-e0013600-7cfc-11ea-9776-fdc83c7ab337.PNG)

Object **data : any ** merupakan variabel yang dapat dibaca pada komponen HTML.
4. Selanjutnya, modifikasi kode pada file detail-alamat.component.html yang sebelumnya adalah isian data berupa nama ,kota ,provinsi,dsb langsung kita isikan identisan didalamnya dan sekarang akan dimmodifikasi dengan menggunakan variabel cth : {{data.nama}}. {{data.nama}} tersebut akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

![41](https://user-images.githubusercontent.com/62318055/79070116-b85e9d80-7cfd-11ea-8ff0-aaa17c9dc60c.PNG)

### MEMPERBARUI DATA
    Pada bagian ini hampir sama dengan penambahan data, perbedaanya bagian ini memiliki dua fungsi yaitu menambahkan data baru apabila data belum ada di list datfar alamat atau memperbarui data yang sudah ada /data sebelumnya.
1. memodifikasi kode pada file app.component.html, pada bagian editAlamat tambahkan parameter **(editAlamat(item))** yang digunakan untuk membuka  dialog tombol **edit data**.

![42](https://user-images.githubusercontent.com/62318055/79118919-52375080-7db9-11ea-9e1f-967a3254a82e.PNG)

2. Kemudian, modifikasi kode pada file app.component.ts. Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir.

![43](https://user-images.githubusercontent.com/62318055/79119447-96772080-7dba-11ea-96dc-e7c5dce94daf.PNG)

3. Setelah itu, modifikasi kode pada file tambah-alamat.component.ts menjadi seperti di bawah ini:

![44](https://user-images.githubusercontent.com/62318055/79119829-785df000-7dbb-11ea-851e-e61fa92e417e.PNG)

Kondisional **if(data.id == undefined)** pada fungsi** simpan(data)** adalah untuk membedakan fungsi tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir baru, jika memiliki id maka hanya akan memperbarui data tersebut jika ingin diubah. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.

4. modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yang sudah dijelaskan diatas tadi. 

![45](https://user-images.githubusercontent.com/62318055/79120242-a7289600-7dbc-11ea-9912-abac2812d342.PNG)

6. Hasil dari fungsi tersebut seperti dibawah ini.
Tampilan Edit data sebelum diubah.

![46](https://user-images.githubusercontent.com/62318055/79120614-83198480-7dbd-11ea-9b21-ef92de38c9e5.PNG)

Sebelumnya pada data diatas bagian kodepos adalah 55872 akan diubah/edit menjadi 55874 kemudian, disimpan dan klik edit lagi maka akan berubah menjadi seperti dibawah ini kodepos berubah menjadi 55874.

![47](https://user-images.githubusercontent.com/62318055/79120618-857bde80-7dbd-11ea-8fd4-02a7deebd69e.PNG)

6. Sebelumnya terjadi kesalahan pada bagian ini karena pada file **api.service.ts** belum tambahkan fungsi **ubah data**. Jadi tambahkan dahulu fungsi ubah data sekalian juga fungsi untuk hapus yang dapat digunakan pada tahap selanjutnya yaitu **Menghapus Data** seperti dibawah ini.

![50](https://user-images.githubusercontent.com/62318055/79122767-c1fe0900-7dc2-11ea-872b-822a02328629.PNG)

dan pastikan dalam penulisan parameter pada file app.component.ts dan api.service.ts tersebut sama.

### MENGHAPUS DATA
1. Untuk menambahkan fungsi penghapusan data, pertama modifikasi kode pada file app.component.ts.

![48](https://user-images.githubusercontent.com/62318055/79121926-a7c32b80-7dc0-11ea-93cd-cb120ccf717c.PNG)

2. kemudian, pada file app.component.ts, lalu kode pada dialog konfirmasiHapus(item.id) sesuaikan dengan penulisan di app.component.ts dan juga pada api.service pastikan dalam penulisan parameter tersebut sama.

![49](https://user-images.githubusercontent.com/62318055/79121932-aabe1c00-7dc0-11ea-8d4a-7ac22f09b3f2.PNG)

### MENDISTRIBUSIKAN KE WEB
1. Tahap terakhir yaitu mendistribusikan project buku-alamat yang telah dibuat tersebut ke web. Dengan cara masuk ke cmd kemudian ketikkan perintah **ng build --base-href ./** dan tunggu sampai selesai.

![51](https://user-images.githubusercontent.com/62318055/79124089-c8da4b00-7dc5-11ea-989f-36d2ff614414.PNG)

  Perintah tersebut akan menciptakan folder dist pada proyek Angular dan didalamnya berisi beberapa file. 
2. Kemudian, pindahkan isi folder tersebut pada folder htdocs pada Xampp lalu, berikan nama folder pada htdocs tersebut adalah buku-alamat. 

![52](https://user-images.githubusercontent.com/62318055/79124096-cd066880-7dc5-11ea-8763-68c4d77b0aa6.PNG)

3. Setelah itu, akses melalui browser dengan alamat localhost/buku-alamat jika berhasil maka tampilan seperti dibawah ini dan ini adalah aplikasi angularnya yang telah disitribusikan ke web.

![53](https://user-images.githubusercontent.com/62318055/79124101-ced02c00-7dc5-11ea-8cc6-43f63bff8226.PNG)

### Cara Upload Project buku-alamat ke github
1. Buka file project buku-alamat tersebut, kemudian klik kanan pilih **gitbash here**.
2. kemudian akan muncul tampilan dari cmd gitbash, ketikan perintah berikut :
- git init

![55](https://user-images.githubusercontent.com/62318055/79125391-4d2dcd80-7dc8-11ea-988d-cbf32b171116.PNG)

- git add .

![54](https://user-images.githubusercontent.com/62318055/79125360-443cfc00-7dc8-11ea-81cb-71383f05914b.PNG)

- git status

![56](https://user-images.githubusercontent.com/62318055/79125387-4c953700-7dc8-11ea-8fd9-9c3ae85e1469.PNG)
- git commit -m "bukualamat"

![57](https://user-images.githubusercontent.com/62318055/79125858-0b515700-7dc9-11ea-924a-fab1190b2b08.PNG)
- git remote add origin https://github.com/inanur-ast/tekweblanjut-1800016023.git

![58](https://user-images.githubusercontent.com/62318055/79125891-173d1900-7dc9-11ea-95ea-d4b03c14d6ad.PNG)
- git push -u origin master

![59](https://user-images.githubusercontent.com/62318055/79125897-199f7300-7dc9-11ea-9771-b843b9b27302.PNG)

jika ada keterangan "done" pada langkah ini maka project buku-alamat tersebut sudah ke push digithub dan untuk memastikan apakah sudah ke push atau belum dapat diperiksa pada alamat github kita.
- Buka alamat github kemudian klik src - app.

![60](https://user-images.githubusercontent.com/62318055/79126690-9c74fd80-7dca-11ea-9711-1b2adfbb0ae2.PNG)
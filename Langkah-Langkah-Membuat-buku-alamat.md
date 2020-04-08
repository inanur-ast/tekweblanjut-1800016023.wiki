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
**1. MEMBUAT TOOLBAR**
1. Tambahkan CSS pada file app.component.css dengan kode berikut ini:

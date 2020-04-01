 Pada pertemuan kali ini kita akan membahas Navigasi Pada Angular  tentu kita sudah harus menginstall angular

pada pertemua kedua dan ketiga kita telah sampai pada peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut

pertama tampilan sekarang adalah seperti berikut dan kita akan memberi navigasi pada 3 praktikum saja sebagai contoh 
![12](https://user-images.githubusercontent.com/62327341/78151871-41a2e400-7463-11ea-888b-334ca0c7fcdc.png)
selanjutnya kita akan membuka gitbash pada folder repository kita seperti berikut
kemudian ketikan ng generate componen pages/pratikum1 ng generate componen pages/pratikum2 ng generate componen pages/pratikum3 karna kita akan melakukan navigasi pada 3 path seperti berikut
![13](https://user-images.githubusercontent.com/62327341/78152211-b24a0080-7463-11ea-98de-7acf59f46814.png)
kemudian kita buka file app.component.ts pada penyimpanan C:\Users\nitro\tekweb2\src\app tergantung penyimpanan kita masing-masing dan kita copy > 
import { Pratikum1Component } from './pages/pratikum1/pratikum1.component'; 
import { Pratikum2Component } from './pages/pratikum2/pratikum2.component'; 
import { Pratikum3Component } from './pages/pratikum3/pratikum3.component'; 
dan kita pindahkan ke app.routing.module.ts setelah itu kemudian kita buat path baru praktikum1 , praktikum2 , praktikum3 
seperti gambari di bawah ini :
![14](https://user-images.githubusercontent.com/62327341/78152741-6ba8d600-7464-11ea-9b26-3965d2fe4498.png)
selanjutnya pada file component html kita tadi kita tambahkan link

agar bisa dipanggil, dan jangan lupa pada bagian bawah kita ketik (router-outlet)(/router-outlet) agar semua navigasi bisa tersinkron seperti gambar berikut

![15](https://user-images.githubusercontent.com/62327341/78153012-ce9a6d00-7464-11ea-86bb-05b0a4723f02.png)
sebagai contoh kita klik pratikum 1  dari hasil link yang bisa di panggil tadi 
![12](https://user-images.githubusercontent.com/62327341/78151871-41a2e400-7463-11ea-888b-334ca0c7fcdc.png)
setelah kita klik link praktikum 1 maka hasilnya seperti ini
![16](https://user-images.githubusercontent.com/62327341/78153339-276a0580-7465-11ea-97fe-917ee78fefd0.png)
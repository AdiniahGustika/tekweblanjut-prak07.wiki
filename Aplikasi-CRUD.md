Pada praktikum sebelumnya, kita sudah membuat form-login dengan CodeIgniter 4. Maka pada praltikum kali ini, kita akan menggunakan folder project pada praktikum sebelumnya.
1.	Membuat file baru dengan nama User_crud.php pada App\Controllers.
 
2.	Membuat file baru dengan nama User_model.php pada App\Models.
 
3.	Membuat file baru dengan nama User_view.php pada App\Views. 
 
4.	Pada file User_model.php, ketikkan code seperti pada gambar dibawah ini.
 
5.	Pada file User_crud.php, ketikkan code seperti pada gambar dibawah ini. (‘/user_view’) pada public function index  merupakan file yang terdapat dalam folder views yang akan ditampilkan.
 
6.	Lalu, pada file User_view.php , ketikkan code seperti pada gambar dibawah ini.
 
7.	Selanjutnya, pada tampilan menu form login, agar setelah diklik pada bagian login lalu bisa masuk ke dalam tampilan menu CRUD, maka cek bagian login.php dan cari code dibawah ini.
 
8.	Lalu, ketikkan http://localhost/form-login/public/. Link tersebut akan masuk kedalam menu form login.
 
9.	Selanjutnya, masukkan email dan password lalu klik login. Maka otomatis akan masuk pada tampian halaman CRUD.
 
10.	Langkah terakhir adalah mengecek apakah fungsi Add New, Edit dan Delete bisa digunakan.

* Mencoba menu Add New(Tambah User Baru)
 
* Pada gambar diatas, jika diklik save, maka user akan terdaftar pada menu. Bisa dilihat pada gambar dibawah ini.
 
* Mencoba menu Edit.
 
* Bisa dilihat pada gambar diatas, disini yang akan diedit adalah passwordnya. Password diatas kita ubah menjadi 12345678. Jika diklik Update, maka password user tersebut akan berubah. bisa dilihat pada gambar dibawah ini.
 
* Menu Delete
 
* Pada gambar diatas, jika klik yes berarti user akan terhapus. Bisa dilihat pada gambar dibawah ini, userID adam sudah tidak ada lagi pada menu CRUD.
 


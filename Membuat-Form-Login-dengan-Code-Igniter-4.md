![ci4](https://user-images.githubusercontent.com/62320758/87054965-f05a7b80-c22d-11ea-9a6e-9a413d701574.png)


## **Pengenalan code igniter**

   Codeigniter merupakan framework PHP untuk membangun aplikasi berbasis web.

   Codeigniter sendiri memberikan 3 pilihan. yaitu: Codeigniter 2, Codeigniter 3, dan Codeigniter 4.

## **Installasi Code Igniter 4**

a. Code Igniter dapat diunduh di web resmi code igniter https://codeigniter.com/download atau dapat diunduh di 
   https://codeigniter.com/user_guide/installation/index.html

b. Ekstrak hasil download, letakan file di xampp htdocs.
   ![CI](https://user-images.githubusercontent.com/62320758/87056542-fcdfd380-c22f-11ea-9916-ddf6e8c13e08.PNG)

c. Untuk mengecek hasil installasi menggunakan browser dan buka alamat http://localhost:8080

   ![localhost](https://user-images.githubusercontent.com/62320758/87056826-5a742000-c230-11ea-8d16-7c0d57f39383.PNG)

   ![welcome to codeigniter 4](https://user-images.githubusercontent.com/62320758/87057250-d53d3b00-c230-11ea-85df-3ce06f11cf7e.PNG)

**### Langkah-langkah membuat form login**
1. Buat tabel database nya terlebih dahulu dengan menggunakan php myadmin atau sqlyog. Pada browser ketikan alamat http://localhost/phpmyadmin/.	 
   Isi datanya untuk dijadikan sampel pengguna 

   ![make a database](https://user-images.githubusercontent.com/62320758/87057564-3bc25900-c231-11ea-8653-39392d839b39.PNG)

2. Buka folder Code Igniter  di code editor, kali ini saya menggunakan Visual Code. Buka folder Config buka file Database.php lalu hubungkan dengan 
   database yang telah kita buat di phpMyAdmin. Setting hostname, user, dan nama databasenya nya seperti berikut. Nama database menyesuaikan nama 
   database yang akan kita hubungkan.

   ![database](https://user-images.githubusercontent.com/62320758/87058276-14b85700-c232-11ea-9a70-b7882014357a.PNG)

3. Buka Folder Models, lalu klik kanan -> New File. Buat model user dalam folder Models dan beri nama M_user

   ![m_user](https://user-images.githubusercontent.com/62320758/87058997-f7d05380-c232-11ea-8e39-1fe0b1dde85e.PNG)

4. Copy template dari folder Controller -> Home.php lalu paste di file M_user. Lalu lengkapi kodenya seperti berikut

   ![muser](https://user-images.githubusercontent.com/62320758/87060967-57c7f980-c235-11ea-8c47-3b01aa329835.PNG)
  
5. Lalu buat new file user_form.php dalam folder Views. user_form berisi kode html yang menampilkan form ketika user akan melakukan login. Untuk form 
   saya menggunakan bootstrap, copy kode dan paste di user_form dan buat fungsinya seperti berikut

   ![copas form nya](https://user-images.githubusercontent.com/62320758/87061583-20a61800-c236-11ea-95c6-f75a8f62464b.PNG)

6. Tambahkan method POST pada user_formnya

   ![formssssss](https://user-images.githubusercontent.com/62320758/87061743-59de8800-c236-11ea-9861-89ad64847055.PNG)

7. Buat Controller Login.php

   ![loginnnnn](https://user-images.githubusercontent.com/62320758/87062011-b17cf380-c236-11ea-9467-65e37252945e.PNG)

8. Buat tampilan setelah login berhasil, buat file user_dashboard.php dalam folder view.

   ![dashboard](https://user-images.githubusercontent.com/62320758/87062223-f9037f80-c236-11ea-88db-ceb9d0073afe.PNG)

9. Lalu buat Controller User.php 

   ![userrrrrrrrrrrr](https://user-images.githubusercontent.com/62320758/87062339-23553d00-c237-11ea-913e-60b5e9ad3730.PNG)

10. Untuk logout kita tambahkan function dalam Login.php

    ![logou](https://user-images.githubusercontent.com/62320758/87062538-5d264380-c237-11ea-800d-f64745f485c0.PNG)

11. Tambahkan fungsi logout pada button logout

    ![logouttt](https://user-images.githubusercontent.com/62320758/87062886-d3c34100-c237-11ea-9247-39fdcb8938b5.PNG)

12. Jalankan pada browser dengan alamat http:/localhost:8080/Login

    ![loginnnnnnnnnz](https://user-images.githubusercontent.com/62320758/87063117-200e8100-c238-11ea-967d-582532db6ac7.PNG)

13. Isi form sesuai dengan database

    ![emmmmmmmmmmmmmm](https://user-images.githubusercontent.com/62320758/87063267-56e49700-c238-11ea-9cf9-76bbd75b1a00.PNG)

14. Lalu kita akan membuat warning / alert ketika username / password salah.

    ![warning](https://user-images.githubusercontent.com/62320758/87154569-ac29b280-c2e3-11ea-8c8a-bd44b47ab24e.PNG)

15. Pada user_form.php tambahkan session seperti berikut di akhir form

    ![session](https://user-images.githubusercontent.com/62320758/87154895-383bda00-c2e4-11ea-9e92-e96804308995.PNG)

16. Pada Controller Login.php tambahkan kode sebagai berikut

    ![salah](https://user-images.githubusercontent.com/62320758/87155304-f1021900-c2e4-11ea-8876-c0f80ffcaf59.PNG)


17. Ketika login berhasil lalu akan diarahkan ke halaman dashboard. Ketika button logout di klik akan kembali ke halaman login.

    ![hello s](https://user-images.githubusercontent.com/62320758/87155056-7c2edf00-c2e4-11ea-880b-eefc85743b93.PNG)

18. Untuk membuat judul halaman dashboard menyesuaikan dengan username pengguna tambahkan session pada user_dashboard

    ![dashboaaaaaaaaaaaaaaaaaaaaaaaaaaard](https://user-images.githubusercontent.com/62320758/87155594-65d55300-c2e5-11ea-89b1-5d5d54b83944.PNG)

19. Ketika login halaman akan otomatis menyesuaikan username yang login.


















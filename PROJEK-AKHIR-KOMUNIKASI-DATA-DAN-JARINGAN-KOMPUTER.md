# Aplikasi Agar.IO Clone

## Laporan ini disusun oleh:
## Anggota Kelompok:
#### Fakhoor Izaaz Wildanrahman (G64170017)
#### Hafizh Haritsa (G64170045)
#### Rizky Abdullah Falah (G64170063)
#### Rafie Fadlurahman (G64170074)

## Sekilas Tentang
### Aplikasi Agar.IO Clone adalah salah satu aplikasi web server berbasis games yang dibangun dengan kanvas socket.IO dan HTML5 di atas NodeJS. Game ini merupakan game multiplayer yang menggambarkan sebuah karakter sel AGAR harus memakan karakter sel AGAR lain untuk berkembang menjadi lebih besar. Besarnya karakter merupakan massa yang telah dikumpulkan oleh pemain. 

#### Sumber Ilustrasi aplikasi web server Agar.IO Clone: https://www.youtube.com/watch?v=SBF5PP4YhRA

## Instalasi
### Kebutuhan Sistem :
1. Mengunduh VDI ubuntu 18.04 headless dari http://repo.apps.cs.ipb.ac.id/lab/ubuntu-server.vdi.gz,
2. Update package system dan ssh,
3. Install Node.JS dan npm,
4. Install Socket.io dan Express.io,
5. Aplikasi Virtual Box dan Aplikasi Putty.

### Langkah-Langkah Instalasi: 

### A. Merancang VM Ubuntu Server
1. Menginstall Ubuntu server di virtual box. Versi Ubuntu server yang akan digunakan adalah versi 64.Bit. Pilih New dan isi dengan nama Ubuntu Server. Lalu pilih Create.
<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/1.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/2.png)

2. Sebelum melanjutkan langkah instalasi, lakukan pengaturan pada Network. Pilih Adapter 1, Klik Advanced. Pilih Port Forwading.

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/3.png)

3. Tambahkan dua port, port pertama untuk http dan port kedua ssh. HTTP di isi dengan Hostport 8888 dan Guestport 80 sedangkan SSH di isi dengan Hostport 2200 dan Guestport 22.

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/4.png)

4. Klik Start. Tunggu hingga proses instalasi sampai selesai masuk ke dalam sshcsipb@localhost.

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/5.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/6.png)

5. Sebelum melakukan install beberapa packages pada ubuntu server, agar mempermudah penginstallan server agar.io, digunakan software bantuan yakni "puTTy". Melalui software puTTy,dilakukan konfigurasi dengan isian host name = "student@localhost" serta port = "2200"

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/7.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/8.png)

### B. | Lakukan Update Packages Terbaru Dari Server |
#### Langkah pertama adalah, sebelum menginstall berbagai packages yang dibutuhkan seperti socket, nodejs, dan npm. Sebaiknya lakukan peng-updatean berbagai sistem yang baru.
#### $ sudo apt update
#### $ sudo apt-get update
---

### C. | Lakukan Instalasi Sistem SSH Terbaru |
#### Langkah kedua adalah, install ssh server baru. Hal ini untuk mencegah agar tidak terjadinya error hostname.
#### $ sudo apt install ssh 
---

### D. | Lakukan Instalasi Socket dan express IO |
#### Langkah ketiga adalah, install socket-socket yang dibutuhkan oleh aplikasi Agar.IO Clone Hal ini nanti akan berguna untuk menyimpan hasil dari proses instalasi.
#### $ npm install socket.io --save
#### $ npm install express.io --save
---

### E. | Lakukan Instalasi npm dan nodejs |
#### Langkah keempat adalah, install npm dan nodejs sebagai program pendukung dari pembuatan aplikasi Agar.IO Clone
#### $ sudo apt-get install npm
#### $ sudo apt-get install nodejs
#### $ sudo add-apt-repository ppa:chris-lea/node.js 
--- 

### F. | Mendownload Aplikasi Web Server Agar.Io Melalui Link Github |
#### $ sudo apt-get install git
#### $ git clone https://github.com/huytd/agar.io-clone.git
#### $ cd agar.io-clone
--- 

### G. | Lakukan Instalasi Aplikasi Agar.Io Clone, ketika akan melakukan instalasi maka akan berada pada direktori agar.io-clone|
#### $ agar.io-clone
#### $npm install
---

### H. | Proses memulai menjalankan program dari Aplikasi Agar.IO Clone |
#### $ agar.io-clone
#### $ npm start
---
<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/9.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/10.png)

## Cara Pemakaian
### Game Basics
- Move your mouse on the screen to move your character
- Eat food and other players in order to grow your character (food respawns every time a player eats it)
- A player's mass is the number of food particles eaten
- Objective: Try to get fat and eat other players

### Gameplay Rules
- Players who haven't eaten yet cannot be eaten
- Everytime a player joins the game, 3 food particles will spawn
- Everytime a food particle is eaten by a player, 1 new food particle will respawn
- The more food you eat, the slower you move

## Pembahasan
### A. Kelebihan: 
- Halaman menu tampilan awal permainan sangat mudah dipahami oleh pengguna. 
- Untuk memulai permainan, pengguna hanya mengisi nama pada kolom Nick dan memilih Play Game.
- Aturan cara pemakaian aplikasi mudah dimengerti oleh pengguna dan tidak banyak tombol yang harus dihafalkan.

### B. Kekurangan: 
- Tampilan mengenai aplikasi sangat sederhana. 
- Tidak ada tantangan yang menarik dari permainan, sehingga hal ini memungkinkan mudah membuat pengguna merasa jenuh dan bosan.
- Tidak ada setting server tambahan yang diperlukan untuk meningkatkan fungsi dan kinerja aplikasi.

### C. Perbandingan dengan aplikasi sejenis.
#### Cacing.Io merupakan salah satu aplikasi web games yang saat ini sedang popular. Jika dibandingkan dengan Aplikasi Agar.Io, aplikasi Cacing.Io memiliki tampilan (user interface yang menarik) dan memiliki fungsi dan kinerja aplikasi yang bagus. Oleh karena, sebaiknya dibutuhkan sebuah Maintenance untuk membuat backup database tiap pekan dan perlu peningkatan lebih dari aplikasi ini.

### Referensi: 
1. https://github.com/huytd/agar.io-clone
2. https://sysads.co.uk/2015/07/21/how-to-install-your-agar-io-server-on-ubuntu-14-04/
3. https://alternativeto.net/software/agar-io-clone/


### Catatan: Untuk melakukan demonstrasi aplikasi web Agar.Io Clone setelah selesai proses instalasi, ketik di halaman web port localhost:8888, maka akan dialihkan ke halaman utama aplikasi Agar.Io Clone: 

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/11.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/12.png)

<break>
<break>

![Ubuntu Server](https://github.com/hafizh1234/Projek-Komdat-Teeworlds/blob/master/Images/13.png)


# Aplikasi Agar.IO Clone

## Laporan ini disusun oleh:
## Anggota Kelompok:
#### Fakhoor Izaaz Wildanrahman (G64170017)
#### Hafizh Haritsa (G64170045)
#### Rizky Abdullah Falah (G64170063)
#### Rafie Fadlurahman (G64170074)

## Sekilas Tentang
#### Aplikasi Agar.IO Clone adalah salah satu aplikasi web server berbasis games yang dibangun dengan kanvas socket.IO dan HTML5 di atas NodeJS. Game ini merupakan game multiplayer yang menggambarkan sebuah karakter harus memakan karakter sel agar lain untuk berkembang menjadi lebih besar.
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

2. Sebelum melanjutkan langkah instalasi, lakukan pengaturan pada Network. Pilih Adapter 1, Klik Advanced. Pilih Port Forwading.

3. Tambahkan dua port, port pertama untuk http dan port kedua ssh. HTTP di isi dengan Hostport 8888 dan Guestport 80 sedangkan SSH di isi dengan Hostport 2200 dan Guestport 20.

4. Klik Start. Tunggu hingga proses instalasi sampai selesai masuk ke dalam sshcsipb@localhost.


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

### | Catatan: Untuk melakukan demonstrasi aplikasi web Agar.Io Clone setelah selesai proses instalasi, ketik di halaman web port localhost:8888, maka akan dialihkan ke halaman utama aplikasi Agar.Io Clone |: 

## Cara Pemakaian

## Game Basics
- Move your mouse on the screen to move your character
- Eat food and other players in order to grow your character (food respawns every time a player eats it)
- A player's mass is the number of food particles eaten
- Objective: Try to get fat and eat other players

## Gameplay Rules
- Players who haven't eaten yet cannot be eaten
- Everytime a player joins the game, 3 food particles will spawn
- Everytime a food particle is eaten by a player, 1 new food particle will respawn
- The more food you eat, the slower you move

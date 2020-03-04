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

### * Merancang VM Ubuntu Server
1. Menginstall Ubuntu server di virtual box. Versi Ubuntu server yang akan digunakan adalah versi 64.Bit. Pilih New dan isi dengan nama Ubuntu Server. Lalu pilih Create.

2. Sebelum melanjutkan langkah instalasi, lakukan pengaturan pada Network. Pilih Adapter 1, Klik Advanced. Pilih Port Forwading.

3. Tambahkan dua port, port pertama untuk http dan port kedua ssh. HTTP di isi dengan Hostport 8888 dan Guestport 80 sedangkan SSH di isi dengan Hostport 2200 dan Guestport 20.

4. Klik Start. Tunggu hingga proses instalasi sampai selesai masuk ke dalam sshcsipb@localhost.

### - Update packages terbaru dari server.
#### $ sudo apt update
#### $ sudo apt-get update
---

### - Install sistem ssh terbaru.
#### $ sudo apt install ssh 
---

### - Install socket dan express IO.
#### $ npm install socket.io --save
#### $ npm install express.io --save
---

### - Install npm dan nodejs
#### $ sudo apt-get install npm
#### $ sudo apt-get install nodejs
#### $ sudo add-apt-repository ppa:chris-lea/node.js 
--- 






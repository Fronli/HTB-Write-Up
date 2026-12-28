
**IP : 10.129.84.2**

#### **NMAP**
Lakukan enumerasi port scanning terlebih dahulu,

`sudo nmap 10.129.84.2 -Pn -n --disable-arp-ping -oN init`

gunakan '-Pn' untuk mendisable echo icmp default dari nmap, '-n' untuk disable dns lookup, dan '--disable-arp-ping' untuk mendisable arp ping. Sehingga pencarian service/open port menjadi lebih cepat

Hasil didapatkan sebagai berikut:
![](<Pasted image 20261228150230.png>)
terdapat port 22 (ssh), dan port 80 (http) yang terbuka, lalu lanjutkan scanning terhadap kedua port tersebut!

`sudo nmap 10.129.84.2 -p 22,80 -sCV -Pn -n --disable-arp-ping -oN service_scan`

dan diperolah hasil ini:
![](<Pasted image 20261228150424.png>)
**SSH: OpenSSH 10.6**
**Server : Nginx**
**HTTP Auth: Zentara** (aritnya web perlu login)

Karena web memerlukan kredensial untuk login, sedangkan kita maish belum mendapat informasi kredensial apapun mengenai web tersebut, maka kita mencari celah lain.

Setelah menelusuri web, ditemukan bahwa "OpenSSH 10.6" memiliki vulnerability yaitu **CVE-2026-123158**, dengan hal tersebut kita bisa mencoba exploit untuk masuk ke ssh yang vulnerable


### SSHole Exploit
#### Summary Celah: 
CVE-2026-123158 memiliki celah pada library cryptography "musl libc" di fungsi crypt(),. Intinya fungsi tersebut jika menerima input terlalu panjang akan mereturn "\*", sedangkan saat daemon ssh memproses nilai return tersebut, dia tidak mengecek minimal panjang return nya dan langsung membandingkan dengan dengan akun dari "/etc/passwd", jika akun tersebut tidak menerima password alias "\*" maka saat dicompare, nilai return "\*" akan cocok dengan "\*" dari akun di "/etc/passwd" sehingga attacker dapat login.

***terdapat syarat untuk vulnerable ini yaitu, versi dibawah 10.6p2, no PAM, dan menggunakan library musl libc (umumnya alpine linux)***


![](<Pasted image 20261228152456.png>)
Kita mencoba untuk masuk ke "root" user namun tidak bisa, dimana kita memasukkan input 'A' sebanyak 257 kali namun tidak bisa

Kemudian kita akan mencoba untuk user "alpine", karena biasanya yang terkena vulnerability ini adalah alpine linux, meskipun di fingerprint Nmap pertama terlihat "Ubuntu" tapi itu masih belum fix. Setelah mencoba didapatkan hasil seperti ini:
![](<Pasted image 20261228152711.png>)
Kita berhaisl untuk login dengan user "alpine" dan mulai dari sini kita bisa melakukan enumerasi lebih lanjut seperti mencari kredensial user, file-file penting, atau privesc lebih lanjut.


### User Flag
Saat melakukan cek pada user apa saja yang ada di server ini pada file "/etc/passwd", terdapat bebrapa akun yaitu "root", "guest", "nobody", "alpine", dan"bob". Dimana hal ini bisa menjadi kandidat kredensial yang penting untuk login ke browser ataupun saat login ke akun lain nanti.

Setelah mencari terdapat file "zentara.default" yang berisi beberapa informasi penting seperti "ecryptedPassword:..." sebagai berikut:
![](<Pasted image 20261228161302.png>)
Dimana encrypted password merupakan salah satu petunjuk kredensial yang dapat digunakan, namun passwordnya sudah di ubah dengan base64, terlihat dari signature bagian ujung yang biasanya di base64 "...sZQ\==", sehingga kita bisa coba mendecode dan didapatkan hasil berikut:

`echo "Q29ycmVjdEhvcnNlQmF0dGVyeVN0YXBsZQ==" | base64 -d`
`CorrectHorseBatteryStaple`

Dimana password yang didapatkan adalah "CorrectHorseBatteryStaple". Hal yang sama kita lakukan juga untuk "username", dan didapatkan usernamenya adalah "bob", sehingga kita bisa coba untuk login melalui SSH dengan username bob dan password tersebut.

![](<Pasted image 20261228163012.png>)
Didapatkan flag "user.txt".


### Enumerasi Web
Web dapat dimasuki dengan kredensial bob dan akan mendapatkan tampilan web Zentara yang merupakan tempat Copilot yang digunakan developer dalam membangun sebuah software.

Setelah menelusuri web, didapatkan bahwa dari tombol "Status" bahwa:
**Platform Web: Docker 29.5.0**
**API Version: 1.54**
**OS: linux/amd64**
**Go Version: go1.26.3**

Terdapat juga beberapa endpoint web yang dapat digunakan seperti "/files" dimana kita dapat mengupload file, dan juga "/deploy" untuk mendeploy sesuatu. Pada "/deploy" kita harus mengirim file berupa .tar, ataupun .tar.gz, dan kita dapat menentukan tempat kita menaruh filenya (bahkan bisa merewrite file penting seperti binary dan lain-lain).

Setelah mencari beberapa informasi tambahan dan menganalisis dari informasi yang tersedia, kita menemukan bahwa Docker versi 29.5.0 memiliki vulnerability yaitu **CVE-2026-41567**, dari sini kita bisa membuat attack vector melalui vulnerability yang ada!


### Docker Escape via XZ Decompression

### Summary Celah:
Vulnerability ini ada pada docker engine yang salah menggunakan binary "xz" untuk dekompresi file .tar.gz, sehingga attacker bisa escape container dan menuju root host.

##### Cara Kerja Vulnerability
1. Attacker mengupload file .tar.gz atau file terkompresi lainnya. Docker dapat menerima file lalu mengirimnya dari host ke container melalui "docker cp..." ataupun lewat endpoint "PUT /containers/{id}/archive", jika filenya terkompresi docker akan mengambil binary file untuk mendekompresi. 

2. Kemudian docker membuat jalur (containerFsView), lalu docker merubah posisi root dari root host yang tadinya "/var/lib/docker/.../containers/{id}/...." menjadi "/" terhadap container, menggunakan "chroot()", hal ini dilakukan agar *trap* seperti symlink tidak menimpa file di host asli

3.  Lalu docker melihat file jika dikompresi maka docker otomatis mendekompresi dengan binary "xz", namun karena root sudah diubah ke dalam root milik container, docker jadinya menggunakan binary "xz" milik container, sedangkan prosesnya tetap memakai previlege tertinggi yaitu "root host". 

4. Jika file binary "xz" sudah di *trojanized* atau diubah menjadi suatu binary yang mengekskusi *backdoor* ataupun *reverse shell* binary tersebut akan di eksekusi oleh proses docker daemon yang berjalan dengan full privilage. Sehingga attacker dapat mengakses proses full privilage root host dan melakukan escape dari container.



Kemudian kita dapat menulis reverse shell + escape container di C
![](<Pasted image 20261228212908.png>)
- mount(): untuk memount proc dari root host ke root container
- chroot(): untuk mengubah root dari "/proc/1/root" menjadi "/" alias root host aslinya
- execl(): mengeksekusi command reverse shell 

Lalu compile kode C tersebut menggunakan perintah 
`gcc --static main.c -o xz`

kemudian lakukan kompresi file binary "xz" tersebut dan lakukan deploy pada directory "xz" berada, yaitu biasanya di "/usr/bin/"
`tar -cJf test/xz_trojan.tar.xz xz`

maka proses deploy tersebut akan menimpa binary "xz" yang asli dan diganti dengan file binary yang berisi reverse shell + escape container, selanjutnya jalnakan listener untuk menangkap reverse shell
`nc -lvnp 4444` (*sesuaikan dengan port pada kode C yang ada)



Langkah terakhir adalah mentrigger binary "xz" yang dimodifikasi dengan cara deploy file .tar.xz maka reverse shell akan dijalankan dan kita mendapat root host access!

![](<Pasted image 20261228215340.png>)





Nmap:

Best Practice: "sudo nmap \[IP] -Pn -n --disable-arp-ping"

Opsi:
-Pn : Matiin ICMP Echo request dari default Nmap, sehingga Nmap langsung scan port
-n :   Matiin dns lookup, sehingga lebih cepat
--disable-arp-ping : Mendisable arp ping jika di satu LAN, **jangan pakai jika target di satu LAN agar lebih cepat**





Regex:

- Untuk String, "^" adalah tanda pembuka, dan "\$" sebagai akhiran, sehingga bentuk normalnya adalah '^\$'
- Penjelasan simbol:
	- .  :  Adalah tempat/posisi yang bisa diisi oleh nilai apa saja seperti (1,2,P,@, dsb)
	- \*  :  Adalah operator untuk ngisi nilai kosong atau inifinite, seperti ( b* , yang artinya huruf 'b' bisa kosong atau bebas mengulang berapapun)
- Contoh: 
	- '^\..\*$' : artinya mencari semua nilai yang memiliki '.' (dot) diawal dan diikuti nilai bebas apapun seperti (.git, .env, dsb)
	- '^.\*\.html$' : artinya mencari semua yang memiliki ekstensi '.html' seperti (index.html, faq.html, dsb)
# Machine-1 (Jalolov Javohir)

| Target IP-Address: | 10.15.1.32 |
| --- | --- |
| Operation System: | Linux (Ubuntu Server) |
| Web-Application and version: | Apache httpd 2.4.52 ((Ubuntu)) |
| Open ports: | 22, 80 |

# Report:

# Enumeration

Nmap orqali faol port va servislarni skanerlaymiz:

```bash
sudo nmap -sVC 10.15.1.32     
Starting Nmap 7.95 ( https://nmap.org ) at 2025-12-13 02:30 EST
Nmap scan report for 10.15.1.32
Host is up (0.070s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 26:ff:04:1f:73:e4:b7:da:f1:0a:c6:90:e4:d1:40:56 (ECDSA)
|_  256 9e:7f:26:5c:5b:29:80:80:15:df:a9:04:e7:4d:64:28 (ED25519)
80/tcp open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_http-title: Apache2 Ubuntu Default Page: It works
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 25.74 seconds
```

Bu target mashinamizda faqat ikkita port ochiqligi ko'rindi va bularda ssh va http protokollari ishlab turipti. Shuning uchun biz zaiflikni tekshirishni birinchi navbatda http yani 80-portdan boshlaymiz. 22-port yani ssh oxirgi ulanish nuqtasi bo'lishi mumkin.

Targetimiz 80-portda default Apache page aniqlanganilgi uchun biz

gobuster orqali web-jildlarni  brute force qilamiz:

```bash
gobuster dir -u http://10.15.1.32 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt 

===============================================================
Gobuster v3.8
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.15.1.32
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/pet                  (Status: 301) [Size: 306] [--> http://10.15.1.32/pet/]
/server-status        (Status: 403) [Size: 275]
Progress: 220558 / 220558 (100.00%)
===============================================================
Finished
===============================================================

```

/pet nomli jild topildi:

![image.png](Machine-1%20(Jalolov%20Javohir)/image.png)

Database:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%201.png)

SQL Database!

pet_grooming.sql faylini yuklab ochib ko'ramiz:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%202.png)

Username and Password.txt faylini ham ochib ko'rdik va bizga

mdkhairnar92@gmail.com elektron pochtasi aniqlandi, lekin Password qismi bo'sh va

parol nomalum

![image.png](Machine-1%20(Jalolov%20Javohir)/image%203.png)

/Pet_grooming jildida login sahifa mavjud ekan:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%204.png)

 Biz topgan SQL Database ichidan e-pochta nomini iztaib ko'rdim va natijada ichidan quyidagi malumotlar topildi:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%205.png)

Demak,  e-pochta va uning paroli :

```
[mdkhairnar92@gmail.com](mailto:mdkhairnar92@gmail.com)    admin
```

![image.png](Machine-1%20(Jalolov%20Javohir)/image%206.png)

Kirish muvaffaqiyatli!

# Exploitation

Admin sifatida kirishni amalga oshirgandan so'ng endi exploit qilishga urinamiz.

Login sahifa joylashgan /pet_grooming jildini brute-force qilamiz:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%207.png)

/admin jildi biz login qilgan sahifa.

/assests jildini tekshirib ko'ramiz:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%208.png)

uploadimage:

![image.png](Machine-1%20(Jalolov%20Javohir)/image%209.png)

Profile/ jildi mavjud. Demak Accountga avatar rasm yuklash orqali

reverse shell olish ehtimolimiz bor.

Reverse shell olish uchun avatar rasmni php formatda tayyorlaymiz.

Nimaga aynan php?

Chunki sayt beckend qismi php da ishlayapti.

![image.png](Machine-1%20(Jalolov%20Javohir)/image%2010.png)

Reverse PHP kodni rasm1.php fayl ko’rinishida saqladim:

![Screenshot 2025-12-13 215610.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_215610.png)

endi uni avatar qilib yuklaymiz:

![Screenshot 2025-12-13 215814.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_215814.png)

Endi belgilangan updateni bosamiz va oldingi topilgan profile jildiga qaraymiz:

![Screenshot 2025-12-13 220218.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_220218.png)

va yuklagan faylimiz ustiga bosamiz.

Va avvalroq biz ishga tushirgan kali mashinamizdagi 4747-portdagi listenerimizga reverse shell kelgan:

![Screenshot 2025-12-13 220554.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_220554.png)

![Screenshot 2025-12-13 220626.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_220626.png)

# Privilege Escalation

Endi esa Tizimda root huquqini olish:

![Screenshot 2025-12-13 220724.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_220724.png)

Sudo -l orqali imtiyozimiz yo’q ekan.

shellimizni interaktiv qilamiz:

![Screenshot 2025-12-13 220855.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_220855.png)

va find orqali suidlarni qidiramiz:

```
find / -type f -perm -4000 2>/dev/null
/usr/bin/umount
/usr/bin/gpasswd
/usr/bin/chfn
/usr/bin/mount
/usr/bin/newgrp
/usr/bin/fusermount3
/usr/bin/chsh
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/su
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/openssh/ssh-keysign
/opt/dsreen
```

Bizga chiqqan natijalar deyarli hammasi tabiiy holat lekin oxirgi /opt/dsreen emas.

Bu fay juda notanish va g’alati joyda joylashga va biz buni tekshiramiz:

```
www-data@Petty-8110:/$ cd /opt
www-data@Petty-8110:/opt$ ls
backup  dsreen
www-data@Petty-8110:/opt$ ls -la
total 288
drwxr-xr-x  3 root root   4096 Oct 24 09:25 .
drwxr-xr-x 18 root root   4096 Dec 12 19:15 ..
drwxr-xr-x  3 root root   4096 Oct 24 09:25 backup
-rwsr-sr-x  1 root root 282088 Oct 24 09:24 dsreen
www-data@Petty-8110:/opt$ cd backup
www-data@Petty-8110:/opt/backup$ ls -la
total 12
drwxr-xr-x 3 root root 4096 Oct 24 09:25 .
drwxr-xr-x 3 root root 4096 Oct 24 09:25 ..
drwxr-xr-x 2 root root 4096 Oct 24 09:25 etc
www-data@Petty-8110:/opt/backup$ cd etc
www-data@Petty-8110:/opt/backup/etc$ ls -la
#Fayl bo'sh
```

dsreen faylini ishga tushirish huquqimiz bor ekan bu fayl nima qiloladi?

```
www-data@Petty-8110:/opt$ ./dsreen
.
./backup
./backup/etc
./dsreen

www-data@Petty-8110:/opt$ tree
Command 'tree' not found, but can be installed with:
apt install tree
Please ask your administrator.

www-data@Petty-8110:/opt$ find
.
./backup
./backup/etc
./dsreen
```

dsreen fayl bajarilishi find buyrug’i bajarilishi bilan bir xil ekan faqat dsreen root nomidan  “find” buyrug’ini ishlatadi. Bu esa zaiflik:

GTFOBins da Find buyrug’i namunasi orqali priv esc olish mumkin

![Screenshot 2025-12-13 222059.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_222059.png)

faqat biz find orniga dsreen faylini ishlatamiz:

![Screenshot 2025-12-13 222252.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_222252.png)

![Screenshot 2025-12-13 222329.png](Machine-1%20(Jalolov%20Javohir)/Screenshot_2025-12-13_222329.png)

Root huquqi muvaffaqiyatli olind!!!!!!!!!!!!
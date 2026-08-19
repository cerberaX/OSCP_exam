# Machine-3 (Jalolov Javohir)

| Target IP-Address: | 10.15.1.76 |
| --- | --- |
| Operation System: | Ubuntu (Linux) |
| Web-Application and version: | Apache httpd 2.4.52 ((Ubuntu)) |
| Open ports: | 22,80,2121,8080 |

# Report:

# Enumeration

nmap scan:

```bash
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.9p1 Ubuntu 3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 89:1a:5a:a3:5c:0e:c1:ed:9c:3d:3a:d5:46:9d:56:d4 (ECDSA)
|_  256 6d:a0:43:7b:c9:c4:dc:f2:6b:72:ae:a2:13:a8:22:7a (ED25519)
80/tcp   open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-title: Apache2 Ubuntu Default Page: It works
| http-robots.txt: 1 disallowed entry 
|_/contacts
|_http-server-header: Apache/2.4.52 (Ubuntu)
2121/tcp open  ftp     vsftpd 3.0.5
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--    1 0        0           55341 Sep 24 05:47 mail.zip
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to 10.15.0.1
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      At session startup, client count was 2
|      vsFTPd 3.0.5 - secure, fast, stable
|_End of status
8080/tcp open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_http-title: Alpha by HTML5 UP
Service Info: OSs: Linux, Unix; CPE: cpe:/o:linux:linux_kernel
```

80-port: Default Apache Page

![image.png](Machine-3%20(Jalolov%20Javohir)/image.png)

8080-port: Alpha by HTML5 UP front-end sayt:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%201.png)

2121-port: FTP  default login: ftp,  parol:  ftp

![image.png](Machine-3%20(Jalolov%20Javohir)/image%202.png)

mail.zip

![image.png](Machine-3%20(Jalolov%20Javohir)/image%203.png)

parollangan zip fayl:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%204.png)

zip faylni  hashini olish va crack qilish:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%205.png)

![image.png](Machine-3%20(Jalolov%20Javohir)/image%206.png)

zip kodi  tinkerbell

![image.png](Machine-3%20(Jalolov%20Javohir)/image%207.png)

Va pdf ichidagi malumotlar:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%208.png)

![image.png](Machine-3%20(Jalolov%20Javohir)/image%209.png)

```
From: it-support@corp.example.com
To: lab-manager@corp.example.com
Cc: research@corp.example.com, hr@corp.example.com, security@corp.example.com
Subject: [SECURE] Lab & service credentials — 10 staff provisioned (one-time delivery)
Date: Tue, 30 Sep 2025 09:00:00 +0000
Team — quick summary (short):
1) Temporary lab user accounts created for the upcoming test window. Usernames only here
— passwords were delivered via CorpVault one-time links (do not forward links or paste
passwords in email).
Usernames:
j.smith
d.thomas
n.johnson
j.evans
m.taylor
b.roberts
s.carter
o.young
g.miller
s.simons
Action for each staff: open your personal CorpVault message (subject: “One-time lab
credential”), retrieve the temporary password (one-time reveal), change at first login, and
enroll MFA.
— IT Support
---
From: research@corp.example.com
To: it-support@corp.example.com, lab-manager@corp.example.com
Cc: security@corp.example.com
Subject: Re: [SECURE] Lab & service credentials — instrument/service shares
Date: Tue, 30 Sep 2025 09:05:00 +0000

Acknowledged. For lab workflows we also need to share service credentials for two internal
resources — instrument control and test DB. As agreed, I uploaded those secrets to
CorpVault and shared one-time retrieval links with IT and Lab Manager (no passwords in
email).
Shared items (links only):
- Instrument X (OSC-controller): \<ONE-TIME-LINK: INSTRUMENT-X>
- TestDB (readonly): \<ONE-TIME-LINK: TESTDB-READ>
- Shared SFTP drop (incoming only): \<ONE-TIME-LINK: SFTP-IN>
IT / Lab Manager — please confirm you have retrieval/audit logs so Security can review after
distribution.
— Research
---
From: security@corp.example.com
To: it-support@corp.example.com, lab-manager@corp.example.com,
research@corp.example.com
Cc: hr@corp.example.com
Subject: Re: Audit note — lab credential distribution
Date: Tue, 30 Sep 2025 09:10:00 +0000
Quick audit notes / checklist (completed or required):
- One-time links created for each user and for each shared service — OK.
- Vault audit enabled: retrieval events logged (user, timestamp, source IP) — IT to provide
export.
- Requirement: each temporary password must be changed at first login and MFA enforced
— Lab Manager to verify.
- If any credential was copied into email/chat, mark it as exposed and request rotation
immediately (report to security@corp.example.com).
Please confirm when all 10 staff have retrieved and completed MFA so we can close the
provisioning ticket.
— Security

```

bu Malumotlarda bir nechta userlar berilgan va biz boshqa joylarni ham tekshiramiz balki bu userlar ham kerak bo’lar:

Gobuster:

```
gobuster dir -u http://10.15.1.76/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
===============================================================
Gobuster v3.8
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.15.1.76/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/server-status        (Status: 403) [Size: 275]
Progress: 107370 / 220558 (48.68%)[ERROR] error on word dla_edukacji: timeout occurred during the request
Progress: 107421 / 220558 (48.70%)[ERROR] error on word cgi-lib: timeout occurred during the request
/documentcenter       (Status: 301) [Size: 317] [--> http://10.15.1.76/documentcenter/]
Progress: 178483 / 220558 (80.92%)[ERROR] error on word FoolProofHack: timeout occurred during the request
Progress: 178947 / 220558 (81.13%)[ERROR] error on word 161202: timeout occurred during the request
Progress: 216039 / 220558 (97.95%)[ERROR] error on word t9139: timeout occurred during the request
[ERROR] error on word t8933: timeout occurred during the request
[ERROR] error on word t8947: timeout occurred during the request
Progress: 220558 / 220558 (100.00%)
===============================================================
Finished
===============================================================

```

documentcenter/ jildi mavjud ekan:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2010.png)

documentcenter/ jildini ham bruteforce qilamiz:

```
gobuster dir -u http://10.15.1.76/documentcenter/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
===============================================================
Gobuster v3.8
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.15.1.76/documentcenter/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/uploads              (Status: 301) [Size: 325] [--> http://10.15.1.76/documentcenter/uploads/]
```

uploads/ jildi topildi.

# Exploitation

Documentcenterga file yuklab ko’ramiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2011.png)

rasm fayl yuklandi:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2012.png)

va yuklangan rasm uploadsda ha ko’rinadi:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2013.png)

endi esa biz php reverse shell oluvchi faylni burp suite orqali yuklaymiz:

Burp Suite da interceptni yoqib oddiy rasm yuklaymiz va POST requestni repeater ga jo’natamiz va tahlil qilamiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2014.png)

Bu yerda 

filename=qwert.png ni filename=qwerty.php ga o’zgartiramiz.
Content-Type: image/png ni esa image/jpeg ga o’zgartiramiz

va pastdagi asosiy rasm qismini 3-4 qator qoldirib qolganini o’chiramiz va php kod yuklaymiz
oldin php kodni reverse shell generatorda php formatda yasaymiz.

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2015.png)

php kodni burp suiteda joylaymiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2016.png)

va send ni bosamiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2017.png)

endi kali mashinamizda listener sozlaymiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2018.png)

va yuklangan qwerty.php faylni uploads jildidan ishga tushiramiz:

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2019.png)

![image.png](Machine-3%20(Jalolov%20Javohir)/image%2020.png)

# Privilege Escelation

/etc/passwd

```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
messagebus:x:100:102::/nonexistent:/usr/sbin/nologin
syslog:x:101:103::/home/syslog:/usr/sbin/nologin
postfix:x:102:109::/var/spool/postfix:/usr/sbin/nologin
_apt:x:103:65534::/nonexistent:/usr/sbin/nologin
sshd:x:104:65534::/run/sshd:/usr/sbin/nologin
systemd-network:x:105:113:systemd Network Management,,,:/run/systemd:/usr/sbin/nologin
systemd-resolve:x:106:114:systemd Resolver,,,:/run/systemd:/usr/sbin/nologin
systemd-timesync:x:107:115:systemd Time Synchronization,,,:/run/systemd:/usr/sbin/nologin
uuidd:x:108:116::/run/uuidd:/usr/sbin/nologin
tcpdump:x:109:117::/nonexistent:/usr/sbin/nologin
mysql:x:110:118:MySQL Server,,,:/nonexistent:/bin/false
john:x:1000:1000:John Wick,20,+12061809070,3:/home/john:/bin/bash
smith:x:1001:1001:,,,:/home/smith:/bin/bash
ftp:x:111:119:ftp daemon,,,:/srv/ftp:/usr/sbin/nologin

```
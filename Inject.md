Scan nmap

nmap -sV -sC  10.48.131.142
Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-29 23:21 -0500
Nmap scan report for 10.48.131.142
Host is up (0.27s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 d8:33:68:a9:49:56:a4:80:dc:8d:bc:0a:c4:97:7a:2b (RSA)
|   256 8c:5e:8e:3e:b3:8f:7f:4e:4a:93:df:52:6f:3a:0a:c5 (ECDSA)
|_  256 fd:24:44:df:36:28:e4:98:3a:58:20:b9:de:2c:dc:23 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
|_http-title: Injectics Leaderboard
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 22.81 seconds


Scan các đường dẫn của web

gobuster dir -u 10.49.186.53 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 40
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.49.186.53
[+] Method:                  GET
[+] Threads:                 40
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
flags                (Status: 301) [Size: 312] [--> http://10.49.186.53/flags/]
css                  (Status: 301) [Size: 310] [--> http://10.49.186.53/css/]
js                   (Status: 301) [Size: 309] [--> http://10.49.186.53/js/]
javascript           (Status: 301) [Size: 317] [--> http://10.49.186.53/javascript/]
vendor               (Status: 301) [Size: 313] [--> http://10.49.186.53/vendor/]
phpmyadmin           (Status: 301) [Size: 317] [--> http://10.49.186.53/phpmyadmin/]
server-status        (Status: 403) [Size: 277]
Progress: 220558 / 220558 (100.00%)
===============================================================
Finished
===============================================================
                                                                        

                                                                        
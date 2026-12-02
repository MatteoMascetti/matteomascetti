Contains Lab Notes before being reviewed

## DanglingTree
```
$ sudo nmap -sV -Pn 10.129.105.214
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-02 05:06 EST
Nmap scan report for 10.129.105.214
Host is up (0.21s latency).
Not shown: 986 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
80/tcp   open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-02 17:07:24Z)
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb0., Site: Default-First-Site-Name)
443/tcp  open  ssl/http      Microsoft IIS httpd 10.0
445/tcp  open  microsoft-ds?
464/tcp  open  kpasswd5?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp  open  ssl/ldap
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb0., Site: Default-First-Site-Name)
3269/tcp open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb0., Site: Default-First-Site-Name)
3389/tcp open  ms-wbt-server
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port3389-TCP:V=7.95%I=7%D=12/2%Time=6B0FEDE1%P=x86_64-pc-linux-gnu%r(Te
SF:rminalServerCookie,13,"\x03\0\0\x13\x0e\xd0\0\0\x124\0\x02\?\x08\0\x02\
SF:0\0\0");
Service Info: Host: DC; OS: Windows; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 83.74 seconds
```
#### SMB
```
$ smbclient -L //10.129.105.214 -U ''
Password for [WORKGROUP\]:

	Sharename       Type      Comment
	---------       ----      -------
	ADMIN$          Disk      Remote Admin
	C$              Disk      Default share
	IPC$            IPC       Remote IPC
	IT              Disk      
	NETLOGON        Disk      Logon server share 
	SYSVOL          Disk      Logon server share 
SMB1 disabled -- no workgroup available
┌─[eu-dedivip-2]─[10.10.15.6]─[matteomascetti@htb-r0na6qfyvs]─[~]
└──╼ [★]$ smbclient //10.129.105.214/IT -U ''
Password for [WORKGROUP\]:
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Sat Apr  4 21:05:09 2026
  ..                                  D        0  Sat Apr  4 20:57:30 2026
  Security                            D        0  Sat Apr  4 21:05:20 2026

		7062015 blocks of size 4096. 2232075 blocks available
smb: \> cd Security
smb: \Security\> ls
  .                                   D        0  Sat Apr  4 21:05:20 2026
  ..                                  D        0  Sat Apr  4 21:05:09 2026
  DanglingTree_RoE_Assessment.pdf      A    28905  Sat Apr  4 11:50:23 2026

		7062015 blocks of size 4096. 2232067 blocks available
smb: \Security\> get DanglingTree_RoE_Assessment.pdf 
getting file \Security\DanglingTree_RoE_Assessment.pdf of size 28905 as DanglingTree_RoE_Assessment.pdf (641.5 KiloBytes/sec) (average 641.5 KiloBytes/sec)
```
<img width="1362" height="730" alt="immagine" src="https://github.com/user-attachments/assets/9064e5bf-19cd-49eb-aacf-e6ab1a347047" />

```
anderson.w
R3dT3am@Acc3ss#01
```
```
$ nxc smb 10.129.105.214 -u anderson.2 -p 'R3dT3am@Acc3ss#01'
SMB         10.129.105.214  445    DC               [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC) (domain:danglingtree.htb) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.129.105.214  445    DC               [+] danglingtree.htb\anderson.2:R3dT3am@Acc3ss#01 (Guest)

$ bloodhound-python -d danglingtree.htb -v --zip -ns 10.129.105.214 -c all -u anderson.w

```


## Nexus
```
$ sudo nmap -sV -Pn 10.129.234.54
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-02 08:31 EST
Nmap scan report for 10.129.234.54
Host is up (0.0084s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    nginx 1.24.0 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.49 seconds
```

redirect to nexus.htb -> add to hosts file

<img width="1874" height="854" alt="immagine" src="https://github.com/user-attachments/assets/80b8eb66-914c-4040-9a28-88d18891a00e" />

```
$ ffuf -H "Host: FUZZ.nexus.htb" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -u http://nexus.htb -fs 154

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://nexus.htb
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
 :: Header           : Host: FUZZ.nexus.htb
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
 :: Filter           : Response size: 154
________________________________________________

git                     [Status: 200, Size: 14472, Words: 1195, Lines: 242, Duration: 13ms]
billing                 [Status: 302, Size: 390, Words: 60, Lines: 12, Duration: 67ms]
:: Progress: [114442/114442] :: Job [1/1] :: 5555 req/sec :: Duration: [0:00:21] :: Errors: 0 ::
```
<img width="1876" height="828" alt="immagine" src="https://github.com/user-attachments/assets/25421bc4-d09a-4d22-8e0d-debc064bb92d" />

<img width="1868" height="827" alt="immagine" src="https://github.com/user-attachments/assets/9206c129-715f-4c4a-a312-4888b530594e" />

<img width="1720" height="459" alt="immagine" src="https://github.com/user-attachments/assets/c29f03a9-6232-4164-b97a-7a4274551e5d" />
<img width="835" height="256" alt="immagine" src="https://github.com/user-attachments/assets/da8688c0-eacf-4368-9104-0bc733989c82" />

```
j.matthew@nexus.htb
```
Gitea
<img width="1866" height="753" alt="immagine" src="https://github.com/user-attachments/assets/d6c504f7-20ac-4862-9b7c-6ea06dc41813" />

.env
```

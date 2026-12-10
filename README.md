# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:
<img width="955" height="910" alt="M-1" src="https://github.com/user-attachments/assets/3c41304f-ae90-46d6-b224-574c3eaa4157" />

Invoke msfconsole:
## OUTPUT:
<img width="955" height="910" alt="M-2" src="https://github.com/user-attachments/assets/16ca105a-789a-4789-b5e1-d773a7a4ce8f" />


Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.




Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
<img width="955" height="910" alt="M-3" src="https://github.com/user-attachments/assets/29b490f5-5f38-41b7-9aff-95b66e382fff" />


step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:

<img width="816" height="497" alt="image" src="https://github.com/user-attachments/assets/ebabb90a-54ae-435b-85a4-ffe2840adcd7" />


Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:

<img width="955" height="910" alt="M-4" src="https://github.com/user-attachments/assets/11291d87-6d31-4a4a-9154-021088931e79" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:

<img width="955" height="910" alt="M-5" src="https://github.com/user-attachments/assets/81c3f92e-9f70-4382-b102-17258448a80d" />


The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:

<img width="1217" height="765" alt="image" src="https://github.com/user-attachments/assets/79ae498b-597a-466c-b6fe-41d67273d753" />



## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
<img width="900" height="610" alt="image" src="https://github.com/user-attachments/assets/475c0fe1-fc24-42bd-96ce-dcf695ba6753" />

<img width="940" height="152" alt="image" src="https://github.com/user-attachments/assets/9c0f4735-1a67-45f7-8cee-3cc55fa92982" />

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:

<img width="1707" height="682" alt="image-8" src="https://github.com/user-attachments/assets/14c88421-4276-4d97-89b9-00e7a9332918" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="893" height="485" alt="image" src="https://github.com/user-attachments/assets/3781732c-ce6c-407f-b7fb-0184558b6a81" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:

<img width="940" height="155" alt="image" src="https://github.com/user-attachments/assets/3b0439c9-87d8-4ed1-ad0d-83bad64038d7" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:

<img width="937" height="155" alt="image" src="https://github.com/user-attachments/assets/7bd03d5b-cc1b-4f2c-9048-e0ed01c87f5b" />



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:

<img width="833" height="751" alt="image" src="https://github.com/user-attachments/assets/e8654586-8d91-41f5-b17b-6629f3ecfffb" />
## RESULT:


Thus, Metasploit for reconnaissance in pentesting is successfully completed.



## RESULT:
The Metasploit framework for reconnaissance is  examined successfully

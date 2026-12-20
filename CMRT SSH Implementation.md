# SSH Implementation

## Introduction

SSH, *Secure SHell*, access into the VentraIP *cmrailtr* account allows a remote PC terminal to issue bash commands to run applications. For example, backing up the sql database. It provides a similar service as C-Panel *Terminal*.

SCP, *Secure CoPy*, is a partner application to *SSH*, which allows the copying of files from a remote PC terminal to the VentraIP *cmrailtr* account and vice versa.

Allowing SSH access is a potential VentraIP security issue, so it is not enabled by default. The following describes the steps to enable SSH on the VentraIP system. 

## C-Panel
File permissions on Desktop PC
```
700
drwx------  2 ian      ian          4096 May 20 09:55  .ssh
600
-rw------- 1 ian ian  1766 May 19 11:19 id_rsa
644
-rw-rw-r-- 1 ian ian   382 May 17 19:34 id_rsa.pub
```

File permissions on the VentraIP server
```
[cmrailtr@s03dd ~]$ ls -l .ssh/
total 28
-rw-r--r-- 1 cmrailtr cmrailtr  381 May 17 10:22 authorized_keys
-rw------- 1 cmrailtr cmrailtr 1766 May 17 08:22 id_rsa
-rw-r--r-- 1 cmrailtr cmrailtr  382 May 17 08:22 id_rsa.pub
drwx------ 2 cmrailtr cmrailtr 4096 May 17 10:17 putty

```

After changing the id_rsa to chmod 600

ian@hp:~$ ssh cmrailtr@s03dd.syd6.hostingplatform.net.au -p 2683
sign_and_send_pubkey: signing failed for RSA "/home/ian/.ssh/id_rsa" from agent: agent refused operation
cmrailtr@s03dd.syd6.hostingplatform.net.au's password: 
[cmrailtr@s03dd ~]$ 
[cmrailtr@s03dd ~]$ 


The local desktop PC that will be used to make SSH connections to the VentraIP server, needs to have OpenSSH-client installed on it, to provide the *ssh* related applications. With Ubunutu desktop OpenSSH can be installed with the command:
```
$ sudo apt install openssh-client
```
Note that there is also a product called *openssh-server*. It should not be necessaryu to instyall this on the desktop PC. This application is on the VentraIP server and it is what the ssh application on the desktop PC commimnicates with on the server.

THe VertraIP server contains a private key in the file *id_rsa* and a public key in the file id_rsa.pub. The private key is downloaded/copied to the file ~/.ssh/id_rsa. This private key file is the same as the file in the VentraIP *cmrailtr* account ~/.ssh/id_rsa directory.

When this file id_rsa is added to the dektop PC ~/.ssh/ directory. It should be set with Owner Read/Write Only. i.e.
```
$ chmod 600 ~/.ssh/id_rsa
```
It then needs to be added to the desktop PC's local ssh. The *ssh-add* application is used as follows:
```
ian@hp:~$ ssh-add
Enter passphrase for /home/ian/.ssh/id_rsa:   <-- The passphrase is the password to the VentraIP cmrailtr account. E.g *S-12-]* 
Identity added: /home/ian/.ssh/id_rsa (/home/ian/.ssh/id_rsa)

A Passkey window may open and ask for a passphrase. Enter the $-12-] password.
```
Now, when making a connection from the desktop PC to the VertraIP server, it will not prompt for the password and will directly login to the cmrailtr account:
Note: The ssh port used by VentraIP is not the default of 22, but is 2683.
Note: For ssh its -p (lower case p) for scp it is -P (capital P) 

```
ian@hp:~$ ssh cmrailtr@s03dd.syd6.hostingplatform.net.au -p 2683
[cmrailtr@s03dd ~]$
```
```
ls
access-logs                             etc         public_ftp
bin                                     index.html  public_html
civicrm-6.14.0-standalone.tar.gz        index.php   ssl
civicrm_backup_2026-04-09_11:11:33.sql  logs        tmp
civicrm_backup_2026-04-09_12:12:44.sql  lscache     virtualenv
civicrm_log                             lscmData    wordpress-backups
civicrm_logs                            mail        www
civicrm-standalone                      php
[cmrailtr@s03dd ~]$ 

```

## SCP

Sending a file from the desktop PC to the VentrIP server. 
Note -P 2683 is the SSH port to use at VentraIP
Note for scp it is -P (capital P) for ssh its -p (lower case p)

Copy from local PC to VentraIP server
```
$ scp -P 2683 test_scp.txt cmrailtr@s03dd.syd6.hostingplatform.net.au:
test_scp.txt                                  100%  116     2.1KB/s   00:00    

```
Checking the file got to the VentraIP server cmrailtr account
```
[cmrailtr@s03dd ~]$ ls -l test_scp.txt
-rw-rw-r-- 1 cmrailtr cmrailtr 116 May 19 19:10 test_scp.txt
[cmrailtr@s03dd ~]$ cat test_scp.txt
This is test_scp.txt

It is used to test if a file can be scp'ed from a PC to the VentraIP server.

Ian 2026-05-19
```
Copy from VentraIP server to local PC
Note: -P (not -p)
```
$ scp -P 2683 cmrailtr@s03dd.syd6.hostingplatform.net.au:/home/cmrailtr/system.json /home/ian/civicrm_system.json

system.json                                      100%   36KB 136.9KB/s   00:00 
```

## SSH Server Setup

The server is setup to accept SSH connections from C-Panel


## SSH Server Whitelisting

The VentraIP server needs to *whitelist* the IP addresses of the remote desktop PC's that will make SSH connections. The remote PC may be on a network that hands out IP addresses from a pool. Thus the IP address of the desktop PC change. For example, when the modem is restarted. If this happens the desktop PC receives a new IP address and the *whitewlist* at VentraIP needs to be updated before a SSH connection can be re-established.

To find out the IP address of the desktop PC. Use a browser to open [https://www.showmyip.com/](https://www.showmyip.com/)

It will display an IPV4 address like: `122.63.67.51` OR an IPV6 address, like `2001:8004:6fe2:30b1:c3fe:02c4:3c50`. Make a note of this IP address.

On the browser connect to the VIP account at VentraIP: `https://vip.ventraip.com.au/login`. As well as a *username* and *password* being required there is 2FA and an authorization code is sent.

Upon logging into this, top level, VIP account: 

* Click on **Websites & Hosting** tab.
* Then, below the tab, click on **Web Hosting** button.
* Then, on the right hand side, click on **Manage** button
* The left-hand column provides a list of items that can be managed. Under the Configuration section, Click on **SSH Access**.
* The SSH Access will display something like:
```
Your hosting account can be enabled for SSH access by allowing the IP address you want to give access to.
Username: cmrailtr
Hostname: s03dd.syd6.hostingplatform.net.au
Port: 2683
This device's IP Address: 122.63.67.51
```
* Confirm that the *This device's IP Address* is the same address as was observer when using **www.showmyip.com/**
* Click the button **ADD IP ADDRESS +**.
* A new screen is displayed to **Add IP Address for SSH Access** with radio buttons to choose:
    * Add my IP address
    * Add my IPV6 address
    * Add a different address
* Select one of the above and click on **Enable SSH Access**.
* On returning to the previous screen the address should now have been added to the *whitelist* table.
* Note that there is an option to Enable IPv6 Management.
  
Finished: Log-out of VIP services account.

## Simple Password access with SSH Config fiel

Example of setting up a PC to have password based SSH into cmrt
```
ian@laptop:~$ ls /home/ian/.ssh
authorized_keys
ian@laptop:~$ cat /home/ian/.ssh/authorized_keys 
ian@laptop:~$ ls /home/ian/.ssh -l
total 0
-rw------- 1 ian ian 0 Dec  3 22:53 authorized_keys
ian@laptop:~$ 


ian@laptop:~$ ssh
ssh          ssh-agent    ssh-copy-id  ssh-keyscan  
ssh-add      ssh-argv0    ssh-keygen   
ian@laptop:~$ ssh

$ apt search ssh | grep install

openssh-client/resolute-updates,resolute-security,now 1:10.2p1-2ubuntu3.8 amd64 [installed,automatic]

===

ian@laptop:~$ sudo apt install --reinstall openssh-client
[sudo: authenticate] Password:      
Summary:                        
  Upgrading: 0, Installing: 0, Reinstalling: 1, Removing: 0, Not Upgrading: 0
  Download size: 936 kB
  Space needed: 0 B / 96.9 GB available

Get:1 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 openssh-client amd64 1:10.2p1-2ubuntu3.8 [936 kB]
Fetched 936 kB in 4s (258 kB/s)                            
(Reading database… 321565 files and directories currently installed.)
Preparing to unpack …/openssh-client_1%3a10.2p1-2ubuntu3.8_amd64.deb…
Unpacking openssh-client (1:10.2p1-2ubuntu3.8) over (1:10.2p1-2ubuntu3.8)…
Setting up openssh-client (1:10.2p1-2ubuntu3.8)…
Processing triggers for man-db (2.13.1-1build1)…
ian@laptop:~$ 

===

ian@laptop:~$ ls /home/ian/.ssh -l
total 0
-rw------- 1 ian ian 0 Dec  3 22:53 authorized_keys
ian@laptop:~$ 


===

[cmrailtr@s03dd ~]$ ls -la .ssh/
total 36
drwx------  3 cmrailtr cmrailtr 4096 May 17  2026 .
drwx--x--x 40 cmrailtr cmrailtr 4096 Dec 19 20:50 ..
-rw-r--r--  1 cmrailtr cmrailtr  381 May 17  2026 authorized_keys
-rw-------  1 cmrailtr cmrailtr 1766 May 17  2026 id_rsa
-rw-r--r--  1 cmrailtr cmrailtr  382 May 17  2026 id_rsa.pub
drwx------  2 cmrailtr cmrailtr 4096 May 17  2026 putty
[cmrailtr@s03dd ~]$

[cmrailtr@s03dd ~]$ cat .ssh/authorized_keys
ssh-rsa AAAAB3NzaC1yc...rGcgyJj
[cmrailtr@s03dd ~]$

[cmrailtr@s03dd ~]$ cat .ssh/id_rsa
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-128-CBC,E675FBC3A0E619BB6023D42FD696AD12

gpqTfuBr
...
UC9xNaGq8so2xToPq8o
-----END RSA PRIVATE KEY-----
[cmrailtr@s03dd ~]$

[cmrailtr@s03dd ~]$ cat .ssh/id_rsa.pub
ssh-rsa AAAAB3...TsTQJjKrGcgyJj
[cmrailtr@s03dd ~]$

===

I have the account and password of a remove server. The server has the files: ~/.ssh/id_rsa and ~/.ssh/id_rsa.pub. I have a fresh install of openssh on my local PC. The local PC .ssh directory is effectively empty :~$ ls /home/ian/.ssh -l
-rw------- 1 ian ian 0 Dec  3 22:53 authorized_keys
How do I setup my local PC's ssh to make an ssh connection to the remote server?

===

Whitelist my IP at Ken's place...

VentraIP Manage -> Configuration --> SSH Access
Username: cmrailtr
Hostname: s03dd.syd6.hostingplatform.net.au
Port: 2683
This device's IP Address: 2001:8004:6ba0:dd30:56a3:9ee6:5a18:23c7

===

ian@laptop:~$ ssh cmrailtr@s03dd.syd6.hostingplatform.net.au -p 2683
The authenticity of host '[s03dd.syd6.hostingplatform.net.au]:2683 ([2400:b800:8::15]:2683)' can't be established.
ED25519 key fingerprint is: SHA256:JxwSeOObTCmRTK6UKaECQfCDAvPbjoRTxnc0EVdsot0
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[s03dd.syd6.hostingplatform.net.au]:2683' (ED25519) to the list of known hosts.
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
cmrailtr@s03dd.syd6.hostingplatform.net.au's password: 
[cmrailtr@s03dd ~]$ 

===

[cmrailtr@s03dd ~]$ ls ~/.ssh/ -l
total 28
-rw-r--r-- 1 cmrailtr cmrailtr  381 May 17  2026 authorized_keys
-rw------- 1 cmrailtr cmrailtr 1766 May 17  2026 id_rsa
-rw-r--r-- 1 cmrailtr cmrailtr  382 May 17  2026 id_rsa.pub
drwx------ 2 cmrailtr cmrailtr 4096 May 17  2026 putty
[cmrailtr@s03dd ~]$ 


===

ian@laptop:~$ ls ~/.ssh/ -l
total 8
-rw------- 1 ian ian   0 Dec  3 22:53 authorized_keys
-rw------- 1 ian ian 806 Dec 20 19:36 known_hosts
-rw-r--r-- 1 ian ian 142 Dec 20 19:36 known_hosts.old
ian@laptop:~$ 

ian@laptop:~$ cat ~/.ssh/known_hosts
|1|PEn7Vh...hI7q9NPp
|1|n8PGQC...JRdqhUPV
|1|tlIktv...BvUrCo2LM=
ian@laptop:~$ 

ian@laptop:~$ cat ~/.ssh/known_hosts.old
|1|PEn7Vh....hI7q9NPp
ian@laptop:~$ 
===

Optional: Add a ~/.ssh/config shortcut

Once working, you can avoid typing user, host, or custom ports every time:

For Option 3 (password-based login), you don't need an identity file at all. Leave IdentityFile and IdentitiesOnly out:

Local PC ~/.ssh/config

Host cmrt
    HostName s03dd.syd6.hostingplatform.net.au
    User cmrailtr
    Port 2683


Set chmod 600 ~/.ssh/config, then connect with ssh my-remote.

===

ian@laptop:~/.ssh$ touch config
ian@laptop:~/.ssh$ ls -l
total 8
-rw------- 1 ian ian   0 Dec  3 22:53 authorized_keys
-rw-rw-r-- 1 ian ian   0 Dec 20 19:53 config
-rw------- 1 ian ian 806 Dec 20 19:36 known_hosts
-rw-r--r-- 1 ian ian 142 Dec 20 19:36 known_hosts.old
ian@laptop:~/.ssh$ chmod 660 config
ian@laptop:~/.ssh$ ls -l
total 8
-rw------- 1 ian ian   0 Dec  3 22:53 authorized_keys
-rw-rw---- 1 ian ian   0 Dec 20 19:53 config
-rw------- 1 ian ian 806 Dec 20 19:36 known_hosts
-rw-r--r-- 1 ian ian 142 Dec 20 19:36 known_hosts.old
ian@laptop:~/.ssh$ chmod 600 config
ian@laptop:~/.ssh$ ls -l
total 8
-rw------- 1 ian ian   0 Dec  3 22:53 authorized_keys
-rw------- 1 ian ian   0 Dec 20 19:53 config
-rw------- 1 ian ian 806 Dec 20 19:36 known_hosts
-rw-r--r-- 1 ian ian 142 Dec 20 19:36 known_hosts.old
ian@laptop:~/.ssh$ 

ian@laptop:~/.ssh$ cat config
Host cmrt
    HostName s03dd.syd6.hostingplatform.net.au
    User cmrailtr
    Port 2683
ian@laptop:~/.ssh$

Use $ ssh -G ssh_config_file_name
===

ssh my-remote
ssh cmrt

ian@laptop:~$ ssh cmrt
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
cmrailtr@s03dd.syd6.hostingplatform.net.au's password: 
[cmrailtr@s03dd ~]$ 
===

Generate a list of options for the config file...
ian@laptop:~/.ssh$ ssh -G cmrt
host cmrt
user cmrailtr
hostname s03dd.syd6.hostingplatform.net.au
port 2683
... 

===

Can the password be included in the ~/.ssh/config file?

No. OpenSSH's ~/.ssh/config does not support a password directive—putting a password in it will cause an error when you try to connect.

That design is intentional: ssh_config is a plain-text client file, so storing credentials there would expose passwords on disk and break SSH's interactive authentication flow.

===

pw: S-12-]

```


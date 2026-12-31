Docs:       https://doc.termux.com
Community:  https://community.termux.com

Working with packages:
 - Search:  pkg search <query>
 - Install: pkg install <package>
 - Upgrade: pkg upgrade

Report issues at https://bugs.termux.com
~ $ pkg update && pkg upgrade -y
Get:1 https://termux.net stable InRelease [1089 B]
Get:2 https://termux.net stable/main aarch64 Packages [253 kB]
Fetched 254 kB in 1s (312 kB/s)
All packages are up to date.
Hit:1 https://termux.net stable InRelease
All packages are up to date.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
~ $ pkg install git unzip -y
unzip is already the newest version (6.0-10).
Installing:
  git

Installing dependencies:
  krb5  ldns  libdb  libedit  libexpat  libresolv-wrapper  openssh  openssh-sftp-server  resolv-conf  termux-auth

Suggested packages:
  perl  termux-services

Summary:
  Upgrading: 0, Installing: 11, Removing: 0, Not Upgrading: 0
  Download size: 7874 kB
  Space needed: 46.6 MB

Get:1 https://termux.net stable/main aarch64 libexpat aarch64 2.8.1 [93.7 kB]
Get:2 https://termux.net stable/main aarch64 git aarch64 2.54.0 [5022 kB]
Get:3 https://termux.net stable/main aarch64 resolv-conf aarch64 1.3 [992 B]
Get:4 https://termux.net stable/main aarch64 libresolv-wrapper aarch64 1.1.7-6 [11.3 kB]
Get:5 https://termux.net stable/main aarch64 libdb aarch64 18.1.40-5 [499 kB]
Get:6 https://termux.net stable/main aarch64 krb5 aarch64 1.22.2 [897 kB]
Get:7 https://termux.net stable/main aarch64 ldns aarch64 1.8.4-1 [303 kB]
Get:8 https://termux.net stable/main aarch64 libedit aarch64 20240517-3.1-1 [79.2 kB]
Get:9 https://termux.net stable/main aarch64 openssh-sftp-server aarch64 10.3p1-1 [55.8 kB]
Get:10 https://termux.net stable/main aarch64 termux-auth aarch64 1.5.0-1 [7020 B]
Get:11 https://termux.net stable/main aarch64 openssh aarch64 10.3p1-1 [905 kB]
Fetched 7874 kB in 1s (5954 kB/s)
Selecting previously unselected package libexpat.
(Reading database ... 3796 files and directories currently installed.)
Preparing to unpack .../00-libexpat_2.8.1_aarch64.deb ...
Unpacking libexpat (2.8.1) ...
Selecting previously unselected package git.
Preparing to unpack .../01-git_2.54.0_aarch64.deb ...
Unpacking git (2.54.0) ...
Selecting previously unselected package resolv-conf.
Preparing to unpack .../02-resolv-conf_1.3_aarch64.deb ...
Unpacking resolv-conf (1.3) ...
Selecting previously unselected package libresolv-wrapper.
Preparing to unpack .../03-libresolv-wrapper_1.1.7-6_aarch64.deb ...
Unpacking libresolv-wrapper (1.1.7-6) ...
Selecting previously unselected package libdb.
Preparing to unpack .../04-libdb_18.1.40-5_aarch64.deb ...
Unpacking libdb (18.1.40-5) ...
Selecting previously unselected package krb5.
Preparing to unpack .../05-krb5_1.22.2_aarch64.deb ...
Unpacking krb5 (1.22.2) ...
Selecting previously unselected package ldns.
Preparing to unpack .../06-ldns_1.8.4-1_aarch64.deb ...
Unpacking ldns (1.8.4-1) ...
Selecting previously unselected package libedit.
Preparing to unpack .../07-libedit_20240517-3.1-1_aarch64.deb ...
Unpacking libedit (20240517-3.1-1) ...
Selecting previously unselected package openssh-sftp-server.
Preparing to unpack .../08-openssh-sftp-server_10.3p1-1_aarch64.deb ...
Unpacking openssh-sftp-server (10.3p1-1) ...
Selecting previously unselected package termux-auth.
Preparing to unpack .../09-termux-auth_1.5.0-1_aarch64.deb ...
Unpacking termux-auth (1.5.0-1) ...
Selecting previously unselected package openssh.
Preparing to unpack .../10-openssh_10.3p1-1_aarch64.deb ...
Unpacking openssh (10.3p1-1) ...
Setting up libedit (20240517-3.1-1) ...
Setting up openssh-sftp-server (10.3p1-1) ...
Setting up resolv-conf (1.3) ...
Setting up ldns (1.8.4-1) ...
Setting up libexpat (2.8.1) ...
Setting up git (2.54.0) ...
Setting up libresolv-wrapper (1.1.7-6) ...
Setting up termux-auth (1.5.0-1) ...
Setting up libdb (18.1.40-5) ...
Setting up krb5 (1.22.2) ...
Setting up openssh (10.3p1-1) ...
Generating public/private rsa key pair.
Your identification has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_rsa_key
Your public key has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_rsa_key.pub
The key fingerprint is:
SHA256:0f4aoNEntNpKBvOSc3SokMwuSlXrQ6Z8nmzuDLhcVXs u0_a333@localhost
The key's randomart image is:
+---[RSA 3072]----+
|                 |
|         .       |
|     . .o .      |
| o .. o+.+       |
|  =.o=+.SEo      |
| .+.*B *.+ .     |
|.o.==+B . . .    |
|+.o *Bo.   o     |
|.o  +B.   .      |
+----[SHA256]-----+
Generating public/private ecdsa key pair.
Your identification has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_ecdsa_key
Your public key has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_ecdsa_key.pub
The key fingerprint is:
SHA256:2CjG/FrjXTt//kV9AE3BEpsQCM1fgRZrignG94igcLY u0_a333@localhost
The key's randomart image is:
+---[ECDSA 256]---+
|      .+ .+++*o. |
|   .    + ooo+o  |
|. + + .  oo.o..  |
|.+ * + O o.    ..|
|. E * * S       +|
|   . o         ..|
|      +   .     .|
|     + o ...  . .|
|    . . . .o.o...|
+----[SHA256]-----+
Generating public/private ed25519 key pair.
Your identification has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_ed25519_key
Your public key has been saved in /data/data/com.termux/files/usr/etc/ssh/ssh_host_ed25519_key.pub
The key fingerprint is:
SHA256:3Hhj0mV4h13bzuPRhBIg6N1OTQRE6wwkKXab2uRiuAk u0_a333@localhost
The key's randomart image is:
+--[ED25519 256]--+
|      .ooo=+o   .|
|    o +o . o.+ oo|
|   . + +..oo* +.o|
|      =..Bo+.o +.|
|   . =  SoO    o+|
|E . + o  +..  . o|
| . + .         . |
|  o              |
|                 |
+----[SHA256]-----+

If you plan to use the 'ssh-agent'
it is recommended to run it as a service.
Run 'pkg i termux-services'
to install the ('runit') service manager

You can enable the ssh-agent service
using 'sv-enable ssh-agent'
You can also enable sshd to autostart
using 'sv-enable sshd'
~ $ termux-setup-storage
~ $ cd ~/storage/downloads
~/storage/downloads $ unzip -o MEDSTUDY_AI_source.zip -d ~/
Archive:  MEDSTUDY_AI_source.zip
   creating: /data/data/com.termux/files/home/medstudy-ai/
   creating: /data/data/com.termux/files/home/medstudy-ai/lib/
  inflating: /data/data/com.termux/files/home/medstudy-ai/lib/supabase.js
   creating: /data/data/com.termux/files/home/medstudy-ai/app/
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/globals.css
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/page.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/layout.js
   creating: /data/data/com.termux/files/home/medstudy-ai/app/api/
   creating: /data/data/com.termux/files/home/medstudy-ai/app/api/study/
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/api/study/route.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/.env.example
  inflating: /data/data/com.termux/files/home/medstudy-ai/README.md
  inflating: /data/data/com.termux/files/home/medstudy-ai/package.json
   creating: /data/data/com.termux/files/home/medstudy-ai/supabase/
  inflating: /data/data/com.termux/files/home/medstudy-ai/supabase/schema.sql
  inflating: /data/data/com.termux/files/home/medstudy-ai/next.config.mjs
~/storage/downloads $ cd ~/medstudy-ai
git init

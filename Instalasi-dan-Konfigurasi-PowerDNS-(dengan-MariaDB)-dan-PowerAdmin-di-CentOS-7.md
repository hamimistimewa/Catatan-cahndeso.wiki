### PENGELANAN POWERDNS

Membuat Sebuah DNS Server adalah hal yang sangat asik, tau kah Anda bahwa ada aplikasi selain BIND yang dapat Anda gunakan untuk membuat sebuah DNS Server aplikasi tersebut bernama PowerDNS, apa itu PowerDNS ?

PowerDNS adalah aplikasi yang dapat Anda gunakan untuk membangun sebuah DNS Server. PowerDNS salah satu aplikasi DNS Server yang handal. 

Perbedaan yang utama dari BIND yaitu kalau PowerDNS menggunakan MySQL sebagai media penyimpanan record DNS, sedangkan BING menggunakan text. Power DNS salah satu aplikasi DNS yang dikenal reliable dari dan diantara aplikasi DNS yang ada.

Pada kesempatan kali ini kami akan sharing bagaimana cara instalasi dan konfigurasi DNS Server menggunakan PowerDNS di sistem Operasi CentOS 7

### STEP 1 : INSTALASI POWERDNS 

1. Langkah yang paling utama yaitu melakukan update pada sistem operasi CentOS 7 dengan mengetikkan perintah `yum update -y`
2. Jika sudah selanjutnya Anda dapat menambahkan repositori epel, berikut perintahnya 
```
yum install epel-release.noarch
```
3. Berikutnya silakan install database MariaDB. Peran dari MariaDB disini yaitu digunakan sebagai backend dari si PowerDNS, berikut perintah untuk instalasinya 
```
yum -y install mariadb-server mariadb
```
Jika sudah pastikan semua service database telah running dan agar database MariaDB dapat otomatis running pada saat Server dalam keadaan down (mati) silakan `enable` service mariadb seperti berikut ini 
```
[root@serv ~]# systemctl enable mariadb.service
Created symlink from /etc/systemd/system/multi-user.target.wants/mariadb.service to /usr/lib/systemd/system/mariadb.service.
[root@serv ~]# systemctl start mariadb.service
[root@serv ~]# systemctl status mariadb.servicce
[root@serv ~]# systemctl status mariadb.service
● mariadb.service - MariaDB database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: disabled)
   Active: active (running) since Sab 2018-12-22 10:14:34 WIB; 13s ago
  Process: 1461 ExecStartPost=/usr/libexec/mariadb-wait-ready $MAINPID (code=exited, status=0/SUCCESS)
  Process: 1382 ExecStartPre=/usr/libexec/mariadb-prepare-db-dir %n (code=exited, status=0/SUCCESS)
 Main PID: 1460 (mysqld_safe)
   CGroup: /system.slice/mariadb.service
           ├─1460 /bin/sh /usr/bin/mysqld_safe --basedir=/usr
           └─1621 /usr/libexec/mysqld --basedir=/usr --datadir=/var/lib/mysql --plugin-dir=/usr/lib64/mysql/plugin --log-error=/var/log/mariadb/mariadb.log --pid-file=/var/run/mariadb/mariadb.pid --socket=/var/lib/mysql/mysql.sock

Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: MySQL manual for more instructions.
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: Please report any problems at http://mariadb.org/jira
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: The latest information about MariaDB is available at http://mariadb.org/.
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: You can find additional information about the MySQL part at:
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: http://dev.mysql.com
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: Consider joining MariaDB's strong and vibrant community:
Des 22 10:14:32 serv.infone.info mariadb-prepare-db-dir[1382]: https://mariadb.org/get-involved/
Des 22 10:14:32 serv.infone.info mysqld_safe[1460]: 181222 10:14:32 mysqld_safe Logging to '/var/log/mariadb/mariadb.log'.
Des 22 10:14:32 serv.infone.info mysqld_safe[1460]: 181222 10:14:32 mysqld_safe Starting mysqld daemon with databases from /var/lib/mysql
Des 22 10:14:34 serv.infone.info systemd[1]: Started MariaDB database server.
[root@serv ~]# 
```
Selanjutnya melakukan konfigurasi database MariaDB dengan menjalankan baris perintah sebagai berikut 
```
[root@serv ~]# 
[root@serv ~]# mysql_secure_installation 

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none): 
OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

Set root password? [Y/n] 
New password: 
Re-enter new password: 
Password updated successfully!
Reloading privilege tables..
 ... Success!


By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] 
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] 
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] 
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] 
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
[root@serv ~]#
```
4. Setelah instalasi dan konfigurasi Database MariaDB telah berjalan dengan sempurna, selanjutnya Anda dapat melanjutnya ke tahap pemasangan PowerDNS, berikut perintahnya 
```
yum -y install pdns pdns-backend-mysql
```
5. Secara default file konfigurasi untuk PowerDNS berada di `/etc/pdns/pdns.conf`, namun sebelum kita melakukan konfigurasi pada powerdns, kami menyarankan Anda untuk menyiapkan terlebih dahulu database MariaDB untuk PowerDNS. Langkah pertama yang dilakukan yaitu silakan akses MariaDB dan membuat database dengan powerdns, disini kami akan memberikan nama database sebagai powerdns.

```
[root@serv ~]# 
[root@serv ~]# mysql -u root -p
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 13
Server version: 5.5.60-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE powerdns;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]>  GRANT ALL ON powerdns.* TO 'powerdns'@'localhost' IDENTIFIED BY 'ISIKAN_PASSWORD';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> GRANT ALL ON powerdns.* TO 'powerdns'@'serv.hamimaja' IDENTIFIED BY 'ISIKAN_PASSWORD';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> 
MariaDB [(none)]> 
MariaDB [(none)]> USE powerdns;
Database changed
MariaDB [powerdns]> CREATE TABLE domains (
    -> id INT auto_increment,
    -> name VARCHAR(255) NOT NULL,
    -> master VARCHAR(128) DEFAULT NULL,
    -> last_check INT DEFAULT NULL,
    -> type VARCHAR(6) NOT NULL,
    -> notified_serial INT DEFAULT NULL,
    -> account VARCHAR(40) DEFAULT NULL,
    -> primary key (id)
    -> );
Query OK, 0 rows affected (0.01 sec)

MariaDB [powerdns]> CREATE UNIQUE INDEX name_index ON domains(name);
Query OK, 0 rows affected (0.07 sec)
Records: 0  Duplicates: 0  Warnings: 0

MariaDB [powerdns]> CREATE TABLE records (
    -> id INT auto_increment,
    -> domain_id INT DEFAULT NULL,
    -> name VARCHAR(255) DEFAULT NULL,
    -> type VARCHAR(6) DEFAULT NULL,
    -> content VARCHAR(255) DEFAULT NULL,
    -> ttl INT DEFAULT NULL,
    -> prio INT DEFAULT NULL,
    -> change_date INT DEFAULT NULL,
    -> primary key(id)
    -> );
Query OK, 0 rows affected (0.01 sec)

MariaDB [powerdns]> 
MariaDB [powerdns]> 
MariaDB [powerdns]> CREATE INDEX rec_name_index ON records(name);
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

MariaDB [powerdns]> CREATE INDEX nametype_index ON records(name,type);
Query OK, 0 rows affected (0.06 sec)
Records: 0  Duplicates: 0  Warnings: 0

MariaDB [powerdns]> CREATE INDEX domain_id ON records(domain_id);
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

MariaDB [powerdns]> 
MariaDB [powerdns]> 
MariaDB [powerdns]> CREATE TABLE supermasters (
    -> ip VARCHAR(25) NOT NULL,
    -> nameserver VARCHAR(255) NOT NULL,
    -> account VARCHAR(40) DEFAULT NULL
    -> );
Query OK, 0 rows affected (0.01 sec)

MariaDB [powerdns]> 
MariaDB [powerdns]> 
MariaDB [powerdns]> quit;
Bye
[root@serv ~]# 
[root@serv ~]# 
```

6. Konfigurasi PowerDNS silakan buka file `pdns.conf` yang berada di direktori `/etc/pdns` menggunakan editor yang Anda sukai misalnya `vi, vim atau nano` seperti berikut ini 
```
vim /etc/pdns/pdns.conf 
```
Setelah itu carilah baris seperti di bawah ini
```
#################################
# launch        Which backends to launch and order to query them in
#
launch=bind
```
Setelah itu masukkan konfigurasi berikut 
```
#################################
# launch        Which backends to launch and order to query them in
#
# launch=
launch=gmysql
gmysql-host=localhost
gmysql-user=powerdns
gmysql-password=user-pass
gmysql-dbname=powerdns
```
Jika sudah silakan simpan konfigurasi PowerDNS tersebut. Selanjutnya silakan `enable` dan pastikan semua service PowerDNS telah running (berjalan) dengan baik. Seperti berikut perintahnya 
```
[root@serv ~]# systemctl enable pdns.service
Created symlink from /etc/systemd/system/multi-user.target.wants/pdns.service to /usr/lib/systemd/system/pdns.service.
[root@serv ~]# systemctl start pdns.service
[root@serv ~]# systemctl status pdns.service
● pdns.service - PowerDNS Authoritative Server
   Loaded: loaded (/usr/lib/systemd/system/pdns.service; enabled; vendor preset: disabled)
   Active: active (running) since Sab 2018-12-22 10:53:47 WIB; 8s ago
     Docs: man:pdns_server(1)
           man:pdns_control(1)
           https://doc.powerdns.com
 Main PID: 1857 (pdns_server)
   CGroup: /system.slice/pdns.service
           └─1857 /usr/sbin/pdns_server --guardian=no --daemon=no --disable-syslog --write-pid=no

Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 UDPv6 server bound to [::]:53
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 TCP server bound to 0.0.0.0:53
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 TCPv6 server bound to [::]:53
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 PowerDNS Authoritative Server 4.0.6 (C) 2001-2017 PowerDNS.COM BV
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 Using 64-bits mode. Built using gcc 4.8.5 20150623 (Red Hat 4.8.5-36).
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 PowerDNS comes with ABSOLUTELY NO WARRANTY. This is free software, and you are welcome to redistribute it according to the terms of the GPL version 2.
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 Creating backend connection for TCP
Des 22 10:53:47 serv.infone.info systemd[1]: Started PowerDNS Authoritative Server.
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 About to create 3 backend threads for UDP
Des 22 10:53:47 serv.infone.info pdns_server[1857]: Dec 22 10:53:47 Done launching threads, ready to distribute questions
[root@serv ~]# 
```
Sampai pada step ini PowerDNS telah berhasil di install dan berjalan dengan baik. 

### STEP 2 : INSTALASI POWERADMIN 

PowerAdmin disini digunakan untuk melakukan Manage (mengelola) PowerDNS menggunanakan media web, dengan demikian kiat perlua menginstall webserver apache dan beberapa modul PHP yang dibutuhkan oleh PowerAdmin. 

Berikut tahapan - tahapan instalasinya : 

1. Instal webserver apache (httpd) dan beberapa modul php berikut 
```
yum install httpd php php-devel php-gd php-imap php-ldap php-mysql php-odbc php-pear php-xml php-xmlrpc php-mbstring php-mcrypt php-mhash gettext
```
2. PowerAdmin juga membutuhkan 2 paket `PEAR`, jadi silakan intall paket yang dibutuhkan tersebut, berikut perintahnya 
```
yum -y install php-pear-DB php-pear-MDB2-Driver-mysql
```
Jika sudah, selanjutnya memastikan semua service apache telah berjalan dengan normal berikut perintahnya 
```
[root@serv ~]# systemctl enable httpd.service
Created symlink from /etc/systemd/system/multi-user.target.wants/httpd.service to /usr/lib/systemd/system/httpd.service.
[root@serv ~]# systemctl start httpd.service
[root@serv ~]# systemctl status httpd.service
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
   Active: active (running) since Sab 2018-12-22 11:05:09 WIB; 4s ago
     Docs: man:httpd(8)
           man:apachectl(8)
 Main PID: 2048 (httpd)
   Status: "Processing requests..."
   CGroup: /system.slice/httpd.service
           ├─2048 /usr/sbin/httpd -DFOREGROUND
           ├─2050 /usr/sbin/httpd -DFOREGROUND
           ├─2051 /usr/sbin/httpd -DFOREGROUND
           ├─2052 /usr/sbin/httpd -DFOREGROUND
           ├─2053 /usr/sbin/httpd -DFOREGROUND
           └─2054 /usr/sbin/httpd -DFOREGROUND

Des 22 11:05:09 serv.infone.info systemd[1]: Starting The Apache HTTP Server...
Des 22 11:05:09 serv.infone.info httpd[2048]: AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using serv.infone.info. Set the 'ServerName' directive globally to suppress this message
Des 22 11:05:09 serv.infone.info systemd[1]: Started The Apache HTTP Server.
[root@serv ~]# 
```
3. Saat ini semua persyaratan telah terpenuhi selanjutnya Anda dapat mengunduh terlebih dahulu paket PowerAdmin, sebelum itu silakan pindah ke direktori default webserver apache yang berada di '/var/www/html`. Seperti berikut ini : 

```
[root@serv ~]# 
[root@serv ~]# cd /var/www/html/
[root@serv html]# wget http://downloads.sourceforge.net/project/poweradmin/poweradmin-2.1.7.tgz
--2018-12-22 11:11:43--  http://downloads.sourceforge.net/project/poweradmin/poweradmin-2.1.7.tgz
Resolving downloads.sourceforge.net (downloads.sourceforge.net)... 216.105.38.13
Connecting to downloads.sourceforge.net (downloads.sourceforge.net)|216.105.38.13|:80... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://nchc.dl.sourceforge.net/project/poweradmin/poweradmin-2.1.7.tgz [following]
--2018-12-22 11:11:44--  https://nchc.dl.sourceforge.net/project/poweradmin/poweradmin-2.1.7.tgz
Resolving nchc.dl.sourceforge.net (nchc.dl.sourceforge.net)... 211.79.60.17, 2001:e10:ffff:1f02::17
Connecting to nchc.dl.sourceforge.net (nchc.dl.sourceforge.net)|211.79.60.17|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 296469 (290K) [application/octet-stream]
Saving to: ‘poweradmin-2.1.7.tgz’

100%[========================================================================================================================================================================================================================================>] 296.469      215KB/s   in 1,3s   

2018-12-22 11:11:47 (215 KB/s) - ‘poweradmin-2.1.7.tgz’ saved [296469/296469]

[root@serv html]# 
[root@serv html]# 
[root@serv html]#  tar xfv poweradmin-2.1.7.tgz
poweradmin-2.1.7/
poweradmin-2.1.7/.gitignore
poweradmin-2.1.7/LICENSE
poweradmin-2.1.7/README.md
poweradmin-2.1.7/add_perm_templ.php
poweradmin-2.1.7/add_record.php
poweradmin-2.1.7/add_supermaster.php
 
........
````

Jika sudah selanjutnya Anda dapat mengakses poweradmin dengan mengetikkan URL berikut http://IP_SERVER/poweradmin-2.1.7/install/ pada browser Laptop/Komputer Anda
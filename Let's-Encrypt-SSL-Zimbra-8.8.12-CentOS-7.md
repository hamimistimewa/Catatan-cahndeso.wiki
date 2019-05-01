Berikut langkah - langkah instalasi dan pemasangan SSL Let's Encrypt Zimbra 8.8.12:

1. Silakan masuk ke user zimbra dan jalankan beberapa perintah berikut

```
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# su - zimbra
Last login: Rab Mei  1 03:01:48 WIB 2019 on pts/0
[zimbra@mail ~]$ zmproxyctl stop
Stopping proxy...done.
[zimbra@mail ~]$ 
[zimbra@mail ~]$ zmmailboxdctl stop
Stopping mailboxd...done.
[zimbra@mail ~]$ 
[zimbra@mail ~]$ 
[zimbra@mail ~]$ exit
logout
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
```
2. Install git 

```
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# cd
[root@mail ~]# 
[root@mail ~]# yum install git -y
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: centos.biz.net.id
 * extras: mirror.dionipe.net
 * updates: centos.biz.net.id
Resolving Dependencies
--> Running transaction check
---> Package git.x86_64 0:1.8.3.1-20.el7 will be installed
--> Processing Dependency: perl-Git = 1.8.3.1-20.el7 for package: git-1.8.3.1-20.el7.x86_64
--> Processing Dependency: perl(Term::ReadKey) for package: git-1.8.3.1-20.el7.x86_64
--> Processing Dependency: perl(Git) for package: git-1.8.3.1-20.el7.x86_64
--> Processing Dependency: perl(Error) for package: git-1.8.3.1-20.el7.x86_64
--> Running transaction check
---> Package perl-Error.noarch 1:0.17020-2.el7 will be installed
---> Package perl-Git.noarch 0:1.8.3.1-20.el7 will be installed
---> Package perl-TermReadKey.x86_64 0:2.30-20.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================================================
 Package                        Arch                 Version                         Repository             Size
=================================================================================================================
Installing:
 git                            x86_64               1.8.3.1-20.el7                  updates               4.4 M
Installing for dependencies:
 perl-Error                     noarch               1:0.17020-2.el7                 base                   32 k
 perl-Git                       noarch               1.8.3.1-20.el7                  updates                55 k
 perl-TermReadKey               x86_64               2.30-20.el7                     base                   31 k

Transaction Summary
=================================================================================================================
Install  1 Package (+3 Dependent packages)

Total download size: 4.5 M
Installed size: 22 M
Downloading packages:
(1/4): perl-Error-0.17020-2.el7.noarch.rpm                                                |  32 kB  00:00:00     
(2/4): perl-TermReadKey-2.30-20.el7.x86_64.rpm                                            |  31 kB  00:00:00     
(3/4): perl-Git-1.8.3.1-20.el7.noarch.rpm                                                 |  55 kB  00:00:00     
(4/4): git-1.8.3.1-20.el7.x86_64.rpm                                                      | 4.4 MB  00:00:00     
-----------------------------------------------------------------------------------------------------------------
Total                                                                             18 MB/s | 4.5 MB  00:00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : 1:perl-Error-0.17020-2.el7.noarch                                                             1/4 
  Installing : perl-TermReadKey-2.30-20.el7.x86_64                                                           2/4 
  Installing : git-1.8.3.1-20.el7.x86_64                                                                     3/4 
  Installing : perl-Git-1.8.3.1-20.el7.noarch                                                                4/4 
  Verifying  : perl-Git-1.8.3.1-20.el7.noarch                                                                1/4 
  Verifying  : 1:perl-Error-0.17020-2.el7.noarch                                                             2/4 
  Verifying  : git-1.8.3.1-20.el7.x86_64                                                                     3/4 
  Verifying  : perl-TermReadKey-2.30-20.el7.x86_64                                                           4/4 

Installed:
  git.x86_64 0:1.8.3.1-20.el7                                                                                    

Dependency Installed:
  perl-Error.noarch 1:0.17020-2.el7   perl-Git.noarch 0:1.8.3.1-20.el7   perl-TermReadKey.x86_64 0:2.30-20.el7  

Complete!
[root@mail ~]# 
```

3. Clone Let's Encrypt
```
[root@mail ~]# 
[root@mail ~]# git clone https://github.com/letsencrypt/letsencrypt
Cloning into 'letsencrypt'...
remote: Enumerating objects: 64595, done.
remote: Total 64595 (delta 0), reused 0 (delta 0), pack-reused 64595
Receiving objects: 100% (64595/64595), 21.35 MiB | 4.61 MiB/s, done.
Resolving deltas: 100% (47214/47214), done.
[root@mail ~]# 
```
4. Pindah ke direktori Let's Encrypt dan run Let's Encrypt beserta isikan nama domain untuk mail server Anda
```
[root@mail ~]# 
[root@mail ~]# cd letsencrypt/
[root@mail letsencrypt]# 
[root@mail letsencrypt]# ./letsencrypt-auto certonly --standalone -d mail.hamim.web.id
Bootstrapping dependencies for RedHat-based OSes... (you can skip this with --no-bootstrap)
yum is /usr/bin/yum
yum is hashed (/usr/bin/yum)
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: centos.biz.net.id
 * extras: mirror.dionipe.net
 * updates: centos.biz.net.id
Package 1:openssl-1.0.2k-16.el7_6.1.x86_64 already installed and latest version
Package ca-certificates-2018.2.22-70.0.el7_5.noarch already installed and latest version
No package python-pip available.
Resolving Dependencies
--> Running transaction check
---> Package augeas-libs.x86_64 0:1.4.0-6.el7_6.1 will be installed
---> Package gcc.x86_64 0:4.8.5-36.el7_6.2 will be installed
--> Processing Dependency: libgomp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
--> Processing Dependency: cpp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
--> Processing Dependency: libmpfr.so.4()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
--> Processing Dependency: libmpc.so.3()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
--> Processing Dependency: libgomp.so.1()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
---> Package libffi-devel.x86_64 0:3.0.13-18.el7 will be installed
---> Package openssl-devel.x86_64 1:1.0.2k-16.el7_6.1 will be installed
--> Processing Dependency: zlib-devel(x86-64) for package: 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64
--> Processing Dependency: krb5-devel(x86-64) for package: 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64
---> Package python-devel.x86_64 0:2.7.5-77.el7_6 will be installed
---> Package python-tools.x86_64 0:2.7.5-77.el7_6 will be installed
--> Processing Dependency: tkinter = 2.7.5-77.el7_6 for package: python-tools-2.7.5-77.el7_6.x86_64
---> Package python-virtualenv.noarch 0:15.1.0-2.el7 will be installed
--> Processing Dependency: python-setuptools for package: python-virtualenv-15.1.0-2.el7.noarch
---> Package redhat-rpm-config.noarch 0:9.1.0-87.el7.centos will be installed
--> Processing Dependency: dwz >= 0.4 for package: redhat-rpm-config-9.1.0-87.el7.centos.noarch
--> Processing Dependency: zip for package: redhat-rpm-config-9.1.0-87.el7.centos.noarch
--> Processing Dependency: perl-srpm-macros for package: redhat-rpm-config-9.1.0-87.el7.centos.noarch
--> Running transaction check
---> Package cpp.x86_64 0:4.8.5-36.el7_6.2 will be installed
---> Package dwz.x86_64 0:0.11-3.el7 will be installed
---> Package krb5-devel.x86_64 0:1.15.1-37.el7_6 will be installed
--> Processing Dependency: libkadm5(x86-64) = 1.15.1-37.el7_6 for package: krb5-devel-1.15.1-37.el7_6.x86_64
--> Processing Dependency: libverto-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
--> Processing Dependency: libselinux-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
--> Processing Dependency: libcom_err-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
--> Processing Dependency: keyutils-libs-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
---> Package libgomp.x86_64 0:4.8.5-36.el7_6.2 will be installed
---> Package libmpc.x86_64 0:1.0.1-3.el7 will be installed
---> Package mpfr.x86_64 0:3.1.1-4.el7 will be installed
---> Package perl-srpm-macros.noarch 0:1-8.el7 will be installed
---> Package python-setuptools.noarch 0:0.9.8-7.el7 will be installed
--> Processing Dependency: python-backports-ssl_match_hostname for package: python-setuptools-0.9.8-7.el7.noarch
---> Package tkinter.x86_64 0:2.7.5-77.el7_6 will be installed
--> Processing Dependency: libtk8.5.so()(64bit) for package: tkinter-2.7.5-77.el7_6.x86_64
--> Processing Dependency: libtcl8.5.so()(64bit) for package: tkinter-2.7.5-77.el7_6.x86_64
--> Processing Dependency: libX11.so.6()(64bit) for package: tkinter-2.7.5-77.el7_6.x86_64
--> Processing Dependency: libTix.so()(64bit) for package: tkinter-2.7.5-77.el7_6.x86_64
---> Package zip.x86_64 0:3.0-11.el7 will be installed
---> Package zlib-devel.x86_64 0:1.2.7-18.el7 will be installed
--> Running transaction check
---> Package keyutils-libs-devel.x86_64 0:1.5.8-3.el7 will be installed
---> Package libX11.x86_64 0:1.6.5-2.el7 will be installed
--> Processing Dependency: libX11-common >= 1.6.5-2.el7 for package: libX11-1.6.5-2.el7.x86_64
--> Processing Dependency: libxcb.so.1()(64bit) for package: libX11-1.6.5-2.el7.x86_64
---> Package libcom_err-devel.x86_64 0:1.42.9-13.el7 will be installed
---> Package libkadm5.x86_64 0:1.15.1-37.el7_6 will be installed
---> Package libselinux-devel.x86_64 0:2.5-14.1.el7 will be installed
--> Processing Dependency: libsepol-devel(x86-64) >= 2.5-10 for package: libselinux-devel-2.5-14.1.el7.x86_64
--> Processing Dependency: pkgconfig(libsepol) for package: libselinux-devel-2.5-14.1.el7.x86_64
--> Processing Dependency: pkgconfig(libpcre) for package: libselinux-devel-2.5-14.1.el7.x86_64
---> Package libverto-devel.x86_64 0:0.2.5-4.el7 will be installed
---> Package python-backports-ssl_match_hostname.noarch 0:3.5.0.1-1.el7 will be installed
--> Processing Dependency: python-ipaddress for package: python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch
--> Processing Dependency: python-backports for package: python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch
---> Package tcl.x86_64 1:8.5.13-8.el7 will be installed
---> Package tix.x86_64 1:8.4.3-12.el7 will be installed
---> Package tk.x86_64 1:8.5.13-6.el7 will be installed
--> Processing Dependency: libfreetype.so.6()(64bit) for package: 1:tk-8.5.13-6.el7.x86_64
--> Processing Dependency: libXft.so.2()(64bit) for package: 1:tk-8.5.13-6.el7.x86_64
--> Running transaction check
---> Package freetype.x86_64 0:2.8-12.el7_6.1 will be installed
--> Processing Dependency: libpng15.so.15(PNG15_0)(64bit) for package: freetype-2.8-12.el7_6.1.x86_64
--> Processing Dependency: libpng15.so.15()(64bit) for package: freetype-2.8-12.el7_6.1.x86_64
---> Package libX11-common.noarch 0:1.6.5-2.el7 will be installed
---> Package libXft.x86_64 0:2.3.2-2.el7 will be installed
--> Processing Dependency: fontconfig >= 2.2-1 for package: libXft-2.3.2-2.el7.x86_64
--> Processing Dependency: libfontconfig.so.1()(64bit) for package: libXft-2.3.2-2.el7.x86_64
--> Processing Dependency: libXrender.so.1()(64bit) for package: libXft-2.3.2-2.el7.x86_64
---> Package libsepol-devel.x86_64 0:2.5-10.el7 will be installed
---> Package libxcb.x86_64 0:1.13-1.el7 will be installed
--> Processing Dependency: libXau.so.6()(64bit) for package: libxcb-1.13-1.el7.x86_64
---> Package pcre-devel.x86_64 0:8.32-17.el7 will be installed
---> Package python-backports.x86_64 0:1.0-8.el7 will be installed
---> Package python-ipaddress.noarch 0:1.0.16-2.el7 will be installed
--> Running transaction check
---> Package fontconfig.x86_64 0:2.13.0-4.3.el7 will be installed
--> Processing Dependency: fontpackages-filesystem for package: fontconfig-2.13.0-4.3.el7.x86_64
--> Processing Dependency: dejavu-sans-fonts for package: fontconfig-2.13.0-4.3.el7.x86_64
---> Package libXau.x86_64 0:1.0.8-2.1.el7 will be installed
---> Package libXrender.x86_64 0:0.9.10-1.el7 will be installed
---> Package libpng.x86_64 2:1.5.13-7.el7_2 will be installed
--> Running transaction check
---> Package dejavu-sans-fonts.noarch 0:2.33-6.el7 will be installed
--> Processing Dependency: dejavu-fonts-common = 2.33-6.el7 for package: dejavu-sans-fonts-2.33-6.el7.noarch
---> Package fontpackages-filesystem.noarch 0:1.44-8.el7 will be installed
--> Running transaction check
---> Package dejavu-fonts-common.noarch 0:2.33-6.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================================================
 Package                                     Arch           Version                        Repository       Size
=================================================================================================================
Installing:
 augeas-libs                                 x86_64         1.4.0-6.el7_6.1                updates         355 k
 gcc                                         x86_64         4.8.5-36.el7_6.2               updates          16 M
 libffi-devel                                x86_64         3.0.13-18.el7                  base             23 k
 openssl-devel                               x86_64         1:1.0.2k-16.el7_6.1            updates         1.5 M
 python-devel                                x86_64         2.7.5-77.el7_6                 updates         398 k
 python-tools                                x86_64         2.7.5-77.el7_6                 updates         856 k
 python-virtualenv                           noarch         15.1.0-2.el7                   base            1.7 M
 redhat-rpm-config                           noarch         9.1.0-87.el7.centos            base             81 k
Installing for dependencies:
 cpp                                         x86_64         4.8.5-36.el7_6.2               updates         5.9 M
 dejavu-fonts-common                         noarch         2.33-6.el7                     base             64 k
 dejavu-sans-fonts                           noarch         2.33-6.el7                     base            1.4 M
 dwz                                         x86_64         0.11-3.el7                     base             99 k
 fontconfig                                  x86_64         2.13.0-4.3.el7                 base            254 k
 fontpackages-filesystem                     noarch         1.44-8.el7                     base            9.9 k
 freetype                                    x86_64         2.8-12.el7_6.1                 updates         380 k
 keyutils-libs-devel                         x86_64         1.5.8-3.el7                    base             37 k
 krb5-devel                                  x86_64         1.15.1-37.el7_6                updates         271 k
 libX11                                      x86_64         1.6.5-2.el7                    base            606 k
 libX11-common                               noarch         1.6.5-2.el7                    base            164 k
 libXau                                      x86_64         1.0.8-2.1.el7                  base             29 k
 libXft                                      x86_64         2.3.2-2.el7                    base             58 k
 libXrender                                  x86_64         0.9.10-1.el7                   base             26 k
 libcom_err-devel                            x86_64         1.42.9-13.el7                  base             31 k
 libgomp                                     x86_64         4.8.5-36.el7_6.2               updates         158 k
 libkadm5                                    x86_64         1.15.1-37.el7_6                updates         178 k
 libmpc                                      x86_64         1.0.1-3.el7                    base             51 k
 libpng                                      x86_64         2:1.5.13-7.el7_2               base            213 k
 libselinux-devel                            x86_64         2.5-14.1.el7                   base            187 k
 libsepol-devel                              x86_64         2.5-10.el7                     base             77 k
 libverto-devel                              x86_64         0.2.5-4.el7                    base             12 k
 libxcb                                      x86_64         1.13-1.el7                     base            214 k
 mpfr                                        x86_64         3.1.1-4.el7                    base            203 k
 pcre-devel                                  x86_64         8.32-17.el7                    base            480 k
 perl-srpm-macros                            noarch         1-8.el7                        base            4.6 k
 python-backports                            x86_64         1.0-8.el7                      base            5.8 k
 python-backports-ssl_match_hostname         noarch         3.5.0.1-1.el7                  base             13 k
 python-ipaddress                            noarch         1.0.16-2.el7                   base             34 k
 python-setuptools                           noarch         0.9.8-7.el7                    base            397 k
 tcl                                         x86_64         1:8.5.13-8.el7                 base            1.9 M
 tix                                         x86_64         1:8.4.3-12.el7                 base            254 k
 tk                                          x86_64         1:8.5.13-6.el7                 base            1.4 M
 tkinter                                     x86_64         2.7.5-77.el7_6                 updates         326 k
 zip                                         x86_64         3.0-11.el7                     base            260 k
 zlib-devel                                  x86_64         1.2.7-18.el7                   base             50 k

Transaction Summary
=================================================================================================================
Install  8 Packages (+36 Dependent packages)

Total download size: 37 M
Installed size: 91 M
Downloading packages:
(1/44): augeas-libs-1.4.0-6.el7_6.1.x86_64.rpm                                            | 355 kB  00:00:00     
(2/44): dwz-0.11-3.el7.x86_64.rpm                                                         |  99 kB  00:00:00     
(3/44): dejavu-fonts-common-2.33-6.el7.noarch.rpm                                         |  64 kB  00:00:00     
(4/44): dejavu-sans-fonts-2.33-6.el7.noarch.rpm                                           | 1.4 MB  00:00:00     
(5/44): fontpackages-filesystem-1.44-8.el7.noarch.rpm                                     | 9.9 kB  00:00:00     
(6/44): fontconfig-2.13.0-4.3.el7.x86_64.rpm                                              | 254 kB  00:00:00     
(7/44): keyutils-libs-devel-1.5.8-3.el7.x86_64.rpm                                        |  37 kB  00:00:00     
(8/44): freetype-2.8-12.el7_6.1.x86_64.rpm                                                | 380 kB  00:00:00     
(9/44): krb5-devel-1.15.1-37.el7_6.x86_64.rpm                                             | 271 kB  00:00:00     
(10/44): cpp-4.8.5-36.el7_6.2.x86_64.rpm                                                  | 5.9 MB  00:00:00     
(11/44): libX11-1.6.5-2.el7.x86_64.rpm                                                    | 606 kB  00:00:00     
(12/44): libX11-common-1.6.5-2.el7.noarch.rpm                                             | 164 kB  00:00:00     
(13/44): libXft-2.3.2-2.el7.x86_64.rpm                                                    |  58 kB  00:00:00     
(14/44): libXau-1.0.8-2.1.el7.x86_64.rpm                                                  |  29 kB  00:00:00     
(15/44): libcom_err-devel-1.42.9-13.el7.x86_64.rpm                                        |  31 kB  00:00:00     
(16/44): libXrender-0.9.10-1.el7.x86_64.rpm                                               |  26 kB  00:00:00     
(17/44): libmpc-1.0.1-3.el7.x86_64.rpm                                                    |  51 kB  00:00:00     
(18/44): libkadm5-1.15.1-37.el7_6.x86_64.rpm                                              | 178 kB  00:00:00     
(19/44): libpng-1.5.13-7.el7_2.x86_64.rpm                                                 | 213 kB  00:00:00     
(20/44): libselinux-devel-2.5-14.1.el7.x86_64.rpm                                         | 187 kB  00:00:00     
(21/44): libverto-devel-0.2.5-4.el7.x86_64.rpm                                            |  12 kB  00:00:00     
(22/44): libxcb-1.13-1.el7.x86_64.rpm                                                     | 214 kB  00:00:00     
(23/44): libsepol-devel-2.5-10.el7.x86_64.rpm                                             |  77 kB  00:00:00     
(24/44): libffi-devel-3.0.13-18.el7.x86_64.rpm                                            |  23 kB  00:00:00     
(25/44): mpfr-3.1.1-4.el7.x86_64.rpm                                                      | 203 kB  00:00:00     
(26/44): libgomp-4.8.5-36.el7_6.2.x86_64.rpm                                              | 158 kB  00:00:00     
(27/44): perl-srpm-macros-1-8.el7.noarch.rpm                                              | 4.6 kB  00:00:00     
(28/44): python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch.rpm                     |  13 kB  00:00:00     
(29/44): openssl-devel-1.0.2k-16.el7_6.1.x86_64.rpm                                       | 1.5 MB  00:00:00     
(30/44): python-ipaddress-1.0.16-2.el7.noarch.rpm                                         |  34 kB  00:00:00     
(31/44): python-devel-2.7.5-77.el7_6.x86_64.rpm                                           | 398 kB  00:00:00     
(32/44): pcre-devel-8.32-17.el7.x86_64.rpm                                                | 480 kB  00:00:00     
(33/44): python-setuptools-0.9.8-7.el7.noarch.rpm                                         | 397 kB  00:00:00     
(34/44): redhat-rpm-config-9.1.0-87.el7.centos.noarch.rpm                                 |  81 kB  00:00:00     
(35/44): python-backports-1.0-8.el7.x86_64.rpm                                            | 5.8 kB  00:00:00     
(36/44): tix-8.4.3-12.el7.x86_64.rpm                                                      | 254 kB  00:00:00     
(37/44): tcl-8.5.13-8.el7.x86_64.rpm                                                      | 1.9 MB  00:00:00     
(38/44): tkinter-2.7.5-77.el7_6.x86_64.rpm                                                | 326 kB  00:00:00     
(39/44): gcc-4.8.5-36.el7_6.2.x86_64.rpm                                                  |  16 MB  00:00:00     
(40/44): zip-3.0-11.el7.x86_64.rpm                                                        | 260 kB  00:00:00     
(41/44): python-tools-2.7.5-77.el7_6.x86_64.rpm                                           | 856 kB  00:00:00     
(42/44): tk-8.5.13-6.el7.x86_64.rpm                                                       | 1.4 MB  00:00:00     
(43/44): python-virtualenv-15.1.0-2.el7.noarch.rpm                                        | 1.7 MB  00:00:00     
(44/44): zlib-devel-1.2.7-18.el7.x86_64.rpm                                               |  50 kB  00:00:00     
-----------------------------------------------------------------------------------------------------------------
Total                                                                             44 MB/s |  37 MB  00:00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : mpfr-3.1.1-4.el7.x86_64                                                                      1/44 
  Installing : 1:tcl-8.5.13-8.el7.x86_64                                                                    2/44 
  Installing : libmpc-1.0.1-3.el7.x86_64                                                                    3/44 
  Installing : fontpackages-filesystem-1.44-8.el7.noarch                                                    4/44 
  Installing : dejavu-fonts-common-2.33-6.el7.noarch                                                        5/44 
  Installing : dejavu-sans-fonts-2.33-6.el7.noarch                                                          6/44 
  Installing : cpp-4.8.5-36.el7_6.2.x86_64                                                                  7/44 
  Installing : dwz-0.11-3.el7.x86_64                                                                        8/44 
  Installing : python-ipaddress-1.0.16-2.el7.noarch                                                         9/44 
  Installing : libX11-common-1.6.5-2.el7.noarch                                                            10/44 
  Installing : zip-3.0-11.el7.x86_64                                                                       11/44 
  Installing : libkadm5-1.15.1-37.el7_6.x86_64                                                             12/44 
  Installing : libXau-1.0.8-2.1.el7.x86_64                                                                 13/44 
  Installing : libxcb-1.13-1.el7.x86_64                                                                    14/44 
  Installing : libX11-1.6.5-2.el7.x86_64                                                                   15/44 
  Installing : libXrender-0.9.10-1.el7.x86_64                                                              16/44 
  Installing : libsepol-devel-2.5-10.el7.x86_64                                                            17/44 
  Installing : python-backports-1.0-8.el7.x86_64                                                           18/44 
  Installing : python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch                                    19/44 
  Installing : python-setuptools-0.9.8-7.el7.noarch                                                        20/44 
  Installing : libgomp-4.8.5-36.el7_6.2.x86_64                                                             21/44 
  Installing : perl-srpm-macros-1-8.el7.noarch                                                             22/44 
  Installing : zlib-devel-1.2.7-18.el7.x86_64                                                              23/44 
  Installing : libverto-devel-0.2.5-4.el7.x86_64                                                           24/44 
  Installing : keyutils-libs-devel-1.5.8-3.el7.x86_64                                                      25/44 
  Installing : libcom_err-devel-1.42.9-13.el7.x86_64                                                       26/44 
  Installing : 2:libpng-1.5.13-7.el7_2.x86_64                                                              27/44 
  Installing : freetype-2.8-12.el7_6.1.x86_64                                                              28/44 
  Installing : fontconfig-2.13.0-4.3.el7.x86_64                                                            29/44 
  Installing : libXft-2.3.2-2.el7.x86_64                                                                   30/44 
  Installing : 1:tk-8.5.13-6.el7.x86_64                                                                    31/44 
  Installing : 1:tix-8.4.3-12.el7.x86_64                                                                   32/44 
  Installing : tkinter-2.7.5-77.el7_6.x86_64                                                               33/44 
  Installing : pcre-devel-8.32-17.el7.x86_64                                                               34/44 
  Installing : libselinux-devel-2.5-14.1.el7.x86_64                                                        35/44 
  Installing : krb5-devel-1.15.1-37.el7_6.x86_64                                                           36/44 
  Installing : python-devel-2.7.5-77.el7_6.x86_64                                                          37/44 
  Installing : python-virtualenv-15.1.0-2.el7.noarch                                                       38/44 
  Installing : 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64                                                    39/44 
  Installing : python-tools-2.7.5-77.el7_6.x86_64                                                          40/44 
  Installing : redhat-rpm-config-9.1.0-87.el7.centos.noarch                                                41/44 
  Installing : gcc-4.8.5-36.el7_6.2.x86_64                                                                 42/44 
  Installing : augeas-libs-1.4.0-6.el7_6.1.x86_64                                                          43/44 
  Installing : libffi-devel-3.0.13-18.el7.x86_64                                                           44/44 
  Verifying  : 1:tcl-8.5.13-8.el7.x86_64                                                                    1/44 
  Verifying  : python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch                                     2/44 
  Verifying  : python-tools-2.7.5-77.el7_6.x86_64                                                           3/44 
  Verifying  : python-devel-2.7.5-77.el7_6.x86_64                                                           4/44 
  Verifying  : libXrender-0.9.10-1.el7.x86_64                                                               5/44 
  Verifying  : mpfr-3.1.1-4.el7.x86_64                                                                      6/44 
  Verifying  : pcre-devel-8.32-17.el7.x86_64                                                                7/44 
  Verifying  : 1:tix-8.4.3-12.el7.x86_64                                                                    8/44 
  Verifying  : 2:libpng-1.5.13-7.el7_2.x86_64                                                               9/44 
  Verifying  : gcc-4.8.5-36.el7_6.2.x86_64                                                                 10/44 
  Verifying  : python-setuptools-0.9.8-7.el7.noarch                                                        11/44 
  Verifying  : libcom_err-devel-1.42.9-13.el7.x86_64                                                       12/44 
  Verifying  : krb5-devel-1.15.1-37.el7_6.x86_64                                                           13/44 
  Verifying  : keyutils-libs-devel-1.5.8-3.el7.x86_64                                                      14/44 
  Verifying  : libffi-devel-3.0.13-18.el7.x86_64                                                           15/44 
  Verifying  : libverto-devel-0.2.5-4.el7.x86_64                                                           16/44 
  Verifying  : zlib-devel-1.2.7-18.el7.x86_64                                                              17/44 
  Verifying  : perl-srpm-macros-1-8.el7.noarch                                                             18/44 
  Verifying  : dejavu-fonts-common-2.33-6.el7.noarch                                                       19/44 
  Verifying  : libselinux-devel-2.5-14.1.el7.x86_64                                                        20/44 
  Verifying  : libgomp-4.8.5-36.el7_6.2.x86_64                                                             21/44 
  Verifying  : libxcb-1.13-1.el7.x86_64                                                                    22/44 
  Verifying  : 1:tk-8.5.13-6.el7.x86_64                                                                    23/44 
  Verifying  : redhat-rpm-config-9.1.0-87.el7.centos.noarch                                                24/44 
  Verifying  : cpp-4.8.5-36.el7_6.2.x86_64                                                                 25/44 
  Verifying  : python-backports-1.0-8.el7.x86_64                                                           26/44 
  Verifying  : freetype-2.8-12.el7_6.1.x86_64                                                              27/44 
  Verifying  : libX11-1.6.5-2.el7.x86_64                                                                   28/44 
  Verifying  : dejavu-sans-fonts-2.33-6.el7.noarch                                                         29/44 
  Verifying  : python-virtualenv-15.1.0-2.el7.noarch                                                       30/44 
  Verifying  : fontconfig-2.13.0-4.3.el7.x86_64                                                            31/44 
  Verifying  : libsepol-devel-2.5-10.el7.x86_64                                                            32/44 
  Verifying  : 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64                                                    33/44 
  Verifying  : libXau-1.0.8-2.1.el7.x86_64                                                                 34/44 
  Verifying  : libkadm5-1.15.1-37.el7_6.x86_64                                                             35/44 
  Verifying  : zip-3.0-11.el7.x86_64                                                                       36/44 
  Verifying  : libX11-common-1.6.5-2.el7.noarch                                                            37/44 
  Verifying  : python-ipaddress-1.0.16-2.el7.noarch                                                        38/44 
  Verifying  : fontpackages-filesystem-1.44-8.el7.noarch                                                   39/44 
  Verifying  : dwz-0.11-3.el7.x86_64                                                                       40/44 
  Verifying  : libXft-2.3.2-2.el7.x86_64                                                                   41/44 
  Verifying  : augeas-libs-1.4.0-6.el7_6.1.x86_64                                                          42/44 
  Verifying  : tkinter-2.7.5-77.el7_6.x86_64                                                               43/44 
  Verifying  : libmpc-1.0.1-3.el7.x86_64                                                                   44/44 

Installed:
  augeas-libs.x86_64 0:1.4.0-6.el7_6.1                gcc.x86_64 0:4.8.5-36.el7_6.2                             
  libffi-devel.x86_64 0:3.0.13-18.el7                 openssl-devel.x86_64 1:1.0.2k-16.el7_6.1                  
  python-devel.x86_64 0:2.7.5-77.el7_6                python-tools.x86_64 0:2.7.5-77.el7_6                      
  python-virtualenv.noarch 0:15.1.0-2.el7             redhat-rpm-config.noarch 0:9.1.0-87.el7.centos            

Dependency Installed:
  cpp.x86_64 0:4.8.5-36.el7_6.2                 dejavu-fonts-common.noarch 0:2.33-6.el7                         
  dejavu-sans-fonts.noarch 0:2.33-6.el7         dwz.x86_64 0:0.11-3.el7                                         
  fontconfig.x86_64 0:2.13.0-4.3.el7            fontpackages-filesystem.noarch 0:1.44-8.el7                     
  freetype.x86_64 0:2.8-12.el7_6.1              keyutils-libs-devel.x86_64 0:1.5.8-3.el7                        
  krb5-devel.x86_64 0:1.15.1-37.el7_6           libX11.x86_64 0:1.6.5-2.el7                                     
  libX11-common.noarch 0:1.6.5-2.el7            libXau.x86_64 0:1.0.8-2.1.el7                                   
  libXft.x86_64 0:2.3.2-2.el7                   libXrender.x86_64 0:0.9.10-1.el7                                
  libcom_err-devel.x86_64 0:1.42.9-13.el7       libgomp.x86_64 0:4.8.5-36.el7_6.2                               
  libkadm5.x86_64 0:1.15.1-37.el7_6             libmpc.x86_64 0:1.0.1-3.el7                                     
  libpng.x86_64 2:1.5.13-7.el7_2                libselinux-devel.x86_64 0:2.5-14.1.el7                          
  libsepol-devel.x86_64 0:2.5-10.el7            libverto-devel.x86_64 0:0.2.5-4.el7                             
  libxcb.x86_64 0:1.13-1.el7                    mpfr.x86_64 0:3.1.1-4.el7                                       
  pcre-devel.x86_64 0:8.32-17.el7               perl-srpm-macros.noarch 0:1-8.el7                               
  python-backports.x86_64 0:1.0-8.el7           python-backports-ssl_match_hostname.noarch 0:3.5.0.1-1.el7      
  python-ipaddress.noarch 0:1.0.16-2.el7        python-setuptools.noarch 0:0.9.8-7.el7                          
  tcl.x86_64 1:8.5.13-8.el7                     tix.x86_64 1:8.4.3-12.el7                                       
  tk.x86_64 1:8.5.13-6.el7                      tkinter.x86_64 0:2.7.5-77.el7_6                                 
  zip.x86_64 0:3.0-11.el7                       zlib-devel.x86_64 0:1.2.7-18.el7                                

Complete!
```
Berikut proses generate SSL, Anda diminta untuk mengisikan alamat email, dan tekan A untuk melanjutkannya

```
Creating virtual environment...
Installing Python packages...
Installation succeeded.
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Enter email address (used for urgent renewal and security notices) (Enter 'c' to
cancel): info@nurhamim.net      

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
agree in order to register with the ACME server at
https://acme-v02.api.letsencrypt.org/directory
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(A)gree/(C)ancel: A

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let's Encrypt project and the non-profit
organization that develops Certbot? We'd like to send you email about our work
encrypting the web, EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: Y
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for mail.hamim.web.id
Waiting for verification...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/mail.hamim.web.id/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/mail.hamim.web.id/privkey.pem
   Your cert will expire on 2019-07-29. To obtain a new or tweaked
   version of this certificate in the future, simply run
   letsencrypt-auto again. To non-interactively renew *all* of your
   certificates, run "letsencrypt-auto renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le

[root@mail letsencrypt]# 
[root@mail letsencrypt]# 
```

5. Jika sudah pindah ke direktori letsencrypt mail server Anda 

```
[root@mail letsencrypt]# cd /etc/letsencrypt/live/mail.hamim.web.id/
[root@mail mail.hamim.web.id]# ls -lah
total 12K
drwxr-xr-x 2 root root 4,0K Mei  1 05:39 .
drwx------ 3 root root 4,0K Mei  1 05:39 ..
lrwxrwxrwx 1 root root   41 Mei  1 05:39 cert.pem -> ../../archive/mail.hamim.web.id/cert1.pem
lrwxrwxrwx 1 root root   42 Mei  1 05:39 chain.pem -> ../../archive/mail.hamim.web.id/chain1.pem
lrwxrwxrwx 1 root root   46 Mei  1 05:39 fullchain.pem -> ../../archive/mail.hamim.web.id/fullchain1.pem
lrwxrwxrwx 1 root root   44 Mei  1 05:39 privkey.pem -> ../../archive/mail.hamim.web.id/privkey1.pem
-rw-r--r-- 1 root root  692 Mei  1 05:39 README
[root@mail mail.hamim.web.id]# 
```

6. Menambahkan CA Intermediate plus Root CA di `chain.pem` , silakan buka `chain.pem`menggunakan teks editor dan tambahkan  CA Intermediate 

```
-----BEGIN CERTIFICATE-----
MIIDSjCCAjKgAwIBAgIQRK+wgNajJ7qJMDmGLvhAazANBgkqhkiG9w0BAQUFADA/
MSQwIgYDVQQKExtEaWdpdGFsIFNpZ25hdHVyZSBUcnVzdCBDby4xFzAVBgNVBAMT
DkRTVCBSb290IENBIFgzMB4XDTAwMDkzMDIxMTIxOVoXDTIxMDkzMDE0MDExNVow
PzEkMCIGA1UEChMbRGlnaXRhbCBTaWduYXR1cmUgVHJ1c3QgQ28uMRcwFQYDVQQD
Ew5EU1QgUm9vdCBDQSBYMzCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEB
AN+v6ZdQCINXtMxiZfaQguzH0yxrMMpb7NnDfcdAwRgUi+DoM3ZJKuM/IUmTrE4O
rz5Iy2Xu/NMhD2XSKtkyj4zl93ewEnu1lcCJo6m67XMuegwGMoOifooUMM0RoOEq
OLl5CjH9UL2AZd+3UWODyOKIYepLYYHsUmu5ouJLGiifSKOeDNoJjj4XLh7dIN9b
xiqKqy69cK3FCxolkHRyxXtqqzTWMIn/5WgTe1QLyNau7Fqckh49ZLOMxt+/yUFw
7BZy1SbsOFU5Q9D8/RhcQPGX69Wam40dutolucbY38EVAjqr2m7xPi71XAicPNaD
aeQQmxkqtilX4+U9m5/wAl0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNV
HQ8BAf8EBAMCAQYwHQYDVR0OBBYEFMSnsaR7LHH62+FLkHX/xBVghYkQMA0GCSqG
SIb3DQEBBQUAA4IBAQCjGiybFwBcqR7uKGY3Or+Dxz9LwwmglSBd49lZRNI+DT69
ikugdB/OEIKcdBodfpga3csTS7MgROSR6cz8faXbauX+5v3gTt23ADq1cEmv8uXr
AvHRAosZy5Q6XkjEGB5YGV8eAlrwDPGxrancWYaLbumR9YbK+rlmM6pZW87ipxZz
R8srzJmwN0jP41ZL9c8PDHIyh8bwRLtTcm1D9SZImlJnt1ir/md2cXjbDaJWFBM5
JDGFoqgCWjBH4d1QB7wCCZAA62RjYJsWvIjJEubSfZGL+T0yjWW06XyxV3bqxbYo
Ob8VZRzI9neWagqNdwvYkQsEjgfbKbYK7p2CNTUQ
-----END CERTIFICATE-----
````

Hasilnya akan seperti berikut:

```
-----BEGIN CERTIFICATE-----
MIIEkjCCA3qgAwIBAgIQCgFBQgAAAVOFc2oLheynCDANBgkqhkiG9w0BAQsFADA/
MSQwIgYDVQQKExtEaWdpdGFsIFNpZ25hdHVyZSBUcnVzdCBDby4xFzAVBgNVBAMT
DkRTVCBSb290IENBIFgzMB4XDTE2MDMxNzE2NDA0NloXDTIxMDMxNzE2NDA0Nlow
SjELMAkGA1UEBhMCVVMxFjAUBgNVBAoTDUxldCdzIEVuY3J5cHQxIzAhBgNVBAMT
GkxldCdzIEVuY3J5cHQgQXV0aG9yaXR5IFgzMIIBIjANBgkqhkiG9w0BAQEFAAOC
AQ8AMIIBCgKCAQEAnNMM8FrlLke3cl03g7NoYzDq1zUmGSXhvb418XCSL7e4S0EF
q6meNQhY7LEqxGiHC6PjdeTm86dicbp5gWAf15Gan/PQeGdxyGkOlZHP/uaZ6WA8
SMx+yk13EiSdRxta67nsHjcAHJyse6cF6s5K671B5TaYucv9bTyWaN8jKkKQDIZ0
Z8h/pZq4UmEUEz9l6YKHy9v6Dlb2honzhT+Xhq+w3Brvaw2VFn3EK6BlspkENnWA
a6xK8xuQSXgvopZPKiAlKQTGdMDQMc2PMTiVFrqoM7hD8bEfwzB/onkxEz0tNvjj
/PIzark5McWvxI0NHWQWM6r6hCm21AvA2H3DkwIDAQABo4IBfTCCAXkwEgYDVR0T
AQH/BAgwBgEB/wIBADAOBgNVHQ8BAf8EBAMCAYYwfwYIKwYBBQUHAQEEczBxMDIG
CCsGAQUFBzABhiZodHRwOi8vaXNyZy50cnVzdGlkLm9jc3AuaWRlbnRydXN0LmNv
bTA7BggrBgEFBQcwAoYvaHR0cDovL2FwcHMuaWRlbnRydXN0LmNvbS9yb290cy9k
c3Ryb290Y2F4My5wN2MwHwYDVR0jBBgwFoAUxKexpHsscfrb4UuQdf/EFWCFiRAw
VAYDVR0gBE0wSzAIBgZngQwBAgEwPwYLKwYBBAGC3xMBAQEwMDAuBggrBgEFBQcC
ARYiaHR0cDovL2Nwcy5yb290LXgxLmxldHNlbmNyeXB0Lm9yZzA8BgNVHR8ENTAz
MDGgL6AthitodHRwOi8vY3JsLmlkZW50cnVzdC5jb20vRFNUUk9PVENBWDNDUkwu
Y3JsMB0GA1UdDgQWBBSoSmpjBH3duubRObemRWXv86jsoTANBgkqhkiG9w0BAQsF
AAOCAQEA3TPXEfNjWDjdGBX7CVW+dla5cEilaUcne8IkCJLxWh9KEik3JHRRHGJo
uM2VcGfl96S8TihRzZvoroed6ti6WqEBmtzw3Wodatg+VyOeph4EYpr/1wXKtx8/
wApIvJSwtmVi4MFU5aMqrSDE6ea73Mj2tcMyo5jMd6jmeWUHK8so/joWUoHOUgwu
X4Po1QYz+3dszkDqMp4fklxBwXRsW10KXzPMTZ+sOPAveyxindmjkW8lGy+QsRlG
PfZ+G6Z6h7mjem0Y+iWlkYcV4PIWL1iwBi8saCbGS5jN2p8M+X+Q7UNKEkROb3N6
KOqkqm57TH2H3eDJAkSnh6/DNFu0Qg==
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIDSjCCAjKgAwIBAgIQRK+wgNajJ7qJMDmGLvhAazANBgkqhkiG9w0BAQUFADA/
MSQwIgYDVQQKExtEaWdpdGFsIFNpZ25hdHVyZSBUcnVzdCBDby4xFzAVBgNVBAMT
DkRTVCBSb290IENBIFgzMB4XDTAwMDkzMDIxMTIxOVoXDTIxMDkzMDE0MDExNVow
PzEkMCIGA1UEChMbRGlnaXRhbCBTaWduYXR1cmUgVHJ1c3QgQ28uMRcwFQYDVQQD
Ew5EU1QgUm9vdCBDQSBYMzCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEB
AN+v6ZdQCINXtMxiZfaQguzH0yxrMMpb7NnDfcdAwRgUi+DoM3ZJKuM/IUmTrE4O
rz5Iy2Xu/NMhD2XSKtkyj4zl93ewEnu1lcCJo6m67XMuegwGMoOifooUMM0RoOEq
OLl5CjH9UL2AZd+3UWODyOKIYepLYYHsUmu5ouJLGiifSKOeDNoJjj4XLh7dIN9b
xiqKqy69cK3FCxolkHRyxXtqqzTWMIn/5WgTe1QLyNau7Fqckh49ZLOMxt+/yUFw
7BZy1SbsOFU5Q9D8/RhcQPGX69Wam40dutolucbY38EVAjqr2m7xPi71XAicPNaD
aeQQmxkqtilX4+U9m5/wAl0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNV
HQ8BAf8EBAMCAQYwHQYDVR0OBBYEFMSnsaR7LHH62+FLkHX/xBVghYkQMA0GCSqG
SIb3DQEBBQUAA4IBAQCjGiybFwBcqR7uKGY3Or+Dxz9LwwmglSBd49lZRNI+DT69
ikugdB/OEIKcdBodfpga3csTS7MgROSR6cz8faXbauX+5v3gTt23ADq1cEmv8uXr
AvHRAosZy5Q6XkjEGB5YGV8eAlrwDPGxrancWYaLbumR9YbK+rlmM6pZW87ipxZz
R8srzJmwN0jP41ZL9c8PDHIyh8bwRLtTcm1D9SZImlJnt1ir/md2cXjbDaJWFBM5
JDGFoqgCWjBH4d1QB7wCCZAA62RjYJsWvIjJEubSfZGL+T0yjWW06XyxV3bqxbYo
Ob8VZRzI9neWagqNdwvYkQsEjgfbKbYK7p2CNTUQ
-----END CERTIFICATE-----
```
7. Membuat direktori letsencrypt di dalam zimbra, dan memberikan hak owner direktori letsencrypt.

```
[root@mail mail.hamim.web.id]# 
[root@mail mail.hamim.web.id]# mkdir /opt/zimbra/ssl/letsencrypt
[root@mail mail.hamim.web.id]# cp /etc/letsencrypt/live/mail.hamim.web.id/* /opt/zimbra/ssl/letsencrypt/
[root@mail mail.hamim.web.id]# chown zimbra:zimbra /opt/zimbra/ssl/letsencrypt/*
[root@mail mail.hamim.web.id]# ls -la /opt/zimbra/ssl/letsencrypt/
total 28
drwxr-xr-x 2 root   root   4096 Mei  1 05:46 .
drwxr-xr-x 9 zimbra zimbra 4096 Mei  1 05:46 ..
-rw-r--r-- 1 zimbra zimbra 1915 Mei  1 05:46 cert.pem
-rw-r--r-- 1 zimbra zimbra 2847 Mei  1 05:46 chain.pem
-rw-r--r-- 1 zimbra zimbra 3562 Mei  1 05:46 fullchain.pem
-rw------- 1 zimbra zimbra 1704 Mei  1 05:46 privkey.pem
-rw-r--r-- 1 zimbra zimbra  692 Mei  1 05:46 README
[root@mail mail.hamim.web.id]# 
```
8. Silakan login ke user zimbra 

```
[root@mail mail.hamim.web.id]# su - zimbra
Last login: Rab Mei  1 05:30:47 WIB 2019 on pts/0
[zimbra@mail ~]$
[zimbra@mail ~]$ cd /opt/zimbra/ssl/letsencrypt/
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ ls -lah
total 28K
drwxr-xr-x 2 root   root   4.0K May  1 05:46 .
drwxr-xr-x 9 zimbra zimbra 4.0K May  1 05:46 ..
-rw-r--r-- 1 zimbra zimbra  692 May  1 05:46 README
-rw-r--r-- 1 zimbra zimbra 1.9K May  1 05:46 cert.pem
-rw-r--r-- 1 zimbra zimbra 2.8K May  1 05:46 chain.pem
-rw-r--r-- 1 zimbra zimbra 3.5K May  1 05:46 fullchain.pem
-rw------- 1 zimbra zimbra 1.7K May  1 05:46 privkey.pem
[zimbra@mail letsencrypt]$ 
```
Berikutnya verifikasi SSL 
```
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ /opt/zimbra/bin/zmcertmgr verifycrt comm privkey.pem cert.pem chain.pem
** Verifying 'cert.pem' against 'privkey.pem'
Certificate 'cert.pem' and private key 'privkey.pem' match.
** Verifying 'cert.pem' against 'chain.pem'
Valid certificate chain: cert.pem: OK
[zimbra@mail letsencrypt]$ 
```
Backup file SSL zimbra dan copy private key ke commercial key 
```
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ cp -a /opt/zimbra/ssl/zimbra /opt/zimbra/ssl/zimbra.$(date "+%Y%m%d")
[zimbra@mail letsencrypt]$ cp /opt/zimbra/ssl/letsencrypt/privkey.pem /opt/zimbra/ssl/zimbra/commercial/commercial.key
[zimbra@mail letsencrypt]$ 
```
Eksekusi/Deploy SSL menggunakan perintah berikut

```
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ /opt/zimbra/bin/zmcertmgr deploycrt comm cert.pem chain.pem
** Verifying 'cert.pem' against '/opt/zimbra/ssl/zimbra/commercial/commercial.key'
Certificate 'cert.pem' and private key '/opt/zimbra/ssl/zimbra/commercial/commercial.key' match.
** Verifying 'cert.pem' against 'chain.pem'
Valid certificate chain: cert.pem: OK
** Copying 'cert.pem' to '/opt/zimbra/ssl/zimbra/commercial/commercial.crt'
** Copying 'chain.pem' to '/opt/zimbra/ssl/zimbra/commercial/commercial_ca.crt'
** Appending ca chain 'chain.pem' to '/opt/zimbra/ssl/zimbra/commercial/commercial.crt'
** Importing cert '/opt/zimbra/ssl/zimbra/commercial/commercial_ca.crt' as 'zcs-user-commercial_ca' into cacerts '/opt/zimbra/common/lib/jvm/java/lib/security/cacerts'
** NOTE: restart mailboxd to use the imported certificate.
** Saving config key 'zimbraSSLCertificate' via zmprov modifyServer mail.hamim.web.id...ok
** Saving config key 'zimbraSSLPrivateKey' via zmprov modifyServer mail.hamim.web.id...ok
** Installing imapd certificate '/opt/zimbra/conf/imapd.crt' and key '/opt/zimbra/conf/imapd.key'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.crt' to '/opt/zimbra/conf/imapd.crt'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.key' to '/opt/zimbra/conf/imapd.key'
** Creating file '/opt/zimbra/ssl/zimbra/jetty.pkcs12'
** Creating keystore '/opt/zimbra/conf/imapd.keystore'
** Installing ldap certificate '/opt/zimbra/conf/slapd.crt' and key '/opt/zimbra/conf/slapd.key'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.crt' to '/opt/zimbra/conf/slapd.crt'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.key' to '/opt/zimbra/conf/slapd.key'
** Creating file '/opt/zimbra/ssl/zimbra/jetty.pkcs12'
** Creating keystore '/opt/zimbra/mailboxd/etc/keystore'
** Installing mta certificate '/opt/zimbra/conf/smtpd.crt' and key '/opt/zimbra/conf/smtpd.key'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.crt' to '/opt/zimbra/conf/smtpd.crt'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.key' to '/opt/zimbra/conf/smtpd.key'
** Installing proxy certificate '/opt/zimbra/conf/nginx.crt' and key '/opt/zimbra/conf/nginx.key'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.crt' to '/opt/zimbra/conf/nginx.crt'
** Copying '/opt/zimbra/ssl/zimbra/commercial/commercial.key' to '/opt/zimbra/conf/nginx.key'
** NOTE: restart services to use the new certificates.
** Cleaning up 3 files from '/opt/zimbra/conf/ca'
** Removing /opt/zimbra/conf/ca/51773ab9.0
** Removing /opt/zimbra/conf/ca/ca.pem
** Removing /opt/zimbra/conf/ca/ca.key
** Copying CA to /opt/zimbra/conf/ca
** Copying '/opt/zimbra/ssl/zimbra/ca/ca.key' to '/opt/zimbra/conf/ca/ca.key'
** Copying '/opt/zimbra/ssl/zimbra/ca/ca.pem' to '/opt/zimbra/conf/ca/ca.pem'
** Creating CA hash symlink '51773ab9.0' -> 'ca.pem'
** Creating /opt/zimbra/conf/ca/commercial_ca_1.crt
** Creating CA hash symlink '4f06f81d.0' -> 'commercial_ca_1.crt'
** Creating /opt/zimbra/conf/ca/commercial_ca_2.crt
** Creating CA hash symlink '2e5ac55d.0' -> 'commercial_ca_2.crt'
[zimbra@mail letsencrypt]$ 
```
Melakukan restart pada zimbra
```
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ zmcontrol restart
Host mail.hamim.web.id
	Stopping zmconfigd...Done.
	Stopping imapd...Done.
	Stopping zimlet webapp...Done.
	Stopping zimbraAdmin webapp...Done.
	Stopping zimbra webapp...Done.
	Stopping service webapp...Done.
	Stopping stats...Done.
	Stopping mta...Done.
	Stopping spell...Done.
	Stopping snmp...Done.
	Stopping cbpolicyd...Done.
	Stopping archiving...Done.
	Stopping opendkim...Done.
	Stopping amavis...Done.
	Stopping antivirus...Done.
	Stopping antispam...Done.
	Stopping proxy...Done.
	Stopping memcached...Done.
	Stopping mailbox...Done.
	Stopping logger...Done.
	Stopping dnscache...Done.
	Stopping ldap...Done.
Host mail.hamim.web.id
	Starting ldap...Done.
	Starting zmconfigd...Done.
	Starting logger...Done.
	Starting mailbox...Done.
	Starting memcached...Done.
	Starting proxy...Done.
	Starting amavis...Done.
	Starting antispam...Done.
	Starting antivirus...Done.
	Starting opendkim...Done.
	Starting snmp...Done.
	Starting spell...Done.
	Starting mta...Done.
	Starting stats...Done.
	Starting service webapp...Done.
	Starting zimbra webapp...Done.
	Starting zimbraAdmin webapp...Done.
	Starting zimlet webapp...Done.
	Starting imapd...Done.
[zimbra@mail letsencrypt]$ 
[zimbra@mail letsencrypt]$ 
```

Selamat mencoba, semoga bermanfaat :)
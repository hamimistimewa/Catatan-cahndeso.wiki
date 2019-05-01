Berikut tahapan - tahapan install dan konfigurasi zimbra 8.8.12 di CentOS 7

1. Login ke VPS Anda masing - masing

```
ssh root@103.23.20.126                                                   
The authenticity of host '103.23.20.126 (103.23.20.126)' can't be established.
ECDSA key fingerprint is SHA256:a3VBnkGUmkz2ZuvDdxKtJhVusey++2d0r6IIeNnroxA.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '103.23.20.126' (ECDSA) to the list of known hosts.
root@103.23.20.126's password: 
Last failed login: Tue Apr 30 06:21:56 WIB 2019 from 203.128.75.75 on ssh:notty
There was 1 failed login attempt since the last successful login.
[root@mail-zimbra ~]# 
[root@mail-zimbra ~]# 
```
2. Update VPS CentOS 7 Anda 
```
[root@mail-zimbra ~]# 
[root@mail-zimbra ~]# yum update -y
Loaded plugins: fastestmirror
base                                                                                                 | 3.6 kB  00:00:00     
extras                                                                                               | 3.4 kB  00:00:00     
updates                                                                                              | 3.4 kB  00:00:00     
(1/4): base/7/x86_64/group_gz                                                                        | 166 kB  00:00:00     
(2/4): extras/7/x86_64/primary_db                                                                    | 188 kB  00:00:00     
(3/4): updates/7/x86_64/primary_db                                                                   | 4.2 MB  00:00:00     
(4/4): base/7/x86_64/primary_db                                                                      | 6.0 MB  00:00:00     
Determining fastest mirrors
 * base: mirror.dionipe.net
 * extras: mirror.dionipe.net
 * updates: repo.apiknet.co.id
Resolving Dependencies
--> Running transaction check
---> Package GeoIP.x86_64 0:1.5.0-11.el7 will be updated
---> Package GeoIP.x86_64 0:1.5.0-13.el7 will be an update
---> Package acl.x86_64 0:2.2.51-12.el7 will be updated
---> Package acl.x86_64 0:2.2.51-14.el7 will be an update
---> Package attr.x86_64 0:2.4.46-12.el7 will be updated
---> Package attr.x86_64 0:2.4.46-13.el7 will be an update
---> Package audit-libs.x86_64 0:2.6.5-3.el7_3.1 will be updated
---> Package audit-libs.x86_64 0:2.8.4-4.el7 will be an update
---> Package authconfig.x86_64 0:6.2.8-14.el7 will be updated
---> Package authconfig.x86_64 0:6.2.8-30.el7 will be an update
---> Package avahi-libs.x86_64 0:0.6.31-17.el7 will be updated
---> Package avahi-libs.x86_64 0:0.6.31-19.el7 will be an update
---> Package bash.x86_64 0:4.2.46-21.el7_3 will be updated
---> Package bash.x86_64 0:4.2.46-31.el7 will be an update
---> Package bind.x86_64 32:9.9.4-50.el7_3.1 will be updated
---> Package bind.x86_64 32:9.9.4-73.el7_6 will be an update
--> Processing Dependency: selinux-policy for package: 32:bind-9.9.4-73.el7_6.x86_64
--> Processing Dependency: selinux-policy for package: 32:bind-9.9.4-73.el7_6.x86_64
--> Processing Dependency: python-ply for package: 32:bind-9.9.4-73.el7_6.x86_64
--> Processing Dependency: policycoreutils-python for package: 32:bind-9.9.4-73.el7_6.x86_64
--> Processing Dependency: policycoreutils-python for package: 32:bind-9.9.4-73.el7_6.x86_64
---> Package bind-libs.x86_64 32:9.9.4-50.el7_3.1 will be updated
---> Package bind-libs.x86_64 32:9.9.4-73.el7_6 will be an update
---> Package bind-libs-lite.x86_64 32:9.9.4-50.el7_3.1 will be updated
---> Package bind-libs-lite.x86_64 32:9.9.4-73.el7_6 will be an update
---> Package bind-license.noarch 32:9.9.4-50.el7_3.1 will be updated
---> Package bind-license.noarch 32:9.9.4-73.el7_6 will be an update
---> Package binutils.x86_64 0:2.25.1-22.base.el7 will be updated
---> Package binutils.x86_64 0:2.27-34.base.el7 will be an update
---> Package ca-certificates.noarch 0:2017.2.14-70.1.el7_3 will be updated
---> Package ca-certificates.noarch 0:2018.2.22-70.0.el7_5 will be an update
---> Package centos-release.x86_64 0:7-3.1611.el7.centos will be updated
---> Package centos-release.x86_64 0:7-6.1810.2.el7.centos will be an update
---> Package chkconfig.x86_64 0:1.7.2-1.el7_3.1 will be updated
---> Package chkconfig.x86_64 0:1.7.4-1.el7 will be an update
---> Package coreutils.x86_64 0:8.22-18.el7 will be updated
---> Package coreutils.x86_64 0:8.22-23.el7 will be an update
---> Package cpio.x86_64 0:2.11-24.el7 will be updated
---> Package cpio.x86_64 0:2.11-27.el7 will be an update
---> Package cronie.x86_64 0:1.4.11-14.el7_2.1 will be updated
---> Package cronie.x86_64 0:1.4.11-20.el7_6 will be an update
---> Package cronie-noanacron.x86_64 0:1.4.11-14.el7_2.1 will be updated
---> Package cronie-noanacron.x86_64 0:1.4.11-20.el7_6 will be an update
---> Package cryptsetup-libs.x86_64 0:1.7.2-1.el7 will be updated
---> Package cryptsetup-libs.x86_64 0:2.0.3-3.el7 will be an update
---> Package cups-libs.x86_64 1:1.6.3-26.el7 will be updated
---> Package cups-libs.x86_64 1:1.6.3-35.el7 will be an update
---> Package curl.x86_64 0:7.29.0-35.el7.centos will be updated
---> Package curl.x86_64 0:7.29.0-51.el7 will be an update
---> Package cyrus-sasl.x86_64 0:2.1.26-20.el7_2 will be updated
---> Package cyrus-sasl.x86_64 0:2.1.26-23.el7 will be an update
---> Package cyrus-sasl-lib.x86_64 0:2.1.26-20.el7_2 will be updated
---> Package cyrus-sasl-lib.x86_64 0:2.1.26-23.el7 will be an update
---> Package dbus.x86_64 1:1.6.12-17.el7 will be updated
---> Package dbus.x86_64 1:1.10.24-13.el7_6 will be an update
---> Package dbus-libs.x86_64 1:1.6.12-17.el7 will be updated
---> Package dbus-libs.x86_64 1:1.10.24-13.el7_6 will be an update
---> Package device-mapper.x86_64 7:1.02.135-1.el7_3.5 will be updated
---> Package device-mapper.x86_64 7:1.02.149-10.el7_6.7 will be an update
---> Package device-mapper-libs.x86_64 7:1.02.135-1.el7_3.5 will be updated
---> Package device-mapper-libs.x86_64 7:1.02.149-10.el7_6.7 will be an update
---> Package dhclient.x86_64 12:4.2.5-47.el7.centos will be updated
---> Package dhclient.x86_64 12:4.2.5-68.el7.centos.1 will be an update
---> Package dhcp-common.x86_64 12:4.2.5-47.el7.centos will be updated
---> Package dhcp-common.x86_64 12:4.2.5-68.el7.centos.1 will be an update
---> Package dhcp-libs.x86_64 12:4.2.5-47.el7.centos will be updated
---> Package dhcp-libs.x86_64 12:4.2.5-68.el7.centos.1 will be an update
---> Package dracut.x86_64 0:033-463.el7_3.2 will be updated
---> Package dracut.x86_64 0:033-554.el7 will be an update
---> Package e2fsprogs.x86_64 0:1.42.9-9.el7 will be updated
---> Package e2fsprogs.x86_64 0:1.42.9-13.el7 will be an update
---> Package e2fsprogs-libs.x86_64 0:1.42.9-9.el7 will be updated
---> Package e2fsprogs-libs.x86_64 0:1.42.9-13.el7 will be an update
---> Package elfutils.x86_64 0:0.166-2.el7 will be updated
---> Package elfutils.x86_64 0:0.172-2.el7 will be an update
---> Package elfutils-libelf.x86_64 0:0.166-2.el7 will be updated
---> Package elfutils-libelf.x86_64 0:0.172-2.el7 will be an update
---> Package elfutils-libs.x86_64 0:0.166-2.el7 will be updated
---> Package elfutils-libs.x86_64 0:0.172-2.el7 will be an update
--> Processing Dependency: default-yama-scope for package: elfutils-libs-0.172-2.el7.x86_64
---> Package ethtool.x86_64 2:4.5-3.el7 will be updated
---> Package ethtool.x86_64 2:4.8-9.el7 will be an update
---> Package fetchmail.x86_64 0:6.3.24-5.el7 will be updated
---> Package fetchmail.x86_64 0:6.3.24-7.el7 will be an update
---> Package file-libs.x86_64 0:5.11-33.el7 will be updated
---> Package file-libs.x86_64 0:5.11-35.el7 will be an update
---> Package filesystem.x86_64 0:3.2-21.el7 will be updated
---> Package filesystem.x86_64 0:3.2-25.el7 will be an update
---> Package findutils.x86_64 1:4.5.11-5.el7 will be updated
---> Package findutils.x86_64 1:4.5.11-6.el7 will be an update
---> Package fipscheck.x86_64 0:1.4.1-5.el7 will be updated
---> Package fipscheck.x86_64 0:1.4.1-6.el7 will be an update
---> Package fipscheck-lib.x86_64 0:1.4.1-5.el7 will be updated
---> Package fipscheck-lib.x86_64 0:1.4.1-6.el7 will be an update
---> Package glib2.x86_64 0:2.46.2-4.el7 will be updated
---> Package glib2.x86_64 0:2.56.1-2.el7 will be an update
---> Package glibc.x86_64 0:2.17-157.el7_3.5 will be updated
---> Package glibc.x86_64 0:2.17-260.el7_6.4 will be an update
---> Package glibc-common.x86_64 0:2.17-157.el7_3.5 will be updated
---> Package glibc-common.x86_64 0:2.17-260.el7_6.4 will be an update
---> Package gmp.x86_64 1:6.0.0-12.el7_1 will be updated
---> Package gmp.x86_64 1:6.0.0-15.el7 will be an update
---> Package gnupg2.x86_64 0:2.0.22-4.el7 will be updated
---> Package gnupg2.x86_64 0:2.0.22-5.el7_5 will be an update
---> Package grep.x86_64 0:2.20-2.el7 will be updated
---> Package grep.x86_64 0:2.20-3.el7 will be an update
---> Package gzip.x86_64 0:1.5-8.el7 will be updated
---> Package gzip.x86_64 0:1.5-10.el7 will be an update
---> Package hunspell-en.noarch 0:0.20121024-5.el7 will be updated
---> Package hunspell-en.noarch 0:0.20121024-6.el7 will be an update
---> Package hunspell-en-GB.noarch 0:0.20121024-5.el7 will be updated
---> Package hunspell-en-GB.noarch 0:0.20121024-6.el7 will be an update
---> Package hunspell-en-US.noarch 0:0.20121024-5.el7 will be updated
---> Package hunspell-en-US.noarch 0:0.20121024-6.el7 will be an update
---> Package info.x86_64 0:5.1-4.el7 will be updated
---> Package info.x86_64 0:5.1-5.el7 will be an update
---> Package initscripts.x86_64 0:9.49.37-1.el7_3.1 will be updated
---> Package initscripts.x86_64 0:9.49.46-1.el7 will be an update
---> Package iproute.x86_64 0:3.10.0-74.el7 will be updated
---> Package iproute.x86_64 0:4.11.0-14.el7_6.2 will be an update
---> Package iptables.x86_64 0:1.4.21-17.el7 will be updated
---> Package iptables.x86_64 0:1.4.21-28.el7 will be an update
---> Package iptables-services.x86_64 0:1.4.21-17.el7 will be updated
---> Package iptables-services.x86_64 0:1.4.21-28.el7 will be an update
---> Package iputils.x86_64 0:20160308-8.el7 will be updated
---> Package iputils.x86_64 0:20160308-10.el7 will be an update
---> Package kmod.x86_64 0:20-9.el7 will be updated
---> Package kmod.x86_64 0:20-23.el7 will be an update
---> Package kmod-libs.x86_64 0:20-9.el7 will be updated
---> Package kmod-libs.x86_64 0:20-23.el7 will be an update
---> Package kpartx.x86_64 0:0.4.9-99.el7_3.3 will be updated
---> Package kpartx.x86_64 0:0.4.9-123.el7 will be an update
---> Package krb5-libs.x86_64 0:1.14.1-27.el7_3 will be updated
---> Package krb5-libs.x86_64 0:1.15.1-37.el7_6 will be an update
---> Package libacl.x86_64 0:2.2.51-12.el7 will be updated
---> Package libacl.x86_64 0:2.2.51-14.el7 will be an update
---> Package libattr.x86_64 0:2.4.46-12.el7 will be updated
---> Package libattr.x86_64 0:2.4.46-13.el7 will be an update
---> Package libblkid.x86_64 0:2.23.2-33.el7_3.2 will be updated
---> Package libblkid.x86_64 0:2.23.2-59.el7_6.1 will be an update
---> Package libcap.x86_64 0:2.22-8.el7 will be updated
---> Package libcap.x86_64 0:2.22-9.el7 will be an update
---> Package libcom_err.x86_64 0:1.42.9-9.el7 will be updated
---> Package libcom_err.x86_64 0:1.42.9-13.el7 will be an update
---> Package libcurl.x86_64 0:7.29.0-35.el7.centos will be updated
---> Package libcurl.x86_64 0:7.29.0-51.el7 will be an update
--> Processing Dependency: nss-pem(x86-64) >= 1.0.3-5 for package: libcurl-7.29.0-51.el7.x86_64
---> Package libdb.x86_64 0:5.3.21-19.el7 will be updated
---> Package libdb.x86_64 0:5.3.21-24.el7 will be an update
---> Package libdb-utils.x86_64 0:5.3.21-19.el7 will be updated
---> Package libdb-utils.x86_64 0:5.3.21-24.el7 will be an update
---> Package libgcc.x86_64 0:4.8.5-11.el7 will be updated
---> Package libgcc.x86_64 0:4.8.5-36.el7_6.2 will be an update
---> Package libgcrypt.x86_64 0:1.5.3-13.el7_3.1 will be updated
---> Package libgcrypt.x86_64 0:1.5.3-14.el7 will be an update
---> Package libldb.x86_64 0:1.1.26-1.el7 will be updated
---> Package libldb.x86_64 0:1.3.4-1.el7 will be an update
---> Package libmount.x86_64 0:2.23.2-33.el7_3.2 will be updated
---> Package libmount.x86_64 0:2.23.2-59.el7_6.1 will be an update
---> Package libpcap.x86_64 14:1.5.3-8.el7 will be updated
---> Package libpcap.x86_64 14:1.5.3-11.el7 will be an update
---> Package libpwquality.x86_64 0:1.2.3-4.el7 will be updated
---> Package libpwquality.x86_64 0:1.2.3-5.el7 will be an update
---> Package libselinux.x86_64 0:2.5-6.el7 will be updated
---> Package libselinux.x86_64 0:2.5-14.1.el7 will be an update
---> Package libselinux-utils.x86_64 0:2.5-6.el7 will be updated
---> Package libselinux-utils.x86_64 0:2.5-14.1.el7 will be an update
---> Package libsemanage.x86_64 0:2.5-5.1.el7_3 will be updated
---> Package libsemanage.x86_64 0:2.5-14.el7 will be an update
---> Package libsepol.x86_64 0:2.5-6.el7 will be updated
---> Package libsepol.x86_64 0:2.5-10.el7 will be an update
---> Package libsmbclient.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package libsmbclient.x86_64 0:4.8.3-4.el7 will be an update
---> Package libss.x86_64 0:1.42.9-9.el7 will be updated
---> Package libss.x86_64 0:1.42.9-13.el7 will be an update
---> Package libssh2.x86_64 0:1.4.3-10.el7_2.1 will be updated
---> Package libssh2.x86_64 0:1.4.3-12.el7_6.2 will be an update
---> Package libstdc++.x86_64 0:4.8.5-11.el7 will be updated
---> Package libstdc++.x86_64 0:4.8.5-36.el7_6.2 will be an update
---> Package libtalloc.x86_64 0:2.1.6-1.el7 will be updated
---> Package libtalloc.x86_64 0:2.1.13-1.el7 will be an update
---> Package libtasn1.x86_64 0:3.8-3.el7 will be updated
---> Package libtasn1.x86_64 0:4.10-1.el7 will be an update
---> Package libtdb.x86_64 0:1.3.8-1.el7_2 will be updated
---> Package libtdb.x86_64 0:1.3.15-1.el7 will be an update
---> Package libtevent.x86_64 0:0.9.28-1.el7 will be updated
---> Package libtevent.x86_64 0:0.9.36-1.el7 will be an update
---> Package libtirpc.x86_64 0:0.2.4-0.8.el7_3 will be updated
---> Package libtirpc.x86_64 0:0.2.4-0.15.el7 will be an update
---> Package libuser.x86_64 0:0.60-7.el7_1 will be updated
---> Package libuser.x86_64 0:0.60-9.el7 will be an update
---> Package libuuid.x86_64 0:2.23.2-33.el7_3.2 will be updated
---> Package libuuid.x86_64 0:2.23.2-59.el7_6.1 will be an update
---> Package libwbclient.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package libwbclient.x86_64 0:4.8.3-4.el7 will be an update
---> Package lm_sensors-libs.x86_64 0:3.4.0-4.20160601gitf9185e5.el7 will be updated
---> Package lm_sensors-libs.x86_64 0:3.4.0-6.20160601gitf9185e5.el7 will be an update
---> Package logrotate.x86_64 0:3.8.6-12.el7 will be updated
---> Package logrotate.x86_64 0:3.8.6-17.el7 will be an update
---> Package lsof.x86_64 0:4.87-4.el7 will be updated
---> Package lsof.x86_64 0:4.87-6.el7 will be an update
---> Package mailx.x86_64 0:12.5-12.el7_0 will be updated
---> Package mailx.x86_64 0:12.5-19.el7 will be an update
---> Package man-db.x86_64 0:2.6.3-9.el7 will be updated
---> Package man-db.x86_64 0:2.6.3-11.el7 will be an update
---> Package mariadb-libs.x86_64 1:5.5.52-1.el7 will be updated
---> Package mariadb-libs.x86_64 1:5.5.60-1.el7_5 will be an update
---> Package mlocate.x86_64 0:0.26-6.el7 will be updated
---> Package mlocate.x86_64 0:0.26-8.el7 will be an update
---> Package ncurses.x86_64 0:5.9-13.20130511.el7 will be updated
---> Package ncurses.x86_64 0:5.9-14.20130511.el7_4 will be an update
---> Package ncurses-base.noarch 0:5.9-13.20130511.el7 will be updated
---> Package ncurses-base.noarch 0:5.9-14.20130511.el7_4 will be an update
---> Package ncurses-libs.x86_64 0:5.9-13.20130511.el7 will be updated
---> Package ncurses-libs.x86_64 0:5.9-14.20130511.el7_4 will be an update
---> Package net-snmp.x86_64 1:5.7.2-24.el7_3.2 will be updated
---> Package net-snmp.x86_64 1:5.7.2-37.el7 will be an update
---> Package net-snmp-agent-libs.x86_64 1:5.7.2-24.el7_3.2 will be updated
---> Package net-snmp-agent-libs.x86_64 1:5.7.2-37.el7 will be an update
---> Package net-snmp-libs.x86_64 1:5.7.2-24.el7_3.2 will be updated
---> Package net-snmp-libs.x86_64 1:5.7.2-37.el7 will be an update
---> Package net-snmp-utils.x86_64 1:5.7.2-24.el7_3.2 will be updated
---> Package net-snmp-utils.x86_64 1:5.7.2-37.el7 will be an update
---> Package nscd.x86_64 0:2.17-157.el7_3.5 will be updated
---> Package nscd.x86_64 0:2.17-260.el7_6.4 will be an update
---> Package nspr.x86_64 0:4.13.1-1.0.el7_3 will be updated
---> Package nspr.x86_64 0:4.19.0-1.el7_5 will be an update
---> Package nss.x86_64 0:3.28.4-1.2.el7_3 will be updated
---> Package nss.x86_64 0:3.36.0-7.1.el7_6 will be an update
---> Package nss-softokn.x86_64 0:3.16.2.3-14.4.el7 will be updated
---> Package nss-softokn.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-softokn-freebl.x86_64 0:3.16.2.3-14.4.el7 will be updated
---> Package nss-softokn-freebl.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-sysinit.x86_64 0:3.28.4-1.2.el7_3 will be updated
---> Package nss-sysinit.x86_64 0:3.36.0-7.1.el7_6 will be an update
---> Package nss-tools.x86_64 0:3.28.4-1.2.el7_3 will be updated
---> Package nss-tools.x86_64 0:3.36.0-7.1.el7_6 will be an update
---> Package nss-util.x86_64 0:3.28.4-1.0.el7_3 will be updated
---> Package nss-util.x86_64 0:3.36.0-1.1.el7_6 will be an update
---> Package ntsysv.x86_64 0:1.7.2-1.el7_3.1 will be updated
---> Package ntsysv.x86_64 0:1.7.4-1.el7 will be an update
---> Package openldap.x86_64 0:2.4.40-13.el7 will be updated
---> Package openldap.x86_64 0:2.4.44-21.el7_6 will be an update
---> Package openssh.x86_64 0:6.6.1p1-35.el7_3 will be updated
---> Package openssh.x86_64 0:7.4p1-16.el7 will be an update
---> Package openssh-clients.x86_64 0:6.6.1p1-35.el7_3 will be updated
---> Package openssh-clients.x86_64 0:7.4p1-16.el7 will be an update
---> Package openssh-server.x86_64 0:6.6.1p1-35.el7_3 will be updated
---> Package openssh-server.x86_64 0:7.4p1-16.el7 will be an update
---> Package openssl.x86_64 1:1.0.1e-60.el7_3.1 will be updated
---> Package openssl.x86_64 1:1.0.2k-16.el7_6.1 will be an update
---> Package openssl-libs.x86_64 1:1.0.1e-60.el7_3.1 will be updated
---> Package openssl-libs.x86_64 1:1.0.2k-16.el7_6.1 will be an update
---> Package p11-kit.x86_64 0:0.20.7-3.el7 will be updated
---> Package p11-kit.x86_64 0:0.23.5-3.el7 will be an update
---> Package p11-kit-trust.x86_64 0:0.20.7-3.el7 will be updated
---> Package p11-kit-trust.x86_64 0:0.23.5-3.el7 will be an update
---> Package pam.x86_64 0:1.1.8-18.el7 will be updated
---> Package pam.x86_64 0:1.1.8-22.el7 will be an update
---> Package pcre.x86_64 0:8.32-15.el7_2.1 will be updated
---> Package pcre.x86_64 0:8.32-17.el7 will be an update
---> Package perl.x86_64 4:5.16.3-291.el7 will be updated
---> Package perl.x86_64 4:5.16.3-294.el7_6 will be an update
---> Package perl-Getopt-Long.noarch 0:2.40-2.el7 will be updated
---> Package perl-Getopt-Long.noarch 0:2.40-3.el7 will be an update
---> Package perl-Pod-Escapes.noarch 1:1.04-291.el7 will be updated
---> Package perl-Pod-Escapes.noarch 1:1.04-294.el7_6 will be an update
---> Package perl-libs.x86_64 4:5.16.3-291.el7 will be updated
---> Package perl-libs.x86_64 4:5.16.3-294.el7_6 will be an update
---> Package perl-macros.x86_64 4:5.16.3-291.el7 will be updated
---> Package perl-macros.x86_64 4:5.16.3-294.el7_6 will be an update
---> Package policycoreutils.x86_64 0:2.5-11.el7_3 will be updated
---> Package policycoreutils.x86_64 0:2.5-29.el7_6.1 will be an update
---> Package procmail.x86_64 0:3.22-35.el7 will be updated
---> Package procmail.x86_64 0:3.22-36.el7_4.1 will be an update
---> Package procps-ng.x86_64 0:3.3.10-10.el7 will be updated
---> Package procps-ng.x86_64 0:3.3.10-23.el7 will be an update
---> Package psmisc.x86_64 0:22.20-11.el7 will be updated
---> Package psmisc.x86_64 0:22.20-15.el7 will be an update
---> Package pytalloc.x86_64 0:2.1.6-1.el7 will be updated
---> Package pytalloc.x86_64 0:2.1.13-1.el7 will be an update
---> Package python.x86_64 0:2.7.5-48.el7 will be updated
---> Package python.x86_64 0:2.7.5-77.el7_6 will be an update
---> Package python-libs.x86_64 0:2.7.5-48.el7 will be updated
---> Package python-libs.x86_64 0:2.7.5-77.el7_6 will be an update
---> Package python-urlgrabber.noarch 0:3.10-8.el7 will be updated
---> Package python-urlgrabber.noarch 0:3.10-9.el7 will be an update
---> Package quota.x86_64 1:4.01-14.el7 will be updated
---> Package quota.x86_64 1:4.01-17.el7 will be an update
---> Package quota-nls.noarch 1:4.01-14.el7 will be updated
---> Package quota-nls.noarch 1:4.01-17.el7 will be an update
---> Package readline.x86_64 0:6.2-9.el7 will be updated
---> Package readline.x86_64 0:6.2-10.el7 will be an update
---> Package rpcbind.x86_64 0:0.2.0-38.el7_3.1 will be updated
---> Package rpcbind.x86_64 0:0.2.0-47.el7 will be an update
---> Package rpm.x86_64 0:4.11.3-21.el7 will be updated
---> Package rpm.x86_64 0:4.11.3-35.el7 will be an update
---> Package rpm-build-libs.x86_64 0:4.11.3-21.el7 will be updated
---> Package rpm-build-libs.x86_64 0:4.11.3-35.el7 will be an update
---> Package rpm-libs.x86_64 0:4.11.3-21.el7 will be updated
---> Package rpm-libs.x86_64 0:4.11.3-35.el7 will be an update
---> Package rpm-python.x86_64 0:4.11.3-21.el7 will be updated
---> Package rpm-python.x86_64 0:4.11.3-35.el7 will be an update
---> Package rsync.x86_64 0:3.0.9-17.el7 will be updated
---> Package rsync.x86_64 0:3.1.2-6.el7_6.1 will be an update
---> Package rsyslog.x86_64 0:7.4.7-16.el7 will be updated
---> Package rsyslog.x86_64 0:8.24.0-34.el7 will be an update
--> Processing Dependency: libfastjson.so.4()(64bit) for package: rsyslog-8.24.0-34.el7.x86_64
---> Package samba.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba.x86_64 0:4.8.3-4.el7 will be an update
---> Package samba-client.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba-client.x86_64 0:4.8.3-4.el7 will be an update
---> Package samba-client-libs.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba-client-libs.x86_64 0:4.8.3-4.el7 will be an update
---> Package samba-common.noarch 0:4.4.4-14.el7_3 will be updated
---> Package samba-common.noarch 0:4.8.3-4.el7 will be an update
---> Package samba-common-libs.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba-common-libs.x86_64 0:4.8.3-4.el7 will be an update
---> Package samba-common-tools.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba-common-tools.x86_64 0:4.8.3-4.el7 will be an update
---> Package samba-libs.x86_64 0:4.4.4-14.el7_3 will be updated
---> Package samba-libs.x86_64 0:4.8.3-4.el7 will be an update
---> Package screen.x86_64 0:4.1.0-0.23.20120314git3c2946.el7_2 will be updated
---> Package screen.x86_64 0:4.1.0-0.25.20120314git3c2946.el7 will be an update
---> Package sendmail.x86_64 0:8.14.7-4.el7 will be updated
---> Package sendmail.x86_64 0:8.14.7-5.el7 will be an update
---> Package sendmail-cf.noarch 0:8.14.7-4.el7 will be updated
---> Package sendmail-cf.noarch 0:8.14.7-5.el7 will be an update
---> Package setup.noarch 0:2.8.71-7.el7 will be updated
---> Package setup.noarch 0:2.8.71-10.el7 will be an update
---> Package shadow-utils.x86_64 2:4.1.5.1-24.el7 will be updated
---> Package shadow-utils.x86_64 2:4.1.5.1-25.el7_6.1 will be an update
---> Package shared-mime-info.x86_64 0:1.1-9.el7 will be updated
---> Package shared-mime-info.x86_64 0:1.8-4.el7 will be an update
---> Package sudo.x86_64 0:1.8.6p7-23.el7_3 will be updated
---> Package sudo.x86_64 0:1.8.23-3.el7 will be an update
---> Package systemd.x86_64 0:219-30.el7_3.9 will be updated
---> Package systemd.x86_64 0:219-62.el7_6.6 will be an update
--> Processing Dependency: liblz4.so.1()(64bit) for package: systemd-219-62.el7_6.6.x86_64
---> Package systemd-libs.x86_64 0:219-30.el7_3.9 will be updated
---> Package systemd-libs.x86_64 0:219-62.el7_6.6 will be an update
---> Package systemd-sysv.x86_64 0:219-30.el7_3.9 will be updated
---> Package systemd-sysv.x86_64 0:219-62.el7_6.6 will be an update
---> Package tar.x86_64 2:1.26-31.el7 will be updated
---> Package tar.x86_64 2:1.26-35.el7 will be an update
---> Package tcpdump.x86_64 14:4.5.1-3.el7 will be updated
---> Package tcpdump.x86_64 14:4.9.2-3.el7 will be an update
---> Package tcsh.x86_64 0:6.18.01-13.el7_3.1 will be updated
---> Package tcsh.x86_64 0:6.18.01-15.el7 will be an update
---> Package telnet.x86_64 1:0.17-60.el7 will be updated
---> Package telnet.x86_64 1:0.17-64.el7 will be an update
---> Package tzdata.noarch 0:2017b-1.el7 will be updated
---> Package tzdata.noarch 0:2019a-1.el7 will be an update
---> Package unzip.x86_64 0:6.0-16.el7 will be updated
---> Package unzip.x86_64 0:6.0-19.el7 will be an update
---> Package util-linux.x86_64 0:2.23.2-33.el7_3.2 will be updated
---> Package util-linux.x86_64 0:2.23.2-59.el7_6.1 will be an update
--> Processing Dependency: libsmartcols = 2.23.2-59.el7_6.1 for package: util-linux-2.23.2-59.el7_6.1.x86_64
--> Processing Dependency: libsmartcols.so.1(SMARTCOLS_2.25)(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
--> Processing Dependency: libsmartcols.so.1()(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
---> Package vim-common.x86_64 2:7.4.160-1.el7_3.1 will be updated
---> Package vim-common.x86_64 2:7.4.160-5.el7 will be an update
---> Package vim-enhanced.x86_64 2:7.4.160-1.el7_3.1 will be updated
---> Package vim-enhanced.x86_64 2:7.4.160-5.el7 will be an update
---> Package vim-filesystem.x86_64 2:7.4.160-1.el7_3.1 will be updated
---> Package vim-filesystem.x86_64 2:7.4.160-5.el7 will be an update
---> Package vim-minimal.x86_64 2:7.4.160-1.el7_3.1 will be updated
---> Package vim-minimal.x86_64 2:7.4.160-5.el7 will be an update
---> Package wget.x86_64 0:1.14-13.el7 will be updated
---> Package wget.x86_64 0:1.14-18.el7 will be an update
---> Package yum.noarch 0:3.4.3-150.el7.centos will be updated
---> Package yum.noarch 0:3.4.3-161.el7.centos will be an update
---> Package yum-plugin-fastestmirror.noarch 0:1.1.31-40.el7 will be updated
---> Package yum-plugin-fastestmirror.noarch 0:1.1.31-50.el7 will be an update
---> Package zlib.x86_64 0:1.2.7-17.el7 will be updated
---> Package zlib.x86_64 0:1.2.7-18.el7 will be an update
--> Running transaction check
---> Package elfutils-default-yama-scope.noarch 0:0.172-2.el7 will be installed
---> Package libfastjson.x86_64 0:0.99.4-3.el7 will be installed
---> Package libsmartcols.x86_64 0:2.23.2-59.el7_6.1 will be installed
---> Package lz4.x86_64 0:1.7.5-2.el7 will be installed
---> Package nss-pem.x86_64 0:1.0.3-5.el7_6.1 will be installed
---> Package policycoreutils-python.x86_64 0:2.5-29.el7_6.1 will be installed
--> Processing Dependency: setools-libs >= 3.3.8-4 for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libsemanage-python >= 2.5-14 for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: audit-libs-python >= 2.1.3-4 for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: python-IPy for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libselinux-python for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libqpol.so.1(VERS_1.4)(64bit) for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libqpol.so.1(VERS_1.2)(64bit) for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libcgroup for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libapol.so.4(VERS_4.0)(64bit) for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: checkpolicy for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libqpol.so.1()(64bit) for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
--> Processing Dependency: libapol.so.4()(64bit) for package: policycoreutils-python-2.5-29.el7_6.1.x86_64
---> Package python-ply.noarch 0:3.4-11.el7 will be installed
---> Package selinux-policy.noarch 0:3.13.1-229.el7_6.12 will be installed
--> Running transaction check
---> Package audit-libs-python.x86_64 0:2.8.4-4.el7 will be installed
---> Package checkpolicy.x86_64 0:2.5-8.el7 will be installed
---> Package libcgroup.x86_64 0:0.41-20.el7 will be installed
---> Package libselinux-python.x86_64 0:2.5-14.1.el7 will be installed
---> Package libsemanage-python.x86_64 0:2.5-14.el7 will be installed
---> Package python-IPy.noarch 0:0.75-6.el7 will be installed
---> Package setools-libs.x86_64 0:3.3.8-4.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================================
 Package                               Arch             Version                                     Repository         Size
============================================================================================================================
Updating:
 GeoIP                                 x86_64           1.5.0-13.el7                                base              1.5 M
 acl                                   x86_64           2.2.51-14.el7                               base               81 k
 attr                                  x86_64           2.4.46-13.el7                               base               66 k
 audit-libs                            x86_64           2.8.4-4.el7                                 base              100 k
 authconfig                            x86_64           6.2.8-30.el7                                base              424 k
 avahi-libs                            x86_64           0.6.31-19.el7                               base               61 k
 bash                                  x86_64           4.2.46-31.el7                               base              1.0 M
 bind                                  x86_64           32:9.9.4-73.el7_6                           updates           1.8 M
 bind-libs                             x86_64           32:9.9.4-73.el7_6                           updates           1.0 M
 bind-libs-lite                        x86_64           32:9.9.4-73.el7_6                           updates           741 k
 bind-license                          noarch           32:9.9.4-73.el7_6                           updates            87 k
 binutils                              x86_64           2.27-34.base.el7                            base              5.9 M
 ca-certificates                       noarch           2018.2.22-70.0.el7_5                        base              392 k
 centos-release                        x86_64           7-6.1810.2.el7.centos                       base               26 k
 chkconfig                             x86_64           1.7.4-1.el7                                 base              181 k
 coreutils                             x86_64           8.22-23.el7                                 base              3.3 M
 cpio                                  x86_64           2.11-27.el7                                 base              211 k
 cronie                                x86_64           1.4.11-20.el7_6                             updates            91 k
 cronie-noanacron                      x86_64           1.4.11-20.el7_6                             updates            14 k
 cryptsetup-libs                       x86_64           2.0.3-3.el7                                 base              338 k
 cups-libs                             x86_64           1:1.6.3-35.el7                              base              357 k
 curl                                  x86_64           7.29.0-51.el7                               base              269 k
 cyrus-sasl                            x86_64           2.1.26-23.el7                               base               88 k
 cyrus-sasl-lib                        x86_64           2.1.26-23.el7                               base              155 k
 dbus                                  x86_64           1:1.10.24-13.el7_6                          updates           245 k
 dbus-libs                             x86_64           1:1.10.24-13.el7_6                          updates           169 k
 device-mapper                         x86_64           7:1.02.149-10.el7_6.7                       updates           293 k
 device-mapper-libs                    x86_64           7:1.02.149-10.el7_6.7                       updates           320 k
 dhclient                              x86_64           12:4.2.5-68.el7.centos.1                    base              284 k
 dhcp-common                           x86_64           12:4.2.5-68.el7.centos.1                    base              175 k
 dhcp-libs                             x86_64           12:4.2.5-68.el7.centos.1                    base              131 k
 dracut                                x86_64           033-554.el7                                 base              327 k
 e2fsprogs                             x86_64           1.42.9-13.el7                               base              699 k
 e2fsprogs-libs                        x86_64           1.42.9-13.el7                               base              167 k
 elfutils                              x86_64           0.172-2.el7                                 base              299 k
 elfutils-libelf                       x86_64           0.172-2.el7                                 base              194 k
 elfutils-libs                         x86_64           0.172-2.el7                                 base              285 k
 ethtool                               x86_64           2:4.8-9.el7                                 base              127 k
 fetchmail                             x86_64           6.3.24-7.el7                                base              546 k
 file-libs                             x86_64           5.11-35.el7                                 base              340 k
 filesystem                            x86_64           3.2-25.el7                                  base              1.0 M
 findutils                             x86_64           1:4.5.11-6.el7                              base              559 k
 fipscheck                             x86_64           1.4.1-6.el7                                 base               21 k
 fipscheck-lib                         x86_64           1.4.1-6.el7                                 base               11 k
 glib2                                 x86_64           2.56.1-2.el7                                base              2.5 M
 glibc                                 x86_64           2.17-260.el7_6.4                            updates           3.7 M
 glibc-common                          x86_64           2.17-260.el7_6.4                            updates            12 M
 gmp                                   x86_64           1:6.0.0-15.el7                              base              281 k
 gnupg2                                x86_64           2.0.22-5.el7_5                              base              1.5 M
 grep                                  x86_64           2.20-3.el7                                  base              344 k
 gzip                                  x86_64           1.5-10.el7                                  base              130 k
 hunspell-en                           noarch           0.20121024-6.el7                            base              194 k
 hunspell-en-GB                        noarch           0.20121024-6.el7                            base              239 k
 hunspell-en-US                        noarch           0.20121024-6.el7                            base              190 k
 info                                  x86_64           5.1-5.el7                                   base              233 k
 initscripts                           x86_64           9.49.46-1.el7                               base              439 k
 iproute                               x86_64           4.11.0-14.el7_6.2                           updates           764 k
 iptables                              x86_64           1.4.21-28.el7                               base              433 k
 iptables-services                     x86_64           1.4.21-28.el7                               base               52 k
 iputils                               x86_64           20160308-10.el7                             base              148 k
 kmod                                  x86_64           20-23.el7                                   base              121 k
 kmod-libs                             x86_64           20-23.el7                                   base               50 k
 kpartx                                x86_64           0.4.9-123.el7                               base               77 k
 krb5-libs                             x86_64           1.15.1-37.el7_6                             updates           803 k
 libacl                                x86_64           2.2.51-14.el7                               base               27 k
 libattr                               x86_64           2.4.46-13.el7                               base               18 k
 libblkid                              x86_64           2.23.2-59.el7_6.1                           updates           181 k
 libcap                                x86_64           2.22-9.el7                                  base               47 k
 libcom_err                            x86_64           1.42.9-13.el7                               base               41 k
 libcurl                               x86_64           7.29.0-51.el7                               base              221 k
 libdb                                 x86_64           5.3.21-24.el7                               base              720 k
 libdb-utils                           x86_64           5.3.21-24.el7                               base              132 k
 libgcc                                x86_64           4.8.5-36.el7_6.2                            updates           102 k
 libgcrypt                             x86_64           1.5.3-14.el7                                base              263 k
 libldb                                x86_64           1.3.4-1.el7                                 base              137 k
 libmount                              x86_64           2.23.2-59.el7_6.1                           updates           182 k
 libpcap                               x86_64           14:1.5.3-11.el7                             base              138 k
 libpwquality                          x86_64           1.2.3-5.el7                                 base               85 k
 libselinux                            x86_64           2.5-14.1.el7                                base              162 k
 libselinux-utils                      x86_64           2.5-14.1.el7                                base              151 k
 libsemanage                           x86_64           2.5-14.el7                                  base              151 k
 libsepol                              x86_64           2.5-10.el7                                  base              297 k
 libsmbclient                          x86_64           4.8.3-4.el7                                 base              134 k
 libss                                 x86_64           1.42.9-13.el7                               base               46 k
 libssh2                               x86_64           1.4.3-12.el7_6.2                            updates           135 k
 libstdc++                             x86_64           4.8.5-36.el7_6.2                            updates           305 k
 libtalloc                             x86_64           2.1.13-1.el7                                base               32 k
 libtasn1                              x86_64           4.10-1.el7                                  base              320 k
 libtdb                                x86_64           1.3.15-1.el7                                base               48 k
 libtevent                             x86_64           0.9.36-1.el7                                base               36 k
 libtirpc                              x86_64           0.2.4-0.15.el7                              base               89 k
 libuser                               x86_64           0.60-9.el7                                  base              400 k
 libuuid                               x86_64           2.23.2-59.el7_6.1                           updates            82 k
 libwbclient                           x86_64           4.8.3-4.el7                                 base              109 k
 lm_sensors-libs                       x86_64           3.4.0-6.20160601gitf9185e5.el7              base               42 k
 logrotate                             x86_64           3.8.6-17.el7                                base               70 k
 lsof                                  x86_64           4.87-6.el7                                  base              331 k
 mailx                                 x86_64           12.5-19.el7                                 base              245 k
 man-db                                x86_64           2.6.3-11.el7                                base              832 k
 mariadb-libs                          x86_64           1:5.5.60-1.el7_5                            base              758 k
 mlocate                               x86_64           0.26-8.el7                                  base              113 k
 ncurses                               x86_64           5.9-14.20130511.el7_4                       base              304 k
 ncurses-base                          noarch           5.9-14.20130511.el7_4                       base               68 k
 ncurses-libs                          x86_64           5.9-14.20130511.el7_4                       base              316 k
 net-snmp                              x86_64           1:5.7.2-37.el7                              base              331 k
 net-snmp-agent-libs                   x86_64           1:5.7.2-37.el7                              base              705 k
 net-snmp-libs                         x86_64           1:5.7.2-37.el7                              base              749 k
 net-snmp-utils                        x86_64           1:5.7.2-37.el7                              base              199 k
 nscd                                  x86_64           2.17-260.el7_6.4                            updates           281 k
 nspr                                  x86_64           4.19.0-1.el7_5                              base              127 k
 nss                                   x86_64           3.36.0-7.1.el7_6                            updates           835 k
 nss-softokn                           x86_64           3.36.0-5.el7_5                              base              315 k
 nss-softokn-freebl                    x86_64           3.36.0-5.el7_5                              base              222 k
 nss-sysinit                           x86_64           3.36.0-7.1.el7_6                            updates            62 k
 nss-tools                             x86_64           3.36.0-7.1.el7_6                            updates           515 k
 nss-util                              x86_64           3.36.0-1.1.el7_6                            updates            78 k
 ntsysv                                x86_64           1.7.4-1.el7                                 base               38 k
 openldap                              x86_64           2.4.44-21.el7_6                             updates           356 k
 openssh                               x86_64           7.4p1-16.el7                                base              510 k
 openssh-clients                       x86_64           7.4p1-16.el7                                base              655 k
 openssh-server                        x86_64           7.4p1-16.el7                                base              458 k
 openssl                               x86_64           1:1.0.2k-16.el7_6.1                         updates           493 k
 openssl-libs                          x86_64           1:1.0.2k-16.el7_6.1                         updates           1.2 M
 p11-kit                               x86_64           0.23.5-3.el7                                base              252 k
 p11-kit-trust                         x86_64           0.23.5-3.el7                                base              129 k
 pam                                   x86_64           1.1.8-22.el7                                base              720 k
 pcre                                  x86_64           8.32-17.el7                                 base              422 k
 perl                                  x86_64           4:5.16.3-294.el7_6                          updates           8.0 M
 perl-Getopt-Long                      noarch           2.40-3.el7                                  base               56 k
 perl-Pod-Escapes                      noarch           1:1.04-294.el7_6                            updates            51 k
 perl-libs                             x86_64           4:5.16.3-294.el7_6                          updates           688 k
 perl-macros                           x86_64           4:5.16.3-294.el7_6                          updates            44 k
 policycoreutils                       x86_64           2.5-29.el7_6.1                              updates           916 k
 procmail                              x86_64           3.22-36.el7_4.1                             base              171 k
 procps-ng                             x86_64           3.3.10-23.el7                               base              291 k
 psmisc                                x86_64           22.20-15.el7                                base              141 k
 pytalloc                              x86_64           2.1.13-1.el7                                base               17 k
 python                                x86_64           2.7.5-77.el7_6                              updates            94 k
 python-libs                           x86_64           2.7.5-77.el7_6                              updates           5.6 M
 python-urlgrabber                     noarch           3.10-9.el7                                  base              108 k
 quota                                 x86_64           1:4.01-17.el7                               base              179 k
 quota-nls                             noarch           1:4.01-17.el7                               base               90 k
 readline                              x86_64           6.2-10.el7                                  base              193 k
 rpcbind                               x86_64           0.2.0-47.el7                                base               60 k
 rpm                                   x86_64           4.11.3-35.el7                               base              1.2 M
 rpm-build-libs                        x86_64           4.11.3-35.el7                               base              106 k
 rpm-libs                              x86_64           4.11.3-35.el7                               base              277 k
 rpm-python                            x86_64           4.11.3-35.el7                               base               83 k
 rsync                                 x86_64           3.1.2-6.el7_6.1                             updates           404 k
 rsyslog                               x86_64           8.24.0-34.el7                               base              614 k
 samba                                 x86_64           4.8.3-4.el7                                 base              680 k
 samba-client                          x86_64           4.8.3-4.el7                                 base              618 k
 samba-client-libs                     x86_64           4.8.3-4.el7                                 base              4.8 M
 samba-common                          noarch           4.8.3-4.el7                                 base              206 k
 samba-common-libs                     x86_64           4.8.3-4.el7                                 base              164 k
 samba-common-tools                    x86_64           4.8.3-4.el7                                 base              448 k
 samba-libs                            x86_64           4.8.3-4.el7                                 base              276 k
 screen                                x86_64           4.1.0-0.25.20120314git3c2946.el7            base              552 k
 sendmail                              x86_64           8.14.7-5.el7                                base              736 k
 sendmail-cf                           noarch           8.14.7-5.el7                                base              186 k
 setup                                 noarch           2.8.71-10.el7                               base              166 k
 shadow-utils                          x86_64           2:4.1.5.1-25.el7_6.1                        updates           1.1 M
 shared-mime-info                      x86_64           1.8-4.el7                                   base              312 k
 sudo                                  x86_64           1.8.23-3.el7                                base              841 k
 systemd                               x86_64           219-62.el7_6.6                              updates           5.1 M
 systemd-libs                          x86_64           219-62.el7_6.6                              updates           407 k
 systemd-sysv                          x86_64           219-62.el7_6.6                              updates            84 k
 tar                                   x86_64           2:1.26-35.el7                               base              846 k
 tcpdump                               x86_64           14:4.9.2-3.el7                              base              421 k
 tcsh                                  x86_64           6.18.01-15.el7                              base              338 k
 telnet                                x86_64           1:0.17-64.el7                               base               64 k
 tzdata                                noarch           2019a-1.el7                                 updates           494 k
 unzip                                 x86_64           6.0-19.el7                                  base              170 k
 util-linux                            x86_64           2.23.2-59.el7_6.1                           updates           2.0 M
 vim-common                            x86_64           2:7.4.160-5.el7                             base              5.9 M
 vim-enhanced                          x86_64           2:7.4.160-5.el7                             base              1.0 M
 vim-filesystem                        x86_64           2:7.4.160-5.el7                             base               10 k
 vim-minimal                           x86_64           2:7.4.160-5.el7                             base              437 k
 wget                                  x86_64           1.14-18.el7                                 base              547 k
 yum                                   noarch           3.4.3-161.el7.centos                        base              1.2 M
 yum-plugin-fastestmirror              noarch           1.1.31-50.el7                               base               34 k
 zlib                                  x86_64           1.2.7-18.el7                                base               90 k
Installing for dependencies:
 audit-libs-python                     x86_64           2.8.4-4.el7                                 base               76 k
 checkpolicy                           x86_64           2.5-8.el7                                   base              295 k
 elfutils-default-yama-scope           noarch           0.172-2.el7                                 base               32 k
 libcgroup                             x86_64           0.41-20.el7                                 base               66 k
 libfastjson                           x86_64           0.99.4-3.el7                                base               27 k
 libselinux-python                     x86_64           2.5-14.1.el7                                base              235 k
 libsemanage-python                    x86_64           2.5-14.el7                                  base              113 k
 libsmartcols                          x86_64           2.23.2-59.el7_6.1                           updates           140 k
 lz4                                   x86_64           1.7.5-2.el7                                 base               98 k
 nss-pem                               x86_64           1.0.3-5.el7_6.1                             updates            74 k
 policycoreutils-python                x86_64           2.5-29.el7_6.1                              updates           456 k
 python-IPy                            noarch           0.75-6.el7                                  base               32 k
 python-ply                            noarch           3.4-11.el7                                  base              123 k
 selinux-policy                        noarch           3.13.1-229.el7_6.12                         updates           484 k
 setools-libs                          x86_64           3.3.8-4.el7                                 base              620 k

Transaction Summary
============================================================================================================================
Install               ( 15 Dependent packages)
Upgrade  182 Packages

Total download size: 117 M
Downloading packages:
Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
warning: /var/cache/yum/x86_64/7/base/packages/acl-2.2.51-14.el7.x86_64.rpm: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
Public key for acl-2.2.51-14.el7.x86_64.rpm is not installed
(1/197): acl-2.2.51-14.el7.x86_64.rpm                                                                |  81 kB  00:00:00     
(2/197): GeoIP-1.5.0-13.el7.x86_64.rpm                                                               | 1.5 MB  00:00:00     
(3/197): audit-libs-2.8.4-4.el7.x86_64.rpm                                                           | 100 kB  00:00:00     
(4/197): authconfig-6.2.8-30.el7.x86_64.rpm                                                          | 424 kB  00:00:00     
(5/197): attr-2.4.46-13.el7.x86_64.rpm                                                               |  66 kB  00:00:00     
(6/197): audit-libs-python-2.8.4-4.el7.x86_64.rpm                                                    |  76 kB  00:00:00     
(7/197): avahi-libs-0.6.31-19.el7.x86_64.rpm                                                         |  61 kB  00:00:00     
(8/197): bash-4.2.46-31.el7.x86_64.rpm                                                               | 1.0 MB  00:00:00     
Public key for bind-libs-9.9.4-73.el7_6.x86_64.rpm is not installed
(9/197): bind-libs-9.9.4-73.el7_6.x86_64.rpm                                                         | 1.0 MB  00:00:00     
(10/197): bind-libs-lite-9.9.4-73.el7_6.x86_64.rpm                                                   | 741 kB  00:00:00     
(11/197): bind-9.9.4-73.el7_6.x86_64.rpm                                                             | 1.8 MB  00:00:00     
(12/197): bind-license-9.9.4-73.el7_6.noarch.rpm                                                     |  87 kB  00:00:00     
(13/197): ca-certificates-2018.2.22-70.0.el7_5.noarch.rpm                                            | 392 kB  00:00:00     
(14/197): centos-release-7-6.1810.2.el7.centos.x86_64.rpm                                            |  26 kB  00:00:00     
(15/197): chkconfig-1.7.4-1.el7.x86_64.rpm                                                           | 181 kB  00:00:00     
(16/197): cpio-2.11-27.el7.x86_64.rpm                                                                | 211 kB  00:00:00     
(17/197): cronie-noanacron-1.4.11-20.el7_6.x86_64.rpm                                                |  14 kB  00:00:00     
(18/197): cryptsetup-libs-2.0.3-3.el7.x86_64.rpm                                                     | 338 kB  00:00:00     
(19/197): checkpolicy-2.5-8.el7.x86_64.rpm                                                           | 295 kB  00:00:00     
(20/197): cups-libs-1.6.3-35.el7.x86_64.rpm                                                          | 357 kB  00:00:00     
(21/197): curl-7.29.0-51.el7.x86_64.rpm                                                              | 269 kB  00:00:00     
(22/197): cyrus-sasl-2.1.26-23.el7.x86_64.rpm                                                        |  88 kB  00:00:00     
(23/197): cyrus-sasl-lib-2.1.26-23.el7.x86_64.rpm                                                    | 155 kB  00:00:00     
(24/197): dbus-1.10.24-13.el7_6.x86_64.rpm                                                           | 245 kB  00:00:00     
(25/197): cronie-1.4.11-20.el7_6.x86_64.rpm                                                          |  91 kB  00:00:00     
(26/197): dbus-libs-1.10.24-13.el7_6.x86_64.rpm                                                      | 169 kB  00:00:00     
(27/197): coreutils-8.22-23.el7.x86_64.rpm                                                           | 3.3 MB  00:00:00     
(28/197): device-mapper-libs-1.02.149-10.el7_6.7.x86_64.rpm                                          | 320 kB  00:00:00     
(29/197): device-mapper-1.02.149-10.el7_6.7.x86_64.rpm                                               | 293 kB  00:00:00     
(30/197): binutils-2.27-34.base.el7.x86_64.rpm                                                       | 5.9 MB  00:00:00     
(31/197): dhclient-4.2.5-68.el7.centos.1.x86_64.rpm                                                  | 284 kB  00:00:00     
(32/197): dhcp-common-4.2.5-68.el7.centos.1.x86_64.rpm                                               | 175 kB  00:00:00     
(33/197): dhcp-libs-4.2.5-68.el7.centos.1.x86_64.rpm                                                 | 131 kB  00:00:00     
(34/197): e2fsprogs-1.42.9-13.el7.x86_64.rpm                                                         | 699 kB  00:00:00     
(35/197): elfutils-default-yama-scope-0.172-2.el7.noarch.rpm                                         |  32 kB  00:00:00     
(36/197): elfutils-libelf-0.172-2.el7.x86_64.rpm                                                     | 194 kB  00:00:00     
(37/197): elfutils-0.172-2.el7.x86_64.rpm                                                            | 299 kB  00:00:00     
(38/197): elfutils-libs-0.172-2.el7.x86_64.rpm                                                       | 285 kB  00:00:00     
(39/197): dracut-033-554.el7.x86_64.rpm                                                              | 327 kB  00:00:00     
(40/197): e2fsprogs-libs-1.42.9-13.el7.x86_64.rpm                                                    | 167 kB  00:00:00     
(41/197): ethtool-4.8-9.el7.x86_64.rpm                                                               | 127 kB  00:00:00     
(42/197): fetchmail-6.3.24-7.el7.x86_64.rpm                                                          | 546 kB  00:00:00     
(43/197): filesystem-3.2-25.el7.x86_64.rpm                                                           | 1.0 MB  00:00:00     
(44/197): fipscheck-1.4.1-6.el7.x86_64.rpm                                                           |  21 kB  00:00:00     
(45/197): fipscheck-lib-1.4.1-6.el7.x86_64.rpm                                                       |  11 kB  00:00:00     
(46/197): file-libs-5.11-35.el7.x86_64.rpm                                                           | 340 kB  00:00:00     
(47/197): glib2-2.56.1-2.el7.x86_64.rpm                                                              | 2.5 MB  00:00:00     
(48/197): gmp-6.0.0-15.el7.x86_64.rpm                                                                | 281 kB  00:00:00     
(49/197): findutils-4.5.11-6.el7.x86_64.rpm                                                          | 559 kB  00:00:00     
(50/197): gzip-1.5-10.el7.x86_64.rpm                                                                 | 130 kB  00:00:00     
(51/197): grep-2.20-3.el7.x86_64.rpm                                                                 | 344 kB  00:00:00     
(52/197): gnupg2-2.0.22-5.el7_5.x86_64.rpm                                                           | 1.5 MB  00:00:00     
(53/197): hunspell-en-0.20121024-6.el7.noarch.rpm                                                    | 194 kB  00:00:00     
(54/197): hunspell-en-GB-0.20121024-6.el7.noarch.rpm                                                 | 239 kB  00:00:00     
(55/197): hunspell-en-US-0.20121024-6.el7.noarch.rpm                                                 | 190 kB  00:00:00     
(56/197): initscripts-9.49.46-1.el7.x86_64.rpm                                                       | 439 kB  00:00:00     
(57/197): glibc-2.17-260.el7_6.4.x86_64.rpm                                                          | 3.7 MB  00:00:00     
(58/197): iptables-1.4.21-28.el7.x86_64.rpm                                                          | 433 kB  00:00:00     
(59/197): iproute-4.11.0-14.el7_6.2.x86_64.rpm                                                       | 764 kB  00:00:00     
(60/197): iputils-20160308-10.el7.x86_64.rpm                                                         | 148 kB  00:00:00     
(61/197): info-5.1-5.el7.x86_64.rpm                                                                  | 233 kB  00:00:00     
(62/197): kmod-libs-20-23.el7.x86_64.rpm                                                             |  50 kB  00:00:00     
(63/197): kpartx-0.4.9-123.el7.x86_64.rpm                                                            |  77 kB  00:00:00     
(64/197): libacl-2.2.51-14.el7.x86_64.rpm                                                            |  27 kB  00:00:00     
(65/197): libattr-2.4.46-13.el7.x86_64.rpm                                                           |  18 kB  00:00:00     
(66/197): iptables-services-1.4.21-28.el7.x86_64.rpm                                                 |  52 kB  00:00:00     
(67/197): glibc-common-2.17-260.el7_6.4.x86_64.rpm                                                   |  12 MB  00:00:00     
(68/197): kmod-20-23.el7.x86_64.rpm                                                                  | 121 kB  00:00:00     
(69/197): krb5-libs-1.15.1-37.el7_6.x86_64.rpm                                                       | 803 kB  00:00:00     
(70/197): libblkid-2.23.2-59.el7_6.1.x86_64.rpm                                                      | 181 kB  00:00:00     
(71/197): libcgroup-0.41-20.el7.x86_64.rpm                                                           |  66 kB  00:00:00     
(72/197): libcap-2.22-9.el7.x86_64.rpm                                                               |  47 kB  00:00:00     
(73/197): libcom_err-1.42.9-13.el7.x86_64.rpm                                                        |  41 kB  00:00:00     
(74/197): libfastjson-0.99.4-3.el7.x86_64.rpm                                                        |  27 kB  00:00:00     
(75/197): libdb-utils-5.3.21-24.el7.x86_64.rpm                                                       | 132 kB  00:00:00     
(76/197): libcurl-7.29.0-51.el7.x86_64.rpm                                                           | 221 kB  00:00:00     
(77/197): libldb-1.3.4-1.el7.x86_64.rpm                                                              | 137 kB  00:00:00     
(78/197): libpcap-1.5.3-11.el7.x86_64.rpm                                                            | 138 kB  00:00:00     
(79/197): libpwquality-1.2.3-5.el7.x86_64.rpm                                                        |  85 kB  00:00:00     
(80/197): libselinux-2.5-14.1.el7.x86_64.rpm                                                         | 162 kB  00:00:00     
(81/197): libgcc-4.8.5-36.el7_6.2.x86_64.rpm                                                         | 102 kB  00:00:00     
(82/197): libgcrypt-1.5.3-14.el7.x86_64.rpm                                                          | 263 kB  00:00:00     
(83/197): libdb-5.3.21-24.el7.x86_64.rpm                                                             | 720 kB  00:00:00     
(84/197): libselinux-python-2.5-14.1.el7.x86_64.rpm                                                  | 235 kB  00:00:00     
(85/197): libmount-2.23.2-59.el7_6.1.x86_64.rpm                                                      | 182 kB  00:00:00     
(86/197): libsemanage-2.5-14.el7.x86_64.rpm                                                          | 151 kB  00:00:00     
(87/197): libsepol-2.5-10.el7.x86_64.rpm                                                             | 297 kB  00:00:00     
(88/197): libsmartcols-2.23.2-59.el7_6.1.x86_64.rpm                                                  | 140 kB  00:00:00     
(89/197): libss-1.42.9-13.el7.x86_64.rpm                                                             |  46 kB  00:00:00     
(90/197): libssh2-1.4.3-12.el7_6.2.x86_64.rpm                                                        | 135 kB  00:00:00     
(91/197): libselinux-utils-2.5-14.1.el7.x86_64.rpm                                                   | 151 kB  00:00:00     
(92/197): libtalloc-2.1.13-1.el7.x86_64.rpm                                                          |  32 kB  00:00:00     
(93/197): libtdb-1.3.15-1.el7.x86_64.rpm                                                             |  48 kB  00:00:00     
(94/197): libtevent-0.9.36-1.el7.x86_64.rpm                                                          |  36 kB  00:00:00     
(95/197): libtirpc-0.2.4-0.15.el7.x86_64.rpm                                                         |  89 kB  00:00:00     
(96/197): libsemanage-python-2.5-14.el7.x86_64.rpm                                                   | 113 kB  00:00:00     
(97/197): libtasn1-4.10-1.el7.x86_64.rpm                                                             | 320 kB  00:00:00     
(98/197): libuser-0.60-9.el7.x86_64.rpm                                                              | 400 kB  00:00:00     
(99/197): libuuid-2.23.2-59.el7_6.1.x86_64.rpm                                                       |  82 kB  00:00:00     
(100/197): lm_sensors-libs-3.4.0-6.20160601gitf9185e5.el7.x86_64.rpm                                 |  42 kB  00:00:00     
(101/197): lsof-4.87-6.el7.x86_64.rpm                                                                | 331 kB  00:00:00     
(102/197): libsmbclient-4.8.3-4.el7.x86_64.rpm                                                       | 134 kB  00:00:00     
(103/197): lz4-1.7.5-2.el7.x86_64.rpm                                                                |  98 kB  00:00:00     
(104/197): libstdc++-4.8.5-36.el7_6.2.x86_64.rpm                                                     | 305 kB  00:00:00     
(105/197): man-db-2.6.3-11.el7.x86_64.rpm                                                            | 832 kB  00:00:00     
(106/197): logrotate-3.8.6-17.el7.x86_64.rpm                                                         |  70 kB  00:00:00     
(107/197): libwbclient-4.8.3-4.el7.x86_64.rpm                                                        | 109 kB  00:00:00     
(108/197): mailx-12.5-19.el7.x86_64.rpm                                                              | 245 kB  00:00:00     
(109/197): mlocate-0.26-8.el7.x86_64.rpm                                                             | 113 kB  00:00:00     
(110/197): ncurses-5.9-14.20130511.el7_4.x86_64.rpm                                                  | 304 kB  00:00:00     
(111/197): ncurses-base-5.9-14.20130511.el7_4.noarch.rpm                                             |  68 kB  00:00:00     
(112/197): net-snmp-5.7.2-37.el7.x86_64.rpm                                                          | 331 kB  00:00:00     
(113/197): ncurses-libs-5.9-14.20130511.el7_4.x86_64.rpm                                             | 316 kB  00:00:00     
(114/197): net-snmp-utils-5.7.2-37.el7.x86_64.rpm                                                    | 199 kB  00:00:00     
(115/197): mariadb-libs-5.5.60-1.el7_5.x86_64.rpm                                                    | 758 kB  00:00:00     
(116/197): net-snmp-libs-5.7.2-37.el7.x86_64.rpm                                                     | 749 kB  00:00:00     
(117/197): nspr-4.19.0-1.el7_5.x86_64.rpm                                                            | 127 kB  00:00:00     
(118/197): net-snmp-agent-libs-5.7.2-37.el7.x86_64.rpm                                               | 705 kB  00:00:00     
(119/197): nss-3.36.0-7.1.el7_6.x86_64.rpm                                                           | 835 kB  00:00:00     
(120/197): nss-softokn-3.36.0-5.el7_5.x86_64.rpm                                                     | 315 kB  00:00:00     
(121/197): nss-pem-1.0.3-5.el7_6.1.x86_64.rpm                                                        |  74 kB  00:00:00     
(122/197): nss-sysinit-3.36.0-7.1.el7_6.x86_64.rpm                                                   |  62 kB  00:00:00     
(123/197): nscd-2.17-260.el7_6.4.x86_64.rpm                                                          | 281 kB  00:00:00     
(124/197): ntsysv-1.7.4-1.el7.x86_64.rpm                                                             |  38 kB  00:00:00     
(125/197): nss-util-3.36.0-1.1.el7_6.x86_64.rpm                                                      |  78 kB  00:00:00     
(126/197): openssh-7.4p1-16.el7.x86_64.rpm                                                           | 510 kB  00:00:00     
(127/197): openssh-server-7.4p1-16.el7.x86_64.rpm                                                    | 458 kB  00:00:00     
(128/197): nss-tools-3.36.0-7.1.el7_6.x86_64.rpm                                                     | 515 kB  00:00:00     
(129/197): openldap-2.4.44-21.el7_6.x86_64.rpm                                                       | 356 kB  00:00:00     
(130/197): nss-softokn-freebl-3.36.0-5.el7_5.x86_64.rpm                                              | 222 kB  00:00:00     
(131/197): openssh-clients-7.4p1-16.el7.x86_64.rpm                                                   | 655 kB  00:00:00     
(132/197): p11-kit-0.23.5-3.el7.x86_64.rpm                                                           | 252 kB  00:00:00     
(133/197): openssl-1.0.2k-16.el7_6.1.x86_64.rpm                                                      | 493 kB  00:00:00     
(134/197): p11-kit-trust-0.23.5-3.el7.x86_64.rpm                                                     | 129 kB  00:00:00     
(135/197): pcre-8.32-17.el7.x86_64.rpm                                                               | 422 kB  00:00:00     
(136/197): pam-1.1.8-22.el7.x86_64.rpm                                                               | 720 kB  00:00:00     
(137/197): openssl-libs-1.0.2k-16.el7_6.1.x86_64.rpm                                                 | 1.2 MB  00:00:00     
(138/197): perl-Getopt-Long-2.40-3.el7.noarch.rpm                                                    |  56 kB  00:00:00     
(139/197): perl-Pod-Escapes-1.04-294.el7_6.noarch.rpm                                                |  51 kB  00:00:00     
(140/197): perl-libs-5.16.3-294.el7_6.x86_64.rpm                                                     | 688 kB  00:00:00     
(141/197): perl-macros-5.16.3-294.el7_6.x86_64.rpm                                                   |  44 kB  00:00:00     
(142/197): policycoreutils-2.5-29.el7_6.1.x86_64.rpm                                                 | 916 kB  00:00:00     
(143/197): procmail-3.22-36.el7_4.1.x86_64.rpm                                                       | 171 kB  00:00:00     
(144/197): policycoreutils-python-2.5-29.el7_6.1.x86_64.rpm                                          | 456 kB  00:00:00     
(145/197): pytalloc-2.1.13-1.el7.x86_64.rpm                                                          |  17 kB  00:00:00     
(146/197): python-2.7.5-77.el7_6.x86_64.rpm                                                          |  94 kB  00:00:00     
(147/197): python-IPy-0.75-6.el7.noarch.rpm                                                          |  32 kB  00:00:00     
(148/197): python-ply-3.4-11.el7.noarch.rpm                                                          | 123 kB  00:00:00     
(149/197): python-urlgrabber-3.10-9.el7.noarch.rpm                                                   | 108 kB  00:00:00     
(150/197): quota-4.01-17.el7.x86_64.rpm                                                              | 179 kB  00:00:00     
(151/197): quota-nls-4.01-17.el7.noarch.rpm                                                          |  90 kB  00:00:00     
(152/197): psmisc-22.20-15.el7.x86_64.rpm                                                            | 141 kB  00:00:00     
(153/197): readline-6.2-10.el7.x86_64.rpm                                                            | 193 kB  00:00:00     
(154/197): rpcbind-0.2.0-47.el7.x86_64.rpm                                                           |  60 kB  00:00:00     
(155/197): rpm-build-libs-4.11.3-35.el7.x86_64.rpm                                                   | 106 kB  00:00:00     
(156/197): procps-ng-3.3.10-23.el7.x86_64.rpm                                                        | 291 kB  00:00:00     
(157/197): rpm-4.11.3-35.el7.x86_64.rpm                                                              | 1.2 MB  00:00:00     
(158/197): rpm-libs-4.11.3-35.el7.x86_64.rpm                                                         | 277 kB  00:00:00     
(159/197): rpm-python-4.11.3-35.el7.x86_64.rpm                                                       |  83 kB  00:00:00     
(160/197): python-libs-2.7.5-77.el7_6.x86_64.rpm                                                     | 5.6 MB  00:00:00     
(161/197): perl-5.16.3-294.el7_6.x86_64.rpm                                                          | 8.0 MB  00:00:00     
(162/197): rsync-3.1.2-6.el7_6.1.x86_64.rpm                                                          | 404 kB  00:00:00     
(163/197): rsyslog-8.24.0-34.el7.x86_64.rpm                                                          | 614 kB  00:00:00     
(164/197): samba-common-4.8.3-4.el7.noarch.rpm                                                       | 206 kB  00:00:00     
(165/197): samba-client-4.8.3-4.el7.x86_64.rpm                                                       | 618 kB  00:00:00     
(166/197): samba-4.8.3-4.el7.x86_64.rpm                                                              | 680 kB  00:00:00     
(167/197): samba-common-libs-4.8.3-4.el7.x86_64.rpm                                                  | 164 kB  00:00:00     
(168/197): samba-common-tools-4.8.3-4.el7.x86_64.rpm                                                 | 448 kB  00:00:00     
(169/197): samba-libs-4.8.3-4.el7.x86_64.rpm                                                         | 276 kB  00:00:00     
(170/197): sendmail-cf-8.14.7-5.el7.noarch.rpm                                                       | 186 kB  00:00:00     
(171/197): setools-libs-3.3.8-4.el7.x86_64.rpm                                                       | 620 kB  00:00:00     
(172/197): setup-2.8.71-10.el7.noarch.rpm                                                            | 166 kB  00:00:00     
(173/197): samba-client-libs-4.8.3-4.el7.x86_64.rpm                                                  | 4.8 MB  00:00:00     
(174/197): sendmail-8.14.7-5.el7.x86_64.rpm                                                          | 736 kB  00:00:00     
(175/197): selinux-policy-3.13.1-229.el7_6.12.noarch.rpm                                             | 484 kB  00:00:00     
(176/197): screen-4.1.0-0.25.20120314git3c2946.el7.x86_64.rpm                                        | 552 kB  00:00:00     
(177/197): shadow-utils-4.1.5.1-25.el7_6.1.x86_64.rpm                                                | 1.1 MB  00:00:00     
(178/197): shared-mime-info-1.8-4.el7.x86_64.rpm                                                     | 312 kB  00:00:00     
(179/197): systemd-libs-219-62.el7_6.6.x86_64.rpm                                                    | 407 kB  00:00:00     
(180/197): sudo-1.8.23-3.el7.x86_64.rpm                                                              | 841 kB  00:00:00     
(181/197): systemd-sysv-219-62.el7_6.6.x86_64.rpm                                                    |  84 kB  00:00:00     
(182/197): tar-1.26-35.el7.x86_64.rpm                                                                | 846 kB  00:00:00     
(183/197): tcsh-6.18.01-15.el7.x86_64.rpm                                                            | 338 kB  00:00:00     
(184/197): unzip-6.0-19.el7.x86_64.rpm                                                               | 170 kB  00:00:00     
(185/197): tcpdump-4.9.2-3.el7.x86_64.rpm                                                            | 421 kB  00:00:00     
(186/197): telnet-0.17-64.el7.x86_64.rpm                                                             |  64 kB  00:00:00     
(187/197): tzdata-2019a-1.el7.noarch.rpm                                                             | 494 kB  00:00:00     
(188/197): systemd-219-62.el7_6.6.x86_64.rpm                                                         | 5.1 MB  00:00:00     
(189/197): util-linux-2.23.2-59.el7_6.1.x86_64.rpm                                                   | 2.0 MB  00:00:00     
(190/197): vim-minimal-7.4.160-5.el7.x86_64.rpm                                                      | 437 kB  00:00:00     
(191/197): vim-filesystem-7.4.160-5.el7.x86_64.rpm                                                   |  10 kB  00:00:00     
(192/197): wget-1.14-18.el7.x86_64.rpm                                                               | 547 kB  00:00:00     
(193/197): yum-3.4.3-161.el7.centos.noarch.rpm                                                       | 1.2 MB  00:00:00     
(194/197): yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm                                         |  34 kB  00:00:00     
(195/197): zlib-1.2.7-18.el7.x86_64.rpm                                                              |  90 kB  00:00:00     
(196/197): vim-enhanced-7.4.160-5.el7.x86_64.rpm                                                     | 1.0 MB  00:00:00     
(197/197): vim-common-7.4.160-5.el7.x86_64.rpm                                                       | 5.9 MB  00:00:00     
----------------------------------------------------------------------------------------------------------------------------
Total                                                                                        30 MB/s | 117 MB  00:00:03     
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Importing GPG key 0xF4A80EB5:
 Userid     : "CentOS-7 Key (CentOS 7 Official Signing Key) <security@centos.org>"
 Fingerprint: 6341 ab27 53d7 8a78 a7c2 7bb1 24c6 a8a7 f4a8 0eb5
 Package    : centos-release-7-3.1611.el7.centos.x86_64 (installed)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : libgcc-4.8.5-36.el7_6.2.x86_64                                                                         1/379 
  Updating   : 32:bind-license-9.9.4-73.el7_6.noarch                                                                  2/379 
  Updating   : 1:quota-nls-4.01-17.el7.noarch                                                                         3/379 
  Updating   : ncurses-base-5.9-14.20130511.el7_4.noarch                                                              4/379 
  Updating   : hunspell-en-US-0.20121024-6.el7.noarch                                                                 5/379 
  Updating   : tzdata-2019a-1.el7.noarch                                                                              6/379 
  Updating   : nss-softokn-freebl-3.36.0-5.el7_5.x86_64                                                               7/379 
  Updating   : glibc-common-2.17-260.el7_6.4.x86_64                                                                   8/379 
  Updating   : glibc-2.17-260.el7_6.4.x86_64                                                                          9/379 
warning: /etc/nsswitch.conf created as /etc/nsswitch.conf.rpmnew
  Updating   : nspr-4.19.0-1.el7_5.x86_64                                                                            10/379 
  Updating   : nss-util-3.36.0-1.1.el7_6.x86_64                                                                      11/379 
  Updating   : libstdc++-4.8.5-36.el7_6.2.x86_64                                                                     12/379 
  Updating   : ncurses-libs-5.9-14.20130511.el7_4.x86_64                                                             13/379 
  Updating   : bash-4.2.46-31.el7.x86_64                                                                             14/379 
  Updating   : libsepol-2.5-10.el7.x86_64                                                                            15/379 
  Updating   : pcre-8.32-17.el7.x86_64                                                                               16/379 
  Updating   : libselinux-2.5-14.1.el7.x86_64                                                                        17/379 
  Updating   : zlib-1.2.7-18.el7.x86_64                                                                              18/379 
  Updating   : libcom_err-1.42.9-13.el7.x86_64                                                                       19/379 
  Updating   : audit-libs-2.8.4-4.el7.x86_64                                                                         20/379 
  Updating   : info-5.1-5.el7.x86_64                                                                                 21/379 
  Updating   : grep-2.20-3.el7.x86_64                                                                                22/379 
  Updating   : chkconfig-1.7.4-1.el7.x86_64                                                                          23/379 
  Updating   : libdb-5.3.21-24.el7.x86_64                                                                            24/379 
  Updating   : libtalloc-2.1.13-1.el7.x86_64                                                                         25/379 
  Updating   : libattr-2.4.46-13.el7.x86_64                                                                          26/379 
  Updating   : libacl-2.2.51-14.el7.x86_64                                                                           27/379 
  Updating   : libcap-2.22-9.el7.x86_64                                                                              28/379 
  Updating   : libtevent-0.9.36-1.el7.x86_64                                                                         29/379 
  Updating   : elfutils-libelf-0.172-2.el7.x86_64                                                                    30/379 
  Updating   : perl-Getopt-Long-2.40-3.el7.noarch                                                                    31/379 
  Updating   : 4:perl-macros-5.16.3-294.el7_6.x86_64                                                                 32/379 
  Updating   : 4:perl-libs-5.16.3-294.el7_6.x86_64                                                                   33/379 
  Updating   : 4:perl-5.16.3-294.el7_6.x86_64                                                                        34/379 
  Updating   : libuuid-2.23.2-59.el7_6.1.x86_64                                                                      35/379 
  Updating   : libtdb-1.3.15-1.el7.x86_64                                                                            36/379 
  Updating   : libgcrypt-1.5.3-14.el7.x86_64                                                                         37/379 
  Updating   : cpio-2.11-27.el7.x86_64                                                                               38/379 
  Updating   : readline-6.2-10.el7.x86_64                                                                            39/379 
  Updating   : libsemanage-2.5-14.el7.x86_64                                                                         40/379 
  Updating   : libldb-1.3.4-1.el7.x86_64                                                                             41/379 
  Updating   : 1:findutils-4.5.11-6.el7.x86_64                                                                       42/379 
  Updating   : GeoIP-1.5.0-13.el7.x86_64                                                                             43/379 
  Updating   : e2fsprogs-libs-1.42.9-13.el7.x86_64                                                                   44/379 
  Updating   : file-libs-5.11-35.el7.x86_64                                                                          45/379 
  Updating   : libselinux-utils-2.5-14.1.el7.x86_64                                                                  46/379 
  Updating   : iptables-1.4.21-28.el7.x86_64                                                                         47/379 
  Updating   : iproute-4.11.0-14.el7_6.2.x86_64                                                                      48/379 
  Updating   : nss-softokn-3.36.0-5.el7_5.x86_64                                                                     49/379 
  Updating   : lm_sensors-libs-3.4.0-6.20160601gitf9185e5.el7.x86_64                                                 50/379 
  Updating   : p11-kit-0.23.5-3.el7.x86_64                                                                           51/379 
  Installing : lz4-1.7.5-2.el7.x86_64                                                                                52/379 
  Updating   : acl-2.2.51-14.el7.x86_64                                                                              53/379 
  Updating   : 2:vim-minimal-7.4.160-5.el7.x86_64                                                                    54/379 
  Updating   : 2:tar-1.26-35.el7.x86_64                                                                              55/379 
  Updating   : libdb-utils-5.3.21-24.el7.x86_64                                                                      56/379 
  Updating   : libss-1.42.9-13.el7.x86_64                                                                            57/379 
  Updating   : kmod-libs-20-23.el7.x86_64                                                                            58/379 
  Installing : setools-libs-3.3.8-4.el7.x86_64                                                                       59/379 
  Updating   : procmail-3.22-36.el7_4.1.x86_64                                                                       60/379 
  Updating   : ncurses-5.9-14.20130511.el7_4.x86_64                                                                  61/379 
  Updating   : 1:gmp-6.0.0-15.el7.x86_64                                                                             62/379 
  Updating   : 14:libpcap-1.5.3-11.el7.x86_64                                                                        63/379 
  Installing : libfastjson-0.99.4-3.el7.x86_64                                                                       64/379 
  Updating   : libtasn1-4.10-1.el7.x86_64                                                                            65/379 
  Updating   : p11-kit-trust-0.23.5-3.el7.x86_64                                                                     66/379 
  Updating   : ca-certificates-2018.2.22-70.0.el7_5.noarch                                                           67/379 
  Updating   : krb5-libs-1.15.1-37.el7_6.x86_64                                                                      68/379 
  Updating   : 1:openssl-libs-1.0.2k-16.el7_6.1.x86_64                                                               69/379 
  Updating   : coreutils-8.22-23.el7.x86_64                                                                          70/379 
  Updating   : libpwquality-1.2.3-5.el7.x86_64                                                                       71/379 
  Updating   : pam-1.1.8-22.el7.x86_64                                                                               72/379 
  Updating   : python-libs-2.7.5-77.el7_6.x86_64                                                                     73/379 
  Updating   : python-2.7.5-77.el7_6.x86_64                                                                          74/379 
  Updating   : libblkid-2.23.2-59.el7_6.1.x86_64                                                                     75/379 
  Updating   : libmount-2.23.2-59.el7_6.1.x86_64                                                                     76/379 
  Updating   : glib2-2.56.1-2.el7.x86_64                                                                             77/379 
  Updating   : shared-mime-info-1.8-4.el7.x86_64                                                                     78/379 
  Updating   : gzip-1.5-10.el7.x86_64                                                                                79/379 
  Updating   : centos-release-7-6.1810.2.el7.centos.x86_64                                                           80/379 
  Updating   : setup-2.8.71-10.el7.noarch                                                                            81/379 
warning: /etc/group created as /etc/group.rpmnew
warning: /etc/shadow created as /etc/shadow.rpmnew
warning: /etc/shells created as /etc/shells.rpmnew
  Updating   : 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64                                                              82/379 
  Updating   : 1:net-snmp-libs-5.7.2-37.el7.x86_64                                                                   83/379 
  Updating   : cyrus-sasl-lib-2.1.26-23.el7.x86_64                                                                   84/379 
  Updating   : filesystem-3.2-25.el7.x86_64                                                                          85/379 
  Updating   : pytalloc-2.1.13-1.el7.x86_64                                                                          86/379 
  Installing : libselinux-python-2.5-14.1.el7.x86_64                                                                 87/379 
  Updating   : python-urlgrabber-3.10-9.el7.noarch                                                                   88/379 
  Installing : audit-libs-python-2.8.4-4.el7.x86_64                                                                  89/379 
  Installing : python-IPy-0.75-6.el7.noarch                                                                          90/379 
  Installing : libsemanage-python-2.5-14.el7.x86_64                                                                  91/379 
  Installing : python-ply-3.4-11.el7.noarch                                                                          92/379 
  Updating   : logrotate-3.8.6-17.el7.x86_64                                                                         93/379 
  Updating   : binutils-2.27-34.base.el7.x86_64                                                                      94/379 
  Installing : nss-pem-1.0.3-5.el7_6.1.x86_64                                                                        95/379 
  Updating   : nss-3.36.0-7.1.el7_6.x86_64                                                                           96/379 
  Updating   : nss-sysinit-3.36.0-7.1.el7_6.x86_64                                                                   97/379 
  Updating   : nss-tools-3.36.0-7.1.el7_6.x86_64                                                                     98/379 
  Updating   : 1:openssl-1.0.2k-16.el7_6.1.x86_64                                                                    99/379 
  Updating   : fipscheck-lib-1.4.1-6.el7.x86_64                                                                     100/379 
  Updating   : fipscheck-1.4.1-6.el7.x86_64                                                                         101/379 
  Updating   : 32:bind-libs-lite-9.9.4-73.el7_6.x86_64                                                              102/379 
  Updating   : libssh2-1.4.3-12.el7_6.2.x86_64                                                                      103/379 
  Updating   : libcurl-7.29.0-51.el7.x86_64                                                                         104/379 
  Updating   : curl-7.29.0-51.el7.x86_64                                                                            105/379 
  Updating   : rpm-libs-4.11.3-35.el7.x86_64                                                                        106/379 
  Updating   : rpm-4.11.3-35.el7.x86_64                                                                             107/379 
  Updating   : openldap-2.4.44-21.el7_6.x86_64                                                                      108/379 
  Updating   : libuser-0.60-9.el7.x86_64                                                                            109/379 
  Updating   : gnupg2-2.0.22-5.el7_5.x86_64                                                                         110/379 
  Updating   : rpm-build-libs-4.11.3-35.el7.x86_64                                                                  111/379 
  Updating   : rpm-python-4.11.3-35.el7.x86_64                                                                      112/379 
  Updating   : yum-plugin-fastestmirror-1.1.31-50.el7.noarch                                                        113/379 
  Updating   : yum-3.4.3-161.el7.centos.noarch                                                                      114/379 
  Updating   : 1:net-snmp-agent-libs-5.7.2-37.el7.x86_64                                                            115/379 
  Updating   : 1:mariadb-libs-5.5.60-1.el7_5.x86_64                                                                 116/379 
  Updating   : 32:bind-libs-9.9.4-73.el7_6.x86_64                                                                   117/379 
  Updating   : libtirpc-0.2.4-0.15.el7.x86_64                                                                       118/379 
  Installing : libsmartcols-2.23.2-59.el7_6.1.x86_64                                                                119/379 
  Updating   : util-linux-2.23.2-59.el7_6.1.x86_64                                                                  120/379 
  Updating   : procps-ng-3.3.10-23.el7.x86_64                                                                       121/379 
  Updating   : kpartx-0.4.9-123.el7.x86_64                                                                          122/379 
  Updating   : 7:device-mapper-1.02.149-10.el7_6.7.x86_64                                                           123/379 
  Updating   : dracut-033-554.el7.x86_64                                                                            124/379 
  Updating   : kmod-20-23.el7.x86_64                                                                                125/379 
  Updating   : 7:device-mapper-libs-1.02.149-10.el7_6.7.x86_64                                                      126/379 
  Updating   : cryptsetup-libs-2.0.3-3.el7.x86_64                                                                   127/379 
  Updating   : elfutils-libs-0.172-2.el7.x86_64                                                                     128/379 
  Updating   : systemd-libs-219-62.el7_6.6.x86_64                                                                   129/379 
  Updating   : 1:dbus-libs-1.10.24-13.el7_6.x86_64                                                                  130/379 
  Updating   : systemd-219-62.el7_6.6.x86_64                                                                        131/379 
  Installing : elfutils-default-yama-scope-0.172-2.el7.noarch                                                       132/379 
  Updating   : 1:dbus-1.10.24-13.el7_6.x86_64                                                                       133/379 
  Updating   : samba-common-4.8.3-4.el7.noarch                                                                      134/379 
  Updating   : systemd-sysv-219-62.el7_6.6.x86_64                                                                   135/379 
  Updating   : policycoreutils-2.5-29.el7_6.1.x86_64                                                                136/379 
  Updating   : iputils-20160308-10.el7.x86_64                                                                       137/379 
  Updating   : initscripts-9.49.46-1.el7.x86_64                                                                     138/379 
  Updating   : avahi-libs-0.6.31-19.el7.x86_64                                                                      139/379 
  Updating   : 12:dhcp-libs-4.2.5-68.el7.centos.1.x86_64                                                            140/379 
  Updating   : openssh-7.4p1-16.el7.x86_64                                                                          141/379 
  Updating   : 12:dhcp-common-4.2.5-68.el7.centos.1.x86_64                                                          142/379 
  Updating   : 1:cups-libs-1.6.3-35.el7.x86_64                                                                      143/379 
  Updating   : samba-common-libs-4.8.3-4.el7.x86_64                                                                 144/379 
  Updating   : libwbclient-4.8.3-4.el7.x86_64                                                                       145/379 
  Updating   : samba-client-libs-4.8.3-4.el7.x86_64                                                                 146/379 
  Updating   : samba-libs-4.8.3-4.el7.x86_64                                                                        147/379 
  Updating   : samba-common-tools-4.8.3-4.el7.x86_64                                                                148/379 
  Updating   : libsmbclient-4.8.3-4.el7.x86_64                                                                      149/379 
  Updating   : cyrus-sasl-2.1.26-23.el7.x86_64                                                                      150/379 
  Updating   : sendmail-8.14.7-5.el7.x86_64                                                                         151/379 
  Installing : selinux-policy-3.13.1-229.el7_6.12.noarch                                                            152/379 
  Updating   : rpcbind-0.2.0-47.el7.x86_64                                                                          153/379 
  Updating   : cronie-noanacron-1.4.11-20.el7_6.x86_64                                                              154/379 
  Updating   : cronie-1.4.11-20.el7_6.x86_64                                                                        155/379 
  Installing : libcgroup-0.41-20.el7.x86_64                                                                         156/379 
  Installing : checkpolicy-2.5-8.el7.x86_64                                                                         157/379 
  Installing : policycoreutils-python-2.5-29.el7_6.1.x86_64                                                         158/379 
  Updating   : hunspell-en-GB-0.20121024-6.el7.noarch                                                               159/379 
  Updating   : 2:vim-filesystem-7.4.160-5.el7.x86_64                                                                160/379 
  Updating   : 2:vim-common-7.4.160-5.el7.x86_64                                                                    161/379 
  Updating   : 2:vim-enhanced-7.4.160-5.el7.x86_64                                                                  162/379 
  Updating   : hunspell-en-0.20121024-6.el7.noarch                                                                  163/379 
  Updating   : 32:bind-9.9.4-73.el7_6.x86_64                                                                        164/379 
  Updating   : 1:quota-4.01-17.el7.x86_64                                                                           165/379 
  Updating   : sendmail-cf-8.14.7-5.el7.noarch                                                                      166/379 
  Updating   : samba-client-4.8.3-4.el7.x86_64                                                                      167/379 
  Updating   : samba-4.8.3-4.el7.x86_64                                                                             168/379 
  Updating   : 12:dhclient-4.2.5-68.el7.centos.1.x86_64                                                             169/379 
  Updating   : openssh-clients-7.4p1-16.el7.x86_64                                                                  170/379 
  Updating   : openssh-server-7.4p1-16.el7.x86_64                                                                   171/379 
warning: /etc/ssh/sshd_config created as /etc/ssh/sshd_config.rpmnew
  Updating   : 1:net-snmp-5.7.2-37.el7.x86_64                                                                       172/379 
  Updating   : authconfig-6.2.8-30.el7.x86_64                                                                       173/379 
  Updating   : rsync-3.1.2-6.el7_6.1.x86_64                                                                         174/379 
  Updating   : rsyslog-8.24.0-34.el7.x86_64                                                                         175/379 
  Updating   : nscd-2.17-260.el7_6.4.x86_64                                                                         176/379 
  Updating   : iptables-services-1.4.21-28.el7.x86_64                                                               177/379 
  Updating   : elfutils-0.172-2.el7.x86_64                                                                          178/379 
  Updating   : sudo-1.8.23-3.el7.x86_64                                                                             179/379 
  Updating   : mailx-12.5-19.el7.x86_64                                                                             180/379 
  Updating   : 1:net-snmp-utils-5.7.2-37.el7.x86_64                                                                 181/379 
  Updating   : 14:tcpdump-4.9.2-3.el7.x86_64                                                                        182/379 
  Updating   : screen-4.1.0-0.25.20120314git3c2946.el7.x86_64                                                       183/379 
  Updating   : mlocate-0.26-8.el7.x86_64                                                                            184/379 
  Updating   : man-db-2.6.3-11.el7.x86_64                                                                           185/379 
  Updating   : e2fsprogs-1.42.9-13.el7.x86_64                                                                       186/379 
  Updating   : tcsh-6.18.01-15.el7.x86_64                                                                           187/379 
  Updating   : fetchmail-6.3.24-7.el7.x86_64                                                                        188/379 
  Updating   : wget-1.14-18.el7.x86_64                                                                              189/379 
  Updating   : 1:perl-Pod-Escapes-1.04-294.el7_6.noarch                                                             190/379 
  Updating   : attr-2.4.46-13.el7.x86_64                                                                            191/379 
  Updating   : ntsysv-1.7.4-1.el7.x86_64                                                                            192/379 
  Updating   : psmisc-22.20-15.el7.x86_64                                                                           193/379 
  Updating   : lsof-4.87-6.el7.x86_64                                                                               194/379 
  Updating   : unzip-6.0-19.el7.x86_64                                                                              195/379 
  Updating   : 1:telnet-0.17-64.el7.x86_64                                                                          196/379 
  Updating   : 2:ethtool-4.8-9.el7.x86_64                                                                           197/379 
  Cleanup    : samba-client-4.4.4-14.el7_3.x86_64                                                                   198/379 
  Cleanup    : samba-4.4.4-14.el7_3.x86_64                                                                          199/379 
  Cleanup    : samba-common-tools-4.4.4-14.el7_3.x86_64                                                             200/379 
  Cleanup    : samba-libs-4.4.4-14.el7_3.x86_64                                                                     201/379 
  Cleanup    : samba-common-libs-4.4.4-14.el7_3.x86_64                                                              202/379 
  Cleanup    : 12:dhclient-4.2.5-47.el7.centos.x86_64                                                               203/379 
  Cleanup    : libsmbclient-4.4.4-14.el7_3.x86_64                                                                   204/379 
  Cleanup    : samba-client-libs-4.4.4-14.el7_3.x86_64                                                              205/379 
  Cleanup    : libwbclient-4.4.4-14.el7_3.x86_64                                                                    206/379 
  Cleanup    : yum-plugin-fastestmirror-1.1.31-40.el7.noarch                                                        207/379 
  Cleanup    : yum-3.4.3-150.el7.centos.noarch                                                                      208/379 
  Cleanup    : iptables-services-1.4.21-17.el7.x86_64                                                               209/379 
  Cleanup    : samba-common-4.4.4-14.el7_3.noarch                                                                   210/379 
  Cleanup    : hunspell-en-0.20121024-5.el7.noarch                                                                  211/379 
  Cleanup    : sendmail-cf-8.14.7-4.el7.noarch                                                                      212/379 
  Cleanup    : 1:net-snmp-5.7.2-24.el7_3.2.x86_64                                                                   213/379 
  Cleanup    : openssh-server-6.6.1p1-35.el7_3.x86_64                                                               214/379 
  Cleanup    : 32:bind-9.9.4-50.el7_3.1.x86_64                                                                      215/379 
  Cleanup    : rpm-python-4.11.3-21.el7.x86_64                                                                      216/379 
  Cleanup    : sendmail-8.14.7-4.el7.x86_64                                                                         217/379 
  Cleanup    : cyrus-sasl-2.1.26-20.el7_2.x86_64                                                                    218/379 

UPGRADE: Automatically re-enabling default systemd units:
	brandbot.path
	rhel-autorelabel.service
	rhel-autorelabel-mark.service
	rhel-configure.service
	rhel-dmesg.service
	rhel-domainname.service
	rhel-import-state.service
	rhel-loadmodules.service
	rhel-readonly.service

  Cleanup    : initscripts-9.49.37-1.el7_3.1.x86_64                                                                 219/379 
  Cleanup    : rpm-build-libs-4.11.3-21.el7.x86_64                                                                  220/379 
  Cleanup    : openssh-clients-6.6.1p1-35.el7_3.x86_64                                                              221/379 
  Cleanup    : 1:cups-libs-1.6.3-26.el7.x86_64                                                                      222/379 
  Cleanup    : 1:net-snmp-agent-libs-5.7.2-24.el7_3.2.x86_64                                                        223/379 
  Cleanup    : openssh-6.6.1p1-35.el7_3.x86_64                                                                      224/379 
  Cleanup    : gnupg2-2.0.22-4.el7.x86_64                                                                           225/379 
  Cleanup    : 32:bind-libs-9.9.4-50.el7_3.1.x86_64                                                                 226/379 
  Cleanup    : 32:bind-libs-lite-9.9.4-50.el7_3.1.x86_64                                                            227/379 
  Cleanup    : sudo-1.8.6p7-23.el7_3.x86_64                                                                         228/379 
  Cleanup    : nscd-2.17-157.el7_3.5.x86_64                                                                         229/379 
  Cleanup    : 2:vim-enhanced-7.4.160-1.el7_3.1.x86_64                                                              230/379 
  Cleanup    : wget-1.14-13.el7.x86_64                                                                              231/379 
  Cleanup    : rsyslog-7.4.7-16.el7.x86_64                                                                          232/379 
  Cleanup    : authconfig-6.2.8-14.el7.x86_64                                                                       233/379 
  Cleanup    : policycoreutils-2.5-11.el7_3.x86_64                                                                  234/379 
  Cleanup    : 1:openssl-1.0.1e-60.el7_3.1.x86_64                                                                   235/379 
  Cleanup    : elfutils-0.166-2.el7.x86_64                                                                          236/379 
  Cleanup    : iputils-20160308-8.el7.x86_64                                                                        237/379 
  Cleanup    : mailx-12.5-12.el7_0.x86_64                                                                           238/379 
  Cleanup    : 1:quota-4.01-14.el7.x86_64                                                                           239/379 
  Cleanup    : rpcbind-0.2.0-38.el7_3.1.x86_64                                                                      240/379 
  Cleanup    : fetchmail-6.3.24-5.el7.x86_64                                                                        241/379 
  Cleanup    : e2fsprogs-1.42.9-9.el7.x86_64                                                                        242/379 
  Cleanup    : iproute-3.10.0-74.el7.x86_64                                                                         243/379 
  Cleanup    : 1:mariadb-libs-5.5.52-1.el7.x86_64                                                                   244/379 
  Cleanup    : man-db-2.6.3-9.el7.x86_64                                                                            245/379 
  Cleanup    : 1:net-snmp-utils-5.7.2-24.el7_3.2.x86_64                                                             246/379 
  Cleanup    : screen-4.1.0-0.23.20120314git3c2946.el7_2.x86_64                                                     247/379 
  Cleanup    : logrotate-3.8.6-12.el7.x86_64                                                                        248/379 
  Cleanup    : pytalloc-2.1.6-1.el7.x86_64                                                                          249/379 
  Cleanup    : 14:tcpdump-4.5.1-3.el7.x86_64                                                                        250/379 
  Cleanup    : tcsh-6.18.01-13.el7_3.1.x86_64                                                                       251/379 
  Cleanup    : systemd-sysv-219-30.el7_3.9.x86_64                                                                   252/379 
  Cleanup    : python-urlgrabber-3.10-8.el7.noarch                                                                  253/379 
  Cleanup    : 12:dhcp-common-4.2.5-47.el7.centos.x86_64                                                            254/379 
  Cleanup    : 12:dhcp-libs-4.2.5-47.el7.centos.x86_64                                                              255/379 
  Cleanup    : cronie-1.4.11-14.el7_2.1.x86_64                                                                      256/379 
  Cleanup    : cronie-noanacron-1.4.11-14.el7_2.1.x86_64                                                            257/379 
  Cleanup    : 1:perl-Pod-Escapes-1.04-291.el7.noarch                                                               258/379 
  Cleanup    : perl-Getopt-Long-2.40-2.el7.noarch                                                                   259/379 
  Cleanup    : 4:perl-libs-5.16.3-291.el7.x86_64                                                                    260/379 
  Cleanup    : 4:perl-macros-5.16.3-291.el7.x86_64                                                                  261/379 
  Cleanup    : 4:perl-5.16.3-291.el7.x86_64                                                                         262/379 
  Cleanup    : python-2.7.5-48.el7.x86_64                                                                           263/379 
  Cleanup    : python-libs-2.7.5-48.el7.x86_64                                                                      264/379 
  Cleanup    : readline-6.2-9.el7.x86_64                                                                            265/379 
  Cleanup    : 2:vim-minimal-7.4.160-1.el7_3.1.x86_64                                                               266/379 
  Cleanup    : libldb-1.1.26-1.el7.x86_64                                                                           267/379 
  Cleanup    : ntsysv-1.7.2-1.el7_3.1.x86_64                                                                        268/379 
  Cleanup    : rsync-3.0.9-17.el7.x86_64                                                                            269/379 
  Cleanup    : kpartx-0.4.9-99.el7_3.3.x86_64                                                                       270/379 
  Cleanup    : cryptsetup-libs-1.7.2-1.el7.x86_64                                                                   271/379 
  Cleanup    : kmod-20-9.el7.x86_64                                                                                 272/379 
  Cleanup    : dracut-033-463.el7_3.2.x86_64                                                                        273/379 
  Cleanup    : 7:device-mapper-libs-1.02.135-1.el7_3.5.x86_64                                                       274/379 
  Cleanup    : 7:device-mapper-1.02.135-1.el7_3.5.x86_64                                                            275/379 
  Cleanup    : 1:dbus-1.6.12-17.el7.x86_64                                                                          276/379 
  Cleanup    : systemd-219-30.el7_3.9.x86_64                                                                        277/379 
  Cleanup    : util-linux-2.23.2-33.el7_3.2.x86_64                                                                  278/379 
  Cleanup    : binutils-2.25.1-22.base.el7.x86_64                                                                   279/379 
  Cleanup    : libuser-0.60-7.el7_1.x86_64                                                                          280/379 
  Cleanup    : openldap-2.4.40-13.el7.x86_64                                                                        281/379 
  Cleanup    : libcurl-7.29.0-35.el7.centos.x86_64                                                                  282/379 
  Cleanup    : curl-7.29.0-35.el7.centos.x86_64                                                                     283/379 
  Cleanup    : rpm-libs-4.11.3-21.el7.x86_64                                                                        284/379 
  Cleanup    : rpm-4.11.3-21.el7.x86_64                                                                             285/379 
  Cleanup    : nss-tools-3.28.4-1.2.el7_3.x86_64                                                                    286/379 
  Cleanup    : nss-sysinit-3.28.4-1.2.el7_3.x86_64                                                                  287/379 
  Cleanup    : nss-3.28.4-1.2.el7_3.x86_64                                                                          288/379 
  Cleanup    : nss-softokn-3.16.2.3-14.4.el7.x86_64                                                                 289/379 
  Cleanup    : shared-mime-info-1.1-9.el7.x86_64                                                                    290/379 
  Cleanup    : glib2-2.46.2-4.el7.x86_64                                                                            291/379 
  Cleanup    : libmount-2.23.2-33.el7_3.2.x86_64                                                                    292/379 
  Cleanup    : libblkid-2.23.2-33.el7_3.2.x86_64                                                                    293/379 
  Cleanup    : 2:tar-1.26-31.el7.x86_64                                                                             294/379 
  Cleanup    : nss-util-3.28.4-1.0.el7_3.x86_64                                                                     295/379 
  Cleanup    : 1:findutils-4.5.11-5.el7.x86_64                                                                      296/379 
  Cleanup    : procps-ng-3.3.10-10.el7.x86_64                                                                       297/379 
  Cleanup    : systemd-libs-219-30.el7_3.9.x86_64                                                                   298/379 
  Cleanup    : libpwquality-1.2.3-4.el7.x86_64                                                                      299/379 
  Cleanup    : pam-1.1.8-18.el7.x86_64                                                                              300/379 
  Cleanup    : elfutils-libs-0.166-2.el7.x86_64                                                                     301/379 
  Cleanup    : libssh2-1.4.3-10.el7_2.1.x86_64                                                                      302/379 
  Cleanup    : kmod-libs-20-9.el7.x86_64                                                                            303/379 
  Cleanup    : gzip-1.5-8.el7.x86_64                                                                                304/379 
  Cleanup    : libtirpc-0.2.4-0.8.el7_3.x86_64                                                                      305/379 
  Cleanup    : libselinux-utils-2.5-6.el7.x86_64                                                                    306/379 
  Cleanup    : mlocate-0.26-6.el7.x86_64                                                                            307/379 
  Cleanup    : 2:shadow-utils-4.1.5.1-24.el7.x86_64                                                                 308/379 
  Cleanup    : libsemanage-2.5-5.1.el7_3.x86_64                                                                     309/379 
  Cleanup    : psmisc-22.20-11.el7.x86_64                                                                           310/379 
  Cleanup    : elfutils-libelf-0.166-2.el7.x86_64                                                                   311/379 
  Cleanup    : libdb-utils-5.3.21-19.el7.x86_64                                                                     312/379 
  Cleanup    : cyrus-sasl-lib-2.1.26-20.el7_2.x86_64                                                                313/379 
  Cleanup    : acl-2.2.51-12.el7.x86_64                                                                             314/379 
  Cleanup    : cpio-2.11-24.el7.x86_64                                                                              315/379 
  Cleanup    : libtevent-0.9.28-1.el7.x86_64                                                                        316/379 
  Cleanup    : 1:net-snmp-libs-5.7.2-24.el7_3.2.x86_64                                                              317/379 
  Cleanup    : e2fsprogs-libs-1.42.9-9.el7.x86_64                                                                   318/379 
  Cleanup    : libss-1.42.9-9.el7.x86_64                                                                            319/379 
  Cleanup    : 2:vim-common-7.4.160-1.el7_3.1.x86_64                                                                320/379 
  Cleanup    : GeoIP-1.5.0-11.el7.x86_64                                                                            321/379 
  Cleanup    : fipscheck-lib-1.4.1-5.el7.x86_64                                                                     322/379 
  Cleanup    : fipscheck-1.4.1-5.el7.x86_64                                                                         323/379 
  Cleanup    : krb5-libs-1.14.1-27.el7_3.x86_64                                                                     324/379 
  Cleanup    : coreutils-8.22-18.el7.x86_64                                                                         325/379 
  Cleanup    : 1:openssl-libs-1.0.1e-60.el7_3.1.x86_64                                                              326/379 
  Cleanup    : grep-2.20-2.el7.x86_64                                                                               327/379 
  Cleanup    : info-5.1-4.el7.x86_64                                                                                328/379 
  Cleanup    : 1:gmp-6.0.0-12.el7_1.x86_64                                                                          329/379 
  Cleanup    : ca-certificates-2017.2.14-70.1.el7_3.noarch                                                          330/379 
  Cleanup    : p11-kit-trust-0.20.7-3.el7.x86_64                                                                    331/379 
  Cleanup    : chkconfig-1.7.2-1.el7_3.1.x86_64                                                                     332/379 
  Cleanup    : libacl-2.2.51-12.el7.x86_64                                                                          333/379 
  Cleanup    : libcap-2.22-8.el7.x86_64                                                                             334/379 
  Cleanup    : ncurses-5.9-13.20130511.el7.x86_64                                                                   335/379 
  Cleanup    : avahi-libs-0.6.31-17.el7.x86_64                                                                      336/379 
  Cleanup    : file-libs-5.11-33.el7.x86_64                                                                         337/379 
  Cleanup    : lsof-4.87-4.el7.x86_64                                                                               338/379 
  Cleanup    : 1:telnet-0.17-60.el7.x86_64                                                                          339/379 
  Cleanup    : iptables-1.4.21-17.el7.x86_64                                                                        340/379 
  Cleanup    : procmail-3.22-35.el7.x86_64                                                                          341/379 
  Cleanup    : attr-2.4.46-12.el7.x86_64                                                                            342/379 
  Cleanup    : unzip-6.0-16.el7.x86_64                                                                              343/379 
  Cleanup    : filesystem-3.2-21.el7.x86_64                                                                         344/379 
  Cleanup    : setup-2.8.71-7.el7.noarch                                                                            345/379 
  Cleanup    : libattr-2.4.46-12.el7.x86_64                                                                         346/379 
  Cleanup    : zlib-1.2.7-17.el7.x86_64                                                                             347/379 
  Cleanup    : 1:dbus-libs-1.6.12-17.el7.x86_64                                                                     348/379 
  Cleanup    : p11-kit-0.20.7-3.el7.x86_64                                                                          349/379 
  Cleanup    : libtasn1-3.8-3.el7.x86_64                                                                            350/379 
  Cleanup    : libcom_err-1.42.9-9.el7.x86_64                                                                       351/379 
  Cleanup    : libtalloc-2.1.6-1.el7.x86_64                                                                         352/379 
  Cleanup    : libdb-5.3.21-19.el7.x86_64                                                                           353/379 
  Cleanup    : audit-libs-2.6.5-3.el7_3.1.x86_64                                                                    354/379 
  Cleanup    : libgcrypt-1.5.3-13.el7_3.1.x86_64                                                                    355/379 
  Cleanup    : nspr-4.13.1-1.0.el7_3.x86_64                                                                         356/379 
  Cleanup    : libuuid-2.23.2-33.el7_3.2.x86_64                                                                     357/379 
  Cleanup    : libtdb-1.3.8-1.el7_2.x86_64                                                                          358/379 
  Cleanup    : 14:libpcap-1.5.3-8.el7.x86_64                                                                        359/379 
  Cleanup    : lm_sensors-libs-3.4.0-4.20160601gitf9185e5.el7.x86_64                                                360/379 
  Cleanup    : 2:ethtool-4.5-3.el7.x86_64                                                                           361/379 
  Cleanup    : centos-release-7-3.1611.el7.centos.x86_64                                                            362/379 
  Cleanup    : 2:vim-filesystem-7.4.160-1.el7_3.1.x86_64                                                            363/379 
  Cleanup    : 1:quota-nls-4.01-14.el7.noarch                                                                       364/379 
  Cleanup    : 32:bind-license-9.9.4-50.el7_3.1.noarch                                                              365/379 
  Cleanup    : hunspell-en-GB-0.20121024-5.el7.noarch                                                               366/379 
  Cleanup    : hunspell-en-US-0.20121024-5.el7.noarch                                                               367/379 
  Cleanup    : libsepol-2.5-6.el7.x86_64                                                                            368/379 
  Cleanup    : pcre-8.32-15.el7_2.1.x86_64                                                                          369/379 
  Cleanup    : libselinux-2.5-6.el7.x86_64                                                                          370/379 
  Cleanup    : glibc-common-2.17-157.el7_3.5.x86_64                                                                 371/379 
  Cleanup    : libstdc++-4.8.5-11.el7.x86_64                                                                        372/379 
  Cleanup    : ncurses-libs-5.9-13.20130511.el7.x86_64                                                              373/379 
  Cleanup    : bash-4.2.46-21.el7_3.x86_64                                                                          374/379 
  Cleanup    : nss-softokn-freebl-3.16.2.3-14.4.el7.x86_64                                                          375/379 
  Cleanup    : glibc-2.17-157.el7_3.5.x86_64                                                                        376/379 
  Cleanup    : ncurses-base-5.9-13.20130511.el7.noarch                                                              377/379 
  Cleanup    : tzdata-2017b-1.el7.noarch                                                                            378/379 
  Cleanup    : libgcc-4.8.5-11.el7.x86_64                                                                           379/379 
ValueError: SELinux policy is not managed or store cannot be accessed.
/var/tmp/rpm-tmp.bWboIQ: line 12: /etc/selinux/targeted/rpmbooleans.custom: No such file or directory
ValueError: SELinux policy is not managed or store cannot be accessed.
/var/tmp/rpm-tmp.bWboIQ: line 30: /etc/selinux/targeted/rpmbooleans.custom: No such file or directory
ValueError: SELinux policy is not managed or store cannot be accessed.
warning: %posttrans(bind-32:9.9.4-73.el7_6.x86_64) scriptlet failed, exit status 1
Non-fatal POSTTRANS scriptlet failure in rpm package 32:bind-9.9.4-73.el7_6.x86_64
  Verifying  : rpm-python-4.11.3-35.el7.x86_64                                                                        1/379 
  Verifying  : iproute-4.11.0-14.el7_6.2.x86_64                                                                       2/379 
  Verifying  : 14:libpcap-1.5.3-11.el7.x86_64                                                                         3/379 
  Verifying  : file-libs-5.11-35.el7.x86_64                                                                           4/379 
  Verifying  : sendmail-cf-8.14.7-5.el7.noarch                                                                        5/379 
  Verifying  : libtalloc-2.1.13-1.el7.x86_64                                                                          6/379 
  Verifying  : fipscheck-1.4.1-6.el7.x86_64                                                                           7/379 
  Verifying  : libsemanage-2.5-14.el7.x86_64                                                                          8/379 
  Verifying  : 1:openssl-libs-1.0.2k-16.el7_6.1.x86_64                                                                9/379 
  Verifying  : tcsh-6.18.01-15.el7.x86_64                                                                            10/379 
  Verifying  : samba-libs-4.8.3-4.el7.x86_64                                                                         11/379 
  Verifying  : setools-libs-3.3.8-4.el7.x86_64                                                                       12/379 
  Verifying  : rpm-libs-4.11.3-35.el7.x86_64                                                                         13/379 
  Verifying  : libmount-2.23.2-59.el7_6.1.x86_64                                                                     14/379 
  Verifying  : libldb-1.3.4-1.el7.x86_64                                                                             15/379 
  Verifying  : 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64                                                              16/379 
  Verifying  : iputils-20160308-10.el7.x86_64                                                                        17/379 
  Verifying  : rpm-build-libs-4.11.3-35.el7.x86_64                                                                   18/379 
  Verifying  : elfutils-libelf-0.172-2.el7.x86_64                                                                    19/379 
  Verifying  : libsepol-2.5-10.el7.x86_64                                                                            20/379 
  Verifying  : ca-certificates-2018.2.22-70.0.el7_5.noarch                                                           21/379 
  Verifying  : 2:vim-filesystem-7.4.160-5.el7.x86_64                                                                 22/379 
  Verifying  : gzip-1.5-10.el7.x86_64                                                                                23/379 
  Verifying  : 1:perl-Pod-Escapes-1.04-294.el7_6.noarch                                                              24/379 
  Verifying  : pytalloc-2.1.13-1.el7.x86_64                                                                          25/379 
  Verifying  : cpio-2.11-27.el7.x86_64                                                                               26/379 
  Verifying  : sudo-1.8.23-3.el7.x86_64                                                                              27/379 
  Verifying  : glib2-2.56.1-2.el7.x86_64                                                                             28/379 
  Verifying  : systemd-sysv-219-62.el7_6.6.x86_64                                                                    29/379 
  Verifying  : 14:tcpdump-4.9.2-3.el7.x86_64                                                                         30/379 
  Verifying  : selinux-policy-3.13.1-229.el7_6.12.noarch                                                             31/379 
  Verifying  : libdb-5.3.21-24.el7.x86_64                                                                            32/379 
  Verifying  : kmod-20-23.el7.x86_64                                                                                 33/379 
  Verifying  : screen-4.1.0-0.25.20120314git3c2946.el7.x86_64                                                        34/379 
  Verifying  : nspr-4.19.0-1.el7_5.x86_64                                                                            35/379 
  Verifying  : 2:ethtool-4.8-9.el7.x86_64                                                                            36/379 
  Verifying  : kpartx-0.4.9-123.el7.x86_64                                                                           37/379 
  Verifying  : glibc-2.17-260.el7_6.4.x86_64                                                                         38/379 
  Verifying  : rsync-3.1.2-6.el7_6.1.x86_64                                                                          39/379 
  Verifying  : nss-util-3.36.0-1.1.el7_6.x86_64                                                                      40/379 
  Verifying  : 32:bind-libs-lite-9.9.4-73.el7_6.x86_64                                                               41/379 
  Verifying  : 32:bind-9.9.4-73.el7_6.x86_64                                                                         42/379 
  Verifying  : 1:net-snmp-5.7.2-37.el7.x86_64                                                                        43/379 
  Verifying  : libgcrypt-1.5.3-14.el7.x86_64                                                                         44/379 
  Verifying  : yum-3.4.3-161.el7.centos.noarch                                                                       45/379 
  Verifying  : curl-7.29.0-51.el7.x86_64                                                                             46/379 
  Verifying  : nss-pem-1.0.3-5.el7_6.1.x86_64                                                                        47/379 
  Verifying  : acl-2.2.51-14.el7.x86_64                                                                              48/379 
  Verifying  : zlib-1.2.7-18.el7.x86_64                                                                              49/379 
  Verifying  : 2:vim-common-7.4.160-5.el7.x86_64                                                                     50/379 
  Verifying  : libss-1.42.9-13.el7.x86_64                                                                            51/379 
  Verifying  : logrotate-3.8.6-17.el7.x86_64                                                                         52/379 
  Verifying  : libselinux-python-2.5-14.1.el7.x86_64                                                                 53/379 
  Verifying  : readline-6.2-10.el7.x86_64                                                                            54/379 
  Verifying  : cyrus-sasl-2.1.26-23.el7.x86_64                                                                       55/379 
  Verifying  : samba-common-4.8.3-4.el7.noarch                                                                       56/379 
  Verifying  : ncurses-libs-5.9-14.20130511.el7_4.x86_64                                                             57/379 
  Verifying  : krb5-libs-1.15.1-37.el7_6.x86_64                                                                      58/379 
  Verifying  : hunspell-en-GB-0.20121024-6.el7.noarch                                                                59/379 
  Verifying  : psmisc-22.20-15.el7.x86_64                                                                            60/379 
  Verifying  : coreutils-8.22-23.el7.x86_64                                                                          61/379 
  Verifying  : nss-3.36.0-7.1.el7_6.x86_64                                                                           62/379 
  Verifying  : rpcbind-0.2.0-47.el7.x86_64                                                                           63/379 
  Verifying  : elfutils-libs-0.172-2.el7.x86_64                                                                      64/379 
  Verifying  : libselinux-utils-2.5-14.1.el7.x86_64                                                                  65/379 
  Verifying  : samba-common-libs-4.8.3-4.el7.x86_64                                                                  66/379 
  Verifying  : perl-Getopt-Long-2.40-3.el7.noarch                                                                    67/379 
  Verifying  : libcom_err-1.42.9-13.el7.x86_64                                                                       68/379 
  Verifying  : openldap-2.4.44-21.el7_6.x86_64                                                                       69/379 
  Verifying  : libssh2-1.4.3-12.el7_6.2.x86_64                                                                       70/379 
  Verifying  : libdb-utils-5.3.21-24.el7.x86_64                                                                      71/379 
  Verifying  : dracut-033-554.el7.x86_64                                                                             72/379 
  Verifying  : libattr-2.4.46-13.el7.x86_64                                                                          73/379 
  Verifying  : tzdata-2019a-1.el7.noarch                                                                             74/379 
  Verifying  : python-urlgrabber-3.10-9.el7.noarch                                                                   75/379 
  Verifying  : e2fsprogs-1.42.9-13.el7.x86_64                                                                        76/379 
  Verifying  : libfastjson-0.99.4-3.el7.x86_64                                                                       77/379 
  Verifying  : binutils-2.27-34.base.el7.x86_64                                                                      78/379 
  Verifying  : 1:net-snmp-utils-5.7.2-37.el7.x86_64                                                                  79/379 
  Verifying  : 4:perl-5.16.3-294.el7_6.x86_64                                                                        80/379 
  Verifying  : policycoreutils-python-2.5-29.el7_6.1.x86_64                                                          81/379 
  Verifying  : libwbclient-4.8.3-4.el7.x86_64                                                                        82/379 
  Verifying  : python-2.7.5-77.el7_6.x86_64                                                                          83/379 
  Verifying  : fetchmail-6.3.24-7.el7.x86_64                                                                         84/379 
  Verifying  : audit-libs-python-2.8.4-4.el7.x86_64                                                                  85/379 
  Verifying  : libuuid-2.23.2-59.el7_6.1.x86_64                                                                      86/379 
  Verifying  : pam-1.1.8-22.el7.x86_64                                                                               87/379 
  Verifying  : glibc-common-2.17-260.el7_6.4.x86_64                                                                  88/379 
  Verifying  : openssh-clients-7.4p1-16.el7.x86_64                                                                   89/379 
  Verifying  : ncurses-5.9-14.20130511.el7_4.x86_64                                                                  90/379 
  Verifying  : util-linux-2.23.2-59.el7_6.1.x86_64                                                                   91/379 
  Verifying  : audit-libs-2.8.4-4.el7.x86_64                                                                         92/379 
  Verifying  : p11-kit-trust-0.23.5-3.el7.x86_64                                                                     93/379 
  Verifying  : 2:vim-minimal-7.4.160-5.el7.x86_64                                                                    94/379 
  Verifying  : libpwquality-1.2.3-5.el7.x86_64                                                                       95/379 
  Verifying  : cyrus-sasl-lib-2.1.26-23.el7.x86_64                                                                   96/379 
  Verifying  : fipscheck-lib-1.4.1-6.el7.x86_64                                                                      97/379 
  Verifying  : authconfig-6.2.8-30.el7.x86_64                                                                        98/379 
  Verifying  : 1:telnet-0.17-64.el7.x86_64                                                                           99/379 
  Verifying  : GeoIP-1.5.0-13.el7.x86_64                                                                            100/379 
  Verifying  : sendmail-8.14.7-5.el7.x86_64                                                                         101/379 
  Verifying  : 12:dhcp-libs-4.2.5-68.el7.centos.1.x86_64                                                            102/379 
  Verifying  : libtevent-0.9.36-1.el7.x86_64                                                                        103/379 
  Verifying  : samba-common-tools-4.8.3-4.el7.x86_64                                                                104/379 
  Verifying  : 7:device-mapper-1.02.149-10.el7_6.7.x86_64                                                           105/379 
  Verifying  : openssh-7.4p1-16.el7.x86_64                                                                          106/379 
  Verifying  : unzip-6.0-19.el7.x86_64                                                                              107/379 
  Verifying  : rsyslog-8.24.0-34.el7.x86_64                                                                         108/379 
  Verifying  : samba-4.8.3-4.el7.x86_64                                                                             109/379 
  Verifying  : openssh-server-7.4p1-16.el7.x86_64                                                                   110/379 
  Verifying  : hunspell-en-US-0.20121024-6.el7.noarch                                                               111/379 
  Verifying  : 1:net-snmp-libs-5.7.2-37.el7.x86_64                                                                  112/379 
  Verifying  : 4:perl-libs-5.16.3-294.el7_6.x86_64                                                                  113/379 
  Verifying  : nss-sysinit-3.36.0-7.1.el7_6.x86_64                                                                  114/379 
  Verifying  : python-IPy-0.75-6.el7.noarch                                                                         115/379 
  Verifying  : 1:openssl-1.0.2k-16.el7_6.1.x86_64                                                                   116/379 
  Verifying  : 12:dhcp-common-4.2.5-68.el7.centos.1.x86_64                                                          117/379 
  Verifying  : samba-client-libs-4.8.3-4.el7.x86_64                                                                 118/379 
  Verifying  : lm_sensors-libs-3.4.0-6.20160601gitf9185e5.el7.x86_64                                                119/379 
  Verifying  : attr-2.4.46-13.el7.x86_64                                                                            120/379 
  Verifying  : libuser-0.60-9.el7.x86_64                                                                            121/379 
  Verifying  : cronie-noanacron-1.4.11-20.el7_6.x86_64                                                              122/379 
  Verifying  : libtasn1-4.10-1.el7.x86_64                                                                           123/379 
  Verifying  : shared-mime-info-1.8-4.el7.x86_64                                                                    124/379 
  Verifying  : centos-release-7-6.1810.2.el7.centos.x86_64                                                          125/379 
  Verifying  : python-libs-2.7.5-77.el7_6.x86_64                                                                    126/379 
  Verifying  : samba-client-4.8.3-4.el7.x86_64                                                                      127/379 
  Verifying  : p11-kit-0.23.5-3.el7.x86_64                                                                          128/379 
  Verifying  : 1:mariadb-libs-5.5.60-1.el7_5.x86_64                                                                 129/379 
  Verifying  : policycoreutils-2.5-29.el7_6.1.x86_64                                                                130/379 
  Verifying  : avahi-libs-0.6.31-19.el7.x86_64                                                                      131/379 
  Verifying  : procmail-3.22-36.el7_4.1.x86_64                                                                      132/379 
  Verifying  : rpm-4.11.3-35.el7.x86_64                                                                             133/379 
  Verifying  : filesystem-3.2-25.el7.x86_64                                                                         134/379 
  Verifying  : 1:dbus-libs-1.10.24-13.el7_6.x86_64                                                                  135/379 
  Verifying  : libsemanage-python-2.5-14.el7.x86_64                                                                 136/379 
  Verifying  : wget-1.14-18.el7.x86_64                                                                              137/379 
  Verifying  : libsmartcols-2.23.2-59.el7_6.1.x86_64                                                                138/379 
  Verifying  : libcurl-7.29.0-51.el7.x86_64                                                                         139/379 
  Verifying  : iptables-1.4.21-28.el7.x86_64                                                                        140/379 
  Verifying  : nscd-2.17-260.el7_6.4.x86_64                                                                         141/379 
  Verifying  : nss-softokn-freebl-3.36.0-5.el7_5.x86_64                                                             142/379 
  Verifying  : 32:bind-libs-9.9.4-73.el7_6.x86_64                                                                   143/379 
  Verifying  : ncurses-base-5.9-14.20130511.el7_4.noarch                                                            144/379 
  Verifying  : libtirpc-0.2.4-0.15.el7.x86_64                                                                       145/379 
  Verifying  : lsof-4.87-6.el7.x86_64                                                                               146/379 
  Verifying  : 12:dhclient-4.2.5-68.el7.centos.1.x86_64                                                             147/379 
  Verifying  : procps-ng-3.3.10-23.el7.x86_64                                                                       148/379 
  Verifying  : yum-plugin-fastestmirror-1.1.31-50.el7.noarch                                                        149/379 
  Verifying  : libgcc-4.8.5-36.el7_6.2.x86_64                                                                       150/379 
  Verifying  : 1:net-snmp-agent-libs-5.7.2-37.el7.x86_64                                                            151/379 
  Verifying  : 1:quota-nls-4.01-17.el7.noarch                                                                       152/379 
  Verifying  : 1:gmp-6.0.0-15.el7.x86_64                                                                            153/379 
  Verifying  : libacl-2.2.51-14.el7.x86_64                                                                          154/379 
  Verifying  : libblkid-2.23.2-59.el7_6.1.x86_64                                                                    155/379 
  Verifying  : pcre-8.32-17.el7.x86_64                                                                              156/379 
  Verifying  : cryptsetup-libs-2.0.3-3.el7.x86_64                                                                   157/379 
  Verifying  : 2:vim-enhanced-7.4.160-5.el7.x86_64                                                                  158/379 
  Verifying  : e2fsprogs-libs-1.42.9-13.el7.x86_64                                                                  159/379 
  Verifying  : systemd-libs-219-62.el7_6.6.x86_64                                                                   160/379 
  Verifying  : setup-2.8.71-10.el7.noarch                                                                           161/379 
  Verifying  : libsmbclient-4.8.3-4.el7.x86_64                                                                      162/379 
  Verifying  : iptables-services-1.4.21-28.el7.x86_64                                                               163/379 
  Verifying  : nss-tools-3.36.0-7.1.el7_6.x86_64                                                                    164/379 
  Verifying  : bash-4.2.46-31.el7.x86_64                                                                            165/379 
  Verifying  : libstdc++-4.8.5-36.el7_6.2.x86_64                                                                    166/379 
  Verifying  : initscripts-9.49.46-1.el7.x86_64                                                                     167/379 
  Verifying  : info-5.1-5.el7.x86_64                                                                                168/379 
  Verifying  : chkconfig-1.7.4-1.el7.x86_64                                                                         169/379 
  Verifying  : python-ply-3.4-11.el7.noarch                                                                         170/379 
  Verifying  : libcap-2.22-9.el7.x86_64                                                                             171/379 
  Verifying  : lz4-1.7.5-2.el7.x86_64                                                                               172/379 
  Verifying  : elfutils-0.172-2.el7.x86_64                                                                          173/379 
  Verifying  : cronie-1.4.11-20.el7_6.x86_64                                                                        174/379 
  Verifying  : systemd-219-62.el7_6.6.x86_64                                                                        175/379 
  Verifying  : libselinux-2.5-14.1.el7.x86_64                                                                       176/379 
  Verifying  : libcgroup-0.41-20.el7.x86_64                                                                         177/379 
  Verifying  : gnupg2-2.0.22-5.el7_5.x86_64                                                                         178/379 
  Verifying  : grep-2.20-3.el7.x86_64                                                                               179/379 
  Verifying  : mlocate-0.26-8.el7.x86_64                                                                            180/379 
  Verifying  : elfutils-default-yama-scope-0.172-2.el7.noarch                                                       181/379 
  Verifying  : 7:device-mapper-libs-1.02.149-10.el7_6.7.x86_64                                                      182/379 
  Verifying  : 1:dbus-1.10.24-13.el7_6.x86_64                                                                       183/379 
  Verifying  : 1:quota-4.01-17.el7.x86_64                                                                           184/379 
  Verifying  : 1:findutils-4.5.11-6.el7.x86_64                                                                      185/379 
  Verifying  : mailx-12.5-19.el7.x86_64                                                                             186/379 
  Verifying  : nss-softokn-3.36.0-5.el7_5.x86_64                                                                    187/379 
  Verifying  : 32:bind-license-9.9.4-73.el7_6.noarch                                                                188/379 
  Verifying  : 2:tar-1.26-35.el7.x86_64                                                                             189/379 
  Verifying  : hunspell-en-0.20121024-6.el7.noarch                                                                  190/379 
  Verifying  : kmod-libs-20-23.el7.x86_64                                                                           191/379 
  Verifying  : ntsysv-1.7.4-1.el7.x86_64                                                                            192/379 
  Verifying  : man-db-2.6.3-11.el7.x86_64                                                                           193/379 
  Verifying  : 4:perl-macros-5.16.3-294.el7_6.x86_64                                                                194/379 
  Verifying  : libtdb-1.3.15-1.el7.x86_64                                                                           195/379 
  Verifying  : checkpolicy-2.5-8.el7.x86_64                                                                         196/379 
  Verifying  : 1:cups-libs-1.6.3-35.el7.x86_64                                                                      197/379 
  Verifying  : 14:tcpdump-4.5.1-3.el7.x86_64                                                                        198/379 
  Verifying  : nss-util-3.28.4-1.0.el7_3.x86_64                                                                     199/379 
  Verifying  : glibc-2.17-157.el7_3.5.x86_64                                                                        200/379 
  Verifying  : binutils-2.25.1-22.base.el7.x86_64                                                                   201/379 
  Verifying  : wget-1.14-13.el7.x86_64                                                                              202/379 
  Verifying  : iptables-1.4.21-17.el7.x86_64                                                                        203/379 
  Verifying  : elfutils-libs-0.166-2.el7.x86_64                                                                     204/379 
  Verifying  : libcurl-7.29.0-35.el7.centos.x86_64                                                                  205/379 
  Verifying  : 4:perl-macros-5.16.3-291.el7.x86_64                                                                  206/379 
  Verifying  : tzdata-2017b-1.el7.noarch                                                                            207/379 
  Verifying  : libtasn1-3.8-3.el7.x86_64                                                                            208/379 
  Verifying  : shared-mime-info-1.1-9.el7.x86_64                                                                    209/379 
  Verifying  : 12:dhcp-common-4.2.5-47.el7.centos.x86_64                                                            210/379 
  Verifying  : 1:net-snmp-libs-5.7.2-24.el7_3.2.x86_64                                                              211/379 
  Verifying  : unzip-6.0-16.el7.x86_64                                                                              212/379 
  Verifying  : pytalloc-2.1.6-1.el7.x86_64                                                                          213/379 
  Verifying  : authconfig-6.2.8-14.el7.x86_64                                                                       214/379 
  Verifying  : yum-plugin-fastestmirror-1.1.31-40.el7.noarch                                                        215/379 
  Verifying  : python-libs-2.7.5-48.el7.x86_64                                                                      216/379 
  Verifying  : libwbclient-4.4.4-14.el7_3.x86_64                                                                    217/379 
  Verifying  : logrotate-3.8.6-12.el7.x86_64                                                                        218/379 
  Verifying  : filesystem-3.2-21.el7.x86_64                                                                         219/379 
  Verifying  : nss-tools-3.28.4-1.2.el7_3.x86_64                                                                    220/379 
  Verifying  : libsepol-2.5-6.el7.x86_64                                                                            221/379 
  Verifying  : coreutils-8.22-18.el7.x86_64                                                                         222/379 
  Verifying  : samba-common-4.4.4-14.el7_3.noarch                                                                   223/379 
  Verifying  : 2:vim-common-7.4.160-1.el7_3.1.x86_64                                                                224/379 
  Verifying  : libcap-2.22-8.el7.x86_64                                                                             225/379 
  Verifying  : 4:perl-5.16.3-291.el7.x86_64                                                                         226/379 
  Verifying  : libuuid-2.23.2-33.el7_3.2.x86_64                                                                     227/379 
  Verifying  : systemd-libs-219-30.el7_3.9.x86_64                                                                   228/379 
  Verifying  : 1:perl-Pod-Escapes-1.04-291.el7.noarch                                                               229/379 
  Verifying  : ncurses-base-5.9-13.20130511.el7.noarch                                                              230/379 
  Verifying  : libsemanage-2.5-5.1.el7_3.x86_64                                                                     231/379 
  Verifying  : nss-softokn-freebl-3.16.2.3-14.4.el7.x86_64                                                          232/379 
  Verifying  : ncurses-5.9-13.20130511.el7.x86_64                                                                   233/379 
  Verifying  : libtirpc-0.2.4-0.8.el7_3.x86_64                                                                      234/379 
  Verifying  : elfutils-libelf-0.166-2.el7.x86_64                                                                   235/379 
  Verifying  : 7:device-mapper-1.02.135-1.el7_3.5.x86_64                                                            236/379 
  Verifying  : nss-3.28.4-1.2.el7_3.x86_64                                                                          237/379 
  Verifying  : openssh-server-6.6.1p1-35.el7_3.x86_64                                                               238/379 
  Verifying  : 2:ethtool-4.5-3.el7.x86_64                                                                           239/379 
  Verifying  : 1:quota-nls-4.01-14.el7.noarch                                                                       240/379 
  Verifying  : libgcrypt-1.5.3-13.el7_3.1.x86_64                                                                    241/379 
  Verifying  : kmod-20-9.el7.x86_64                                                                                 242/379 
  Verifying  : 1:net-snmp-5.7.2-24.el7_3.2.x86_64                                                                   243/379 
  Verifying  : 1:gmp-6.0.0-12.el7_1.x86_64                                                                          244/379 
  Verifying  : 1:mariadb-libs-5.5.52-1.el7.x86_64                                                                   245/379 
  Verifying  : openssh-6.6.1p1-35.el7_3.x86_64                                                                      246/379 
  Verifying  : grep-2.20-2.el7.x86_64                                                                               247/379 
  Verifying  : lsof-4.87-4.el7.x86_64                                                                               248/379 
  Verifying  : iproute-3.10.0-74.el7.x86_64                                                                         249/379 
  Verifying  : gnupg2-2.0.22-4.el7.x86_64                                                                           250/379 
  Verifying  : libmount-2.23.2-33.el7_3.2.x86_64                                                                    251/379 
  Verifying  : libdb-5.3.21-19.el7.x86_64                                                                           252/379 
  Verifying  : screen-4.1.0-0.23.20120314git3c2946.el7_2.x86_64                                                     253/379 
  Verifying  : glibc-common-2.17-157.el7_3.5.x86_64                                                                 254/379 
  Verifying  : 4:perl-libs-5.16.3-291.el7.x86_64                                                                    255/379 
  Verifying  : 2:vim-minimal-7.4.160-1.el7_3.1.x86_64                                                               256/379 
  Verifying  : nspr-4.13.1-1.0.el7_3.x86_64                                                                         257/379 
  Verifying  : lm_sensors-libs-3.4.0-4.20160601gitf9185e5.el7.x86_64                                                258/379 
  Verifying  : p11-kit-trust-0.20.7-3.el7.x86_64                                                                    259/379 
  Verifying  : p11-kit-0.20.7-3.el7.x86_64                                                                          260/379 
  Verifying  : python-2.7.5-48.el7.x86_64                                                                           261/379 
  Verifying  : rsync-3.0.9-17.el7.x86_64                                                                            262/379 
  Verifying  : 1:openssl-1.0.1e-60.el7_3.1.x86_64                                                                   263/379 
  Verifying  : libselinux-utils-2.5-6.el7.x86_64                                                                    264/379 
  Verifying  : 1:dbus-libs-1.6.12-17.el7.x86_64                                                                     265/379 
  Verifying  : krb5-libs-1.14.1-27.el7_3.x86_64                                                                     266/379 
  Verifying  : 12:dhclient-4.2.5-47.el7.centos.x86_64                                                               267/379 
  Verifying  : ca-certificates-2017.2.14-70.1.el7_3.noarch                                                          268/379 
  Verifying  : initscripts-9.49.37-1.el7_3.1.x86_64                                                                 269/379 
  Verifying  : samba-client-4.4.4-14.el7_3.x86_64                                                                   270/379 
  Verifying  : 1:findutils-4.5.11-5.el7.x86_64                                                                      271/379 
  Verifying  : 12:dhcp-libs-4.2.5-47.el7.centos.x86_64                                                              272/379 
  Verifying  : libdb-utils-5.3.21-19.el7.x86_64                                                                     273/379 
  Verifying  : ncurses-libs-5.9-13.20130511.el7.x86_64                                                              274/379 
  Verifying  : hunspell-en-US-0.20121024-5.el7.noarch                                                               275/379 
  Verifying  : sendmail-8.14.7-4.el7.x86_64                                                                         276/379 
  Verifying  : cryptsetup-libs-1.7.2-1.el7.x86_64                                                                   277/379 
  Verifying  : pcre-8.32-15.el7_2.1.x86_64                                                                          278/379 
  Verifying  : file-libs-5.11-33.el7.x86_64                                                                         279/379 
  Verifying  : samba-client-libs-4.4.4-14.el7_3.x86_64                                                              280/379 
  Verifying  : openssh-clients-6.6.1p1-35.el7_3.x86_64                                                              281/379 
  Verifying  : systemd-219-30.el7_3.9.x86_64                                                                        282/379 
  Verifying  : 1:openssl-libs-1.0.1e-60.el7_3.1.x86_64                                                              283/379 
  Verifying  : dracut-033-463.el7_3.2.x86_64                                                                        284/379 
  Verifying  : libpwquality-1.2.3-4.el7.x86_64                                                                      285/379 
  Verifying  : hunspell-en-0.20121024-5.el7.noarch                                                                  286/379 
  Verifying  : 2:shadow-utils-4.1.5.1-24.el7.x86_64                                                                 287/379 
  Verifying  : attr-2.4.46-12.el7.x86_64                                                                            288/379 
  Verifying  : libcom_err-1.42.9-9.el7.x86_64                                                                       289/379 
  Verifying  : glib2-2.46.2-4.el7.x86_64                                                                            290/379 
  Verifying  : curl-7.29.0-35.el7.centos.x86_64                                                                     291/379 
  Verifying  : e2fsprogs-libs-1.42.9-9.el7.x86_64                                                                   292/379 
  Verifying  : mailx-12.5-12.el7_0.x86_64                                                                           293/379 
  Verifying  : samba-4.4.4-14.el7_3.x86_64                                                                          294/379 
  Verifying  : hunspell-en-GB-0.20121024-5.el7.noarch                                                               295/379 
  Verifying  : cyrus-sasl-lib-2.1.26-20.el7_2.x86_64                                                                296/379 
  Verifying  : samba-common-libs-4.4.4-14.el7_3.x86_64                                                              297/379 
  Verifying  : policycoreutils-2.5-11.el7_3.x86_64                                                                  298/379 
  Verifying  : procmail-3.22-35.el7.x86_64                                                                          299/379 
  Verifying  : libsmbclient-4.4.4-14.el7_3.x86_64                                                                   300/379 
  Verifying  : nscd-2.17-157.el7_3.5.x86_64                                                                         301/379 
  Verifying  : audit-libs-2.6.5-3.el7_3.1.x86_64                                                                    302/379 
  Verifying  : fipscheck-1.4.1-5.el7.x86_64                                                                         303/379 
  Verifying  : ntsysv-1.7.2-1.el7_3.1.x86_64                                                                        304/379 
  Verifying  : libss-1.42.9-9.el7.x86_64                                                                            305/379 
  Verifying  : sudo-1.8.6p7-23.el7_3.x86_64                                                                         306/379 
  Verifying  : nss-softokn-3.16.2.3-14.4.el7.x86_64                                                                 307/379 
  Verifying  : chkconfig-1.7.2-1.el7_3.1.x86_64                                                                     308/379 
  Verifying  : libtdb-1.3.8-1.el7_2.x86_64                                                                          309/379 
  Verifying  : setup-2.8.71-7.el7.noarch                                                                            310/379 
  Verifying  : libblkid-2.23.2-33.el7_3.2.x86_64                                                                    311/379 
  Verifying  : kpartx-0.4.9-99.el7_3.3.x86_64                                                                       312/379 
  Verifying  : util-linux-2.23.2-33.el7_3.2.x86_64                                                                  313/379 
  Verifying  : libtevent-0.9.28-1.el7.x86_64                                                                        314/379 
  Verifying  : cyrus-sasl-2.1.26-20.el7_2.x86_64                                                                    315/379 
  Verifying  : procps-ng-3.3.10-10.el7.x86_64                                                                       316/379 
  Verifying  : libstdc++-4.8.5-11.el7.x86_64                                                                        317/379 
  Verifying  : cronie-1.4.11-14.el7_2.1.x86_64                                                                      318/379 
  Verifying  : cpio-2.11-24.el7.x86_64                                                                              319/379 
  Verifying  : 1:net-snmp-utils-5.7.2-24.el7_3.2.x86_64                                                             320/379 
  Verifying  : info-5.1-4.el7.x86_64                                                                                321/379 
  Verifying  : 14:libpcap-1.5.3-8.el7.x86_64                                                                        322/379 
  Verifying  : tcsh-6.18.01-13.el7_3.1.x86_64                                                                       323/379 
  Verifying  : 1:net-snmp-agent-libs-5.7.2-24.el7_3.2.x86_64                                                        324/379 
  Verifying  : 1:dbus-1.6.12-17.el7.x86_64                                                                          325/379 
  Verifying  : bash-4.2.46-21.el7_3.x86_64                                                                          326/379 
  Verifying  : kmod-libs-20-9.el7.x86_64                                                                            327/379 
  Verifying  : fipscheck-lib-1.4.1-5.el7.x86_64                                                                     328/379 
  Verifying  : libuser-0.60-7.el7_1.x86_64                                                                          329/379 
  Verifying  : libacl-2.2.51-12.el7.x86_64                                                                          330/379 
  Verifying  : readline-6.2-9.el7.x86_64                                                                            331/379 
  Verifying  : 7:device-mapper-libs-1.02.135-1.el7_3.5.x86_64                                                       332/379 
  Verifying  : libtalloc-2.1.6-1.el7.x86_64                                                                         333/379 
  Verifying  : 32:bind-libs-9.9.4-50.el7_3.1.x86_64                                                                 334/379 
  Verifying  : samba-common-tools-4.4.4-14.el7_3.x86_64                                                             335/379 
  Verifying  : libldb-1.1.26-1.el7.x86_64                                                                           336/379 
  Verifying  : avahi-libs-0.6.31-17.el7.x86_64                                                                      337/379 
  Verifying  : rsyslog-7.4.7-16.el7.x86_64                                                                          338/379 
  Verifying  : rpm-build-libs-4.11.3-21.el7.x86_64                                                                  339/379 
  Verifying  : cronie-noanacron-1.4.11-14.el7_2.1.x86_64                                                            340/379 
  Verifying  : 2:tar-1.26-31.el7.x86_64                                                                             341/379 
  Verifying  : 32:bind-license-9.9.4-50.el7_3.1.noarch                                                              342/379 
  Verifying  : elfutils-0.166-2.el7.x86_64                                                                          343/379 
  Verifying  : rpm-4.11.3-21.el7.x86_64                                                                             344/379 
  Verifying  : 32:bind-9.9.4-50.el7_3.1.x86_64                                                                      345/379 
  Verifying  : libselinux-2.5-6.el7.x86_64                                                                          346/379 
  Verifying  : 32:bind-libs-lite-9.9.4-50.el7_3.1.x86_64                                                            347/379 
  Verifying  : centos-release-7-3.1611.el7.centos.x86_64                                                            348/379 
  Verifying  : psmisc-22.20-11.el7.x86_64                                                                           349/379 
  Verifying  : 1:quota-4.01-14.el7.x86_64                                                                           350/379 
  Verifying  : libssh2-1.4.3-10.el7_2.1.x86_64                                                                      351/379 
  Verifying  : iptables-services-1.4.21-17.el7.x86_64                                                               352/379 
  Verifying  : python-urlgrabber-3.10-8.el7.noarch                                                                  353/379 
  Verifying  : yum-3.4.3-150.el7.centos.noarch                                                                      354/379 
  Verifying  : pam-1.1.8-18.el7.x86_64                                                                              355/379 
  Verifying  : acl-2.2.51-12.el7.x86_64                                                                             356/379 
  Verifying  : rpcbind-0.2.0-38.el7_3.1.x86_64                                                                      357/379 
  Verifying  : libgcc-4.8.5-11.el7.x86_64                                                                           358/379 
  Verifying  : mlocate-0.26-6.el7.x86_64                                                                            359/379 
  Verifying  : rpm-python-4.11.3-21.el7.x86_64                                                                      360/379 
  Verifying  : gzip-1.5-8.el7.x86_64                                                                                361/379 
  Verifying  : 2:vim-enhanced-7.4.160-1.el7_3.1.x86_64                                                              362/379 
  Verifying  : 1:cups-libs-1.6.3-26.el7.x86_64                                                                      363/379 
  Verifying  : libattr-2.4.46-12.el7.x86_64                                                                         364/379 
  Verifying  : samba-libs-4.4.4-14.el7_3.x86_64                                                                     365/379 
  Verifying  : zlib-1.2.7-17.el7.x86_64                                                                             366/379 
  Verifying  : man-db-2.6.3-9.el7.x86_64                                                                            367/379 
  Verifying  : nss-sysinit-3.28.4-1.2.el7_3.x86_64                                                                  368/379 
  Verifying  : openldap-2.4.40-13.el7.x86_64                                                                        369/379 
  Verifying  : 1:telnet-0.17-60.el7.x86_64                                                                          370/379 
  Verifying  : systemd-sysv-219-30.el7_3.9.x86_64                                                                   371/379 
  Verifying  : sendmail-cf-8.14.7-4.el7.noarch                                                                      372/379 
  Verifying  : perl-Getopt-Long-2.40-2.el7.noarch                                                                   373/379 
  Verifying  : GeoIP-1.5.0-11.el7.x86_64                                                                            374/379 
  Verifying  : fetchmail-6.3.24-5.el7.x86_64                                                                        375/379 
  Verifying  : rpm-libs-4.11.3-21.el7.x86_64                                                                        376/379 
  Verifying  : e2fsprogs-1.42.9-9.el7.x86_64                                                                        377/379 
  Verifying  : iputils-20160308-8.el7.x86_64                                                                        378/379 
  Verifying  : 2:vim-filesystem-7.4.160-1.el7_3.1.x86_64                                                            379/379 

Dependency Installed:
  audit-libs-python.x86_64 0:2.8.4-4.el7                          checkpolicy.x86_64 0:2.5-8.el7                            
  elfutils-default-yama-scope.noarch 0:0.172-2.el7                libcgroup.x86_64 0:0.41-20.el7                            
  libfastjson.x86_64 0:0.99.4-3.el7                               libselinux-python.x86_64 0:2.5-14.1.el7                   
  libsemanage-python.x86_64 0:2.5-14.el7                          libsmartcols.x86_64 0:2.23.2-59.el7_6.1                   
  lz4.x86_64 0:1.7.5-2.el7                                        nss-pem.x86_64 0:1.0.3-5.el7_6.1                          
  policycoreutils-python.x86_64 0:2.5-29.el7_6.1                  python-IPy.noarch 0:0.75-6.el7                            
  python-ply.noarch 0:3.4-11.el7                                  selinux-policy.noarch 0:3.13.1-229.el7_6.12               
  setools-libs.x86_64 0:3.3.8-4.el7                              

Updated:
  GeoIP.x86_64 0:1.5.0-13.el7                                      acl.x86_64 0:2.2.51-14.el7                               
  attr.x86_64 0:2.4.46-13.el7                                      audit-libs.x86_64 0:2.8.4-4.el7                          
  authconfig.x86_64 0:6.2.8-30.el7                                 avahi-libs.x86_64 0:0.6.31-19.el7                        
  bash.x86_64 0:4.2.46-31.el7                                      bind.x86_64 32:9.9.4-73.el7_6                            
  bind-libs.x86_64 32:9.9.4-73.el7_6                               bind-libs-lite.x86_64 32:9.9.4-73.el7_6                  
  bind-license.noarch 32:9.9.4-73.el7_6                            binutils.x86_64 0:2.27-34.base.el7                       
  ca-certificates.noarch 0:2018.2.22-70.0.el7_5                    centos-release.x86_64 0:7-6.1810.2.el7.centos            
  chkconfig.x86_64 0:1.7.4-1.el7                                   coreutils.x86_64 0:8.22-23.el7                           
  cpio.x86_64 0:2.11-27.el7                                        cronie.x86_64 0:1.4.11-20.el7_6                          
  cronie-noanacron.x86_64 0:1.4.11-20.el7_6                        cryptsetup-libs.x86_64 0:2.0.3-3.el7                     
  cups-libs.x86_64 1:1.6.3-35.el7                                  curl.x86_64 0:7.29.0-51.el7                              
  cyrus-sasl.x86_64 0:2.1.26-23.el7                                cyrus-sasl-lib.x86_64 0:2.1.26-23.el7                    
  dbus.x86_64 1:1.10.24-13.el7_6                                   dbus-libs.x86_64 1:1.10.24-13.el7_6                      
  device-mapper.x86_64 7:1.02.149-10.el7_6.7                       device-mapper-libs.x86_64 7:1.02.149-10.el7_6.7          
  dhclient.x86_64 12:4.2.5-68.el7.centos.1                         dhcp-common.x86_64 12:4.2.5-68.el7.centos.1              
  dhcp-libs.x86_64 12:4.2.5-68.el7.centos.1                        dracut.x86_64 0:033-554.el7                              
  e2fsprogs.x86_64 0:1.42.9-13.el7                                 e2fsprogs-libs.x86_64 0:1.42.9-13.el7                    
  elfutils.x86_64 0:0.172-2.el7                                    elfutils-libelf.x86_64 0:0.172-2.el7                     
  elfutils-libs.x86_64 0:0.172-2.el7                               ethtool.x86_64 2:4.8-9.el7                               
  fetchmail.x86_64 0:6.3.24-7.el7                                  file-libs.x86_64 0:5.11-35.el7                           
  filesystem.x86_64 0:3.2-25.el7                                   findutils.x86_64 1:4.5.11-6.el7                          
  fipscheck.x86_64 0:1.4.1-6.el7                                   fipscheck-lib.x86_64 0:1.4.1-6.el7                       
  glib2.x86_64 0:2.56.1-2.el7                                      glibc.x86_64 0:2.17-260.el7_6.4                          
  glibc-common.x86_64 0:2.17-260.el7_6.4                           gmp.x86_64 1:6.0.0-15.el7                                
  gnupg2.x86_64 0:2.0.22-5.el7_5                                   grep.x86_64 0:2.20-3.el7                                 
  gzip.x86_64 0:1.5-10.el7                                         hunspell-en.noarch 0:0.20121024-6.el7                    
  hunspell-en-GB.noarch 0:0.20121024-6.el7                         hunspell-en-US.noarch 0:0.20121024-6.el7                 
  info.x86_64 0:5.1-5.el7                                          initscripts.x86_64 0:9.49.46-1.el7                       
  iproute.x86_64 0:4.11.0-14.el7_6.2                               iptables.x86_64 0:1.4.21-28.el7                          
  iptables-services.x86_64 0:1.4.21-28.el7                         iputils.x86_64 0:20160308-10.el7                         
  kmod.x86_64 0:20-23.el7                                          kmod-libs.x86_64 0:20-23.el7                             
  kpartx.x86_64 0:0.4.9-123.el7                                    krb5-libs.x86_64 0:1.15.1-37.el7_6                       
  libacl.x86_64 0:2.2.51-14.el7                                    libattr.x86_64 0:2.4.46-13.el7                           
  libblkid.x86_64 0:2.23.2-59.el7_6.1                              libcap.x86_64 0:2.22-9.el7                               
  libcom_err.x86_64 0:1.42.9-13.el7                                libcurl.x86_64 0:7.29.0-51.el7                           
  libdb.x86_64 0:5.3.21-24.el7                                     libdb-utils.x86_64 0:5.3.21-24.el7                       
  libgcc.x86_64 0:4.8.5-36.el7_6.2                                 libgcrypt.x86_64 0:1.5.3-14.el7                          
  libldb.x86_64 0:1.3.4-1.el7                                      libmount.x86_64 0:2.23.2-59.el7_6.1                      
  libpcap.x86_64 14:1.5.3-11.el7                                   libpwquality.x86_64 0:1.2.3-5.el7                        
  libselinux.x86_64 0:2.5-14.1.el7                                 libselinux-utils.x86_64 0:2.5-14.1.el7                   
  libsemanage.x86_64 0:2.5-14.el7                                  libsepol.x86_64 0:2.5-10.el7                             
  libsmbclient.x86_64 0:4.8.3-4.el7                                libss.x86_64 0:1.42.9-13.el7                             
  libssh2.x86_64 0:1.4.3-12.el7_6.2                                libstdc++.x86_64 0:4.8.5-36.el7_6.2                      
  libtalloc.x86_64 0:2.1.13-1.el7                                  libtasn1.x86_64 0:4.10-1.el7                             
  libtdb.x86_64 0:1.3.15-1.el7                                     libtevent.x86_64 0:0.9.36-1.el7                          
  libtirpc.x86_64 0:0.2.4-0.15.el7                                 libuser.x86_64 0:0.60-9.el7                              
  libuuid.x86_64 0:2.23.2-59.el7_6.1                               libwbclient.x86_64 0:4.8.3-4.el7                         
  lm_sensors-libs.x86_64 0:3.4.0-6.20160601gitf9185e5.el7          logrotate.x86_64 0:3.8.6-17.el7                          
  lsof.x86_64 0:4.87-6.el7                                         mailx.x86_64 0:12.5-19.el7                               
  man-db.x86_64 0:2.6.3-11.el7                                     mariadb-libs.x86_64 1:5.5.60-1.el7_5                     
  mlocate.x86_64 0:0.26-8.el7                                      ncurses.x86_64 0:5.9-14.20130511.el7_4                   
  ncurses-base.noarch 0:5.9-14.20130511.el7_4                      ncurses-libs.x86_64 0:5.9-14.20130511.el7_4              
  net-snmp.x86_64 1:5.7.2-37.el7                                   net-snmp-agent-libs.x86_64 1:5.7.2-37.el7                
  net-snmp-libs.x86_64 1:5.7.2-37.el7                              net-snmp-utils.x86_64 1:5.7.2-37.el7                     
  nscd.x86_64 0:2.17-260.el7_6.4                                   nspr.x86_64 0:4.19.0-1.el7_5                             
  nss.x86_64 0:3.36.0-7.1.el7_6                                    nss-softokn.x86_64 0:3.36.0-5.el7_5                      
  nss-softokn-freebl.x86_64 0:3.36.0-5.el7_5                       nss-sysinit.x86_64 0:3.36.0-7.1.el7_6                    
  nss-tools.x86_64 0:3.36.0-7.1.el7_6                              nss-util.x86_64 0:3.36.0-1.1.el7_6                       
  ntsysv.x86_64 0:1.7.4-1.el7                                      openldap.x86_64 0:2.4.44-21.el7_6                        
  openssh.x86_64 0:7.4p1-16.el7                                    openssh-clients.x86_64 0:7.4p1-16.el7                    
  openssh-server.x86_64 0:7.4p1-16.el7                             openssl.x86_64 1:1.0.2k-16.el7_6.1                       
  openssl-libs.x86_64 1:1.0.2k-16.el7_6.1                          p11-kit.x86_64 0:0.23.5-3.el7                            
  p11-kit-trust.x86_64 0:0.23.5-3.el7                              pam.x86_64 0:1.1.8-22.el7                                
  pcre.x86_64 0:8.32-17.el7                                        perl.x86_64 4:5.16.3-294.el7_6                           
  perl-Getopt-Long.noarch 0:2.40-3.el7                             perl-Pod-Escapes.noarch 1:1.04-294.el7_6                 
  perl-libs.x86_64 4:5.16.3-294.el7_6                              perl-macros.x86_64 4:5.16.3-294.el7_6                    
  policycoreutils.x86_64 0:2.5-29.el7_6.1                          procmail.x86_64 0:3.22-36.el7_4.1                        
  procps-ng.x86_64 0:3.3.10-23.el7                                 psmisc.x86_64 0:22.20-15.el7                             
  pytalloc.x86_64 0:2.1.13-1.el7                                   python.x86_64 0:2.7.5-77.el7_6                           
  python-libs.x86_64 0:2.7.5-77.el7_6                              python-urlgrabber.noarch 0:3.10-9.el7                    
  quota.x86_64 1:4.01-17.el7                                       quota-nls.noarch 1:4.01-17.el7                           
  readline.x86_64 0:6.2-10.el7                                     rpcbind.x86_64 0:0.2.0-47.el7                            
  rpm.x86_64 0:4.11.3-35.el7                                       rpm-build-libs.x86_64 0:4.11.3-35.el7                    
  rpm-libs.x86_64 0:4.11.3-35.el7                                  rpm-python.x86_64 0:4.11.3-35.el7                        
  rsync.x86_64 0:3.1.2-6.el7_6.1                                   rsyslog.x86_64 0:8.24.0-34.el7                           
  samba.x86_64 0:4.8.3-4.el7                                       samba-client.x86_64 0:4.8.3-4.el7                        
  samba-client-libs.x86_64 0:4.8.3-4.el7                           samba-common.noarch 0:4.8.3-4.el7                        
  samba-common-libs.x86_64 0:4.8.3-4.el7                           samba-common-tools.x86_64 0:4.8.3-4.el7                  
  samba-libs.x86_64 0:4.8.3-4.el7                                  screen.x86_64 0:4.1.0-0.25.20120314git3c2946.el7         
  sendmail.x86_64 0:8.14.7-5.el7                                   sendmail-cf.noarch 0:8.14.7-5.el7                        
  setup.noarch 0:2.8.71-10.el7                                     shadow-utils.x86_64 2:4.1.5.1-25.el7_6.1                 
  shared-mime-info.x86_64 0:1.8-4.el7                              sudo.x86_64 0:1.8.23-3.el7                               
  systemd.x86_64 0:219-62.el7_6.6                                  systemd-libs.x86_64 0:219-62.el7_6.6                     
  systemd-sysv.x86_64 0:219-62.el7_6.6                             tar.x86_64 2:1.26-35.el7                                 
  tcpdump.x86_64 14:4.9.2-3.el7                                    tcsh.x86_64 0:6.18.01-15.el7                             
  telnet.x86_64 1:0.17-64.el7                                      tzdata.noarch 0:2019a-1.el7                              
  unzip.x86_64 0:6.0-19.el7                                        util-linux.x86_64 0:2.23.2-59.el7_6.1                    
  vim-common.x86_64 2:7.4.160-5.el7                                vim-enhanced.x86_64 2:7.4.160-5.el7                      
  vim-filesystem.x86_64 2:7.4.160-5.el7                            vim-minimal.x86_64 2:7.4.160-5.el7                       
  wget.x86_64 0:1.14-18.el7                                        yum.noarch 0:3.4.3-161.el7.centos                        
  yum-plugin-fastestmirror.noarch 0:1.1.31-50.el7                  zlib.x86_64 0:1.2.7-18.el7                               

Complete!
[root@mail-zimbra ~]# 
[root@mail-zimbra ~]# 
```
3. Ubah hostname menjadi FQDN (Fully qualified domain name) misalnya: mail.hamim.web.id
```
[root@mail-zimbra ~]# 
[root@mail-zimbra ~]# 
[root@mail-zimbra ~]# hostnamectl set-hostname mail.hamim.web.id
[root@mail-zimbra ~]# exec bash
[root@mail ~]# 
[root@mail ~]# vim /etc/hosts
```
Isikan hostname sebagai berikut:
```
# Auto-generated hostname. Please do not remove this comment.
#127.0.0.1 mail-zimbra 
103.23.20.126 mail.hamim.web.id
```

Silakan simpan file hosts tersebut, untuk melihat hostname secara detail dapat menggunakan `hostnamectl` 
```
[root@mail ~]# 
[root@mail ~]# hostnamectl 
   Static hostname: mail.hamim.web.id
         Icon name: computer-container
           Chassis: container
        Machine ID: 77589b7965f64452a32a22df33f7ba32
           Boot ID: c7ba847c965a4fb8984060934dc8c8f3
    Virtualization: openvz
  Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 3.10.0
      Architecture: x86-64
[root@mail ~]# 
```
4. Remove postfix, sendmail default CentOS 7

```
[root@mail ~]# 
[root@mail ~]# yum remove sendmail postfix dovecot
Loaded plugins: fastestmirror
No Match for argument: postfix
No Match for argument: dovecot
Resolving Dependencies
--> Running transaction check
---> Package sendmail.x86_64 0:8.14.7-5.el7 will be erased
--> Processing Dependency: sendmail = 8.14.7-5.el7 for package: sendmail-cf-8.14.7-5.el7.noarch
--> Running transaction check
---> Package sendmail-cf.noarch 0:8.14.7-5.el7 will be erased
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================================
 Package                        Arch                      Version                            Repository                Size
============================================================================================================================
Removing:
 sendmail                       x86_64                    8.14.7-5.el7                       @base                    1.7 M
Removing for dependencies:
 sendmail-cf                    noarch                    8.14.7-5.el7                       @base                    938 k

Transaction Summary
============================================================================================================================
Remove  1 Package (+1 Dependent package)

Installed size: 2.6 M
Is this ok [y/N]: y
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Erasing    : sendmail-cf-8.14.7-5.el7.noarch                                                                          1/2 
  Erasing    : sendmail-8.14.7-5.el7.x86_64                                                                             2/2 
  Verifying  : sendmail-8.14.7-5.el7.x86_64                                                                             1/2 
  Verifying  : sendmail-cf-8.14.7-5.el7.noarch                                                                          2/2 

Removed:
  sendmail.x86_64 0:8.14.7-5.el7                                                                                            

Dependency Removed:
  sendmail-cf.noarch 0:8.14.7-5.el7                                                                                         

Complete!
[root@mail ~]# 
[root@mail ~]# 
```

5. Install paket dan service yang dibutuhkan zimbra sebagai berikut
```
[root@mail ~]# 
[root@mail ~]# 
[root@mail ~]# yum install unzip net-tools sysstat openssh-clients perl-core libaio nmap-ncat libstdc++.so.6 wget -y
Loaded plugins: fastestmirror
Determining fastest mirrors
 * base: mirror.dionipe.net
 * extras: mirror.dionipe.net
 * updates: repo.apiknet.co.id
base                                                                                                 | 3.6 kB  00:00:00     
extras                                                                                               | 3.4 kB  00:00:00     
updates                                                                                              | 3.4 kB  00:00:00     
(1/4): base/7/x86_64/group_gz                                                                        | 166 kB  00:00:00     
(2/4): extras/7/x86_64/primary_db                                                                    | 188 kB  00:00:00     
(3/4): updates/7/x86_64/primary_db                                                                   | 4.2 MB  00:00:00     
(4/4): base/7/x86_64/primary_db                                                                      | 6.0 MB  00:00:00     
Package unzip-6.0-19.el7.x86_64 already installed and latest version
Package openssh-clients-7.4p1-16.el7.x86_64 already installed and latest version
Package libaio-0.3.109-13.el7.x86_64 already installed and latest version
Package wget-1.14-18.el7.x86_64 already installed and latest version
Resolving Dependencies
--> Running transaction check
---> Package libstdc++.i686 0:4.8.5-36.el7_6.2 will be installed
--> Processing Dependency: libm.so.6(GLIBC_2.0) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libm.so.6 for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libgcc_s.so.1(GLIBC_2.0) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libgcc_s.so.1(GCC_4.2.0) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libgcc_s.so.1(GCC_3.3) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libgcc_s.so.1(GCC_3.0) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libgcc_s.so.1 for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: libc.so.6(GLIBC_2.4) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: ld-linux.so.2(GLIBC_2.3) for package: libstdc++-4.8.5-36.el7_6.2.i686
--> Processing Dependency: ld-linux.so.2 for package: libstdc++-4.8.5-36.el7_6.2.i686
---> Package net-tools.x86_64 0:2.0-0.24.20131004git.el7 will be installed
---> Package nmap-ncat.x86_64 2:6.40-16.el7 will be installed
---> Package perl-core.x86_64 0:5.16.3-294.el7_6 will be installed
--> Processing Dependency: perl-devel = 4:5.16.3-294.el7_6 for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-version for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-autodie for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Version-Requirements for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Time-Piece for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Thread-Queue for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Text-Soundex for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Test-Simple for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Test-Harness for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Term-UI for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Sys-Syslog for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Pod-Parser for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Pod-LaTeX for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Pod-Checker for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Perl-OSType for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Parse-CPAN-Meta for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Params-Check for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Package-Constants for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Object-Accessor for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Pluggable for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Metadata for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Loaded for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Load-Conditional for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Load for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-CoreList for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Module-Build for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Log-Message-Simple for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Log-Message for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Locale-Maketext-Simple for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Locale-Maketext for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Locale-Codes for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-JSON-PP for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-IPC-Cmd for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-IO-Zlib for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-IO-Compress for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-File-Fetch for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-File-CheckTree for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-ParseXS for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-Manifest for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-MakeMaker for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-Install for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-Embed for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-ExtUtils-CBuilder for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Env for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Digest-SHA for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Digest-MD5 for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Digest for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-DB_File for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Compress-Raw-Zlib for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Compress-Raw-Bzip2 for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPANPLUS-Dist-Build for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPANPLUS for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPAN-Meta-YAML for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPAN-Meta-Requirements for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPAN-Meta for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CPAN for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-CGI for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-B-Lint for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Archive-Tar for package: perl-core-5.16.3-294.el7_6.x86_64
--> Processing Dependency: perl-Archive-Extract for package: perl-core-5.16.3-294.el7_6.x86_64
---> Package sysstat.x86_64 0:10.1.5-17.el7 will be installed
--> Running transaction check
---> Package glibc.i686 0:2.17-260.el7_6.4 will be installed
--> Processing Dependency: libfreebl3.so(NSSRAWHASH_3.12.3) for package: glibc-2.17-260.el7_6.4.i686
--> Processing Dependency: libfreebl3.so for package: glibc-2.17-260.el7_6.4.i686
---> Package libgcc.i686 0:4.8.5-36.el7_6.2 will be installed
---> Package perl-Archive-Extract.noarch 1:0.68-3.el7 will be installed
---> Package perl-Archive-Tar.noarch 0:1.92-2.el7 will be installed
---> Package perl-B-Lint.noarch 0:1.17-3.el7 will be installed
---> Package perl-CGI.noarch 0:3.63-4.el7 will be installed
--> Processing Dependency: perl(FCGI) >= 0.67 for package: perl-CGI-3.63-4.el7.noarch
---> Package perl-CPAN.noarch 0:1.9800-294.el7_6 will be installed
--> Processing Dependency: perl(local::lib) for package: perl-CPAN-1.9800-294.el7_6.noarch
---> Package perl-CPAN-Meta.noarch 0:2.120921-5.el7 will be installed
---> Package perl-CPAN-Meta-Requirements.noarch 0:2.122-7.el7 will be installed
---> Package perl-CPAN-Meta-YAML.noarch 0:0.008-14.el7 will be installed
---> Package perl-CPANPLUS.noarch 0:0.91.38-4.el7 will be installed
--> Processing Dependency: perl(DBIx::Simple) for package: perl-CPANPLUS-0.91.38-4.el7.noarch
--> Processing Dependency: perl(DBD::SQLite) for package: perl-CPANPLUS-0.91.38-4.el7.noarch
---> Package perl-CPANPLUS-Dist-Build.noarch 0:0.70-3.el7 will be installed
---> Package perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7 will be installed
---> Package perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7 will be installed
---> Package perl-DB_File.x86_64 0:1.830-6.el7 will be installed
---> Package perl-Digest.noarch 0:1.17-245.el7 will be installed
---> Package perl-Digest-MD5.x86_64 0:2.52-3.el7 will be installed
---> Package perl-Digest-SHA.x86_64 1:5.85-4.el7 will be installed
---> Package perl-Env.noarch 0:1.04-2.el7 will be installed
---> Package perl-ExtUtils-CBuilder.noarch 1:0.28.2.6-294.el7_6 will be installed
---> Package perl-ExtUtils-Embed.noarch 0:1.30-294.el7_6 will be installed
---> Package perl-ExtUtils-Install.noarch 0:1.58-294.el7_6 will be installed
---> Package perl-ExtUtils-MakeMaker.noarch 0:6.68-3.el7 will be installed
---> Package perl-ExtUtils-Manifest.noarch 0:1.61-244.el7 will be installed
---> Package perl-ExtUtils-ParseXS.noarch 1:3.18-3.el7 will be installed
---> Package perl-File-CheckTree.noarch 0:4.42-3.el7 will be installed
---> Package perl-File-Fetch.noarch 0:0.42-2.el7 will be installed
---> Package perl-IO-Compress.noarch 0:2.061-2.el7 will be installed
---> Package perl-IO-Zlib.noarch 1:1.10-294.el7_6 will be installed
---> Package perl-IPC-Cmd.noarch 1:0.80-4.el7 will be installed
---> Package perl-JSON-PP.noarch 0:2.27202-2.el7 will be installed
---> Package perl-Locale-Codes.noarch 0:3.26-2.el7 will be installed
---> Package perl-Locale-Maketext.noarch 0:1.23-3.el7 will be installed
---> Package perl-Locale-Maketext-Simple.noarch 1:0.21-294.el7_6 will be installed
---> Package perl-Log-Message.noarch 1:0.08-3.el7 will be installed
---> Package perl-Log-Message-Simple.noarch 0:0.10-2.el7 will be installed
---> Package perl-Module-Build.noarch 2:0.40.05-2.el7 will be installed
---> Package perl-Module-CoreList.noarch 1:2.76.02-294.el7_6 will be installed
---> Package perl-Module-Load.noarch 1:0.24-3.el7 will be installed
---> Package perl-Module-Load-Conditional.noarch 0:0.54-3.el7 will be installed
---> Package perl-Module-Loaded.noarch 1:0.08-294.el7_6 will be installed
---> Package perl-Module-Metadata.noarch 0:1.000018-2.el7 will be installed
---> Package perl-Module-Pluggable.noarch 1:4.8-3.el7 will be installed
---> Package perl-Object-Accessor.noarch 1:0.42-294.el7_6 will be installed
---> Package perl-Package-Constants.noarch 1:0.02-294.el7_6 will be installed
---> Package perl-Params-Check.noarch 1:0.38-2.el7 will be installed
---> Package perl-Parse-CPAN-Meta.noarch 1:1.4404-5.el7 will be installed
---> Package perl-Perl-OSType.noarch 0:1.003-3.el7 will be installed
---> Package perl-Pod-Checker.noarch 0:1.60-2.el7 will be installed
---> Package perl-Pod-LaTeX.noarch 0:0.61-2.el7 will be installed
---> Package perl-Pod-Parser.noarch 0:1.61-2.el7 will be installed
---> Package perl-Sys-Syslog.x86_64 0:0.33-3.el7 will be installed
---> Package perl-Term-UI.noarch 0:0.36-2.el7 will be installed
---> Package perl-Test-Harness.noarch 0:3.28-3.el7 will be installed
---> Package perl-Test-Simple.noarch 0:0.98-243.el7 will be installed
---> Package perl-Text-Soundex.x86_64 0:3.04-4.el7 will be installed
--> Processing Dependency: perl(Text::Unidecode) for package: perl-Text-Soundex-3.04-4.el7.x86_64
---> Package perl-Thread-Queue.noarch 0:3.02-2.el7 will be installed
---> Package perl-Time-Piece.x86_64 0:1.20.1-294.el7_6 will be installed
---> Package perl-Version-Requirements.noarch 0:0.101022-244.el7 will be installed
---> Package perl-autodie.noarch 0:2.16-2.el7 will be installed
---> Package perl-devel.x86_64 4:5.16.3-294.el7_6 will be installed
--> Processing Dependency: systemtap-sdt-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
--> Processing Dependency: libdb-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
--> Processing Dependency: glibc-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
--> Processing Dependency: gdbm-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
---> Package perl-version.x86_64 3:0.99.07-3.el7 will be installed
--> Running transaction check
---> Package gdbm-devel.x86_64 0:1.10-8.el7 will be installed
---> Package glibc-devel.x86_64 0:2.17-260.el7_6.4 will be installed
--> Processing Dependency: glibc-headers = 2.17-260.el7_6.4 for package: glibc-devel-2.17-260.el7_6.4.x86_64
--> Processing Dependency: glibc-headers for package: glibc-devel-2.17-260.el7_6.4.x86_64
---> Package libdb-devel.x86_64 0:5.3.21-24.el7 will be installed
---> Package nss-softokn-freebl.i686 0:3.36.0-5.el7_5 will be installed
---> Package perl-DBD-SQLite.x86_64 0:1.39-3.el7 will be installed
--> Processing Dependency: perl(DBI) >= 1.57 for package: perl-DBD-SQLite-1.39-3.el7.x86_64
---> Package perl-DBIx-Simple.noarch 0:1.35-7.el7 will be installed
---> Package perl-FCGI.x86_64 1:0.74-8.el7 will be installed
---> Package perl-Text-Unidecode.noarch 0:0.04-20.el7 will be installed
---> Package perl-local-lib.noarch 0:1.008010-4.el7 will be installed
---> Package systemtap-sdt-devel.x86_64 0:3.3-3.el7 will be installed
--> Processing Dependency: pyparsing for package: systemtap-sdt-devel-3.3-3.el7.x86_64
--> Running transaction check
---> Package glibc-headers.x86_64 0:2.17-260.el7_6.4 will be installed
--> Processing Dependency: kernel-headers >= 2.2.1 for package: glibc-headers-2.17-260.el7_6.4.x86_64
--> Processing Dependency: kernel-headers for package: glibc-headers-2.17-260.el7_6.4.x86_64
---> Package perl-DBI.x86_64 0:1.627-4.el7 will be installed
--> Processing Dependency: perl(RPC::PlServer) >= 0.2001 for package: perl-DBI-1.627-4.el7.x86_64
--> Processing Dependency: perl(RPC::PlClient) >= 0.2000 for package: perl-DBI-1.627-4.el7.x86_64
---> Package pyparsing.noarch 0:1.5.6-9.el7 will be installed
--> Running transaction check
---> Package kernel-headers.x86_64 0:3.10.0-957.12.1.el7 will be installed
---> Package perl-PlRPC.noarch 0:0.2020-14.el7 will be installed
--> Processing Dependency: perl(Net::Daemon) >= 0.13 for package: perl-PlRPC-0.2020-14.el7.noarch
--> Processing Dependency: perl(Net::Daemon::Test) for package: perl-PlRPC-0.2020-14.el7.noarch
--> Processing Dependency: perl(Net::Daemon::Log) for package: perl-PlRPC-0.2020-14.el7.noarch
--> Running transaction check
---> Package perl-Net-Daemon.noarch 0:0.48-5.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================================
 Package                                  Arch               Version                              Repository           Size
============================================================================================================================
Installing:
 libstdc++                                i686               4.8.5-36.el7_6.2                     updates             318 k
 net-tools                                x86_64             2.0-0.24.20131004git.el7             base                306 k
 nmap-ncat                                x86_64             2:6.40-16.el7                        base                206 k
 perl-core                                x86_64             5.16.3-294.el7_6                     updates              43 k
 sysstat                                  x86_64             10.1.5-17.el7                        base                315 k
Installing for dependencies:
 gdbm-devel                               x86_64             1.10-8.el7                           base                 47 k
 glibc                                    i686               2.17-260.el7_6.4                     updates             4.3 M
 glibc-devel                              x86_64             2.17-260.el7_6.4                     updates             1.1 M
 glibc-headers                            x86_64             2.17-260.el7_6.4                     updates             683 k
 kernel-headers                           x86_64             3.10.0-957.12.1.el7                  updates             8.0 M
 libdb-devel                              x86_64             5.3.21-24.el7                        base                 38 k
 libgcc                                   i686               4.8.5-36.el7_6.2                     updates             110 k
 nss-softokn-freebl                       i686               3.36.0-5.el7_5                       base                211 k
 perl-Archive-Extract                     noarch             1:0.68-3.el7                         base                 28 k
 perl-Archive-Tar                         noarch             1.92-2.el7                           base                 73 k
 perl-B-Lint                              noarch             1.17-3.el7                           base                 20 k
 perl-CGI                                 noarch             3.63-4.el7                           base                250 k
 perl-CPAN                                noarch             1.9800-294.el7_6                     updates             293 k
 perl-CPAN-Meta                           noarch             2.120921-5.el7                       base                113 k
 perl-CPAN-Meta-Requirements              noarch             2.122-7.el7                          base                 24 k
 perl-CPAN-Meta-YAML                      noarch             0.008-14.el7                         base                 24 k
 perl-CPANPLUS                            noarch             0.91.38-4.el7                        base                307 k
 perl-CPANPLUS-Dist-Build                 noarch             0.70-3.el7                           base                 28 k
 perl-Compress-Raw-Bzip2                  x86_64             2.061-3.el7                          base                 32 k
 perl-Compress-Raw-Zlib                   x86_64             1:2.061-4.el7                        base                 57 k
 perl-DBD-SQLite                          x86_64             1.39-3.el7                           base                1.3 M
 perl-DBI                                 x86_64             1.627-4.el7                          base                802 k
 perl-DBIx-Simple                         noarch             1.35-7.el7                           base                 43 k
 perl-DB_File                             x86_64             1.830-6.el7                          base                 74 k
 perl-Digest                              noarch             1.17-245.el7                         base                 23 k
 perl-Digest-MD5                          x86_64             2.52-3.el7                           base                 30 k
 perl-Digest-SHA                          x86_64             1:5.85-4.el7                         base                 58 k
 perl-Env                                 noarch             1.04-2.el7                           base                 16 k
 perl-ExtUtils-CBuilder                   noarch             1:0.28.2.6-294.el7_6                 updates              68 k
 perl-ExtUtils-Embed                      noarch             1.30-294.el7_6                       updates              50 k
 perl-ExtUtils-Install                    noarch             1.58-294.el7_6                       updates              75 k
 perl-ExtUtils-MakeMaker                  noarch             6.68-3.el7                           base                275 k
 perl-ExtUtils-Manifest                   noarch             1.61-244.el7                         base                 31 k
 perl-ExtUtils-ParseXS                    noarch             1:3.18-3.el7                         base                 77 k
 perl-FCGI                                x86_64             1:0.74-8.el7                         base                 42 k
 perl-File-CheckTree                      noarch             4.42-3.el7                           base                 18 k
 perl-File-Fetch                          noarch             0.42-2.el7                           base                 27 k
 perl-IO-Compress                         noarch             2.061-2.el7                          base                260 k
 perl-IO-Zlib                             noarch             1:1.10-294.el7_6                     updates              52 k
 perl-IPC-Cmd                             noarch             1:0.80-4.el7                         base                 34 k
 perl-JSON-PP                             noarch             2.27202-2.el7                        base                 55 k
 perl-Locale-Codes                        noarch             3.26-2.el7                           base                314 k
 perl-Locale-Maketext                     noarch             1.23-3.el7                           base                 93 k
 perl-Locale-Maketext-Simple              noarch             1:0.21-294.el7_6                     updates              50 k
 perl-Log-Message                         noarch             1:0.08-3.el7                         base                 29 k
 perl-Log-Message-Simple                  noarch             0.10-2.el7                           base                 11 k
 perl-Module-Build                        noarch             2:0.40.05-2.el7                      base                281 k
 perl-Module-CoreList                     noarch             1:2.76.02-294.el7_6                  updates              86 k
 perl-Module-Load                         noarch             1:0.24-3.el7                         base                 11 k
 perl-Module-Load-Conditional             noarch             0.54-3.el7                           base                 18 k
 perl-Module-Loaded                       noarch             1:0.08-294.el7_6                     updates              46 k
 perl-Module-Metadata                     noarch             1.000018-2.el7                       base                 26 k
 perl-Module-Pluggable                    noarch             1:4.8-3.el7                          base                 29 k
 perl-Net-Daemon                          noarch             0.48-5.el7                           base                 51 k
 perl-Object-Accessor                     noarch             1:0.42-294.el7_6                     updates              56 k
 perl-Package-Constants                   noarch             1:0.02-294.el7_6                     updates              46 k
 perl-Params-Check                        noarch             1:0.38-2.el7                         base                 18 k
 perl-Parse-CPAN-Meta                     noarch             1:1.4404-5.el7                       base                 14 k
 perl-Perl-OSType                         noarch             1.003-3.el7                          base                 20 k
 perl-PlRPC                               noarch             0.2020-14.el7                        base                 36 k
 perl-Pod-Checker                         noarch             1.60-2.el7                           base                 28 k
 perl-Pod-LaTeX                           noarch             0.61-2.el7                           base                 35 k
 perl-Pod-Parser                          noarch             1.61-2.el7                           base                107 k
 perl-Sys-Syslog                          x86_64             0.33-3.el7                           base                 42 k
 perl-Term-UI                             noarch             0.36-2.el7                           base                 22 k
 perl-Test-Harness                        noarch             3.28-3.el7                           base                302 k
 perl-Test-Simple                         noarch             0.98-243.el7                         base                170 k
 perl-Text-Soundex                        x86_64             3.04-4.el7                           base                 19 k
 perl-Text-Unidecode                      noarch             0.04-20.el7                          base                114 k
 perl-Thread-Queue                        noarch             3.02-2.el7                           base                 17 k
 perl-Time-Piece                          x86_64             1.20.1-294.el7_6                     updates              69 k
 perl-Version-Requirements                noarch             0.101022-244.el7                     base                 21 k
 perl-autodie                             noarch             2.16-2.el7                           base                 77 k
 perl-devel                               x86_64             4:5.16.3-294.el7_6                   updates             453 k
 perl-local-lib                           noarch             1.008010-4.el7                       base                 64 k
 perl-version                             x86_64             3:0.99.07-3.el7                      base                 84 k
 pyparsing                                noarch             1.5.6-9.el7                          base                 94 k
 systemtap-sdt-devel                      x86_64             3.3-3.el7                            base                 74 k

Transaction Summary
============================================================================================================================
Install  5 Packages (+78 Dependent packages)

Total download size: 23 M
Installed size: 48 M
Downloading packages:
(1/83): gdbm-devel-1.10-8.el7.x86_64.rpm                                                             |  47 kB  00:00:00     
(2/83): glibc-devel-2.17-260.el7_6.4.x86_64.rpm                                                      | 1.1 MB  00:00:00     
(3/83): glibc-headers-2.17-260.el7_6.4.x86_64.rpm                                                    | 683 kB  00:00:00     
(4/83): libdb-devel-5.3.21-24.el7.x86_64.rpm                                                         |  38 kB  00:00:00     
(5/83): glibc-2.17-260.el7_6.4.i686.rpm                                                              | 4.3 MB  00:00:00     
(6/83): libgcc-4.8.5-36.el7_6.2.i686.rpm                                                             | 110 kB  00:00:00     
(7/83): libstdc++-4.8.5-36.el7_6.2.i686.rpm                                                          | 318 kB  00:00:00     
(8/83): net-tools-2.0-0.24.20131004git.el7.x86_64.rpm                                                | 306 kB  00:00:00     
(9/83): perl-Archive-Tar-1.92-2.el7.noarch.rpm                                                       |  73 kB  00:00:00     
(10/83): perl-B-Lint-1.17-3.el7.noarch.rpm                                                           |  20 kB  00:00:00     
(11/83): perl-CGI-3.63-4.el7.noarch.rpm                                                              | 250 kB  00:00:00     
(12/83): perl-Archive-Extract-0.68-3.el7.noarch.rpm                                                  |  28 kB  00:00:00     
(13/83): nss-softokn-freebl-3.36.0-5.el7_5.i686.rpm                                                  | 211 kB  00:00:00     
(14/83): perl-CPAN-Meta-Requirements-2.122-7.el7.noarch.rpm                                          |  24 kB  00:00:00     
(15/83): perl-CPAN-Meta-2.120921-5.el7.noarch.rpm                                                    | 113 kB  00:00:00     
(16/83): nmap-ncat-6.40-16.el7.x86_64.rpm                                                            | 206 kB  00:00:00     
(17/83): perl-CPAN-Meta-YAML-0.008-14.el7.noarch.rpm                                                 |  24 kB  00:00:00     
(18/83): perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64.rpm                                              |  32 kB  00:00:00     
(19/83): perl-CPANPLUS-Dist-Build-0.70-3.el7.noarch.rpm                                              |  28 kB  00:00:00     
(20/83): perl-Compress-Raw-Zlib-2.061-4.el7.x86_64.rpm                                               |  57 kB  00:00:00     
(21/83): perl-DBI-1.627-4.el7.x86_64.rpm                                                             | 802 kB  00:00:00     
(22/83): perl-DBIx-Simple-1.35-7.el7.noarch.rpm                                                      |  43 kB  00:00:00     
(23/83): perl-DBD-SQLite-1.39-3.el7.x86_64.rpm                                                       | 1.3 MB  00:00:00     
(24/83): perl-DB_File-1.830-6.el7.x86_64.rpm                                                         |  74 kB  00:00:00     
(25/83): perl-Digest-1.17-245.el7.noarch.rpm                                                         |  23 kB  00:00:00     
(26/83): perl-Digest-MD5-2.52-3.el7.x86_64.rpm                                                       |  30 kB  00:00:00     
(27/83): perl-Digest-SHA-5.85-4.el7.x86_64.rpm                                                       |  58 kB  00:00:00     
(28/83): perl-Env-1.04-2.el7.noarch.rpm                                                              |  16 kB  00:00:00     
(29/83): perl-CPANPLUS-0.91.38-4.el7.noarch.rpm                                                      | 307 kB  00:00:00     
(30/83): perl-CPAN-1.9800-294.el7_6.noarch.rpm                                                       | 293 kB  00:00:00     
(31/83): kernel-headers-3.10.0-957.12.1.el7.x86_64.rpm                                               | 8.0 MB  00:00:00     
(32/83): perl-ExtUtils-Embed-1.30-294.el7_6.noarch.rpm                                               |  50 kB  00:00:03     
(33/83): perl-ExtUtils-CBuilder-0.28.2.6-294.el7_6.noarch.rpm                                        |  68 kB  00:00:03     
(34/83): perl-ExtUtils-Install-1.58-294.el7_6.noarch.rpm                                             |  75 kB  00:00:00     
(35/83): perl-ExtUtils-MakeMaker-6.68-3.el7.noarch.rpm                                               | 275 kB  00:00:00     
(36/83): perl-File-CheckTree-4.42-3.el7.noarch.rpm                                                   |  18 kB  00:00:00     
(37/83): perl-File-Fetch-0.42-2.el7.noarch.rpm                                                       |  27 kB  00:00:00     
(38/83): perl-IO-Compress-2.061-2.el7.noarch.rpm                                                     | 260 kB  00:00:00     
(39/83): perl-ExtUtils-ParseXS-3.18-3.el7.noarch.rpm                                                 |  77 kB  00:00:00     
(40/83): perl-IPC-Cmd-0.80-4.el7.noarch.rpm                                                          |  34 kB  00:00:00     
(41/83): perl-JSON-PP-2.27202-2.el7.noarch.rpm                                                       |  55 kB  00:00:00     
(42/83): perl-Locale-Maketext-1.23-3.el7.noarch.rpm                                                  |  93 kB  00:00:00     
(43/83): perl-Locale-Codes-3.26-2.el7.noarch.rpm                                                     | 314 kB  00:00:00     
(44/83): perl-ExtUtils-Manifest-1.61-244.el7.noarch.rpm                                              |  31 kB  00:00:00     
(45/83): perl-FCGI-0.74-8.el7.x86_64.rpm                                                             |  42 kB  00:00:00     
(46/83): perl-Log-Message-0.08-3.el7.noarch.rpm                                                      |  29 kB  00:00:00     
(47/83): perl-Log-Message-Simple-0.10-2.el7.noarch.rpm                                               |  11 kB  00:00:00     
(48/83): perl-IO-Zlib-1.10-294.el7_6.noarch.rpm                                                      |  52 kB  00:00:00     
(49/83): perl-Module-Load-Conditional-0.54-3.el7.noarch.rpm                                          |  18 kB  00:00:00     
(50/83): perl-Module-Build-0.40.05-2.el7.noarch.rpm                                                  | 281 kB  00:00:00     
(51/83): perl-Module-Load-0.24-3.el7.noarch.rpm                                                      |  11 kB  00:00:00     
(52/83): perl-Module-CoreList-2.76.02-294.el7_6.noarch.rpm                                           |  86 kB  00:00:00     
(53/83): perl-Locale-Maketext-Simple-0.21-294.el7_6.noarch.rpm                                       |  50 kB  00:00:00     
(54/83): perl-Module-Loaded-0.08-294.el7_6.noarch.rpm                                                |  46 kB  00:00:00     
(55/83): perl-Module-Metadata-1.000018-2.el7.noarch.rpm                                              |  26 kB  00:00:00     
(56/83): perl-Package-Constants-0.02-294.el7_6.noarch.rpm                                            |  46 kB  00:00:00     
(57/83): perl-Params-Check-0.38-2.el7.noarch.rpm                                                     |  18 kB  00:00:00     
(58/83): perl-Perl-OSType-1.003-3.el7.noarch.rpm                                                     |  20 kB  00:00:00     
(59/83): perl-PlRPC-0.2020-14.el7.noarch.rpm                                                         |  36 kB  00:00:00     
(60/83): perl-Pod-Checker-1.60-2.el7.noarch.rpm                                                      |  28 kB  00:00:00     
(61/83): perl-Parse-CPAN-Meta-1.4404-5.el7.noarch.rpm                                                |  14 kB  00:00:00     
(62/83): perl-Module-Pluggable-4.8-3.el7.noarch.rpm                                                  |  29 kB  00:00:00     
(63/83): perl-Pod-LaTeX-0.61-2.el7.noarch.rpm                                                        |  35 kB  00:00:00     
(64/83): perl-Term-UI-0.36-2.el7.noarch.rpm                                                          |  22 kB  00:00:00     
(65/83): perl-Net-Daemon-0.48-5.el7.noarch.rpm                                                       |  51 kB  00:00:00     
(66/83): perl-Test-Simple-0.98-243.el7.noarch.rpm                                                    | 170 kB  00:00:00     
(67/83): perl-Test-Harness-3.28-3.el7.noarch.rpm                                                     | 302 kB  00:00:00     
(68/83): perl-Text-Soundex-3.04-4.el7.x86_64.rpm                                                     |  19 kB  00:00:00     
(69/83): perl-Thread-Queue-3.02-2.el7.noarch.rpm                                                     |  17 kB  00:00:00     
(70/83): perl-Text-Unidecode-0.04-20.el7.noarch.rpm                                                  | 114 kB  00:00:00     
(71/83): perl-Version-Requirements-0.101022-244.el7.noarch.rpm                                       |  21 kB  00:00:00     
(72/83): perl-autodie-2.16-2.el7.noarch.rpm                                                          |  77 kB  00:00:00     
(73/83): perl-Sys-Syslog-0.33-3.el7.x86_64.rpm                                                       |  42 kB  00:00:00     
(74/83): perl-Pod-Parser-1.61-2.el7.noarch.rpm                                                       | 107 kB  00:00:00     
(75/83): perl-Object-Accessor-0.42-294.el7_6.noarch.rpm                                              |  56 kB  00:00:00     
(76/83): perl-Time-Piece-1.20.1-294.el7_6.x86_64.rpm                                                 |  69 kB  00:00:00     
(77/83): perl-core-5.16.3-294.el7_6.x86_64.rpm                                                       |  43 kB  00:00:00     
(78/83): perl-local-lib-1.008010-4.el7.noarch.rpm                                                    |  64 kB  00:00:00     
(79/83): sysstat-10.1.5-17.el7.x86_64.rpm                                                            | 315 kB  00:00:00     
(80/83): pyparsing-1.5.6-9.el7.noarch.rpm                                                            |  94 kB  00:00:00     
(81/83): systemtap-sdt-devel-3.3-3.el7.x86_64.rpm                                                    |  74 kB  00:00:00     
(82/83): perl-version-0.99.07-3.el7.x86_64.rpm                                                       |  84 kB  00:00:00     
(83/83): perl-devel-5.16.3-294.el7_6.x86_64.rpm                                                      | 453 kB  00:00:00     
----------------------------------------------------------------------------------------------------------------------------
Total                                                                                       4.6 MB/s |  23 MB  00:00:05     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : 1:perl-Module-Load-0.24-3.el7.noarch                                                                    1/83 
  Installing : perl-Test-Harness-3.28-3.el7.noarch                                                                     2/83 
  Installing : perl-Digest-1.17-245.el7.noarch                                                                         3/83 
  Installing : perl-CPAN-Meta-YAML-0.008-14.el7.noarch                                                                 4/83 
  Installing : perl-ExtUtils-Manifest-1.61-244.el7.noarch                                                              5/83 
  Installing : perl-Pod-Parser-1.61-2.el7.noarch                                                                       6/83 
  Installing : 1:perl-Module-Pluggable-4.8-3.el7.noarch                                                                7/83 
  Installing : 1:perl-Package-Constants-0.02-294.el7_6.noarch                                                          8/83 
  Installing : perl-Perl-OSType-1.003-3.el7.noarch                                                                     9/83 
  Installing : 1:perl-Module-Loaded-0.08-294.el7_6.noarch                                                             10/83 
  Installing : perl-JSON-PP-2.27202-2.el7.noarch                                                                      11/83 
  Installing : 1:perl-Parse-CPAN-Meta-1.4404-5.el7.noarch                                                             12/83 
  Installing : perl-Locale-Maketext-1.23-3.el7.noarch                                                                 13/83 
  Installing : 1:perl-Locale-Maketext-Simple-0.21-294.el7_6.noarch                                                    14/83 
  Installing : 1:perl-Params-Check-0.38-2.el7.noarch                                                                  15/83 
  Installing : 1:perl-Log-Message-0.08-3.el7.noarch                                                                   16/83 
  Installing : 1:perl-Object-Accessor-0.42-294.el7_6.noarch                                                           17/83 
  Installing : perl-Log-Message-Simple-0.10-2.el7.noarch                                                              18/83 
  Installing : perl-Term-UI-0.36-2.el7.noarch                                                                         19/83 
  Installing : perl-B-Lint-1.17-3.el7.noarch                                                                          20/83 
  Installing : perl-Pod-LaTeX-0.61-2.el7.noarch                                                                       21/83 
  Installing : perl-Pod-Checker-1.60-2.el7.noarch                                                                     22/83 
  Installing : perl-Test-Simple-0.98-243.el7.noarch                                                                   23/83 
  Installing : perl-File-CheckTree-4.42-3.el7.noarch                                                                  24/83 
  Installing : pyparsing-1.5.6-9.el7.noarch                                                                           25/83 
  Installing : systemtap-sdt-devel-3.3-3.el7.x86_64                                                                   26/83 
  Installing : perl-Text-Unidecode-0.04-20.el7.noarch                                                                 27/83 
  Installing : gdbm-devel-1.10-8.el7.x86_64                                                                           28/83 
  Installing : perl-autodie-2.16-2.el7.noarch                                                                         29/83 
  Installing : perl-Thread-Queue-3.02-2.el7.noarch                                                                    30/83 
  Installing : perl-Locale-Codes-3.26-2.el7.noarch                                                                    31/83 
  Installing : perl-Net-Daemon-0.48-5.el7.noarch                                                                      32/83 
  Installing : perl-Env-1.04-2.el7.noarch                                                                             33/83 
  Installing : perl-local-lib-1.008010-4.el7.noarch                                                                   34/83 
  Installing : libdb-devel-5.3.21-24.el7.x86_64                                                                       35/83 
  Installing : kernel-headers-3.10.0-957.12.1.el7.x86_64                                                              36/83 
  Installing : libgcc-4.8.5-36.el7_6.2.i686                                                                           37/83 
  Installing : nss-softokn-freebl-3.36.0-5.el7_5.i686                                                                 38/83 
  Installing : glibc-2.17-260.el7_6.4.i686                                                                            39/83 
  Installing : 3:perl-version-0.99.07-3.el7.x86_64                                                                    40/83 
  Installing : 1:perl-Module-CoreList-2.76.02-294.el7_6.noarch                                                        41/83 
  Installing : perl-Module-Metadata-1.000018-2.el7.noarch                                                             42/83 
  Installing : perl-Module-Load-Conditional-0.54-3.el7.noarch                                                         43/83 
  Installing : perl-CPAN-Meta-Requirements-2.122-7.el7.noarch                                                         44/83 
  Installing : perl-CPAN-Meta-2.120921-5.el7.noarch                                                                   45/83 
  Installing : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                             46/83 
  Installing : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                            47/83 
  Installing : perl-IO-Compress-2.061-2.el7.noarch                                                                    48/83 
  Installing : 1:perl-IO-Zlib-1.10-294.el7_6.noarch                                                                   49/83 
  Installing : 1:perl-Digest-SHA-5.85-4.el7.x86_64                                                                    50/83 
  Installing : perl-Archive-Tar-1.92-2.el7.noarch                                                                     51/83 
  Installing : perl-PlRPC-0.2020-14.el7.noarch                                                                        52/83 
  Installing : perl-DBI-1.627-4.el7.x86_64                                                                            53/83 
  Installing : perl-DBD-SQLite-1.39-3.el7.x86_64                                                                      54/83 
  Installing : perl-DBIx-Simple-1.35-7.el7.noarch                                                                     55/83 
  Installing : perl-Version-Requirements-0.101022-244.el7.noarch                                                      56/83 
  Installing : perl-Time-Piece-1.20.1-294.el7_6.x86_64                                                                57/83 
  Installing : glibc-headers-2.17-260.el7_6.4.x86_64                                                                  58/83 
  Installing : glibc-devel-2.17-260.el7_6.4.x86_64                                                                    59/83 
  Installing : perl-ExtUtils-Install-1.58-294.el7_6.noarch                                                            60/83 
  Installing : perl-ExtUtils-MakeMaker-6.68-3.el7.noarch                                                              61/83 
  Installing : 1:perl-ExtUtils-ParseXS-3.18-3.el7.noarch                                                              62/83 
  Installing : 4:perl-devel-5.16.3-294.el7_6.x86_64                                                                   63/83 
  Installing : 1:perl-IPC-Cmd-0.80-4.el7.noarch                                                                       64/83 
  Installing : 1:perl-ExtUtils-CBuilder-0.28.2.6-294.el7_6.noarch                                                     65/83 
  Installing : 2:perl-Module-Build-0.40.05-2.el7.noarch                                                               66/83 
  Installing : 1:perl-Archive-Extract-0.68-3.el7.noarch                                                               67/83 
  Installing : perl-File-Fetch-0.42-2.el7.noarch                                                                      68/83 
  Installing : perl-CPANPLUS-0.91.38-4.el7.noarch                                                                     69/83 
  Installing : perl-CPANPLUS-Dist-Build-0.70-3.el7.noarch                                                             70/83 
  Installing : perl-ExtUtils-Embed-1.30-294.el7_6.noarch                                                              71/83 
  Installing : perl-CPAN-1.9800-294.el7_6.noarch                                                                      72/83 
  Installing : perl-Sys-Syslog-0.33-3.el7.x86_64                                                                      73/83 
  Installing : 1:perl-FCGI-0.74-8.el7.x86_64                                                                          74/83 
  Installing : perl-CGI-3.63-4.el7.noarch                                                                             75/83 
  Installing : perl-DB_File-1.830-6.el7.x86_64                                                                        76/83 
  Installing : perl-Text-Soundex-3.04-4.el7.x86_64                                                                    77/83 
  Installing : perl-Digest-MD5-2.52-3.el7.x86_64                                                                      78/83 
  Installing : perl-core-5.16.3-294.el7_6.x86_64                                                                      79/83 
  Installing : sysstat-10.1.5-17.el7.x86_64                                                                           80/83 
  Installing : net-tools-2.0-0.24.20131004git.el7.x86_64                                                              81/83 
  Installing : 2:nmap-ncat-6.40-16.el7.x86_64                                                                         82/83 
  Installing : libstdc++-4.8.5-36.el7_6.2.i686                                                                        83/83 
  Verifying  : perl-ExtUtils-MakeMaker-6.68-3.el7.noarch                                                               1/83 
  Verifying  : perl-IO-Compress-2.061-2.el7.noarch                                                                     2/83 
  Verifying  : 1:perl-IO-Zlib-1.10-294.el7_6.noarch                                                                    3/83 
  Verifying  : perl-Perl-OSType-1.003-3.el7.noarch                                                                     4/83 
  Verifying  : 1:perl-Package-Constants-0.02-294.el7_6.noarch                                                          5/83 
  Verifying  : 1:perl-Module-Pluggable-4.8-3.el7.noarch                                                                6/83 
  Verifying  : perl-core-5.16.3-294.el7_6.x86_64                                                                       7/83 
  Verifying  : 1:perl-ExtUtils-CBuilder-0.28.2.6-294.el7_6.noarch                                                      8/83 
  Verifying  : perl-B-Lint-1.17-3.el7.noarch                                                                           9/83 
  Verifying  : perl-Version-Requirements-0.101022-244.el7.noarch                                                      10/83 
  Verifying  : 1:perl-Object-Accessor-0.42-294.el7_6.noarch                                                           11/83 
  Verifying  : perl-Pod-Parser-1.61-2.el7.noarch                                                                      12/83 
  Verifying  : 1:perl-Parse-CPAN-Meta-1.4404-5.el7.noarch                                                             13/83 
  Verifying  : perl-ExtUtils-Manifest-1.61-244.el7.noarch                                                             14/83 
  Verifying  : libstdc++-4.8.5-36.el7_6.2.i686                                                                        15/83 
  Verifying  : kernel-headers-3.10.0-957.12.1.el7.x86_64                                                              16/83 
  Verifying  : perl-DBD-SQLite-1.39-3.el7.x86_64                                                                      17/83 
  Verifying  : libdb-devel-5.3.21-24.el7.x86_64                                                                       18/83 
  Verifying  : perl-Locale-Maketext-1.23-3.el7.noarch                                                                 19/83 
  Verifying  : 2:perl-Module-Build-0.40.05-2.el7.noarch                                                               20/83 
  Verifying  : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                             21/83 
  Verifying  : sysstat-10.1.5-17.el7.x86_64                                                                           22/83 
  Verifying  : perl-Time-Piece-1.20.1-294.el7_6.x86_64                                                                23/83 
  Verifying  : perl-local-lib-1.008010-4.el7.noarch                                                                   24/83 
  Verifying  : perl-Env-1.04-2.el7.noarch                                                                             25/83 
  Verifying  : perl-CPANPLUS-Dist-Build-0.70-3.el7.noarch                                                             26/83 
  Verifying  : perl-Test-Simple-0.98-243.el7.noarch                                                                   27/83 
  Verifying  : perl-Net-Daemon-0.48-5.el7.noarch                                                                      28/83 
  Verifying  : 1:perl-Params-Check-0.38-2.el7.noarch                                                                  29/83 
  Verifying  : perl-Module-Load-Conditional-0.54-3.el7.noarch                                                         30/83 
  Verifying  : glibc-headers-2.17-260.el7_6.4.x86_64                                                                  31/83 
  Verifying  : perl-Locale-Codes-3.26-2.el7.noarch                                                                    32/83 
  Verifying  : perl-Test-Harness-3.28-3.el7.noarch                                                                    33/83 
  Verifying  : perl-ExtUtils-Embed-1.30-294.el7_6.noarch                                                              34/83 
  Verifying  : perl-Pod-LaTeX-0.61-2.el7.noarch                                                                       35/83 
  Verifying  : perl-Thread-Queue-3.02-2.el7.noarch                                                                    36/83 
  Verifying  : glibc-2.17-260.el7_6.4.i686                                                                            37/83 
  Verifying  : perl-Sys-Syslog-0.33-3.el7.x86_64                                                                      38/83 
  Verifying  : perl-Archive-Tar-1.92-2.el7.noarch                                                                     39/83 
  Verifying  : perl-DBI-1.627-4.el7.x86_64                                                                            40/83 
  Verifying  : 1:perl-Module-CoreList-2.76.02-294.el7_6.noarch                                                        41/83 
  Verifying  : perl-Log-Message-Simple-0.10-2.el7.noarch                                                              42/83 
  Verifying  : 3:perl-version-0.99.07-3.el7.x86_64                                                                    43/83 
  Verifying  : perl-Pod-Checker-1.60-2.el7.noarch                                                                     44/83 
  Verifying  : net-tools-2.0-0.24.20131004git.el7.x86_64                                                              45/83 
  Verifying  : perl-CPAN-Meta-YAML-0.008-14.el7.noarch                                                                46/83 
  Verifying  : perl-autodie-2.16-2.el7.noarch                                                                         47/83 
  Verifying  : perl-ExtUtils-Install-1.58-294.el7_6.noarch                                                            48/83 
  Verifying  : nss-softokn-freebl-3.36.0-5.el7_5.i686                                                                 49/83 
  Verifying  : gdbm-devel-1.10-8.el7.x86_64                                                                           50/83 
  Verifying  : perl-Term-UI-0.36-2.el7.noarch                                                                         51/83 
  Verifying  : 1:perl-Log-Message-0.08-3.el7.noarch                                                                   52/83 
  Verifying  : perl-Text-Unidecode-0.04-20.el7.noarch                                                                 53/83 
  Verifying  : perl-CPAN-1.9800-294.el7_6.noarch                                                                      54/83 
  Verifying  : perl-CGI-3.63-4.el7.noarch                                                                             55/83 
  Verifying  : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                            56/83 
  Verifying  : 1:perl-Archive-Extract-0.68-3.el7.noarch                                                               57/83 
  Verifying  : 1:perl-FCGI-0.74-8.el7.x86_64                                                                          58/83 
  Verifying  : perl-Digest-1.17-245.el7.noarch                                                                        59/83 
  Verifying  : perl-DBIx-Simple-1.35-7.el7.noarch                                                                     60/83 
  Verifying  : 2:nmap-ncat-6.40-16.el7.x86_64                                                                         61/83 
  Verifying  : perl-JSON-PP-2.27202-2.el7.noarch                                                                      62/83 
  Verifying  : 1:perl-IPC-Cmd-0.80-4.el7.noarch                                                                       63/83 
  Verifying  : libgcc-4.8.5-36.el7_6.2.i686                                                                           64/83 
  Verifying  : pyparsing-1.5.6-9.el7.noarch                                                                           65/83 
  Verifying  : 1:perl-Module-Loaded-0.08-294.el7_6.noarch                                                             66/83 
  Verifying  : perl-CPAN-Meta-2.120921-5.el7.noarch                                                                   67/83 
  Verifying  : perl-DB_File-1.830-6.el7.x86_64                                                                        68/83 
  Verifying  : perl-CPANPLUS-0.91.38-4.el7.noarch                                                                     69/83 
  Verifying  : glibc-devel-2.17-260.el7_6.4.x86_64                                                                    70/83 
  Verifying  : 1:perl-Locale-Maketext-Simple-0.21-294.el7_6.noarch                                                    71/83 
  Verifying  : 1:perl-Module-Load-0.24-3.el7.noarch                                                                   72/83 
  Verifying  : perl-File-Fetch-0.42-2.el7.noarch                                                                      73/83 
  Verifying  : 1:perl-Digest-SHA-5.85-4.el7.x86_64                                                                    74/83 
  Verifying  : perl-PlRPC-0.2020-14.el7.noarch                                                                        75/83 
  Verifying  : perl-CPAN-Meta-Requirements-2.122-7.el7.noarch                                                         76/83 
  Verifying  : perl-Text-Soundex-3.04-4.el7.x86_64                                                                    77/83 
  Verifying  : 1:perl-ExtUtils-ParseXS-3.18-3.el7.noarch                                                              78/83 
  Verifying  : 4:perl-devel-5.16.3-294.el7_6.x86_64                                                                   79/83 
  Verifying  : perl-File-CheckTree-4.42-3.el7.noarch                                                                  80/83 
  Verifying  : perl-Module-Metadata-1.000018-2.el7.noarch                                                             81/83 
  Verifying  : perl-Digest-MD5-2.52-3.el7.x86_64                                                                      82/83 
  Verifying  : systemtap-sdt-devel-3.3-3.el7.x86_64                                                                   83/83 

Installed:
  libstdc++.i686 0:4.8.5-36.el7_6.2       net-tools.x86_64 0:2.0-0.24.20131004git.el7     nmap-ncat.x86_64 2:6.40-16.el7    
  perl-core.x86_64 0:5.16.3-294.el7_6     sysstat.x86_64 0:10.1.5-17.el7                 

Dependency Installed:
  gdbm-devel.x86_64 0:1.10-8.el7                               glibc.i686 0:2.17-260.el7_6.4                                
  glibc-devel.x86_64 0:2.17-260.el7_6.4                        glibc-headers.x86_64 0:2.17-260.el7_6.4                      
  kernel-headers.x86_64 0:3.10.0-957.12.1.el7                  libdb-devel.x86_64 0:5.3.21-24.el7                           
  libgcc.i686 0:4.8.5-36.el7_6.2                               nss-softokn-freebl.i686 0:3.36.0-5.el7_5                     
  perl-Archive-Extract.noarch 1:0.68-3.el7                     perl-Archive-Tar.noarch 0:1.92-2.el7                         
  perl-B-Lint.noarch 0:1.17-3.el7                              perl-CGI.noarch 0:3.63-4.el7                                 
  perl-CPAN.noarch 0:1.9800-294.el7_6                          perl-CPAN-Meta.noarch 0:2.120921-5.el7                       
  perl-CPAN-Meta-Requirements.noarch 0:2.122-7.el7             perl-CPAN-Meta-YAML.noarch 0:0.008-14.el7                    
  perl-CPANPLUS.noarch 0:0.91.38-4.el7                         perl-CPANPLUS-Dist-Build.noarch 0:0.70-3.el7                 
  perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7                 perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7                  
  perl-DBD-SQLite.x86_64 0:1.39-3.el7                          perl-DBI.x86_64 0:1.627-4.el7                                
  perl-DBIx-Simple.noarch 0:1.35-7.el7                         perl-DB_File.x86_64 0:1.830-6.el7                            
  perl-Digest.noarch 0:1.17-245.el7                            perl-Digest-MD5.x86_64 0:2.52-3.el7                          
  perl-Digest-SHA.x86_64 1:5.85-4.el7                          perl-Env.noarch 0:1.04-2.el7                                 
  perl-ExtUtils-CBuilder.noarch 1:0.28.2.6-294.el7_6           perl-ExtUtils-Embed.noarch 0:1.30-294.el7_6                  
  perl-ExtUtils-Install.noarch 0:1.58-294.el7_6                perl-ExtUtils-MakeMaker.noarch 0:6.68-3.el7                  
  perl-ExtUtils-Manifest.noarch 0:1.61-244.el7                 perl-ExtUtils-ParseXS.noarch 1:3.18-3.el7                    
  perl-FCGI.x86_64 1:0.74-8.el7                                perl-File-CheckTree.noarch 0:4.42-3.el7                      
  perl-File-Fetch.noarch 0:0.42-2.el7                          perl-IO-Compress.noarch 0:2.061-2.el7                        
  perl-IO-Zlib.noarch 1:1.10-294.el7_6                         perl-IPC-Cmd.noarch 1:0.80-4.el7                             
  perl-JSON-PP.noarch 0:2.27202-2.el7                          perl-Locale-Codes.noarch 0:3.26-2.el7                        
  perl-Locale-Maketext.noarch 0:1.23-3.el7                     perl-Locale-Maketext-Simple.noarch 1:0.21-294.el7_6          
  perl-Log-Message.noarch 1:0.08-3.el7                         perl-Log-Message-Simple.noarch 0:0.10-2.el7                  
  perl-Module-Build.noarch 2:0.40.05-2.el7                     perl-Module-CoreList.noarch 1:2.76.02-294.el7_6              
  perl-Module-Load.noarch 1:0.24-3.el7                         perl-Module-Load-Conditional.noarch 0:0.54-3.el7             
  perl-Module-Loaded.noarch 1:0.08-294.el7_6                   perl-Module-Metadata.noarch 0:1.000018-2.el7                 
  perl-Module-Pluggable.noarch 1:4.8-3.el7                     perl-Net-Daemon.noarch 0:0.48-5.el7                          
  perl-Object-Accessor.noarch 1:0.42-294.el7_6                 perl-Package-Constants.noarch 1:0.02-294.el7_6               
  perl-Params-Check.noarch 1:0.38-2.el7                        perl-Parse-CPAN-Meta.noarch 1:1.4404-5.el7                   
  perl-Perl-OSType.noarch 0:1.003-3.el7                        perl-PlRPC.noarch 0:0.2020-14.el7                            
  perl-Pod-Checker.noarch 0:1.60-2.el7                         perl-Pod-LaTeX.noarch 0:0.61-2.el7                           
  perl-Pod-Parser.noarch 0:1.61-2.el7                          perl-Sys-Syslog.x86_64 0:0.33-3.el7                          
  perl-Term-UI.noarch 0:0.36-2.el7                             perl-Test-Harness.noarch 0:3.28-3.el7                        
  perl-Test-Simple.noarch 0:0.98-243.el7                       perl-Text-Soundex.x86_64 0:3.04-4.el7                        
  perl-Text-Unidecode.noarch 0:0.04-20.el7                     perl-Thread-Queue.noarch 0:3.02-2.el7                        
  perl-Time-Piece.x86_64 0:1.20.1-294.el7_6                    perl-Version-Requirements.noarch 0:0.101022-244.el7          
  perl-autodie.noarch 0:2.16-2.el7                             perl-devel.x86_64 4:5.16.3-294.el7_6                         
  perl-local-lib.noarch 0:1.008010-4.el7                       perl-version.x86_64 3:0.99.07-3.el7                          
  pyparsing.noarch 0:1.5.6-9.el7                               systemtap-sdt-devel.x86_64 0:3.3-3.el7                       

Complete!
[root@mail ~]# 
[root@mail ~]# 
```
6. Mengunduh file zimbra 8.8.12 menggunakan wget, Anda dapat mengunduhnya dengan cara [KLIK DISINI](https://zimbra.org/download/zimbra-collaboration)

```
[root@mail ~]# 
[root@mail ~]# wget https://files.zimbra.com/downloads/8.8.12_GA/zcs-8.8.12_GA_3794.RHEL7_64.20190329045002.tgz
--2019-04-30 06:37:29--  https://files.zimbra.com/downloads/8.8.12_GA/zcs-8.8.12_GA_3794.RHEL7_64.20190329045002.tgz
Resolving files.zimbra.com (files.zimbra.com)... 13.35.14.215
Connecting to files.zimbra.com (files.zimbra.com)|13.35.14.215|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 254480139 (243M) [binary/octet-stream]
Saving to: ‘zcs-8.8.12_GA_3794.RHEL7_64.20190329045002.tgz’

100%[==================================================================================>] 254.480.139 10,9MB/s   in 22s    

2019-04-30 06:37:51 (11,2 MB/s) - ‘zcs-8.8.12_GA_3794.RHEL7_64.20190329045002.tgz’ saved [254480139/254480139]

[root@mail ~]# 
```
Silakan esktrack file yang baru saja diunduh
```
[root@mail ~]# tar xzf zcs-8.8.12_GA_3794.RHEL7_64.20190329045002.tgz 
[root@mail ~]# cd zcs-8.8.12_GA_3794.RHEL7_64.20190329045002
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
```

7. Install dan Konfigurasi zimbra dengan cara menjalankan perintah .sh seperti berikut

```
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# ./install.sh --platform-override

Operations logged to /tmp/install.log.MO00EGR2
Checking for existing installation...
    zimbra-drive...NOT FOUND
    zimbra-imapd...NOT FOUND
    zimbra-patch...NOT FOUND
    zimbra-mta-patch...NOT FOUND
    zimbra-proxy-patch...NOT FOUND
    zimbra-license-tools...NOT FOUND
    zimbra-license-extension...NOT FOUND
    zimbra-network-store...NOT FOUND
    zimbra-network-modules-ng...NOT FOUND
    zimbra-chat...NOT FOUND
    zimbra-talk...NOT FOUND
    zimbra-ldap...NOT FOUND
    zimbra-logger...NOT FOUND
    zimbra-mta...NOT FOUND
    zimbra-dnscache...NOT FOUND
    zimbra-snmp...NOT FOUND
    zimbra-store...NOT FOUND
    zimbra-apache...NOT FOUND
    zimbra-spell...NOT FOUND
    zimbra-convertd...NOT FOUND
    zimbra-memcached...NOT FOUND
    zimbra-proxy...NOT FOUND
    zimbra-archiving...NOT FOUND
    zimbra-core...NOT FOUND


----------------------------------------------------------------------
PLEASE READ THIS AGREEMENT CAREFULLY BEFORE USING THE SOFTWARE.
SYNACOR, INC. ("SYNACOR") WILL ONLY LICENSE THIS SOFTWARE TO YOU IF YOU
FIRST ACCEPT THE TERMS OF THIS AGREEMENT. BY DOWNLOADING OR INSTALLING
THE SOFTWARE, OR USING THE PRODUCT, YOU ARE CONSENTING TO BE BOUND BY
THIS AGREEMENT. IF YOU DO NOT AGREE TO ALL OF THE TERMS OF THIS
AGREEMENT, THEN DO NOT DOWNLOAD, INSTALL OR USE THE PRODUCT.

License Terms for this Zimbra Collaboration Suite Software:
https://www.zimbra.com/license/zimbra-public-eula-2-6.html
----------------------------------------------------------------------

Do you agree with the terms of the software license agreement? [N] y


Use Zimbra's package repository [Y] y

Importing Zimbra GPG key

Configuring package repository

Checking for installable packages

Found zimbra-core (local)
Found zimbra-ldap (local)
Found zimbra-logger (local)
Found zimbra-mta (local)
Found zimbra-dnscache (local)
Found zimbra-snmp (local)
Found zimbra-store (local)
Found zimbra-apache (local)
Found zimbra-spell (local)
Found zimbra-memcached (repo)
Found zimbra-proxy (local)
Found zimbra-drive (repo)
Found zimbra-imapd (local)
Found zimbra-patch (repo)
Found zimbra-mta-patch (repo)
Found zimbra-proxy-patch (repo)


Select the packages to install

Install zimbra-ldap [Y] y

Install zimbra-logger [Y] y

Install zimbra-mta [Y] y

Install zimbra-dnscache [Y] n

Install zimbra-snmp [Y] y

Install zimbra-store [Y] y

Install zimbra-apache [Y] y

Install zimbra-spell [Y] y

Install zimbra-memcached [Y] y

Install zimbra-proxy [Y] y

Install zimbra-drive [Y] y

Install zimbra-imapd (BETA - for evaluation only) [N] y

Install zimbra-chat [Y] y
Checking required space for zimbra-core
Checking space for zimbra-store
Checking required packages for zimbra-store
zimbra-store package check complete.

Installing:
    zimbra-core
    zimbra-ldap
    zimbra-logger
    zimbra-mta
    zimbra-snmp
    zimbra-store
    zimbra-apache
    zimbra-spell
    zimbra-memcached
    zimbra-proxy
    zimbra-drive
    zimbra-imapd
    zimbra-patch
    zimbra-mta-patch
    zimbra-proxy-patch
    zimbra-chat

The system will be modified.  Continue? [N] y

Beginning Installation - see /tmp/install.log.MO00EGR2 for details...

                          zimbra-core-components will be downloaded and installed.
                            zimbra-timezone-data will be installed.
                          zimbra-common-core-jar will be installed.
                         zimbra-common-mbox-conf will be installed.
                   zimbra-common-mbox-conf-attrs will be installed.
                    zimbra-common-mbox-conf-msgs will be installed.
                  zimbra-common-mbox-conf-rights will be installed.
                           zimbra-common-mbox-db will be installed.
                         zimbra-common-mbox-docs will be installed.
                   zimbra-common-mbox-native-lib will be installed.
                         zimbra-common-core-libs will be installed.
                                     zimbra-core will be installed.
                          zimbra-ldap-components will be downloaded and installed.
                                     zimbra-ldap will be installed.
                                   zimbra-logger will be installed.
                           zimbra-mta-components will be downloaded and installed.
                                      zimbra-mta will be installed.
                          zimbra-snmp-components will be downloaded and installed.
                                     zimbra-snmp will be installed.
                         zimbra-store-components will be downloaded and installed.
                       zimbra-jetty-distribution will be downloaded and installed.
                                zimbra-mbox-conf will be installed.
                                 zimbra-mbox-war will be installed.
                             zimbra-mbox-service will be installed.
                       zimbra-mbox-webclient-war will be installed.
                   zimbra-mbox-admin-console-war will be installed.
                          zimbra-mbox-store-libs will be installed.
                                    zimbra-store will be installed.
                        zimbra-apache-components will be downloaded and installed.
                                   zimbra-apache will be installed.
                         zimbra-spell-components will be downloaded and installed.
                                    zimbra-spell will be installed.
                                zimbra-memcached will be downloaded and installed.
                         zimbra-proxy-components will be downloaded and installed.
                                    zimbra-proxy will be installed.
                                    zimbra-drive will be downloaded and installed (later).
                                    zimbra-imapd will be installed.
                                    zimbra-patch will be downloaded and installed (later).
                                zimbra-mta-patch will be downloaded and installed.
                              zimbra-proxy-patch will be downloaded and installed (later).
                                     zimbra-chat will be downloaded and installed (later).

Downloading packages (11):
   zimbra-core-components
   zimbra-ldap-components
   zimbra-mta-components
   zimbra-snmp-components
   zimbra-store-components
   zimbra-jetty-distribution
   zimbra-apache-components
   zimbra-spell-components
   zimbra-memcached
   zimbra-proxy-components
   zimbra-mta-patch
      ...done

Removing /opt/zimbra
Removing zimbra crontab entry...done.
Cleaning up zimbra init scripts...done.
Cleaning up /etc/security/limits.conf...done.

Finished removing Zimbra Collaboration Server.


Installing repo packages (11):
   zimbra-core-components
   zimbra-ldap-components
   zimbra-mta-components
   zimbra-snmp-components
   zimbra-store-components
   zimbra-jetty-distribution
   zimbra-apache-components
   zimbra-spell-components
   zimbra-memcached
   zimbra-proxy-components
   zimbra-mta-patch
      ...done

Installing local packages (26):
   zimbra-timezone-data
   zimbra-common-core-jar
   zimbra-common-mbox-conf
   zimbra-common-mbox-conf-attrs
   zimbra-common-mbox-conf-msgs
   zimbra-common-mbox-conf-rights
   zimbra-common-mbox-db
   zimbra-common-mbox-docs
   zimbra-common-mbox-native-lib
   zimbra-common-core-libs
   zimbra-core
   zimbra-ldap
   zimbra-logger
   zimbra-mta
   zimbra-snmp
   zimbra-mbox-conf
   zimbra-mbox-war
   zimbra-mbox-service
   zimbra-mbox-webclient-war
   zimbra-mbox-admin-console-war
   zimbra-mbox-store-libs
   zimbra-store
   zimbra-apache
   zimbra-spell
   zimbra-proxy
   zimbra-imapd
      ...done

Installing extra packages (4):
   zimbra-drive
   zimbra-patch
   zimbra-proxy-patch
   zimbra-chat
      ...done

Running Post Installation Configuration:
Operations logged to /tmp/zmsetup.20190430-064458.log
Installing LDAP configuration database...done.
Setting defaults...

DNS ERROR resolving MX for mail.hamim.web.id
It is suggested that the domain name have an MX record configured in DNS
Change domain name? [Yes] Yes
Create domain: [mail.hamim.web.id] hamim.web.id
	MX: mail.hamim.web.id (103.23.20.126)

	Interface: 127.0.0.1
	Interface: ::1
	Interface: 103.23.20.126
done.
Checking for port conflicts

Main menu

   1) Common Configuration:                                                  
   2) zimbra-ldap:                             Enabled                       
   3) zimbra-logger:                           Enabled                       
   4) zimbra-mta:                              Enabled                       
   5) zimbra-snmp:                             Enabled                       
   6) zimbra-store:                            Enabled                       
        +Create Admin User:                    yes                           
        +Admin user to create:                 admin@hamim.web.id            
******* +Admin Password                        UNSET                         
        +Anti-virus quarantine user:           virus-quarantine.2jhsgiov@hamim.web.id
        +Enable automated spam training:       yes                           
        +Spam training user:                   spam.r5bc5vve@hamim.web.id    
        +Non-spam(Ham) training user:          ham.hshindxqxn@hamim.web.id   
        +SMTP host:                            mail.hamim.web.id             
        +Web server HTTP port:                 8080                          
        +Web server HTTPS port:                8443                          
        +Web server mode:                      https                         
        +IMAP server port:                     7143                          
        +IMAP server SSL port:                 7993                          
        +POP server port:                      7110                          
        +POP server SSL port:                  7995                          
        +Use spell check server:               yes                           
        +Spell server URL:                     http://mail.hamim.web.id:7780/aspell.php
        +Enable version update checks:         TRUE                          
        +Enable version update notifications:  TRUE                          
        +Version update notification email:    admin@hamim.web.id            
        +Version update source email:          admin@hamim.web.id            
        +Install mailstore (service webapp):   yes                           
        +Install UI (zimbra,zimbraAdmin webapps): yes                           

   7) zimbra-spell:                            Enabled                       
   8) zimbra-proxy:                            Enabled                       
   9) zimbra-imapd:                            Enabled                       
  10) Default Class of Service Configuration:                                
   s) Save config to file                                                    
   x) Expand menu                                                            
   q) Quit                                    
```
Konfigurasi password root login admin zimbra silakan pilih nomor 6 (zimbra-store) lalu pilih nomor 4 untuk mengisikan password baru yang ingin digunakan

```
Address unconfigured (**) items  (? - help) 6


Store configuration

   1) Status:                                  Enabled                       
   2) Create Admin User:                       yes                           
   3) Admin user to create:                    admin@hamim.web.id            
** 4) Admin Password                           UNSET                         
   5) Anti-virus quarantine user:              virus-quarantine.2jhsgiov@hamim.web.id
   6) Enable automated spam training:          yes                           
   7) Spam training user:                      spam.r5bc5vve@hamim.web.id    
   8) Non-spam(Ham) training user:             ham.hshindxqxn@hamim.web.id   
   9) SMTP host:                               mail.hamim.web.id             
  10) Web server HTTP port:                    8080                          
  11) Web server HTTPS port:                   8443                          
  12) Web server mode:                         https                         
  13) IMAP server port:                        7143                          
  14) IMAP server SSL port:                    7993                          
  15) POP server port:                         7110                          
  16) POP server SSL port:                     7995                          
  17) Use spell check server:                  yes                           
  18) Spell server URL:                        http://mail.hamim.web.id:7780/aspell.php
  19) Enable version update checks:            TRUE                          
  20) Enable version update notifications:     TRUE                          
  21) Version update notification email:       admin@hamim.web.id            
  22) Version update source email:             admin@hamim.web.id            
  23) Install mailstore (service webapp):      yes                           
  24) Install UI (zimbra,zimbraAdmin webapps): yes                           

Select, or 'r' for previous menu [r] 4

Password for admin@hamim.web.id (min 6 characters): [7to59Mum] ISIKAN_PASSWORD_LOGIN_ROOT_ANDA_DISINI_YAA

Store configuration

   1) Status:                                  Enabled                       
   2) Create Admin User:                       yes                           
   3) Admin user to create:                    admin@hamim.web.id            
   4) Admin Password                           set                           
   5) Anti-virus quarantine user:              virus-quarantine.2jhsgiov@hamim.web.id
   6) Enable automated spam training:          yes                           
   7) Spam training user:                      spam.r5bc5vve@hamim.web.id    
   8) Non-spam(Ham) training user:             ham.hshindxqxn@hamim.web.id   
   9) SMTP host:                               mail.hamim.web.id             
  10) Web server HTTP port:                    8080                          
  11) Web server HTTPS port:                   8443                          
  12) Web server mode:                         https                         
  13) IMAP server port:                        7143                          
  14) IMAP server SSL port:                    7993                          
  15) POP server port:                         7110                          
  16) POP server SSL port:                     7995                          
  17) Use spell check server:                  yes                           
  18) Spell server URL:                        http://mail.hamim.web.id:7780/aspell.php
  19) Enable version update checks:            TRUE                          
  20) Enable version update notifications:     TRUE                          
  21) Version update notification email:       admin@hamim.web.id            
  22) Version update source email:             admin@hamim.web.id            
  23) Install mailstore (service webapp):      yes                           
  24) Install UI (zimbra,zimbraAdmin webapps): yes                           

Select, or 'r' for previous menu [r] r

Main menu

   1) Common Configuration:                                                  
   2) zimbra-ldap:                             Enabled                       
   3) zimbra-logger:                           Enabled                       
   4) zimbra-mta:                              Enabled                       
   5) zimbra-snmp:                             Enabled                       
   6) zimbra-store:                            Enabled                       
   7) zimbra-spell:                            Enabled                       
   8) zimbra-proxy:                            Enabled                       
   9) zimbra-imapd:                            Enabled                       
  10) Default Class of Service Configuration:                                
   s) Save config to file                                                    
   x) Expand menu                                                            
   q) Quit 
```
Sampai disini zimbra telah berhasil diinstall, berikutnya mengakhiri instalasi silakan ketikan perintah a yang mana nantinya semua service yang telah kita pilih diatas sebelumnya akan terinstall secara otomatis, silakan tunggu proses sampai selesai, seperti berikut ini:                                   

```
*** CONFIGURATION COMPLETE - press 'a' to apply
Select from menu, or press 'a' to apply config (? - help) a
Save configuration data to a file? [Yes] 
Save config in file: [/opt/zimbra/config.7364] 
Saving config in /opt/zimbra/config.7364...done.
The system will be modified - continue? [No] yes
Operations logged to /tmp/zmsetup.20190430-064458.log
Setting local config values...
done.
Initializing core config...Setting up CA...done.
Deploying CA to /opt/zimbra/conf/ca ...done.
Creating SSL zimbra-imapd certificate...done.
Creating new zimbra-store SSL certificate...done.
Creating new zimbra-ldap SSL certificate...done.
Creating new zimbra-mta SSL certificate...done.
Creating new zimbra-proxy SSL certificate...done.
Installing mailboxd SSL certificates...done.
Installing imapd SSL certificates...done.
Installing MTA SSL certificates...done.
Installing LDAP SSL certificate...done.
Installing Proxy SSL certificate...done.
Initializing ldap...done.
Setting replication password...done.
Setting Postfix password...done.
Setting amavis password...done.
Setting nginx password...done.
Setting BES searcher password...done.
Creating server entry for mail.hamim.web.id...done.
Setting Zimbra IP Mode...done.
Saving CA in ldap...done.
Saving SSL Certificate in ldap...done.
Setting spell check URL...done.
Setting service ports on mail.hamim.web.id...done.
Setting zimbraFeatureTasksEnabled=TRUE...done.
Setting zimbraFeatureBriefcasesEnabled=TRUE...done.
Checking current setting of zimbraReverseProxyAvailableLookupTargets
Querying LDAP for other mailstores
Searching LDAP for reverseProxyLookupTargets...done.
Adding mail.hamim.web.id to zimbraReverseProxyAvailableLookupTargets
Updating zimbraLDAPSchemaVersion to version '1537783098'
Setting TimeZone Preference...done.
Disabling strict server name enforcement on mail.hamim.web.id...done.
Initializing mta config...done.
Setting services on mail.hamim.web.id...done.
Adding mail.hamim.web.id to zimbraMailHostPool in default COS...done.
Creating domain hamim.web.id...done.
Setting default domain name...done.
Creating domain hamim.web.id...already exists.
Creating admin account admin@hamim.web.id...done.
Creating root alias...done.
Creating postmaster alias...done.
Creating user spam.r5bc5vve@hamim.web.id...done.
Creating user ham.hshindxqxn@hamim.web.id...done.
Creating user virus-quarantine.2jhsgiov@hamim.web.id...done.
Setting spam training and Anti-virus quarantine accounts...done.
Initializing store sql database...done.
Setting zimbraSmtpHostname for mail.hamim.web.id...done.
Configuring SNMP...done.
Setting up syslog.conf...done.
Enabling IMAP protocol for zimbra-imapd service...done.
Enabling IMAPS protocol for zimbra-imapd service...done.
Starting servers...done.
Installing common zimlets...
	com_zimbra_tooltip...done.
	com_zimbra_attachcontacts...done.
	com_zextras_chat_open...done.
	com_zimbra_cert_manager...done.
	com_zimbra_email...done.
	com_zimbra_ymemoticons...done.
	com_zextras_drive_open...done.
	com_zimbra_proxy_config...done.
	com_zimbra_date...done.
	com_zimbra_attachmail...done.
	com_zimbra_url...done.
	com_zimbra_clientuploader...done.
	com_zimbra_mailarchive...done.
	com_zimbra_webex...done.
	com_zimbra_viewmail...done.
	com_zimbra_adminversioncheck...done.
	com_zimbra_srchhighlighter...done.
	com_zimbra_bulkprovision...done.
	com_zimbra_phone...done.
Finished installing common zimlets.
Restarting mailboxd...done.
Creating galsync account for default domain...done.

You have the option of notifying Zimbra of your installation.
This helps us to track the uptake of the Zimbra Collaboration Server.
The only information that will be transmitted is:
	The VERSION of zcs installed (8.8.12_GA_3794_RHEL7_64)
	The ADMIN EMAIL ADDRESS created (admin@hamim.web.id)

Notify Zimbra of your installation? [Yes] Notifying Zimbra of installation via http://www.zimbra.com/cgi-bin/notify.cgi?VER=8.8.12_GA_3794_RHEL7_64&MAIL=admin@hamim.web.id

Notification complete

Checking if the NG started running...done. 
Setting up zimbra crontab...done.

Moving /tmp/zmsetup.20190430-064458.log to /opt/zimbra/log
````
Instalasi dan konfigurasi sudah selesai silakan klik enter 

```
Configuration complete - press return to exit 

[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]#
```
7. Berikutnya silakan login ke zimbra dengan menggunakan perintah `su - zimbra` seperti berikut:

```
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# 
[root@mail zcs-8.8.12_GA_3794.RHEL7_64.20190329045002]# su - zimbra
Last login: Sel Apr 30 07:00:21 WIB 2019 on pts/0
[zimbra@mail ~]$ zmcontrol start  #PERINTAH UNTUK START ZIMBRA
Host mail.hamim.web.id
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
[zimbra@mail ~]$ 
```
8. Selanjutnya untuk mengamankan zimbra dari indikasi atau isu flooding network dengan begitu kita harus meng-allow port memcache ke localhost untuk menghindari adanya serangan Memcached Exploit/attack pada zimbra mail server dengan cara menjalankan perintah sebagai berikut:

```
[zimbra@mail ~]$ /opt/zimbra/bin/zmprov ms `zmhostname` zimbraMemcachedBindAddress 127.0.0.1
[zimbra@mail ~]$ /opt/zimbra/bin/zmprov ms `zmhostname` zimbraMemcachedClientServerList 127.0.0.1
[zimbra@mail ~]$ zmmemcachedctl restart
Stopping memcached...done.
Starting memcached...done.
[zimbra@mail ~]$ 
```
Pastikan status memcahce running
```
[zimbra@mail ~]$ zmmemcachedctl status 
memcached is running.
[zimbra@mail ~]$
```
Pastikan juga status zimbra running
``` 
[zimbra@mail ~]$ zmcontrol status
Host mail.hamim.web.id
	amavis                  Running
	antispam                Running
	antivirus               Running
	imapd                   Running
	ldap                    Running
	logger                  Running
	mailbox                 Running
	memcached               Running
	mta                     Running
	opendkim                Running
	proxy                   Running
	service webapp          Running
	snmp                    Running
	spell                   Running
	stats                   Running
	zimbra webapp           Running
	zimbraAdmin webapp      Running
	zimlet webapp           Running
	zmconfigd               Running
[zimbra@mail ~]$ 
```

9. Untuk akses zimbra silakan akses IP atau Domain Anda dengan port zimbra 7071, contohnya:
```
https://mail.hamim.web.id:7071
or
https://103.23.20.126:7071
or
https://mail.hamim.web.id
```
Note* : Untuk credential login menggunakan username admin untuk password isikan password root yang telah dibuat sebelumnya pada saat instalasi.

10. Jika Anda ingin uninstall zimbra mail secara keseluruhan dapat dilakukan dengan cara menjalankan perintah berikut:

```
# ./install.sh -u
# cd
# rm -rf zcs-*
```

Selamat mencoba semoga bermanfaat :)
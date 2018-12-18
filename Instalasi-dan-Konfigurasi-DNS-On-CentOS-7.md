Berikut ini merupakan tahapan - tahapan instalasi dan konfigurasi DNS Server Authoritative Di CentOS 7

Update terlebih dahulu system operasi CentOS 7 Anda 
```
yum update -y
```

Jalankan perintah berikut untuk memulai memasang paket BIND di CentOS 7
```
yum install bind bind-utils caching-nameserver
```

Jika sudah silakan melakukan konfigurasi DNS pada direktori `/etc/named.conf`, berikut contoh konfigurasinya : 
```
//
// named.conf
//
// Provided by Red Hat bind package to configure the ISC BIND named(8) DNS
// server as a caching only nameserver (as a localhost DNS resolver only).
//
// See /usr/share/doc/bind*/sample/ for example named configuration files.
//
// See the BIND Administrator's Reference Manual (ARM) for details about the
// configuration located in /usr/share/doc/bind-{version}/Bv9ARM.html

options {
	listen-on port 53 { 127.0.0.1; 103.23.20.82; };
	#listen-on-v6 port 53 { ::1; };
	directory 	"/var/named";
	dump-file 	"/var/named/data/cache_dump.db";
	statistics-file "/var/named/data/named_stats.txt";
	memstatistics-file "/var/named/data/named_mem_stats.txt";
	recursing-file  "/var/named/data/named.recursing";
	secroots-file   "/var/named/data/named.secroots";

	allow-query     { 127.0.0.1; 103.23.20.82; any; };
	allow-query-cache { 127.0.0.1; 103.23.20.82; any; };
	};


logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "infone.info"  {
	type master;
	file "/etc/named/infone-forward.zone";
	};

zone "20.23.103.in-addr.arpa" IN {
	type master;
	file "/etc/named/infone-reverse.zone";
	};
```

Membuat File Forward dan Reverse di direktori '/etc/named/`.

Berikut contoh isi dari file Forward : 
```
$TTL    86400
@	IN	SOA	 infone.info. root.infone.info.(
                2008111914	;Serial
                3600            ;Refresh
                1800            ;Retry
                604800          ;Expire
                86400           ;Minimum TTL
)

@		IN	NS	ns1.infone.info.
@		IN	NS	ns2.infone.info.
@		IN	A	103.23.20.82
ns1		IN	A	103.23.20.82
ns2		IN	A	103.23.20.82
@		IN	MX  10  mail.infone.info.                
mail		IN	A       103.23.20.124
@		IN	TXT	"v=spf1 +a +mx:infone.info ip4:103.23.20.82/32 ~all"
www		IN	CNAME	infone.info.
user1		IN	A	103.23.20.82
```
Berikut contoh isi dari file Reverse :
```
$TTL    86400
@               IN SOA 		infone.info.  root.infone.info. (
                2008111914	;Serial
                3600            ;Refresh
                1800            ;Retry
                604800          ;Expire
                86400           ;Minimum TTL
)

		IN		NS 	ns1.infone.info.
		IN 	 	NS 	ns2.infone.info.
82		IN 		PTR	infone.info.
```

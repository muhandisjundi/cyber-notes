1. Jalankan ip addr dan ip route. Tandai IP laptop, gateway, dan subnet.

IP laptop: 192.168.1.11
Getaway: 192.168.1.1
Subnet: 192.168.1.0/24


2. Jalankan ping ke gateway, lalu ke 1.1.1.1, lalu ke example.com. Jika ping ke angka berhasil tetapi ke nama gagal, masalahnya ada di DNS.

=== ping ke getaway ===
vboxuser@ubuntu:~$ ping 192.168.1.1
PING 192.168.1.1 (192.168.1.1) 56(84) bytes of data.
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=4.46 ms
64 bytes from 192.168.1.1: icmp_seq=2 ttl=64 time=5.02 ms
64 bytes from 192.168.1.1: icmp_seq=3 ttl=64 time=3.77 ms
64 bytes from 192.168.1.1: icmp_seq=4 ttl=64 time=4.12 ms
64 bytes from 192.168.1.1: icmp_seq=5 ttl=64 time=3.42 ms
64 bytes from 192.168.1.1: icmp_seq=6 ttl=64 time=3.32 ms
64 bytes from 192.168.1.1: icmp_seq=7 ttl=64 time=3.90 ms
64 bytes from 192.168.1.1: icmp_seq=8 ttl=64 time=2.59 ms
64 bytes from 192.168.1.1: icmp_seq=9 ttl=64 time=4.06 ms
64 bytes from 192.168.1.1: icmp_seq=10 ttl=64 time=3.73 ms
64 bytes from 192.168.1.1: icmp_seq=11 ttl=64 time=3.39 ms
64 bytes from 192.168.1.1: icmp_seq=12 ttl=64 time=3.18 ms
64 bytes from 192.168.1.1: icmp_seq=13 ttl=64 time=3.75 ms
64 bytes from 192.168.1.1: icmp_seq=14 ttl=64 time=2.96 ms
64 bytes from 192.168.1.1: icmp_seq=15 ttl=64 time=3.55 ms
^C
--- 192.168.1.1 ping statistics ---
15 packets transmitted, 15 received, 0% packet loss, time 20882ms
rtt min/avg/max/mdev = 2.586/3.679/5.020/0.581 ms
```[cite: 3]

=== ping ke 1.1.1.1 ===
vboxuser@ubuntu:~$ ping -c 5 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=249 time=71.5 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=249 time=25.5 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=249 time=24.2 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=249 time=25.2 ms
64 bytes from 1.1.1.1: icmp_seq=5 ttl=249 time=24.6 ms

--- 1.1.1.1 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4023ms
rtt min/avg/max/mdev = 24.154/34.180/71.526/18.678 ms
```[cite: 4]

=== ping ke domain public (google.com) ===
vboxuser@ubuntu:~$ ping -c 5 google.com
PING google.com (2404:6800:4003:c11::64) 56 data bytes

--- google.com ping statistics ---
5 packets transmitted, 0 received, 100% packet loss, time 4131ms


vboxuser@ubuntu:~$
```[cite: 5]

3. Jalankan dig example.com lalu dig MX pada domain sebuah perusahaan, untuk melihat server email yang dipakainya.

vboxuser@ubuntu:~$ dig umn.ac.id

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> umn.ac.id
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48852
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;umn.ac.id.                     IN      A

;; ANSWER SECTION:
umn.ac.id.              300     IN      A       104.20.2.152
umn.ac.id.              300     IN      A       104.20.1.152

;; Query time: 28 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Wed Dec 30 15:55:08 UTC 2026
;; MSG SIZE  rcvd: 70
```[cite: 6]

//berhasil diterjemahin ke ip, dengan ip 104.20.2.152


4. Jalankan curl -I https://example.com dan baca baris header yang muncul.

=== tes ke domain google ===
vboxuser@ubuntu:~$ curl -I https://google.com
HTTP/2 301
location: https://www.google.com/
content-type: text/html; charset=UTF-8
content-security-policy-report-only: object-src 'none';base-uri 'self';script-src 'nonce-OQPRjHO1G3w27vRsYg964w' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
date: Wed, 30 Dec 2026 16:01:49 GMT
expires: Fri, 29 Jan 2027 16:01:49 GMT
cache-control: public, max-age=2592000
server: gws
content-length: 220
x-xss-protection: 0
x-frame-options: SAMEORIGIN
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```[cite: 7]

```text


=== tes ke domain umn ===
vboxuser@ubuntu:~$ curl -I https://umn.ac.id
HTTP/2 301
date: Wed, 30 Dec 2026 16:02:12 GMT
content-type: text/html
location: https://www.umn.ac.id/
server: cloudflare
x-content-type-options: nosniff
cf-cache-status: DYNAMIC
cf-ray: a722447c0fcffdf2-SIN
```[cite: 8]


//kedua nya menghasilkan code 301 yg artinya moved permantly, jadi pengetesan di arahkan ke domain yg di sarankan. keduanya langsung merespon


5. Jalankan ss -tuln di laptop sendiri dan catat tiap port yang berstatus listening beserta alasannya.

vboxuser@ubuntu:~$ ss -tuln
Netid   State    Recv-Q   Send-Q     Local Address:Port      Peer Address:Port   Process
udp     UNCONN   0        0             127.0.0.54:53             0.0.0.0:*
udp     UNCONN   0        0          127.0.0.53%lo:53             0.0.0.0:*
udp     UNCONN   0        0         172.18.255.255:137            0.0.0.0:*
udp     UNCONN   0        0             172.18.0.1:137            0.0.0.0:*
udp     UNCONN   0        0         172.17.255.255:137            0.0.0.0:*
udp     UNCONN   0        0             172.17.0.1:137            0.0.0.0:*
udp     UNCONN   0        0          192.168.1.255:137            0.0.0.0:*
udp     UNCONN   0        0           192.168.1.11:137            0.0.0.0:*
udp     UNCONN   0        0                0.0.0.0:137            0.0.0.0:*
udp     UNCONN   0        0         172.18.255.255:138            0.0.0.0:*
udp     UNCONN   0        0             172.18.0.1:138            0.0.0.0:*
udp     UNCONN   0        0         172.17.255.255:138            0.0.0.0:*
udp     UNCONN   0        0             172.17.0.1:138            0.0.0.0:*
udp     UNCONN   0        0          192.168.1.255:138            0.0.0.0:*
udp     UNCONN   0        0           192.168.1.11:138            0.0.0.0:*
udp     UNCONN   0        0                0.0.0.0:138            0.0.0.0:*
udp     UNCONN   0        0                0.0.0.0:49414          0.0.0.0:*
udp     UNCONN   0        0                0.0.0.0:5353           0.0.0.0:*
udp     UNCONN   0        0                   [::]:48442             [::]:*
udp     UNCONN   0        0                   [::]:5353              [::]:*
tcp     LISTEN   0        4096       127.0.0.53%lo:53             0.0.0.0:*
tcp     LISTEN   0        4096             0.0.0.0:8000           0.0.0.0:*
tcp     LISTEN   0        4096           127.0.0.1:631            0.0.0.0:*
tcp     LISTEN   0        4096             0.0.0.0:9443           0.0.0.0:*
tcp     LISTEN   0        50               0.0.0.0:445            0.0.0.0:*
tcp     LISTEN   0        50               0.0.0.0:139            0.0.0.0:*
tcp     LISTEN   0        4096             0.0.0.0:22             0.0.0.0:*
tcp     LISTEN   0        4096          127.0.0.54:53             0.0.0.0:*
tcp     LISTEN   0        4096               [::1]:631               [::]:*
tcp     LISTEN   0        4096                [::]:8000              [::]:*
tcp     LISTEN   0        4096                [::]:9443              [::]:*
tcp     LISTEN   0        50                  [::]:445               [::]:*
tcp     LISTEN   0        50                  [::]:139               [::]:*
tcp     LISTEN   0        4096                [::]:22                [::]:*
vboxuser@ubuntu:~$
```[cite: 9, 10]



6. Buka panel router, lihat daftar perangkat yang tersambung, dan gambar peta jaringan rumah.

//maaf ka di wifi rumah saya gabisa buat ngecek username sama passwordnya, dan saya coba cari di internet yg biasa buat default pun gabisa ka. Jadi untuk sementara ga saya masukan dulu ya ka 😁
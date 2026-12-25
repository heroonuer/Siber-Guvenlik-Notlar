# Siber Güvenlik Notlarım

Bilgisayar mühendisliği öğrencisiyim ve siber güvenlik alanında ilerlemek için
öğrendiklerimi burada not alıyorum. Notları önce defterime elle yazıyorum,
sonra burada kendi cümlelerimle özetliyorum.



---

## 1. Ağ Temelleri

### 1.1 Ağın temeli
- [x] [Network nedir, nasıl çalışır](01-ag-temelleri/01-network-nedir.md)
- [x] [Bir bilgisayar diğeriyle nasıl haberleşir](01-ag-temelleri/01b-haberlesme.md)
- [x] [LAN, WAN, MAN farkları ve topolojiler](01-ag-temelleri/02-lan-wan-man-topolojiler.md)
- [x] Ağ cihazları konusu bitince tekrar edilecek ve özetleri çıkartılacak

### 1.2 Ağ cihazları
- [x] Hub
- [x] [Switch](01-ag-temelleri/03-switch.md)
  - [x] MAC tablosu, öğrenme, flooding, aging time
  - [x] Collision domain ve broadcast domain
  - [x] Unicast, broadcast, multicast
  - [x] Full-duplex, half-duplex, duplex mismatch
  - [x] Yönetilen ve yönetilmeyen switch
  - [x] Kablo bağlantısı: düz kablo, çapraz kablo, Auto-MDIX
  - [x] Kablolu bağlantı ile Wi-Fi farkı
- [x] [Lab 1: Switch ve MAC tablosu (Packet Tracer)](01-ag-temelleri/lab-01-switch-mac-tablosu.md)
- [x] [Lab 2: Hub ve switch karşılaştırması (Packet Tracer)](01-ag-temelleri/lab-02-hub-ve-switch.md)
- [x] [Router, routing table, default gateway](01-ag-temelleri/04-router.md)
- [x] [Lab 4: İki ağı router ile bağlamak (Packet Tracer)](01-ag-temelleri/lab-04-router.md)
- [x] [Modem ve access point](01-ag-temelleri/05-modem-ve-access-point.md)
- [x] [Firewall: paket filtreleme, stateful, NGFW](01-ag-temelleri/06-firewall.md)
- [x] [Sunucu ve istemci-sunucu modeli](01-ag-temelleri/07-sunucu.md)
- [x] [Ev ağımın şeması](01-ag-temelleri/08-ev-agi-semasi.md)

### 1.3 Modeller ve katmanlar
- [ ] OSI modelinin 7 katmanı ve encapsulation
- [ ] Layer 1 ve Layer 2
- [ ] MAC adresi ve Ethernet çerçevesi
- [x] ARP (temel düzeyde, Lab 1'de görüldü)
- [ ] TCP/IP modeli ve OSI ile farkı
- [ ] Layer 4 ve Layer 7

### 1.4 IP adresleme
- [ ] IP adresi nedir, IPv4 ve IPv6
- [ ] Özel ve genel IP adresleri
- [ ] Subnet mask ve CIDR
- [ ] Subnetting (elle soru çözme)
- [ ] NAT
- [ ] ICMP: ping ve traceroute
- [ ] DHCP (IP dağıtan sunucu)
- [ ] DHCP Discover ve DORA süreci

### 1.5 Switch: ikinci tur 🔁
- [ ] VLAN ve trunk (802.1Q)
- [ ] VLAN'lar arası yönlendirme
- [ ] STP (Spanning Tree Protocol)
- [ ] Layer 3 switch
- [ ] Hiyerarşik ağ tasarımı (core, distribution, access katmanları)
### 1.6 Taşıma katmanı
- [ ] Port nedir, neden bu kadar çok port var
- [ ] Bilinmesi gereken portlar (21, 22, 23, 25, 53, 80, 443, 445, 3389...)
- [ ] TCP ve UDP farkı
- [ ] TCP 3-way handshake

### 1.7 Uygulama katmanı
- [ ] DNS nedir, nasıl çalışır
- [ ] DNS kayıt türleri (A, AAAA, MX, CNAME)
- [ ] DNS adresi (DNS sunucusu) ve 53 numaralı port
- [ ] HTTP ve HTTPS
- [ ] TLS ve sertifikalar
- [ ] HTTP 80 ve HTTPS 443
- [ ] SSH, FTP, e-posta protokolleri (SMTP, POP3, IMAP)

### 1.8 Hepsini birleştir 🎯
- [ ] İnternet nasıl çalışır: "Tarayıcıya google.com yazınca neler olur?"

---

## 2. Bilgisayar ve İşletim Sistemi Temelleri
- [ ] İkilik/onaltılık sayı sistemleri, bit, byte
- [ ] CPU, register, bellek hiyerarşisi
- [ ] Process, thread, bellek yönetimi (stack, heap)
- [ ] Dosya sistemi, kullanıcılar, izinler
- [ ] Kernel ve user space
- [ ] Windows nasıl çalışır (registry, servisler, NTFS, kullanıcı yönetimi)
- [ ] Bir programın derlenip çalışması

## 3. Linux ve Komut Satırı
- [ ] Linux dosya sistemi yapısı
- [ ] Temel komutlar (ls, cd, grep, find, cat, chmod, chown)
- [ ] Pipe ve yönlendirme
- [ ] Process yönetimi (ps, top, kill)
- [ ] Paket yönetimi ve servisler (systemctl)
- [ ] Loglar (/var/log)
- [ ] OverTheWire – Bandit

## 4. Ağ Araçları
- [ ] Wireshark ile trafik analizi
- [ ] nmap (yalnızca kendi laboratuvarımda)
- [ ] netstat / ss, dig / nslookup, curl, traceroute

## 5. Programlama ve Betik Yazma
- [ ] Python temelleri
- [ ] Python ile basit bir port tarayıcı
- [ ] Bash betikleri
- [ ] C temelleri
- [ ] Temel HTML, JavaScript ve SQL

---

## 6. Güvenlik Temelleri
- [ ] CIA üçlüsü (gizlilik, bütünlük, erişilebilirlik)
- [ ] Kimlik doğrulama ve yetkilendirme
- [ ] Kriptografi temelleri: hash, simetrik ve asimetrik şifreleme
- [ ] OWASP Top 10

## 7. Blue Team ve Ağ Güvenliği
- [ ] Blue team için network: anormal trafik analizi
- [ ] IDS ve IPS
- [ ] Ağ segmentasyonu
- [ ] Loglar: firewall, DNS, web sunucusu
- [ ] SIEM nedir, ne işe yarar
- [ ] Port security 🔁
- [ ] Port mirroring (SPAN) 🔁
- [ ] DHCP snooping ve Dynamic ARP Inspection 🔁
- [ ] 802.1X
- [ ] Saldırıları tanımak: MAC flooding, ARP spoofing, MITM
- [ ] Kablosuz ağ güvenliği: WEP, WPA2, WPA3, evil twin
   ### Mail Güvenliği
- [ ] E-posta nasıl çalışır (SMTP, IMAP, POP3) — bkz. 1.7
- [ ] Phishing ve türleri (spear phishing, whaling, BEC)
- [ ] SPF, DKIM, DMARC
- [ ] E-posta başlıklarını (header) okuma
- [ ] Zararlı ekler ve bağlantılar
- [ ] E-posta spoofing ve savunması

## 8. Active Directory
- [ ] Domain, kullanıcı ve grup yapısı
- [ ] LDAP (389)
- [ ] Kerberos
- [ ] Active Directory ile DNS ilişkisi
- [ ] TryHackMe – Active Directory Basics

## 9. Uzmanlık Alanları
- [ ] Siber tehdit istihbaratı (CTI): IOC, MITRE ATT&CK
- [ ] Adli bilişim (forensics): disk, bellek ve ağ incelemesi
- [ ] Assembly (x86) temelleri
- [ ] PE (Portable Executable) dosya formatı
- [ ] Tersine mühendislik

---

## Pratik Platformları
- [ ] TryHackMe – Pre Security
- [ ] TryHackMe – Cyber Security 101
- [ ] Hack The Box
- [ ] CTF yarışmaları

## Kullandığım Kaynaklar
- Professor Messer – CompTIA Network+ (YouTube)
- Practical Networking (YouTube)
- Cisco Packet Tracer ve Cisco Networking Academy
- *Computer Networking: A Top-Down Approach* – Kurose & Ross
- *Code* – Charles Petzold
- *Operating Systems: Three Easy Pieces* (OSTEP)
- nand2tetris.org




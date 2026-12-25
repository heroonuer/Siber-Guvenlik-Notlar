# Ev Ağımın Şeması

Evimdeki gerçek ağı çıkardım. Bütün cihaz konularının (modem, router, switch,
access point) ve topoloji, DHCP, gateway kavramlarının tek bir yerde toplandığı
bir özet oldu.

![Ev ağı şeması](ev-agi-semasi.png)

## Ağ bilgileri
- Ağ: 192.168.1.0/24 (subnet mask 255.255.255.0)
- Gateway (modem): 192.168.1.1
- Bilgisayarım: 192.168.1.101 (Wi-Fi, DHCP vermiş)
- IP'leri bu bilgileri `ipconfig` komutuyla öğrendim.

## Cihazlar
**Kablolu (modemin switch kısmına bağlı):**
- Televizyon
- Digiturk
- Tivibu

**Kablosuz (Wi-Fi / AP kısmına bağlı):**
- 3 telefon
- 2 tablet
- 1 bilgisayar (192.168.1.101)

Toplam 9 cihaz, hepsi aynı ağda (tek broadcast domain).

## Çıkarımlar
- **Topoloji:** Yıldız. Her cihaz merkezi modeme bağlı. Modem bozulursa her şey
  kesilir, bir cihaz kopsa diğerleri çalışır.
- **Modem aslında tek cihaz değil:** modem + router + switch + AP + DHCP + NAT
  bir arada (ev ağ geçidi). TV'ler switch kısmına, telefonlar AP kısmına bağlı.
- **Tek ağ:** Hepsi 192.168.1.x aralığında, aynı broadcast domain'de.
- **/24 ağ:** Bu ağda teorik olarak 254 cihaz olabilir (subnetting konusu).
- **Gateway .1:** Dışarı çıkan her paket önce modeme (192.168.1.1) gider.
- **DHCP:** Cihazların IP'sini modem otomatik veriyor, sabit değil.
- Kameralar bu ağa dahil değil, başka evde ayrı bir sistem.

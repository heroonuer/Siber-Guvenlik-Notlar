# Lab 4: İki Ağı Router ile Bağlamak

## Amaç
<!-- Bu deneyde neyi görmek istedin? -->

## Topoloji

![Topoloji](lab04-topoloji.png)

| Cihaz | IP adresi | Subnet mask | Default gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |
| Router G0/0/0 | 192.168.1.1 | 255.255.255.0 | |
| Router G0/0/1 | 192.168.2.1 | 255.255.255.0 | |

1 adet PT8200 router, 2 adet 2960 switch, 4 PC. Bütün bağlantılar düz kablo
(farklı türden cihazlar).

## Router yapılandırması

```
enable
configure terminal
interface g0/0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface g0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
```

<!-- Komutlar ne işe yarıyor? Arayüzler neden başta kırmızıydı? -->

## Routing table

![Routing table](lab04-show-ip-route.png)

```
C    192.168.1.0/24 is directly connected, GigabitEthernet0/0/0
L    192.168.1.1/32 is directly connected, GigabitEthernet0/0/0
C    192.168.2.0/24 is directly connected, GigabitEthernet0/0/1
L    192.168.2.1/32 is directly connected, GigabitEthernet0/0/1
```

<!-- C ve L ne demek? Router bu ağları nereden öğrendi? -->

## Gateway'siz ping

![Gateway'siz ping](lab04-gatewaysiz.png)

<!-- Ne oldu? Paket neden PC0'dan hiç çıkmadı? -->

## Gateway'li ping

![Gateway'li ping](lab04-ilk-ping.png)

<!-- İlk paket neden kayboldu? -->
<!-- TTL neden 127? -->

## Router'da MAC değişimi

![Router'daki paket](lab04-router-pdu.png)

<!-- In Layers ve Out Layers'ta ne değişti, ne aynı kaldı? -->

## Karşılaştığım sorunlar

![Yanlış IP adresi](lab04-yanlis-ip.png)

<!-- 19.168.1.1 hatası: Nasıl fark ettim, ne sonuç doğururdu, nasıl düzelttim? -->
<!-- "oonfigure" yazım hatası ve "Translating end" mesajı -->

## Öğrendiklerim
<!-- 4-5 maddelik kısa özet -->

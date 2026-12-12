# Lab 1: Switch ve MAC Tablosu

## Amaç
<!-- Bu deneyde neyi görmek istedin? -->

## Topoloji

| Cihaz | IP adresi | Switch portu |
|---|---|---|
| PC0 | 192.168.1.10 | Fa0/1 |
| PC1 | 192.168.1.11 | Fa0/2 |
| PC2 | 192.168.1.12 | Fa0/3 |

1 adet 2960 switch, 3 PC, düz kablo (Copper Straight-Through).

## Bölüm 1: MAC tablosunun dolması

### Ping'den önce
Switch'te `show mac address-table` komutunu çalıştırdığımda tablo boştu.
<!-- Neden boştu? -->

### PC0'dan PC2'ye ping attıktan sonra

![MAC tablosu](lab01-mac-tablosu.png)

```
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0030.f2a8.cee6    DYNAMIC     Fa0/1
   1    0060.3eb1.81b4    DYNAMIC     Fa0/3
```

<!-- Tabloda kaç kayıt var? Hangisi hangi PC'ye ait? -->
<!-- PC1 neden tabloda yok? -->

### PC0'ın ARP tablosu

![ARP tablosu](lab01-arp-tablosu.png)

```
Internet Address      Physical Address      Type
192.168.1.12          0060.3eb1.81b4        dynamic
```

<!-- ARP tablosu ile MAC tablosu arasındaki fark ne? Aynı MAC adresi iki tabloda da var, neden? -->

### PC1'den PC0'a ping attıktan sonra
<!-- Tabloda kaç kayıt oldu? Neden? -->

## Bölüm 2: Simülasyon modunda paketleri izlemek

![Switch'te unicast çerçeve](lab01-simulasyon.png)

<!-- İlk giden paket ARP mi, ICMP mi? Neden? -->
<!-- Switch ARP sorgusunu kaç porta gönderdi? -->
<!-- PC1 ARP sorgusunu ne yaptı? -->
<!-- PC2'nin cevabı kaç porta gitti? Neden? -->

## Karşılaştığım sorunlar
<!-- Simülasyonda FFFF.FFFF.FFFF'i ilk seferde neden göremedim?
     (İpucu: ARP tablosu doluydu ve filtre ayarlı değildi) -->

## Öğrendiklerim
<!-- 3-4 maddelik kısa özet -->

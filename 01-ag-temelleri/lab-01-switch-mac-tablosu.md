# Lab 1: Switch ve MAC Tablosu

## Amaç
<!-- Bu deneyde neyi görmek istedin? -->

## Topoloji

| Cihaz | IP adresi | Switch portu | MAC adresi |
|---|---|---|---|
| PC0 | 192.168.1.10 | Fa0/1 | 00e0.b057.b0b3 |
| PC1 | 192.168.1.11 | Fa0/2 | |
| PC2 | 192.168.1.12 | Fa0/3 | 0003.e439.ab26 |

1 adet 2960 switch, 3 PC, düz kablo (Copper Straight-Through).

## Bölüm 1: MAC tablosunun dolması

Deneyden önce switch'in MAC tablosunu (`clear mac address-table dynamic`) ve
PC0'ın ARP tablosunu (`arp -d`) temizledim.

### PC0'dan PC2'ye ping attıktan sonra switch'in MAC tablosu

![MAC tablosu](lab01-mac-tablosu.png.png)

```
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0003.e439.ab26    DYNAMIC     Fa0/3
   1    00e0.b057.b0b3    DYNAMIC     Fa0/1
```

<!-- Tabloda kaç kayıt var? Hangisi hangi PC'ye ait? -->
<!-- PC1 neden tabloda yok? -->

### PC0'ın ARP tablosu

![ARP tablosu](lab01-arp-tablosu.png.png)

```
Internet Address      Physical Address      Type
192.168.1.12          0003.e439.ab26        dynamic
```

<!-- ARP tablosu ile MAC tablosu arasındaki fark ne?
     0003.e439.ab26 adresi iki tabloda da var, neden? -->

## Bölüm 2: Simülasyon modunda paketleri izlemek

Tabloları tekrar temizledim, simülasyonda yalnızca ARP ve ICMP filtresini
açtım ve PC0'dan PC2'ye ping attım.

### ARP sorgusu switch'te

![ARP broadcast switch'te](lab01-arp-broadcast.png.png)

*Çerçeve switch'e Fa0/1'den girdi, Fa0/2 ve Fa0/3'ten çıktı.
Hedef MAC adresi: FFFF.FFFF.FFFF*

<!-- İlk giden paket neden ARP? -->
<!-- Switch bu çerçeveyi neden iki porta birden gönderdi? -->

### ARP sorgusu PC1'de

![PC1 ARP sorgusunu aldı](lab01-pc1-atti.png.png)

<!-- PC1 bu sorguyu ne yaptı? Neden? -->
<!-- Bu durum PC1'in MAC tablosunda olmamasıyla nasıl ilgili? -->

### Sonrası
<!-- PC2 cevap verdi. Cevap switch'ten kaç porta gitti? Neden? -->

## Karşılaştığım sorunlar
<!-- Simülasyonu ilk denediğimde FFFF.FFFF.FFFF'i neden göremedim?
     (İpucu: ARP tablosu doluydu ve filtre ayarlı değildi) -->

## Öğrendiklerim
<!-- 3-4 maddelik kısa özet -->

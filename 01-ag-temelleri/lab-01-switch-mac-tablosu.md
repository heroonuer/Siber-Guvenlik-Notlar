# Lab 1: Switch ve MAC Tablosu

## Amaç
Bu deneyde switch'e gelen verinin hangi porta gidip hangi porta gitmeyeceğine
nasıl karar verildiğini ve switch'in MAC tablosunu nasıl doldurduğunu öğrenmek
istedim. Bunun için PC0'dan PC2'ye ping attım, switch'in MAC tablosuna ve PC0'ın
ARP tablosuna baktım. Sonra simülasyon modunda paketlerin hangi portlara
gittiğini adım adım izledim.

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

Tabloda 2 kayıt var: `00e0.b057.b0b3` Fa0/1'deki PC0'a, `0003.e439.ab26`
Fa0/3'teki PC2'ye ait.

PC1 tabloda yok. PC1, PC0'ın gönderdiği ARP sorgusunu aldı ama hiçbir çerçeve
göndermedi. Switch cihazları gelen çerçevelerin kaynak MAC adresinden öğrendiği
için PC1'i öğrenemedi. Bir cihazın tabloya girmesi için paket alması yetmez,
göndermesi gerekir.

### PC0'ın ARP tablosu

![ARP tablosu](lab01-arp-tablosu.png.png)

```
Internet Address      Physical Address      Type
192.168.1.12          0003.e439.ab26        dynamic
```

`0003.e439.ab26` adresi hem PC0'ın ARP tablosunda hem de switch'in MAC
tablosunda var, ama iki tablo farklı şeyleri eşliyor:

| Tablo | Nerede tutulur? | Neyi neyle eşler? | Örnek |
|---|---|---|---|
| ARP tablosu | PC0'da | IP adresi → MAC adresi | 192.168.1.12 → 0003.e439.ab26 |
| MAC tablosu | Switch'te | MAC adresi → Port | 0003.e439.ab26 → Fa0/3 |

PC0 bir paketi PC2'ye gönderirken önce ARP tablosundan PC2'nin MAC adresini
bulur ve çerçeveye hedef olarak yazar. Switch de MAC tablosundan bu adresin
hangi portta olduğunu bulur ve çerçeveyi o porta gönderir.

## Bölüm 2: Simülasyon modunda paketleri izlemek

Tabloları tekrar temizledim, simülasyonda yalnızca ARP ve ICMP filtresini
açtım ve PC0'dan PC2'ye ping attım.

### ARP sorgusu switch'te

![ARP broadcast switch'te](lab01-arp-broadcast.png.png)

*Çerçeve switch'e Fa0/1'den girdi, Fa0/2 ve Fa0/3'ten çıktı.
Hedef MAC adresi: FFFF.FFFF.FFFF*

İlk giden paket ping değil ARP oldu. Çünkü deneyden önce `arp -d` ile PC0'ın
ARP tablosunu temizlemiştim ve PC0, PC2'nin MAC adresini bilmiyordu. Çerçevenin
üzerine hedef MAC adresi yazamadığı için ping'i beklemeye aldı ve önce ARP ile
"192.168.1.12 kimin?" diye sordu.

Kime soracağını bilmediği için sorguyu broadcast olarak gönderdi. Hedef MAC
adresi FFFF.FFFF.FFFF olduğu için switch çerçeveyi geldiği port (Fa0/1) hariç
bütün portlara, yani Fa0/2 ve Fa0/3'e gönderdi.

Bu sırada switch, çerçevenin kaynak MAC adresinden PC0'ın Fa0/1'de olduğunu
da öğrendi.

### ARP sorgusu PC1'de

![PC1 ARP sorgusunu aldı](lab01-pc1-atti.png.png)

ARP sorgusu PC1'e de ulaştı. Çerçevenin hedef MAC adresi FFFF.FFFF.FFFF yani
broadcast olduğu için PC1 çerçeveyi Layer 2'de kabul etti ve içindeki ARP
sorgusunu okudu. Sorgu "192.168.1.12 kimin?" diye soruyordu. PC1'in IP adresi
192.168.1.11 olduğu için bu soru ona ait değildi. PC1 cevap vermedi ve paketi
attı.

Lab 2'deki SALDIRGAN ise unicast bir çerçeveyi, hedef MAC adresi kendisine ait
olmadığı için doğrudan Layer 2'de atmıştı. Fark şu: Broadcast herkes içindir,
bu yüzden PC1 onu Layer 2'de atmadı.

PC1 cevap vermediği, yani hiçbir çerçeve göndermediği için switch onun MAC
adresini öğrenemedi. MAC tablosunda olmamasının sebebi de buydu.

### Sonrası
PC2 sorguya "192.168.1.12 benim" diye cevap verdi. Bu cevap switch'ten sadece
tek porta, Fa0/1'e gitti. Çünkü:
1. Cevap unicast'ti. Hedef MAC adresi PC0'ın adresiydi (00e0.b057.b0b3). PC2,
   ARP sorgusunun içinde yazan PC0'ın MAC adresini öğrenmişti.
2. Switch, ARP sorgusunun kaynak MAC adresinden PC0'ın Fa0/1'de olduğunu
   öğrenmişti.

Switch bu cevabın kaynak MAC adresinden de PC2'nin Fa0/3'te olduğunu öğrendi.
Böylece tek bir ARP sorgusu ve cevabıyla MAC tablosundaki iki kayıt da oluştu.
ARP tamamlanınca bekleyen ping paketi yola çıktı ve switch onu doğrudan Fa0/3'e
gönderdi.

## Karşılaştığım sorunlar
Simülasyonu ilk denediğimde FFFF.FFFF.FFFF'i göremedim. Açtığım paket bir ping
paketiydi ve hedef MAC adresi PC2'nin adresiydi. Ayrıca ekranda üç PC'de birden
zarflar görünüyordu.

**Sebebi:**
- PC0'da `arp -d` çalıştırmamıştım. ARP tablosu dolu olduğu için PC0, PC2'nin
  MAC adresini zaten biliyordu ve ARP sorgusu göndermeden ping'i doğrudan
  gönderdi.
- Filtreyi ayarlamamıştım. Üç PC'deki zarflar, switch'in birkaç saniyede bir
  bütün portlarına gönderdiği kendi kontrol mesajlarıydı (STP).

**Çözüm:** Deneyden önce `arp -d` ve `clear mac address-table dynamic` ile
tabloları temizledim, filtrede yalnızca ARP ve ICMP'yi açtım.

## Öğrendiklerim
- PC1 switch'e hiçbir paket göndermediği için MAC tablosunda yoktu. Switch
  cihazları, gönderdikleri çerçevelerin kaynak MAC adresinden öğrenir.
- ARP tablosu IP adresini MAC adresiyle, switch'in MAC tablosu ise MAC adresini
  portla eşler.
- Hedefin MAC adresi bilinmiyorsa, ping gönderilmeden önce MAC adresini
  öğrenmek için ARP sorgusu gider.
- Unicast tek bir cihaza gider, broadcast ise gönderen hariç tüm cihazlara gider.

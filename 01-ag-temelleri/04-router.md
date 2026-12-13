# Lab 4: İki Ağı Router ile Bağlamak

## Amaç
Bu deneyde router'ın temel görevini, yani farklı ağlar arasında paket
taşımasını görmeye çalıştım. Bunun için 2 switch, 1 router ve 4 PC kullanarak
iki ayrı ağ kurdum ve bir ağdaki PC'den diğer ağdaki PC'ye paket göndermeye
çalıştım. Bu sırada default gateway'in neden gerekli olduğunu ve paket router'dan
geçerken MAC ve IP adreslerine ne olduğunu da inceledim.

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
interface g0/0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
```

| Komut | Ne yapar? | İstem |
|---|---|---|
| `enable` | Yönetici moduna geçer | `Router#` |
| `configure terminal` | Yapılandırma moduna geçer | `Router(config)#` |
| `interface g0/0/0` | G0/0/0 arayüzünün ayarlarına girer | `Router(config-if)#` |
| `ip address ...` | Arayüze IP adresi ve subnet mask verir | |
| `no shutdown` | Arayüzü açar | |
| `exit` | Bir üst moda çıkar | `Router(config)#` |
| `end` | Yapılandırma modundan tamamen çıkar | `Router#` |

**Arayüzler neden başta kırmızıydı?** Cisco router'larda arayüzler varsayılan
olarak kapalıdır (shutdown). `no shutdown` komutuyla açılmaları gerekir. Switch
portları ise kendiliğinden açılır.

**Arayüz adları modele göre değişir:** 1941 gibi modellerde `G0/0`, `G0/1`;
PT8200 gibi modellerde `G0/0/0`, `G0/0/1` şeklindedir. Yanlış adı yazarsam
komut hata verir.

## Routing table

![Routing table](lab04-show-ip-route.png)

```
C    192.168.1.0/24 is directly connected, GigabitEthernet0/0/0
L    192.168.1.1/32 is directly connected, GigabitEthernet0/0/0
C    192.168.2.0/24 is directly connected, GigabitEthernet0/0/1
L    192.168.2.1/32 is directly connected, GigabitEthernet0/0/1
```

- **C (Connected):** Doğrudan bağlı ağ. `192.168.1.0/24 → G0/0/0`, "192.168.1.0
  ağı G0/0/0 arayüzüme bağlı" demektir.
- **L (Local):** Router'ın kendi adresi. `192.168.1.1/32`, "192.168.1.1 benim
  adresim" demektir. /32 tek bir adresi gösterir.

Router'a hiçbir yol eklemedim. Arayüzlere IP adresi verip açtığımda router,
bu arayüzlerin hangi ağlara bağlı olduğunu kendiliğinden anladı ve tabloya
C olarak ekledi. Dinamik yönlendirmeyle öğrenilseydi satırların başında O (OSPF)
veya R (RIP) gibi harfler olurdu.

Çıktının üst kısmındaki "Gateway of last resort is not set" ifadesi, default
route ayarlanmadığını gösterir. Router tabloda olmayan bir ağa giden paketi atar.

## Gateway'siz ping

![Gateway'siz ping](lab04-gatewaysiz.png)

PC'lerin default gateway'i boşken PC0'dan PC2'ye (192.168.2.10) ping attım.
4 paketin 4'ü de kayboldu (%100 loss). Router hazırdı ve routing table doğruydu,
ama paket PC0'dan hiç çıkmadı.

PC0'ın düşünce sırası:
1. "192.168.2.10 benim ağımda mı?" → Hayır, ağ kısmı farklı (192.168.1 ≠ 192.168.2).
2. "O zaman paketi default gateway'e vermeliyim."
3. "Ama default gateway boş. Paketi kime vereceğimi bilmiyorum." → Paketi attı.

Router bu süreçte hiçbir şey görmedi, çünkü karar PC0'ın kendisinde verildi.
Default gateway yokken bilgisayar kendi ağındaki cihazlarla konuşabilir, ama
başka ağlarla konuşamaz.

## Gateway'li ping

![Gateway'li ping](lab04-ilk-ping.png)

Gateway'leri ekledikten sonra ping tekrar atıldığında 4 paketten 3'ü gitti,
ilki kayboldu (%25 loss).

**İlk paket neden kayboldu?** İlk paket router'a geldiğinde router, PC2'nin MAC
adresini bilmiyordu ve ARP ile sordu. Cisco router'lar ARP cevabını beklerken
elindeki paketi bekletmek yerine atar. ARP tamamlanınca router PC2'nin MAC
adresini öğrendi ve sonraki paketler sorunsuz gitti. Bilgisayarlar ise ARP
sırasında paketi bekletir, bu yüzden ilk paket PC0'da kaybolmadı.

**TTL neden 127?** Router her paketi geçirdiğinde TTL'yi 1 azaltır. Paketin bir
router'dan geçmesine bir hop denir. PC2'nin cevabı router'dan bir kez geçtiği
için TTL 128'den 127'ye düştü. Aynı ağdaki bir cihaza ping atıldığında TTL 128
görünür. TTL'ye bakarak paketin kaç router'dan geçtiği anlaşılabilir.

## Router'da MAC değişimi

![Router'daki paket](lab04-router-pdu.png)

Simülasyonda PC0'dan PC2'ye giden ping paketi router'a geldiğinde zarfa
tıkladım. In Layers router'a gelen paketi, Out Layers router'dan çıkan paketi
gösteriyor:

| | In Layers (gelen) | Out Layers (çıkan) |
|---|---|---|
| Kaynak MAC | 0001.647B.4634 (PC0) | 0001.C963.6202 (Router G0/0/1) |
| Hedef MAC | 0001.C963.6201 (Router G0/0/0) | 0001.4277.6021 (PC2) |
| Kaynak IP | 192.168.1.10 | 192.168.1.10 |
| Hedef IP | 192.168.2.10 | 192.168.2.10 |
| Port | G0/0/0'dan girdi | G0/0/1'den çıktı |

**Router'dan geçerken MAC adresleri değişti, IP adresleri aynı kaldı.**
MAC adresi bir sonraki durağı, IP adresi son hedefi gösterir.

Router'ın iki arayüzünün MAC adresleri (6201 ve 6202) sadece son rakamda
farklı, çünkü ikisi aynı router'a ait. Paket G0/0/0'dan girdi, routing table'daki
"192.168.2.0/24 → G0/0/1" kaydına göre G0/0/1'den çıktı.

## Karşılaştığım sorunlar

### Sorun 1: Router'a yanlış IP adresi yazmak

![Yanlış IP adresi](lab04-yanlis-ip.png)

Router'ın G0/0/0 arayüzüne IP adresi verirken 192.168.1.1 yerine yanlışlıkla
19.168.1.1 yazdım. Hatayı `show ip route` çıktısında, tabloda 192.168.1.0
yerine 19.168.1.0 ağını görünce fark ettim.

**Düzeltmeseydim ne olurdu?** PC0'ın default gateway'i 192.168.1.1. PC0 başka
bir ağa paket gönderirken ARP ile "192.168.1.1 kimin?" diye sorardı. Router'ın
adresi 19.168.1.1 olduğu için bu soruya kimse cevap vermez, ARP zaman aşımına
uğrar ve PC0 paketi atardı. Sol taraftaki ağ başka hiçbir ağa ulaşamazdı.

**Çözüm:** Arayüze doğru adresi yeniden verdim. Yeni adres eskisinin üzerine
yazıldı:

    configure terminal
    interface g0/0/0
    ip address 192.168.1.1 255.255.255.0
    end

Tek bir rakamlık hata bütün ağı bozabiliyor. `show ip route` bu tür hataları
bulmak için kullanılır.

### Sorun 2: Yazım hatası ve "Translating end" mesajı

`configure terminal` yerine yanlışlıkla `oonfigure terminal` yazdım:

    Router#oonfigure terminal
            ^
    % Invalid input detected at '^' marker.

`^` işareti hatanın komutun neresinde olduğunu gösterir. İlk komut çalışmadığı
için `Router#` modunda kaldım ve yapılandırma moduna (`Router(config)#`)
geçemedim. `interface` ve `ip address` komutları yalnızca yapılandırma modunda
çalıştığı için onlar da hata verdi.

Son olarak `Router#` modunda `end` yazdım. Bu modda `end` diye bir komut
olmadığı için router onu bağlanmak istediğim bir cihazın adı sandı ve DNS'te
aramaya başladı ("Translating end...domain server"). Birkaç saniye bekleyince
kendiliğinden bitti. Ctrl+Shift+6 ile de iptal edilebilir.

**Öğrendiğim:** Bir komut hata verirse devam etmeden önce isteme bakmalıyım.
Komutları Tab tuşuyla tamamlamak yazım hatalarını azaltır.

## Öğrendiklerim
- Router farklı ağları birbirine bağlar ve paketlerin bir ağdan diğerine
  gitmesini sağlar.
- Router'ın arayüzleri vardır ve her arayüz farklı bir ağa bağlıdır. Arayüz
  sayısı ve adları router'ın modeline göre değişir.
- Routing table, router'ın paketin hangi arayüzden çıkacağına karar vermek için
  baktığı tablodur. Arayüzlere IP verince bağlı ağlar tabloya kendiliğinden eklenir.
- Default gateway boşsa bilgisayar başka ağa giden paketi hiç göndermez, atar.
- İlk ping kayboldu, çünkü router ARP ile hedefin MAC adresini öğrenirken ilk
  paketi attı.
- Router'dan geçerken MAC adresleri değişir, IP adresleri değişmez.
- Router paketi her geçirdiğinde TTL 1 azalır. Windows'ta TTL'nin başlangıç
  değeri 128'dir.

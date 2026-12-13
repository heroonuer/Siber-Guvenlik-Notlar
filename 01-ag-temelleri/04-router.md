# Router

## Router nedir?
Router, farklı ağlar arasında paketleri gönderen ve farklı ağları birbirine
bağlayan cihazdır. OSI modelinin 3. katmanında (ağ katmanı) çalışır ve IP
adreslerine bakar. Bu katmanda veri birimine paket (packet) denir.

Switch'ten farkı: Switch sadece kendi ağındaki cihazlara ulaşabilir, router ise
farklı ağlara da ulaşabilir.

**Benzetme:** Switch, apartmanın içindeki kapıcı gibidir. Apartmandaki herkesi
adıyla (MAC adresi) tanır ama apartmanın dışına mektup taşımaz. Router ise
postane gibidir. Mektubu bir apartmandan başka bir apartmana taşır ve bunun için
kişinin adına değil adresine (IP adresi) bakar.

## Router'ın arayüzleri
Router'ın portlarına arayüz (interface) denir. Örneğin 1941 router'ın iki
arayüzü var: GigabitEthernet0/0 (G0/0) ve GigabitEthernet0/1 (G0/1). PT8200
gibi modellerde ise adlar G0/0/0, G0/0/1 şeklindedir. Arayüz sayısı modele göre
değişir ve modül eklenerek artırılabilir.

Router'ın her arayüzü farklı bir ağa bağlıdır ve o ağdan bir IP adresi alır.
Örneğin G0/0 192.168.1.0 ağına bağlıysa IP adresi 192.168.1.1 olabilir.
Switch portlarının IP adresi yoktur, router arayüzlerinin ise vardır. Router,
bağlı olduğu her ağın bir üyesi gibidir. Her arayüzün ayrıca kendi MAC adresi
de vardır.

Router broadcast'leri diğer ağa geçirmez. Bu yüzden router'ın her arayüzü ayrı
bir broadcast domain'dir.

| Cihaz | Katman | Neye bakar? | Collision domain'i böler mi? | Broadcast domain'i böler mi? |
|---|---|---|---|---|
| Hub | Layer 1 | Hiçbir şeye | Hayır | Hayır |
| Switch | Layer 2 | MAC adresi | Evet | Hayır |
| Router | Layer 3 | IP adresi | Evet | Evet |

## Hedef benim ağımda mı?
Bir bilgisayar her paketi göndermeden önce hedefin kendi ağında olup olmadığına
karar verir. Bu kararı switch ya da router değil, bilgisayarın kendisi verir.

IP adresinin iki kısmı vardır: ağ kısmı ve cihaz kısmı. Hangi kısmın ağ kısmı
olduğunu subnet mask belirler. 255.255.255.0, ilk üç sayının ağ kısmı olduğunu
gösterir.

    192.168.1 . 10
    └───┬───┘   └┬┘
      Ağ kısmı   Cihaz kısmı

Bilgisayar kendi ağ kısmıyla hedefin ağ kısmını karşılaştırır:
- **Aynı ağ:** Paketi doğrudan hedefe gönderir.
- **Farklı ağ:** Paketi default gateway'e (router'a) gönderir.

| Bilgisayar: 192.168.1.10, mask 255.255.255.0 | Sonuç |
|---|---|
| Hedef 192.168.1.50 | Aynı ağ → doğrudan |
| Hedef 192.168.3.10 | Farklı ağ → router'a |
| Hedef 10.0.0.5 | Farklı ağ → router'a |

Lab 2'de KURBAN-1S'in (192.168.2.10) 192.168.1.12'ye attığı ping, switch'e bile
ulaşmadan bilgisayarın üzerinde kaldı. Bilgisayar hedefin başka ağda olduğunu
anladı ama default gateway ayarlı olmadığı için paketi kime vereceğini bilemedi.

## Default gateway
Default gateway, bilgisayarın "Paket benim ağımda değil, kime göndermem lazım?"
sorusunun cevabıdır. Ayrı bir cihaz değildir, router'ın bilgisayarla aynı ağdaki
arayüzünün IP adresidir. Bilgisayarın kendi ağından dışarı çıkış kapısı gibi
düşünülebilir.

Evdeki bilgisayarda `ipconfig` yazınca görünen "Default Gateway: 192.168.1.1",
modemin (router'ın) adresidir.

**Boş bırakılırsa:** Bilgisayar kendi ağına bağlı cihazlarla konuşabilir, ama
kendi ağına bağlı olmayan cihazlarla konuşamaz.

**Gateway aynı ağda olmalıdır:** 192.168.1.10 adresli bir bilgisayarın
gateway'i 192.168.2.1 olamaz. Bilgisayar paketi gateway'e göndermek için önce
ARP ile onun MAC adresini sormalıdır. ARP bir broadcast olduğu için kendi ağının
dışına çıkamaz ve başka ağdaki gateway'e ulaşamaz.

## Routing table
Router'ın routing table'ı ağ adresini arayüzle eşler. Router, gelen paketin
hedef IP adresine bakar ve bu tabloya göre paketin hangi arayüzden çıkacağına
karar verir. Hedefin MAC adresini ise bu karardan sonra ARP ile öğrenir.

| Tablo | Kimde? | Neyi neyle eşler? |
|---|---|---|
| ARP tablosu | Bilgisayar ve router | IP adresi → MAC adresi |
| MAC tablosu | Switch | MAC adresi → Port |
| Routing table | Router | Ağ adresi → Arayüz |

**Tabloya kayıtlar üç yoldan girer:**
1. **Doğrudan bağlı ağlar (C):** Arayüze IP adresi verip açınca router o ağı
   kendiliğinden ekler.
2. **Statik yönlendirme (S):** Yönetici elle ekler.
3. **Dinamik yönlendirme:** Router'lar birbirleriyle konuşarak yolları öğrenir
   (OSPF, RIP gibi).

**Default route (0.0.0.0/0):** Tabloda başka bir eşleşme yoksa paket buraya
gönderilir. Bilgisayardaki default gateway'in router'daki karşılığı gibidir.
Evdeki router'da internete giden yol budur.

**Eşleşme yoksa:** Hedef ağ tabloda yoksa ve default route da yoksa router
paketi atar. Switch'in aksine flooding yapmaz.

Cisco router'da tabloyu görmek için: `show ip route`

## Paketin yolculuğu

**Örnek ağ:**
- PC-A: 192.168.1.10, MAC: A, default gateway: 192.168.1.1
- Router: G0/0 = 192.168.1.1 (MAC: R1), G0/1 = 192.168.2.1 (MAC: R2)
- PC-B: 192.168.2.10, MAC: B, default gateway: 192.168.2.1

**PC-A, PC-B'ye ping atıyor:**
1. PC-A hedefin başka ağda olduğunu anlar (192.168.1 ≠ 192.168.2). Paketi
   default gateway'e vermesi gerekir.
2. PC-A, ARP ile router'ın MAC adresini sorar: "192.168.1.1 kimin?"
3. Router (G0/0) cevap verir: "MAC adresim R1."
4. PC-A ping paketini router'a gönderir.
5. Router, MAC başlığını çıkarır, hedef IP'ye bakar, routing table'da
   "192.168.2.0/24 → G0/1" kaydını bulur, TTL'yi 1 azaltır.
6. Router, ARP ile PC-B'nin MAC adresini sorar: "192.168.2.10 kimin?"
7. PC-B cevap verir: "MAC adresim B."
8. Router yeni bir MAC başlığı ekleyip paketi G0/1'den PC-B'ye gönderir.
9. PC-B ping'i alır, cevabı kendi default gateway'i üzerinden aynı yoldan
   geri gönderir.

**PC-A, ARP ile neden PC-B'yi değil router'ı sorar?** Çünkü ikisi aynı ağda
değil. ARP bir broadcast'tir ve router broadcast'i diğer ağa geçirmez. PC-A
"192.168.2.10 kimin?" diye sorsaydı PC-B soruyu hiç duymazdı.

**4. ve 8. adımlardaki çerçeveler:**

| Alan | 4. adım (PC-A → Router) | 8. adım (Router → PC-B) |
|---|---|---|
| Kaynak MAC | A | **R2** ← değişti |
| Hedef MAC | R1 | **B** ← değişti |
| Kaynak IP | 192.168.1.10 | 192.168.1.10 ← aynı |
| Hedef IP | 192.168.2.10 | 192.168.2.10 ← aynı |

**Özet:** MAC adresleri her durakta değişir, IP adresleri değişmez.
- **MAC adresi:** "Bir sonraki durak neresi?" Hedef MAC, paketin teslim
  edileceği arayüzün MAC adresidir.
- **IP adresi:** "Son hedef neresi?" Yol boyunca aynı kalır.

Lab 4'te bunu Packet Tracer'da gördüm. Router'a gelen paketle router'dan çıkan
pakette MAC adresleri farklı, IP adresleri aynıydı:

![Router'daki paket](lab04-router-pdu.png)

**İkinci ping'de:** ARP tabloları dolu olduğu için 2, 3, 6 ve 7. adımlar
atlanır.

**İlk ping neden "Request timed out" verebilir?** Router, 6. adımda ARP
cevabını beklerken ilk paketi bekletmek yerine genelde atar. ARP tamamlanınca
sonraki paketler sorunsuz gider.

## Güvenlik açısından
Ağlar arasındaki bütün trafik router'dan geçer. Bu yüzden router hem trafiği
denetlemek için iyi bir yer, hem de değerli bir hedeftir. Router'ı ele geçiren
saldırgan ağın bütün trafiğini görebilir ve yönlendirebilir.

**Savunma araçları:**
- **ACL (Access Control List):** Router'a "Şu IP'den şu porta gelen trafiğe
  izin verme" gibi kurallar yazılabilir. Firewall'ın en basit hâlidir.
- **NAT:** Evdeki router, iç ağdaki cihazları tek bir genel IP'nin arkasına
  saklar. Dışarıdan iç ağdaki bir cihaza doğrudan ulaşılamaz.

**Router'ın kendisini korumak:** Varsayılan şifreler, güncellenmemiş yazılım
ve internete açık yönetim arayüzü klasik zafiyetlerdir.

**Gateway'e yönelik saldırılar:**
- **ARP spoofing:** Saldırgan "192.168.1.1 benim" diye sahte ARP cevapları
  gönderir. Kurbanlar dış dünyaya giden bütün trafiklerini gerçek router yerine
  saldırgana gönderir. Saldırgan trafiği okur, değiştirir ve fark edilmemek
  için gerçek router'a iletir (MITM). Dış dünyaya giden her şey gateway'den
  geçtiği için saldırganlar özellikle gateway'i taklit eder.
- **Sahte DHCP sunucusu:** Saldırgan cihazlara default gateway olarak kendi
  adresini verir. Sonuç yine aynıdır: Trafik saldırgandan geçer.

## İlgili lablar
- [Lab 4: İki ağı router ile bağlamak](lab-04-router.md)

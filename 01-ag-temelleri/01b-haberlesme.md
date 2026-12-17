# Bir Bilgisayar Diğeriyle Nasıl Haberleşir?

Bu konu bir toparlama: MAC, IP, ARP, switch, router hepsi burada birleşiyor.

## Haberleşmek için 3 şey gerekir
- **Ortak dil:** aynı kuralları kullanmalılar → protokol
- **Adres:** kime göndereceğini bilmeli → MAC ve IP
- **Yol:** veri fiziksel olarak ulaşmalı → switch, router, kablo

## Neden iki adres var?
| | IP adresi | MAC adresi |
|---|---|---|
| Soru | Son hedef neresi? | Bir sonraki durak neresi? |
| Değişir mi? | Yol boyunca aynı | Her durakta değişir |
| Benzetme | Mektubun üzerindeki adres | Mektubu elden kime verdiğin |
| Katman | Layer 3 | Layer 2 |

## İç içe zarf (encapsulation)
Mesaj iç içe zarflar gibi paketlenir:
- En içte veri (mesajın kendisi)
- Üstüne IP adresleri (son hedef)
- Onun üstüne MAC adresleri (sonraki durak)
Bu paketleme işine encapsulation denir. Hedef zarfları açıp (soyarak) veriye ulaşır.

## Senaryo 1: Aynı ağda iki bilgisayar
PC-A (192.168.1.10) → PC-B (192.168.1.20), aralarında switch.
1. PC-A: "192.168.1.20 benim ağımda mı?" → Evet.
2. "Doğrudan gönderebilirim ama MAC'ini bilmiyorum" → ARP: "192.168.1.20 kimin?"
3. PC-B cevap verir, MAC'ini söyler (BB).
4. PC-A zarfı hazırlar: hedef MAC = BB, hedef IP = 192.168.1.20.
5. Switch MAC tablosuna bakıp doğru porta iletir.
6. PC-B zarfları açar, veriye ulaşır.

Burada hedef MAC doğrudan PC-B'nindi, çünkü aynı ağdalar. Switch sadece MAC'e baktı.
Örnek: evde iki bilgisayar arası dosya kopyalama (internete çıkmaz).

## Senaryo 2: Farklı ağda iki bilgisayar
PC-A (192.168.1.10) → PC-C (192.168.2.10), aralarında router.
Router: G0/0 = 192.168.1.1 (R1), G0/1 = 192.168.2.1 (R2)

1. PC-A: "192.168.2.10 benim ağımda mı?" → Hayır → gateway'e vermeliyim.
2. ARP ile ROUTER'ın MAC'ini sorar ("192.168.1.1 kimin?"). PC-C'yi değil, çünkü
   MAC = sonraki durak ve ARP diğer ağa geçmez.
3. Router cevap verir (R1). PC-A zarfı hazırlar: hedef MAC = R1, hedef IP = 192.168.2.10.
4. Çerçeve router'a gider.
5. Router: MAC'i soyar → hedef IP'ye bakar → routing table'dan çıkış arayüzünü
   bulur (192.168.2.0 → G0/1).
6. Router, Ağ 2'de ARP yapar, PC-C'nin MAC'ini öğrenir (CC).
7. Router yeni zarf hazırlar ve gönderir.

### En önemli tablo
| | Router'a gelen | Router'dan çıkan |
|---|---|---|
| Hedef MAC | R1 | CC (değişti) |
| Kaynak MAC | AA | R2 (değişti) |
| Hedef IP | 192.168.2.10 | 192.168.2.10 (aynı) |
| Kaynak IP | 192.168.1.10 | 192.168.1.10 (aynı) |

**MAC her durakta değişir, IP yol boyunca aynı kalır.** Konunun özü bu.

## İnternet üzerinden
Senaryo 2'nin büyük hâli. Aynı mantık ama:
- Tek router değil, onlarca router (hop). Her hop'ta MAC değişir, TTL 1 azalır.
- DNS eklenir: önce "google.com'un IP'si ne?" diye sorulur.
- NAT eklenir: router dışarı çıkarken özel IP'yi genel IP ile değiştirir (IP'nin
  değiştiği tek yer).

## Her kavramın rolü
| Kavram | Rolü |
|---|---|
| IP | Son hedef, değişmez |
| MAC | Sonraki durak, her router'da değişir |
| ARP | IP'den MAC bulur |
| Switch | Çerçeveyi MAC'e göre porta iletir |
| Router | Paketi IP'ye göre ağdan ağa taşır, MAC'i yeniler |
| Gateway | Kendi ağının çıkış kapısı |
| Encapsulation | Veriyi katman katman adreslerle sarar |
| Paket anahtarlama | Veri paketlere bölünüp ayrı ayrı gider |

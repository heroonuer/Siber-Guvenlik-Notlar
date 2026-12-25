# Modeller ve Katmanlar (OSI, Encapsulation, TCP/IP)

## Neden katman?
Ağ iletişimi çok karmaşık, tek parça düşünülemez. İşi katmanlara böleriz, her
katmanın tek görevi vardır ve sadece alt/üst katmanla konuşur.
Faydaları: modülerlik (bir katman değişince diğerleri etkilenmez), standart
(farklı üreticiler uyumlu çalışır), kolay arıza bulma (sorun hangi katmanda?).

## OSI nedir?
OSI bir cihaz veya yazılım DEĞİLDİR. Teorik bir referans modelidir, yani ağı
anlamak ve konuşmak için kullanılan bir harita. Gerçek olan katmanların içindeki
cihazlar ve protokoller; OSI onları düzenler.

## OSI'nin 7 katmanı (yukarıdan aşağı)
| Katman | Görev | Örnek | Veri birimi |
|---|---|---|---|
| 7 Application | Uygulamaların ağla buluşması | HTTP, DNS | Data |
| 6 Presentation | Biçim, şifreleme, sıkıştırma | TLS, JPEG, Unicode | Data |
| 5 Session | Oturum kur/yönet/kapat | RPC, NetBIOS | Data |
| 4 Transport | Uçtan uca iletim, portlar | TCP, UDP | Segment |
| 3 Network | Mantıksal adres, yönlendirme | IP, router | Paket |
| 2 Data Link | Fiziksel adres, çerçeve | MAC, switch | Çerçeve (Frame) |
| 1 Physical | Bitlerin fiziksel iletimi | kablo, Wi-Fi, hub | Bit |

Ezber: "Please Do Not Throw Sausage Pizza Away" (1→7).

### Cihaz-katman eşleştirmesi
- Hub → L1
- Switch → L2 (MAC'e bakar)
- Router → L3 (IP'ye bakar)

### L5 ve L6 bulanıktır
Protokoller bu ikisine net oturmaz, TCP/IP modeli bunları Application'da birleştirir.

## Encapsulation (kapsülleme)
Veri L7'den L1'e inerken her katman kendi başlığını (header) ekler. Veri kat kat
sarılır. Karşı tarafta tersi olur (decapsulation): her katman kendi başlığını
soyar.

| Katman | Eklenen | Veri birimi | İçinde |
|---|---|---|---|
| L7-5 | — | Data | mesaj |
| L4 | TCP/UDP başlığı | Segment | port numaraları |
| L3 | IP başlığı | Paket | IP adresleri |
| L2 | MAC başlığı + FCS | Çerçeve | MAC adresleri, hata kontrol |
| L1 | — | Bit | sinyal |

PDU sırası: Data → Segment → Paket → Çerçeve → Bit.

### İki zarf mantığı (MAC değişir, IP değişmez)
Paketi iki iç içe zarf gibi düşün:
- İç zarf = IP başlığı → son hedefi gösterir, hiç değişmez (uçtan uca anlamlı)
- Dış zarf = MAC başlığı → sonraki durağı gösterir, her router'da değişir (yerel anlamlı)

Router'ın işlemi:
1. Gelen çerçevenin L2 başlığını (MAC) soyar (de-encapsulation)
2. L3'teki (IP) hedefe bakar, ona dokunmaz
3. Routing table'dan çıkış arayüzünü bulur, TTL'yi 1 azaltır
4. Yeni bir L2 başlığı (yeni MAC'ler) ekler (re-encapsulation) ve gönderir

Sonuç: MAC her hop'ta yenilenir (yerel anlamlı), IP korunur (uçtan uca anlamlı,
sadece TTL azalır).

## TCP/IP Modeli
OSI'nin pratik ve sadeleştirilmiş hâli. İnternet gerçekte bunun üzerinde çalışır.
TCP/IP önce geldi (1970'ler, ARPANET), OSI sonra (teorik standart).

| OSI | TCP/IP | Protokoller |
|---|---|---|
| 7+6+5 | Application | HTTP, DNS, DHCP, SMTP, SSH, TLS |
| 4 | Transport | TCP, UDP |
| 3 | Internet | IP, ICMP, ARP |
| 2+1 | Network Access | Ethernet, Wi-Fi, MAC |

- TCP/IP, OSI'nin üst 3'ünü (Application) ve alt 2'sini (Network Access) birleştirir.
- Adı en önemli iki protokolünden gelir: TCP ve IP.
- Bazı kaynaklar Network Access'i ikiye bölüp 5 katman anlatır.

## OSI vs TCP/IP
| | OSI | TCP/IP |
|---|---|---|
| Katman | 7 | 4 (bazen 5) |
| Amaç | Teorik referans, öğretim | Pratik, gerçekte çalışan |
| Kullanım | "Layer 3" diye konuşmak | Gerçek protokoller |

Pratikte: TCP/IP ile çalışılır, OSI ile konuşulur. Siber güvenlikte saldırılar
katmana göre sınıflanır (L2: ARP spoofing, L3: IP spoofing, L4: SYN flood,
L7: SQL injection), bu yüzden OSI katmanları çok önemli.

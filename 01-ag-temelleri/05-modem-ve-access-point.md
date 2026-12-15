# Modem ve Access Point

## Modem nedir?
Modem, dijital veriyi hattın taşıyabileceği sinyale çeviren cihazdır. Adı
modülasyon (dijital veriyi sinyale çevirmek) ve demodülasyon (sinyali tekrar
dijital veriye çevirmek) kelimelerinden gelir. OSI modelinin 1. katmanında
(fiziksel katman) çalışır, adreslerle değil sinyallerle uğraşır.

Fiberde bu cihaza ONT denir, çünkü ışık ile elektrik sinyali arasında çeviri
yapar.

## Modem türleri
Hangi modemi kullandığın eve gelen hattın türüne bağlıdır.

| Bağlantı türü | Eve gelen hat | Taşınan sinyal | Cihazın adı |
|---|---|---|---|
| ADSL / VDSL | Telefon hattı (bakır) | Elektrik | DSL modem |
| Fiber (FTTH) | Fiber optik kablo | Işık | ONT |
| Kablo internet | TV kablosu (koaksiyel) | Elektrik | Kablo modem |
| Mobil | Hava | Radyo dalgası | 4G/5G modem |

Fiberde "modülasyon" yerine ışık ile elektrik sinyali arasında çeviri yapıldığı
için cihaza ONT (Optical Network Terminal) denir. İşlevi aynıdır.

## Evdeki "modem" aslında ne?
Evdeki kutuya "modem" denir ama içinde birçok cihaz bir arada bulunur. Doğru
adı ev ağ geçididir (home gateway). İçinde şunlar vardır:

| Parça | Ne yapar? | Katman |
|---|---|---|
| Modem | Sinyali çevirir | L1 |
| Router | Ev ağını internete bağlar | L3 |
| Switch | Arkadaki LAN portlarını sağlar | L2 |
| Access point | Wi-Fi'ı sağlar | L2 |
| DHCP sunucusu | Cihazlara IP adresi dağıtır | |
| NAT | Bütün evi tek bir genel IP'nin arkasına saklar | |
| Basit firewall | Dışarıdan gelen istenmeyen trafiği engeller | |

Kurumsal ağlarda bu parçaların her biri ayrı bir cihazdır. Evde maliyet ve
kolaylık için hepsi tek kutuda toplanır.

## Bridge mode
Bridge mode, evdeki kutunun router özelliklerini kapatıp sadece modem olarak
kullanmaktır. Kutu sadece sinyali çevirir; IP dağıtmaz, NAT yapmaz, Wi-Fi
yayını yapmaz. Bu işleri arkasındaki başka bir router üstlenir.

Neden yapılır:
- Daha güçlü, daha fazla özelliği olan kendi router'ını kullanmak için
- İki router üst üste çalışınca oluşan çift NAT sorununu önlemek için

## Access point nedir?
Access point (AP, erişim noktası), kablosuz cihazları kablolu ağa bağlayan
cihazdır. Wi-Fi ile kablolu ağ arasında köprü görevi görür. Layer 2'de çalışır,
switch gibi MAC adresleriyle ilgilenir.

Switch ile farkı: Switch'te her portun kendi hattı vardır, bu yüzden full-duplex
çalışır ve çarpışma olmaz. Access point'te ise bütün cihazlar aynı havayı
paylaşır. Bu yüzden half-duplex çalışır, cihazlar sırayla konuşmak zorundadır
ve cihaz sayısı arttıkça herkes yavaşlar.

| | Switch | Access point |
|---|---|---|
| Bağlantı | Kablo | Hava |
| Ortam | Her port ayrı hat | Ortak hava |
| Duplex | Full-duplex | Half-duplex |
| Çarpışma | Yok | CSMA/CA ile önlenir |

## SSID ve BSSID
- **SSID:** Wi-Fi ağının adı. Telefondaki Wi-Fi listesinde görünen isim (ör. EvAgim).
- **BSSID:** O ağı yayınlayan access point'in Wi-Fi arayüzünün MAC adresi.

Bir binada aynı SSID'yi yayınlayan onlarca AP olabilir. Kullanıcı tek bir ağ
görür, ama her AP'nin BSSID'si farklıdır. Cihazın hangi AP'ye bağlı olduğu
BSSID'den anlaşılır.

## Bir cihaz Wi-Fi'a nasıl bağlanır?
1. **Beacon:** AP saniyede ~10 kez "Ben buradayım, ağımın adı şu" diye yayın
   yapar. Telefonun Wi-Fi listesi bu yayınlardan oluşur.
2. **Kimlik doğrulama (authentication):** Cihaz şifreyi bildiğini kanıtlar.
3. **İlişkilendirme (association):** AP, cihazı bağlı cihazlar listesine ekler.
4. **DHCP:** Cihaz ağdaki DHCP sunucusundan IP adresi alır. Bu işi AP yapmaz,
   evde kutunun router kısmı yapar.

## Frekans bantları

| Bant | Menzil | Hız | Kalabalık |
|---|---|---|---|
| 2.4 GHz | En uzun | En yavaş | En kalabalık (mikrodalga, Bluetooth, komşular) |
| 5 GHz | Orta | Hızlı | Daha az kalabalık |
| 6 GHz | En kısa | En hızlı | Neredeyse boş (en yeni) |

Kural: Frekans yükseldikçe hız artar, menzil kısalır ve duvarları geçme gücü
azalır. Modeme yakınsan 5/6 GHz, uzak bir odadaysan 2.4 GHz daha iyi çalışır.
Evdeki modemler genelde iki bandı aynı anda yayınlar (EvAgim ve EvAgim_5G gibi).

## Kanallar
Her bant kanallara bölünür. Kanalları bir otoyolun şeritleri gibi düşün.

2.4 GHz'te kanallar birbirinin üstüne taşar. Birbirine karışmayan sadece 3 kanal
vardır: 1, 6 ve 11. 5 GHz'te ise karışmayan çok daha fazla kanal vardır.

Komşunun Wi-Fi'ı seninle aynı (ya da çakışan) kanaldaysa aynı havayı
paylaşırsınız. CSMA/CA yüzünden sırayla konuşmak zorunda kalır, ikiniz de
yavaşlarsınız. Apartmanlarda 2.4 GHz'in yavaş olmasının en büyük sebebi budur.

## CSMA/CA
CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance), Wi-Fi'da
cihazların aynı havayı sırayla kullanmasını sağlayan yöntemdir.

- **Carrier Sense:** Göndermeden önce dinle, hava boş mu?
- **Multiple Access:** Birden fazla cihaz aynı havayı paylaşır.
- **Collision Avoidance:** Çarpışmayı olmadan önce engellemeye çalış.

**Adımlar:**
1. Dinle: Hava boş mu?
2. Doluysa bekle.
3. Boşsa rastgele kısa bir süre daha bekle. (Bekleyen birden fazla cihaz aynı
   anda göndermesin diye.)
4. Gönder.
5. Onay (ACK) bekle. Onay gelmezse çarpışma olduğunu varsayıp tekrar gönder.

**Wi-Fi neden çarpışmayı algılayamaz?** Bir cihaz yayın yaparken kendi güçlü
sinyali, uzaktan gelen zayıf sinyalleri bastırır (bağırırken fısıltı duyamamak
gibi). Çarpışmayı algılayamadığı için önlemeye çalışır.

**CSMA/CD ile farkı:** Eski kablolu ağlarda (hub) CSMA/CD kullanılırdı:
çarpışmayı algıla, dur, tekrar dene. Wi-Fi'da ise çarpışma önlenmeye çalışılır
ve onay (ACK) mesajı vardır. Bu bekleme süreleri Wi-Fi'ı yavaşlatır.

## Wi-Fi standartları
Standartların teknik adları IEEE 802.11 ile başlar. Akılda kalsın diye numaralı
isimler de verilmiştir.

| Ad | Teknik adı | Çıkış | Bantlar | Öne çıkan |
|---|---|---|---|---|
| Wi-Fi 4 | 802.11n | 2009 | 2.4 / 5 GHz | Çoklu anten (MIMO) |
| Wi-Fi 5 | 802.11ac | 2013 | 5 GHz | Gigabit hızlar |
| Wi-Fi 6 | 802.11ax | 2019 | 2.4 / 5 GHz | Kalabalıkta verim |
| Wi-Fi 6E | 802.11ax | 2020 | + 6 GHz | 6 GHz bandını ekledi |
| Wi-Fi 7 | 802.11be | 2024 | 2.4 / 5 / 6 GHz | Aynı anda çoklu bant |

Kutunun üzerindeki hızlar teoriktir. Gerçek hız mesafeye, duvarlara, cihaz
sayısına ve komşulara göre düşer. İki taraf en düşük ortak standartta anlaşır.

## Wi-Fi'ı genişletmek

| | Repeater (extender) | Mesh |
|---|---|---|
| Nasıl? | Ana AP'nin sinyalini alıp tekrar yayınlar | Birden fazla cihaz tek ağ oluşturur |
| Hız | Genelde yarıya düşer | Çok daha iyi |
| Ağ adı | Ayrı SSID (EvAgim_EXT) | Tek SSID |
| Dolaşma | Geçişte kopabilir | Otomatik, kesintisiz |

En iyi çözüm, ek AP'leri kabloyla bağlamaktır.

## Kurumsal ağlarda access point
Evde AP modemin içinde yerleşiktir. Şirkette tavanlarda onlarca ayrı AP vardır,
hepsi kabloyla switch'e bağlıdır.

| | Autonomous (bağımsız) AP | Lightweight (hafif) AP |
|---|---|---|
| Yönetim | Tek tek | Merkezi (WLC'den) |
| Uygun yer | Küçük ağlar | Büyük ağlar |

**WLC (Wireless LAN Controller):** Onlarca AP'yi tek yerden yönetir, kanalları
ayarlar, kesintisiz dolaşmayı sağlar, rogue AP tespit eder.

**PoE (Power over Ethernet):** Tavandaki AP'ler elektriği ağ kablosu üzerinden
switch'ten alır. IP kameralar ve IP telefonlar da genelde böyle çalışır.

## Güvenlik açısından
Kablolu ağı dinlemek için kabloya fiziksel ulaşmak gerekir. Wi-Fi sinyali ise
duvarların dışına, sokağa kadar taşar. Menzildeki herkes trafiği havadan
yakalayabilir. Bu yüzden şifreleme kritiktir.

**Şifreleme standartları (zayıftan güçlüye):**
- Açık ağ → trafik herkesçe okunabilir
- WEP → tamamen kırık, kullanılmamalı
- WPA → eski ve zayıf
- WPA2 → yaygın, güvenliği şifrenin gücüne bağlı
- WPA3 → en güncel ve en güçlü

**Kimlik doğrulama:**
- Personal (PSK): Herkes aynı şifreyi kullanır. Ev ve küçük işletmeler.
- Enterprise (802.1X): Herkes kendi kullanıcı adı/şifresiyle bağlanır,
  doğrulamayı RADIUS sunucusu yapar. Şirketler.

**Klasik saldırılar:**
| Saldırı | Ne yapar? |
|---|---|
| Rogue AP | Ağa izinsiz takılmış AP. Dışarıdan erişim kapısı açar. |
| Evil twin | Gerçek ağın adını taklit eden sahte AP. Trafik saldırgandan geçer (MITM). |
| Deauthentication | Sahte "bağlantını kes" mesajlarıyla cihazları ağdan düşürür. |
| Şifre kırma | WPA2 el sıkışmasını yakalayıp zayıf şifreleri deneme. |

**Basit savunmalar:** WPA3 kullanmak, uzun ve tahmin edilemez şifre, modem
yönetim şifresini değiştirmek, WPS'i kapatmak, misafir ağı açmak, halka açık
ağlarda VPN.

## Bilinmesi gereken IEEE standartları
- 802.3 → Ethernet (kablolu ağ)
- 802.11 → Wi-Fi (kablosuz ağ)
- 802.1Q → VLAN
- 802.1X → Ağa bağlanırken kimlik doğrulama

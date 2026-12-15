# Firewall (Güvenlik Duvarı)

## Firewall nedir?
<!-- Ne işe yarar, iç ağ ile internet arası bariyer, güvenlik görevlisi benzetmesi -->

## Firewall neye bakarak karar verir?
<!-- IP, port, protokol, uygulama/içerik (L3-L7) -->

## Firewall kuralları ve default deny
<!-- Kurallar yukarıdan aşağı, ilk eşleşen kazanır -->
<!-- Bir kuralın içinde bütün koşullar aynı anda (VE mantığı) -->
<!-- Default deny: açıkça izin verilmeyen her şey yasak (beyaz liste) -->
<!-- Engelleme kuralları en üste yazılır -->

## Firewall türleri

| Tür | Katman | Ne yapar |
|---|---|---|
| Paket filtreleme | | |
| Stateful | | |
| NGFW | | |

## Donanım vs yazılım (host) firewall
<!-- Donanım: bütün ağı, host: tek bilgisayarı -->
<!-- Katmanlı savunma (defense in depth) -->

## DMZ
<!-- İnternete açık sunucuları iç ağdan ayıran tampon bölge -->
<!-- En kritik kural: DMZ -> iç ağ engellidir -->
<!-- Üç bölge: internet, DMZ, iç ağ -->

## Blue team açısından
<!-- Firewall logları, port taraması tespiti, kural yönetimi -->

## Firewall'ın sınırları
<!-- Şifreli trafik, iç tehdit, phishing, izin verilen trafikteki tehdit -->

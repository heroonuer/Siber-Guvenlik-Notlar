# Firewall (Güvenlik Duvarı)

## Firewall nedir?
Firewall, ağ trafiğini önceden belirlenmiş kurallara göre denetleyen ve bu
kurallara göre trafiğe izin veren ya da engelleyen cihaz veya programdır.
Güvenilir bir ağ (iç ağ) ile güvenilmez bir ağ (internet) arasında bir bariyer
oluşturur. İç ağı dışarıdan gelen istenmeyen ve zararlı trafiğe karşı korur.

Bir binanın güvenlik görevlisi gibidir: Geçmek isteyen herkesi bir kural
listesine göre denetler, kimin geçeceğine nereden geldiğine ve nereye gittiğine
bakarak karar verir.

## Firewall neye bakarak karar verir?
Türüne göre şunlara bakabilir:

| Bilgi | Katman |
|---|---|
| Kaynak / hedef IP | L3 |
| Kaynak / hedef port | L4 |
| Protokol (TCP/UDP) | L4 |
| Uygulama / içerik | L7 |

Basit firewall'lar sadece IP, port ve protokole bakar. Gelişmiş olanlar L7'ye
(uygulama katmanı) kadar iner.

## Firewall kuralları ve default deny
Firewall bir kural listesi tutar. Her kuralın bir işlemi vardır: izin ver ya da
engelle.

**Bir kuralın içi:** Koşullara (kaynak IP, hedef IP, port, protokol) aynı anda
bakılır. Hepsi birden tutarsa kural eşleşir (VE mantığı).

**Kurallar listesi:** Firewall listeyi yukarıdan aşağı okur. Bir kural eşleşirse
o kuralın işlemini uygular ve durur. Eşleşmezse bir sonraki kurala geçer. İlk
eşleşen kural kazanır.

**Default deny:** Hiçbir kurala uymayan trafik otomatik engellenir. Yani "açıkça
izin verilmeyen her şey yasaktır" (beyaz liste mantığı). Tersi olan default allow
("açıkça yasaklanmayan her şeye izin ver") daha az güvenlidir.

**Engelleme/kara liste kuralları en üste yazılır.** Aksi hâlde alttaki izin ver
kuralları onları etkisiz bırakır ve güvenlik açığı oluşur.

## Firewall türleri

| Tür | Katman | Ne yapar |
|---|---|---|
| Paket filtreleme | L3-L4 | Her paketi tek tek, bağımsız inceler. Bağlantı takip etmez (stateless). Hızlı ama basit. Router ACL'si gibi. |
| Stateful | L3-L4 + durum | State tablosu tutar. İçeriden istek atılınca tabloya eklenir, cevap gelince tabloya bakılır. Eşleşme varsa izin, dışarıdan gelen tabloda olmayan istekler engellenir. |
| NGFW | L3-L7 | Uygulamayı tanır, içeriğe bakar. IPS/antivirüs içerir. Akıllı ama pahalı ve yavaş. |

Her nesil, bir öncekinin yeteneklerini de içerir.

## Donanım vs yazılım (host) firewall
- **Donanım firewall:** Ağın girişinde ayrı bir cihaz. Bütün ağı korur.
  (FortiGate, Palo Alto, ev modemindeki firewall)
- **Host firewall:** Bilgisayarın üzerinde çalışan yazılım. Sadece o bilgisayarı
  korur. (Windows Defender Firewall, Linux'ta iptables/ufw)

İkisi birlikte kullanılır: Ağ girişinde donanım, her bilgisayarda host firewall.
Biri aşılsa bile diğeri devrede kalır. Buna katmanlı savunma (defense in depth)
denir.

## DMZ
DMZ (Demilitarized Zone), internete açık olması gereken sunucuları (web, mail,
DNS) iç ağdan ayıran tampon bölgedir. Üç bölge olur: internet, DMZ, iç ağ.

| Kimden | Kime | İzin? |
|---|---|---|
| İnternet | DMZ | İzin |
| İnternet | İç ağ | Engel |
| DMZ | İç ağ | Engel (en kritik kural) |
| İç ağ | DMZ ve internet | İzin |

**En kritik kural: DMZ → iç ağ engellidir.** Böylece DMZ'deki bir sunucu
(örneğin web sunucusu) ele geçirilse bile saldırgan iç ağa sıçrayamaz, hasar
DMZ ile sınırlı kalır. Bu, ağ segmentasyonunun güvenlik uygulamasıdır.

Not: Ev modemlerindeki "DMZ" ayarı farklıdır ve tehlikelidir. Bir cihazı oraya
koymak onu firewall korumasından çıkarır, yani korur değil korumasız bırakır.

## Blue team açısından
Firewall logları bir SOC analisti için altın değerindedir. Hangi IP'den hangi
porta bağlantı denendi, hangisi engellendi, hepsi kayıt altındadır.
- **Port taraması tespiti:** Tek bir IP kısa sürede yüzlerce farklı porta
  bağlanmaya çalışıyorsa, bu bir tarama işaretidir.
- **Kural yönetimi:** Zamanla kurallar birikir ve çelişir. En az ayrıcalık
  (least privilege) ilkesine göre sadece gerekli olanlara izin verilmelidir.

## Firewall'ın sınırları
Firewall güçlüdür ama tek başına yetmez:
- **Phishing:** Çalışan sahte bir maile tıklayıp bağlantıyı kendisi başlatırsa,
  firewall bunu normal çıkış trafiği sanıp geçirir.
- **Şifreli trafik:** HTTPS şifreli olduğu için basit firewall içeriğini göremez.
- **İç tehdit:** Dış-iç sınırını korur, zaten içerideki bir saldırgana karşı
  sınırlı fayda sağlar.
- **İzin verilen porttaki tehdit:** 443 açıksa ve zararlı yazılım da 443'ten
  konuşuyorsa basit firewall geçirir (NGFW yakalayabilir).

Bu yüzden firewall; IDS/IPS, antivirüs, log analizi ve kullanıcı eğitimiyle
birlikte katmanlı savunmanın bir parçası olarak çalışır.

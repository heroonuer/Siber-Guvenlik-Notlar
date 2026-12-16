# LAN, WAN, MAN ve Topolojiler

## LAN, WAN, MAN
Bunlar ağın kapladığı alana göre isimleridir. Hepsi ağ, sadece ölçek farklı.

### LAN (Local Area Network) — Yerel Alan Ağı
Küçük bir alanı kapsar: ev, ofis, okul, tek bina. Ağı kuran kişi/kurum sahibidir
(evimdeki LAN'ın sahibi benim). Hızı yüksektir çünkü kendi kablon ve switch'in.
Packet Tracer'da kurduğum her şey birer LAN'dı.

### MAN (Metropolitan Area Network) — Şehir Ağı
Bir şehir büyüklüğündedir. Şehirdeki farklı binaları/kampüsleri birbirine
bağlar. Örnek: bir üniversitenin şehirdeki farklı kampüslerini bağlayan ağ.
Hızı ortadır.

### WAN (Wide Area Network) — Geniş Alan Ağı
En geniş olanı. Şehirler, ülkeler, kıtalar arası. Uzaktaki LAN'ları birbirine
bağlar. Sahibi genelde internet servis sağlayıcılardır (ISP), çünkü şehirler
arası kablo döşemek çok pahalı. En büyük örnek: internet.

| | LAN | MAN | WAN |
|---|---|---|---|
| Alan | Bina | Şehir | Ülke/dünya |
| Sahibi | Sen/kurum | Kurum/belediye | ISP |
| Hız | En yüksek | Orta | Değişken |
| Örnek | Ev ağı | Kampüs ağı | İnternet |

İnternet = en büyük WAN. Dünyadaki bütün LAN'ları birbirine bağlar.

### Bonus (kısa)
- **PAN:** Kişisel, çok küçük. Telefon-kulaklık arası Bluetooth.
- **WLAN:** Kablosuz LAN, yani Wi-Fi.
- **VPN:** İnternet üzerinden güvenli özel tünel (ileride).



## Topolojiler
Topoloji, bir ağdaki cihazların nasıl bağlandığını, yani ağın şeklini gösterir.
Aynı cihazları farklı şekillerde bağlayabiliriz, her şeklin avantajı ve
dezavantajı var.
- Fiziksel topoloji: kabloların gerçekte nasıl döşendiği.
- Mantıksal topoloji: verinin nasıl aktığı.

### Bus (bara)
Bütün cihazlar tek bir ana kabloya bağlıdır. Bir cihaz veri gönderince herkes
duyar, sadece hedef alır (hub mantığı). Kablonun uçlarında sinyalin geri
sekmesini önleyen sonlandırıcılar vardır.
- Avantaj: az kablo, ucuz, basit.
- Dezavantaj: ana kablo koparsa bütün ağ çöker, çarpışma olur, yavaşlar.
- Bugün kullanılmıyor (eski).

### Star (yıldız)
Bütün cihazlar merkezi bir switch'e bağlıdır. Her cihazın merkeze kendi ayrı
kablosu var. Packet Tracer'da kurduğum ağlar hep buydu.
- Avantaj: bir kablo koparsa sadece o cihaz etkilenir, arıza bulmak kolay,
  çarpışma yok.
- Dezavantaj: merkez (switch) bozulursa bütün ağ çöker.
- Bugün LAN'larda en yaygın topoloji.

### Ring (halka)
Cihazlar halka oluşturur, her cihaz iki komşusuna bağlıdır. Veri halka boyunca
sırayla dolaşır. Bazı sistemlerde "token" (jeton) dolaşır, sadece token'ı tutan
cihaz gönderebilir (çarpışma olmaz).
- Avantaj: düzenli çarpışma yönetimi.
- Dezavantaj: bir cihaz/kablo koparsa halka kırılır, ağ çöker.
- Son kullanıcı ağlarında kullanılmıyor, ama sağlayıcı omurgalarında çift halka
  olarak var.

### Mesh (örgü)
Cihazlar birbirine bağlanır. Tam mesh'te her cihaz diğer bütün cihazlara
doğrudan bağlıdır. Kablo sayısı = n(n-1)/2 (5 cihaz = 10 kablo).
- Avantaj: en dayanıklı, tek arıza noktası yok, bir yol koparsa başka yoldan gider.
- Dezavantaj: çok fazla kablo, pahalı, çok cihazda uygulanamaz.
- İnternetin omurgasında ve mesh Wi-Fi'da kullanılır.

### Tree (ağaç) / hiyerarşik
Yıldız topolojilerinin katmanlı birleşimi. Tepede ana switch, altında dağıtım
switch'leri, en altta cihazlar. Lab 3 ve Lab 4'te kurduğum yapı buydu.
- Avantaj: kolay büyür, yönetimi düzenli, büyük ağlar için ideal.
- Dezavantaj: üst katman çökerse altındaki her şey kopar.
- Kurumsal ağların standart yapısı (core, distribution, access katmanları).

### Karşılaştırma
| Topoloji | Tek arıza noktası | Kullanılır mı? |
|---|---|---|
| Bus | Ana kablo | Hayır (eski) |
| Star | Merkez switch | En yaygın (LAN) |
| Ring | Herhangi bir kopma | Nadiren (omurga) |
| Mesh | Yok (en dayanıklı) | İnternet omurgası |
| Tree | Üst katman | Kurumsal ağlar |

Gerçek ağlar genelde melez (hybrid) olur: omurga mesh, kat dağıtımı tree,
masa bağlantısı star bir arada kullanılır.

**Önemli ayrım:** Topoloji "bir LAN'ın içinde nasıl haberleşilir"i anlatır
(Layer 1-2). Başka bir ağa çıkış ise topoloji ne olursa olsun hep router/gateway
üzerindendir (Layer 3). Halka topolojisinde bile hedef başka ağdaysa paket önce
halka boyunca router'a ulaşır, router da diğer ağa gönderir.

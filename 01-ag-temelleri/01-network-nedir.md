# Network (Ağ) Nedir?

## Ağ nedir?
Ağ, veri paylaşmak için birbirine bağlanmış iki veya daha fazla cihazdır.
Tanımda üç şey var: en az iki cihaz, birbirine bağlı olmaları (kablo veya
kablosuz) ve bir amaç (veri paylaşmak). Tek bir cihaz ağ sayılmaz.

En küçük ağ, iki bilgisayarın tek bir kabloyla bağlanmasıdır.

## Ağlar ne işe yarar?
- Veri paylaşımı (dosya, mesaj, mail)
- Kaynak paylaşımı (ortak yazıcı, ortak sunucu)
- Hizmet paylaşımı (internet erişimi)

## Ağlar nasıl büyür?
Hepsi aynı mantık, sadece ölçek büyüyor:
2 cihaz → bir switch'e bağlı ev ağı → bina → şehir → internet.

İnternet = ağların ağı. Yani birbirine router'larla bağlanmış milyonlarca ağ.
Google'a giden paket onlarca router'dan geçiyor, işte o router'lar bu ağları
birbirine bağlıyor.

## Protokol
Cihazların haberleşebilmesi için ortak kuralları, yani ortak bir dili olması
lazım. Bu kurallara protokol denir. İki kişi aynı dili konuşmazsa anlaşamaz;
protokol de cihazların ortak dilidir.

Şimdiye kadar gördüğüm protokoller birer ortak dil:
- ARP → "bu IP kimin?" sorma kuralı
- DHCP → IP alma kuralı
- HTTP → web sayfası isteme kuralı
- TCP/IP → internetin temel kuralları

## Paket anahtarlama
Bir dosya gönderilirken tek parça gitmez. Küçük paketlere bölünür, her paket
ayrı ayrı gider, hedefte tekrar birleştirilir.

Neden böyle:
- **Verimlilik:** Bir kablo aynı anda birçok kişinin paketlerini taşır, tek
  dev dosya hattı tıkamaz.
- **Dayanıklılık:** Bir paket kaybolursa sadece o paket tekrar gönderilir,
  bütün dosya değil.
- **Esneklik:** Paketler farklı yollardan gidebilir, bir yol tıkanırsa başka
  yoldan devam eder.

Her paketin bir numarası var. Farklı yollardan gittikleri için hedefe karışık
sırada varabilirler, hedef numaralara bakıp sıraya dizer ve dosyayı birleştirir.

**Eski yöntem:** Telefon sistemleri devre anahtarlama kullanırdı: iki taraf
arasına özel bir hat kurulur, konuşma boyunca sadece onlara ayrılırdı. Paket
anahtarlama daha verimli, çünkü hat boşken başkaları da kullanabiliyor.

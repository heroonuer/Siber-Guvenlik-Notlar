# Sunucu ve İstemci-Sunucu Modeli

## Sunucu nedir?
Sunucu, ağdaki diğer cihazlara hizmet veren bir bilgisayardır. Bir cihaz türü
değil, bir roldür. Switch ya da router belli cihazlardı, ama "sunucu" öyle
değil: herhangi bir bilgisayar hizmet sunmaya başladığı anda sunucu olur.

Örnek: Laptopum normalde istemcidir, ama üzerine bir web sunucusu kurup
çalıştırırsam o anda web sunucusu olur. Rol, o anda ne yaptığına bağlıdır.

## İstemci-sunucu modeli
- **İstemci (client):** Hizmet isteyen taraf. Tarayıcı, telefondaki uygulama.
- **Sunucu (server):** Hizmeti veren taraf.

Çalışma mantığı: İstemci bir istek (request) gönderir, sunucu bir cevap
(response) döner. İnternetin temel çalışma biçimi budur.

Ping de bu modele uyar: İstemci echo request gönderir, sunucu echo reply döner.

## Sunucu türleri

| Sunucu türü | Hizmet | Port |
|---|---|---|
| Web | Web sayfaları (HTTP/HTTPS) | 80 / 443 |
| DNS | Alan adı → IP çevirisi | 53 |
| DHCP | Cihazlara IP dağıtır | 67/68 |
| Dosya (SMB) | Dosya paylaşımı | 445 |
| Mail | E-posta (SMTP/IMAP/POP3) | 25 / 143 / 110 |
| Veritabanı | Veri saklar (MySQL) | 3306 |
| Active Directory | Kullanıcı/kimlik yönetimi | 389 (LDAP), 88 (Kerberos) |

Her sunucu belli bir portta dinler.

## Fiziksel, sanal ve bulut sunucular
- **Fiziksel:** Veri merkezinde duran gerçek bir makine.
- **Sanal (VM):** Tek bir fiziksel makine üzerinde çalışan birden fazla sanal sunucu.
- **Bulut:** AWS, Azure, Google gibi şirketlerden kiralanan sunucu.

## Güvenlik açısından
Sunucular saldırganların bir numaralı hedefidir. İki sebebi var: üzerlerinde
değerli veri (müşteri bilgileri, şifreler) durur ve hizmet verebilmek için açık
portlara sahip olmak zorundadırlar.

**Açık port = saldırı yüzeyi.** Her açık port saldırganın denediği bir kapıdır.
Saldırgan önce port taraması yapıp açık portları bulur, sonra o portlardaki
hizmetlerin açıklarını dener.

**Sıkılaştırma (hardening):**
- Kullanılmayan portları ve gereksiz hizmetleri kapatmak (küçük saldırı yüzeyi)
- Yazılımı güncel tutmak (bilinen açıklar kapanır)
- Güçlü kimlik doğrulama, varsayılan şifreleri değiştirmek
- En az ayrıcalık (least privilege)
- Loglama: kim, ne zaman, ne yaptı
- Sunucuyu firewall (ve gerekirse DMZ) arkasına almak

# ARP ve ICMP paket analizi

## Amaç

AĞKALKAN'ın ağ izleme bileşenleri için normal yerel ağ haberleşmesine ilişkin referans veri elde etmek.

## Test ortamı

GNS3 üzerinde iki VPCS ve bir Ethernet switch kullanıldı. PC1: 192.168.10.10, PC2: 192.168.10.20. Paketler Wireshark ile sanal bağlantıdan yakalandı. Bu küçük laboratuvar, Oturum 1'deki tam topolojinin yerine geçmez.

## Bulgular

| Paket türü | Adet | Çerçeve boyutu |
|---|---:|---:|
| ARP Request | 1 | 64 bayt |
| ARP Reply | 1 | 64 bayt |
| ICMP Echo Request | 5 | 98 bayt |
| ICMP Echo Reply | 5 | 98 bayt |
| Toplam | 12 | — |

ARP sorgusu ve yanıtı ile IP-MAC adres çözümlemesi incelendi. ICMP istekleri (Type 8) ve yanıtları (Type 0), tanımlayıcı ve sıra numaraları üzerinden eşleştirildi.

- Gözlenen paket kaybı: %0 (5/5 yanıt).
- Ölçülen yanıt süreleri: 1,104–1,390 ms; ortalama 1,240 ms.

## Sonuç ve sınırlılıklar

Bu kayıt normal ağ davranışına ilişkin bir örnektir. Tek bir kısa ölçüm genel ağ performansını veya güvenliği kanıtlamaz. ICMP yanıtı alınamaması tek başına cihazın kapalı olduğunu göstermez. Henüz otomatik tehdit tespit motoru uygulanmamıştır.

## Kayıt ve bütünlük

- [Orijinal paket yakalama dosyası](../captures/AgKalkan_ARP_ICMP_v1.pcapng)
- Dosya boyutu: 1852 bayt.
- SHA-256: `126fba3bc277c36543a36c806806b4f1277afc8ab7ced6d96db5e82cd1723857`.
- Dosyada standart yakalama zamanı ve sistem üst verileri bulunmaktadır.

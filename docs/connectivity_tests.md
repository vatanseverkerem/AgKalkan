# Haberleşme testleri

Kaynak: PC0. Son denemelerde her testte 4/4 ICMP yanıtı alındı.

| Hedef | Paket kaybı | TTL |
|---|---:|---:|
| PC1 | %0 | 128 |
| R1 | %0 | 255 |
| PC2 | %0 | 127 |
| Server0 | %0 | 127 |

PC2 ve Server0 için ilk denemede %25 kayıp görüldü; tekrar denemede kayıp olmadı. Olası neden ARP çözümlemesidir; paket yakalama ile doğrulanmadı. Bu testler erişilebilirliği doğrular, güvenliği değil.

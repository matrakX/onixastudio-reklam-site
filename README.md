# onixastudio.com

Onixa Studio — mimari 3D görselleştirme, Denizli.

Şu an **bakım / hazırlanıyor** sayfası yayında. Amaç: Google İşletme Profili,
Instagram ve Facebook'tan gelen trafiğin 404 görmemesi ve iletişim bilgilerine
doğrudan ulaşabilmesi.

## Yapı

```
public/
  index.html     tek sayfa (inline CSS, harici bağımlılık yok)
  sitemap.xml
Dockerfile       nginx:alpine, statik servis
nginx.conf       tüm yollar index.html'e, gzip, güvenlik başlıkları
```

## Logo

Şu an metin logotype (`ONIXA`) kullanılıyor. Gerçek logo geldiğinde:

1. Dosyayı `public/logo.png` olarak koy (şeffaf PNG veya SVG, en az 400px genişlik)
2. `index.html` içinde `.logo` yorumunu aç, `.mark` + `.sub` bloğunu sil

## Deploy

Dokploy üzerinden bu repodan otomatik build. Domain: `onixastudio.com`

## İletişim bilgileri (tek kaynak)

| | |
|---|---|
| Telefon | 0531 707 19 91 |
| E-posta | onixa3dstudio@gmail.com |
| Instagram | @onixa3dstudio |
| Facebook | facebook.com/onixaa |
| Adres | Çamlaraltı Mah. 6005 Sk. No:1, Merkezefendi / Denizli |

Bu bilgiler Google İşletme Profili ile birebir aynı olmalı (NAP tutarlılığı).
Birini değiştirirsen hepsini değiştir.

# StatesBazaar

StatesBazaar Shopify mağazasının tema kodu ve çalışma notları.

## İçindekiler

| Yol | Ne var |
| --- | --- |
| `sections/siparis-sureci.liquid` | Siparişin Amerika'dan teslimata kadar olan adımlarını gösteren, kaydırdıkça açılan tema bölümü |
| `docs/siparis-sureci.md` | Sipariş ve teslimat süreci |
| `docs/tasarim.md` | Sitenin tasarım kararları |

Mağazanın tam teması henüz bu repoda değil. Aşağıdaki komutla eklenir.

## Temayı repoya ekleme

Bilgisayarda [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) kurulu olmalı.

```bash
shopify theme pull --store vk1qwb-ji.myshopify.com --nodelete
git add .
git commit -m "Mağaza temasını ekle"
git push
```

Komut hangi temayı indireceğini sorar: "States Bazaar — Sahne" seçilir.
`--nodelete`, bu repoda olup mağazada olmayan dosyaların silinmesini önler.

## Değişiklikleri deneme

```bash
shopify theme dev --store vk1qwb-ji.myshopify.com
```

Bu komut geçici bir önizleme açar, yayındaki siteyi değiştirmez.

## Sipariş süreci bölümünü kullanma

Bölüm temaya yüklendikten sonra: tema düzenleyici → **Bölüm ekle** → **Sipariş süreci**.
Başlık, adımlar ve renkler düzenleyiciden değiştirilebilir.

## Repoya konmaması gerekenler

Şifreler, API anahtarları, müşteri ve sipariş bilgileri.

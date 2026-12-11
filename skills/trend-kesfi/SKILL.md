---
name: "trend-kesfi"
description: "Bir nişte trend olan konuları, formatları, hashtag ve sesleri Firecrawl ile araştırıp kanıtlı trend brief'i ve video fikirleri çıkarır."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Trend Keşfi

ScrapeCreators `trend-discovery` (MIT) skill'inden Firecrawl'a uyarlandı. Ücretli API gerekmez.

## Ne zaman
- "X'te ne trend", "bu hafta hangi formatlar tutuyor", "hangi sesler/hashtag'ler popüler"
- Haftalık trend brief'i
- Video için konu/format seçimi

## Araçlar
- `mcp__Firecrawl__firecrawl_search`: ana kaynak. Yoksa WebSearch.
- `mcp__Firecrawl__firecrawl_scrape`: bulunan sayfaları okumak için. Yoksa WebFetch.
- Araçlar deferred ise ToolSearch ile tek seferde yükle.

## Kaynak sırası
1. YouTube araması (`site:youtube.com/shorts <niş> <yıl>`, `site:youtube.com <niş>`): görüntülenme ve tarih sayfada görünür.
2. TikTok Creative Center / TikTok Discover sayfaları (`site:tiktok.com/discover <niş>`), popüler ses/hashtag listeleri.
3. Reddit (`site:reddit.com` + niş subreddit'leri): insanların ne sorduğu.
4. Pinterest ve haber/blog "trend" yazıları: yalnızca destekleyici kanıt.
5. Türkiye odaklıysa sorguları Türkçe de tekrarla (nişin Türkçe karşılıklarıyla).

Instagram/TikTok içleri çoğu zaman giriş ister veya metrik vermez. Metrik görünmüyorsa uydurma, "metrik yok" yaz.

## Akış
1. Niş, bölge, platform ve zaman aralığını belirle. Niş belirtilmemişse tek soruyla sor; diğerleri için varsayılan: Türkiye + global, son 30 gün.
2. 2–4 kaynaktan arama yap. Sorguları paralel gönder.
3. Kanıtı normalize et: URL, üretici, metrik (varsa), tarih, konu, ses/hashtag.
4. Konu, format, hook, ses veya kitle problemi bazında kümele.
5. Ham görüntülenmeye değil, birden fazla kaynakta tekrar edip etmediğine göre sırala.
6. Her trendi çekilebilir bir video fikrine çevir.

## Çıktı
```markdown
# Trend Brief: {niş}

## Değerlendirilecek trendler
| Trend | Platform | Kanıt | Neden önemli | Video açısı |
|---|---|---|---|---|

## Sesler / hashtag'ler / formatlar
- ...

## İncelenecek örnekler
- [hook](url): neden

## Video fikirleri
1. ...

## Uyarılar
- Sadece herkese açık veri. Tek kaynaklı trendler yönlendiricidir.
```

## Tuzaklar
- Tek gönderiden trend ilan etme.
- Bölgeyi atlama, TikTok trendleri ülkeye özeldir.
- Kullanıcının tarzına uymayan trendi önerme.
- Kısa ve karar odaklı yaz.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md

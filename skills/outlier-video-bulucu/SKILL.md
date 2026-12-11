---
name: "outlier-video-bulucu"
description: "Bir içerik üreticisinin (YouTube ağırlıklı) kendi ortalamasını aşan videolarını Firecrawl ile bulur, neden tuttuklarını ve çalınacak hook'ları çıkarır."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Outlier Video Bulucu

ScrapeCreators `outlier-post-finder` (MIT) skill'inden Firecrawl'a uyarlandı. Ücretli API gerekmez.

## Ne zaman
- "@kanalın en iyi videoları", "hangi videosu patladı", "rakip kanal neyle tutuyor"
- Swipe file oluşturma

## Araçlar
- `mcp__Firecrawl__firecrawl_scrape`: kanal sayfası (`youtube.com/@handle/videos`, `/shorts`) ve video sayfaları. Yoksa WebFetch.
- `mcp__Firecrawl__firecrawl_search`: handle bilinmiyorsa kanalı bulmak, ek video listesi için.
- Transkript için `video-transcripts` / Firecrawl transkript akışı.

## Platform gerçekliği
- **YouTube**: görüntülenme ve tarih kanal sayfasında okunabilir. Ana platform budur.
- **TikTok / Instagram**: profil sayfaları çoğu zaman giriş ister veya eksik veri döner. Önce scrape dene. Olmazsa kullanıcıdan video linklerini ve görünen görüntülenme sayılarını iste, ya da sadece YouTube üzerinden analiz yap. Metrik uydurma.

## Akış
1. Platform, handle ve zaman aralığını netleştir (varsayılan: YouTube, son 30 video).
2. Kanalın videolar ve shorts sekmelerini ayrı ayrı scrape et. Long-form ve Shorts'u **ayrı** değerlendir.
3. Her video için başlık, URL, görüntülenme, tarih tablosunu Python ile oluştur.
4. Baseline = **medyan** görüntülenme (ortalama değil).
5. `lift = video_views / medyan`. Etiket: 5x+ büyük, 2–5x güçlü, 1.5–2x hafif.
6. 10'dan az video varsa güveni "düşük" yaz.
7. İlk 3–5 outlier'ın sayfasını ve transkriptini çek. Açılış cümlesini birebir al.
8. Neden tuttuğunu açıkla: hook tipi, konu, format, duygu, güncellik, merak boşluğu, thumbnail/başlık kalıbı.

## Çıktı
```markdown
# Outlier Raporu: {kanal}

## Özet
- Örneklem: {n} video, {format}
- Baseline: medyan {x} görüntülenme
- Güven: Yüksek/Orta/Düşük

## En büyük outlier'lar
| # | Video | Tarih | Görüntülenme | Lift | Neden tuttu |
|---:|---|---|---:|---:|---|

## Tekrarlanabilir kalıplar
1. ...

## Çalınacak hook'lar
- "birebir açılış cümlesi"

## Bu kalıplarla video fikirleri
1. ...
```

## Tuzaklar
- Büyük ve küçük kanalı ham görüntülenmeyle kıyaslama. Herkesi kendi medyanına göre ölç.
- Shorts ile long-form'u aynı baseline'a koyma.
- Transkript çekmeden alıntı uydurma.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md

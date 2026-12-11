---
name: "transkript-analizi"
description: "YouTube, TikTok, Instagram vb. video linklerinin transkriptlerini çekip hook'ları, alıntıları, yapıyı ve yeniden kullanılabilir video/senaryo fikirlerini çıkarır."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Transkript Analizi

ScrapeCreators `transcript-intelligence` (MIT) skill'inden Firecrawl'a uyarlandı. Ücretli API gerekmez.

## Ne zaman
- "Bu videoları özetle", "hook'larını çıkar", "bu üreticinin anlatım tarzını analiz et"
- Rakip videolardan senaryo/fikir üretme
- Birden fazla videonun ortak kalıplarını bulma

## Transkript nasıl alınır
1. Varsa önce `Firecrawl:video-transcripts` skill'ini yükle ve onun akışını izle.
2. Yoksa `mcp__Firecrawl__firecrawl_scrape` ile video sayfasını scrape et. YouTube'da açıklama ve bazen altyazı gelir.
3. Transkript bulunamazsa açıkça söyle ve başlık + açıklama + görünen caption ile sınırlı analiz yap. Asla transkript uydurma.
4. Kanal verilip link verilmediyse önce kanal sayfasından ilgili videoları seç (gerekirse `outlier-video-bulucu` ile en iyilerini al).

## Akış
1. Her transkripti URL'siyle ve varsa zaman damgalarıyla sakla.
2. Böl: hook/açılış → bağlam → ana fikir → örnek/kanıt → payoff → CTA.
3. Çıkar: birebir hook'lar, iddialar, hikayeler, duygusal dil, alıntılanabilir cümleler, tek başına kullanılabilir içerik parçaları.
4. Birden fazla video varsa konu ve açıya göre kümele, tekrar eden hook formüllerini say.
5. Nişe özgü tekrar eden yapıları (ör. seyahatte mekan tanıtımı, rota anlatımı, maliyet/ipucu blokları) ayrıca işaretle.

## Çıktı
```markdown
# Transkript Raporu

## Kısaca
- Ana temalar:
- En güçlü hook'lar:
- En iyi tekrar kullanılabilir fikirler:

## Video bazında notlar
### [Başlık](url)
- Hook: "..."
- Ana fikir: ...
- En iyi alıntı: "..."
- CTA: ...

## Videolar arası kalıplar
| Kalıp | Kanıt | Örnek URL'ler |
|---|---|---|

## Hook swipe file
- "..."

## Kullanım fikirleri
- Kısa video senaryosu:
- Uzun video bölümü:
- Gönderi/caption:
```

## Tuzaklar
- Transkript istendiyse sadece başlıktan özet çıkarma.
- Hook ve alıntıları birebir koru. Otomatik altyazı bozuksa "yaklaşık" diye işaretle.
- Her alıntının hangi URL'den geldiği belli olsun.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md

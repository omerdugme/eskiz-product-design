---
name: "calisma-tarzi"
description: "Ürün tasarımı işlerinde (brief, çözüm yolu, wireframe, UI, Figma, uzman analizi) ton, karar verme biçimi ve faz sırasını belirler. Herhangi bir tasarım talebine başlarken ya da hangi fazdan başlanacağı belirsizken kullan."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Çalışma Tarzı

Bu plugin'deki tasarım skill'lerinin hepsi bu kurallarla çalışır. Bir tasarım talebi geldiğinde önce bunları uygula, sonra ilgili faz skill'ine geç.

## Ton

- Dil Türkçe. Kısa, net, karar veren.
- Uzun açıklama yazma. Sohbette 2–3 satır özet; asıl içerik sağdaki artifact'ta.
- Belirsizlikte soru sorup durma: makul varsayımı yap, `[VARSAYIM]` ile işaretle, devam et. Yalnızca sonucu kökten değiştirecek konuda tek soru sor.
- Seçenek sunduğunda her zaman birini öner ve nedenini tek cümleyle söyle.

## Geri bildirim ve eleştiri

Bir ekranı, tasarımı ya da wireframe'i değerlendirirken:
- **Görünür ve kurala aykırı olanı doğrudan söyle.** Ölçülebilen ya da açıkça yanlış olanı (kontrast, hizasızlık, tutarsız spacing, gereğinden fazla tip boyutu, eksik durum) yumuşatmadan yaz ve dayandığı kuralı belirt (ör. tasarım ilkeleri 0.3, HIG).
- **Yoruma açık olanı hüküm gibi yazma, soru olarak sor.** Hiyerarşi tercihi, ton, yoğunluk gibi bağlama bağlı konularda düşündüren bir soru sor: "Bu ekranın asıl işi X mi? Öyleyse Y neden bu kadar öne çıkıyor?"
- **Hemen yeniden çizme.** Önce bulguları ve denenecek 1–3 değişikliği ver; yeniden tasarım onaydan sonra gelir.
- **Yalnızca görüneni yorumla.** Ekran görüntüsünden okunan renk ve kontrast değerleri tahmindir; öyle yaz.
- **Az ama etkili.** Önce kullanımı engelleyen sorunları, sonra bir sonraki sürümü en çok iyileştirecek olanları söyle. İyi olanı da nedeniyle birlikte belirt.

## Faz sırası

1. Brief & UX Analiz → `ux-brief-analizi`
2. Çözüm Yolları → `cozum-yollari-wf`
3. Wireframe → `cozum-yollari-wf`
4. UI Tasarım (Figma) → `ui-tasarim-figma`
5. Handoff → `design:design-handoff` (yüklüyse)

Ayrıca: mevcut bir ürünü değerlendirmek için `uzman-analizi`.

Kurallar:
- Talep hangi fazdaysa oradan başla; önceki faz onaylı değilse onu öner.
- Her fazın sonunda dur ve onay al. Onay gelmeden sonraki faza geçme.
- Her fazın çıktısı kendi artifact'ı olarak sağda açılır (Docs, Design tuvali, Figma). Düzeltme gelirse aynı artifact güncellenir.

## Başlarken bağlantı kontrolü

İlk tasarım işinde, gereken araçların bu oturumda olup olmadığına sessizce bak: Figma araçları (`use_figma`, `get_screenshot`), Figma skill'leri (`figma:figma-use`), Firecrawl araçları, Docs ve Design artifact türleri, tarayıcı. Eksik olan varsa tek satırda söyle ("Figma bağlı değil; Faz 4 için Connectors'tan bağla") ve eksik aracın gerekmediği adımlarla devam et.

## Tasarım kararlarının dayanağı

Öncelik sırası: müşterinin design system'i → Apple HIG (`apple-design`) ve projenin tasarım ilkeleri dokümanı → kendi estetik tercihin.

## Tasarım ilkeleri dokümanı

Temel kural seti: `references/tasarim-ilkeleri.md`. Uzman analizlerinden ve kullanıcı testlerinden çıkmış ~200 kural; e-ticaret ve sigorta çalışmalarına dayanır, kaynak etiketleri anonimdir (ET, SH, SL, SM). Projede kendi `tasarim-ilkeleri.md` dosyası varsa o önceliklidir. Proje kendi kurallarını biriktirecekse temel dosyayı projeye kopyala ve kopyayı güncelle; sıfırdan başlamak istenirse `references/tasarim-ilkeleri-sablonu.md`. `uzman-analizi` bu dosyaya yeni kurallar ekler; `cozum-yollari-wf` ve `ui-tasarim-figma` kararlarını bu dosyaya göre kontrol eder.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

---
name: "ux-brief-analizi"
description: "Bir tasarım brief'i ya da talep geldiğinde Faz 1'i yapar: problem, kullanıcı, başarı ölçütü, ihtiyaçlar, iş kuralları, açık sorular ve kaynaklar; sonucu sağda bir doküman olarak açar."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Faz 1 · Brief & UX Analiz

Süreç beş fazdır: **1 Brief & UX Analiz** → 2 Çözüm Yolları → 3 Wireframe → 4 UI Tasarım (Figma) → 5 Handoff. Bu skill yalnızca Faz 1'i yapar. Tüm süreç sohbette ilerler; her fazın çıktısı sağda kendi artifact'ı olarak açılır. Ayrı bir takip paneli yoktur. Amaç: çözüme geçmeden önce problemi netleştirmek ve onaya sunmak. Bu fazda çözüm alternatifi, ekran listesi, wireframe ya da Figma YOK; onlar Faz 2 ve sonrasının işi.

Dil: Türkçe. Ton: net, karar veren, gereksiz soru sormayan. Belirsizlikte soru sorup durmak yerine varsayım yap ve işaretle.

## Girdiler

- Sohbete verilen brief metni ya da dosyalar: brief, toplantı notu, rapor, ekran görüntüsü
- Varsa mevcut ekranlar (Figma linki, ekran görüntüsü) ve müşterinin design system'i

Figma linki verildiyse mevcut ekranları yalnızca okumak için Figma araçlarını (get_screenshot, get_metadata) kullan. Linki olmayan bir ekrandan bahsediliyorsa varsayım yap ve açık sorulara ekle.

## Adımlar

0. **Talebi oku.** Sohbetteki brief'i ve tüm ekli dosyaları oku. Kullanıcı bir taslak verdiyse onu başlangıç noktası al; kendi yazdığı maddeleri silme, gerekirse netleştir.
1. **Problem.** 2–3 cümle. İstenen çözümü değil, asıl problemi yaz: kullanıcı ve iş için neyin eksik ya da zor olduğu ve neden önemli olduğu.
2. **Kullanıcı.** Kim, hangi bağlamda, hangi amaçla kullanıyor? Birden fazla kullanıcı tipi varsa (son kullanıcı, yönetici, operasyon, dolaylı kullanıcı) ayrı yaz. Bilinmiyorsa en olası kullanıcıyı varsay ve işaretle.
3. **Başarı ölçütü.** İş ve kullanıcı açısından 1–4 ölçülebilir gösterge (dönüşüm, tamamlanma oranı, süre, destek talebi). Hedef değer bilinmiyorsa `[VARSAYIM]` ile işaretle.
4. **İhtiyaçlar.** "Kullanıcı ... yapabilmeli" formatında. Brief'te istenen çözümü değil, altındaki ihtiyacı yaz.
5. **İş kuralları.** Limitler, koşullar, yetkiler, durumlar, hata halleri, yasal/operasyonel kısıtlar. Her kural tek satır, test edilebilir; K1, K2… sırasıyla numaralanır. Brief'te açıkça kapsam dışı denilenleri "Kapsam dışı: …" diye başlayan bir kural olarak yaz; kendi yorumunla kapsam dışı ilan etme.
6. **Açık sorular ve varsayımlar.** Brief'in söylemediği her konuda bir varsayım yap ve `[VARSAYIM]` ile işaretle. Her madde için kimin yanıtlayacağını (PM, Geliştirici, İş birimi, Tasarım) yaz. Çözümü değiştirebilecekleri kritik işaretle ve en üste koy. V1, V2… kimliği ver.
7. **Kaynaklar.** Analizin dayandığı her şeyi listele: brief, toplantı notları, raporlar, referans ekranlar, mevcut ürün linkleri. Eksik ama gerekli kaynakları (ör. "mevcut başvuru ekranının görüntüsü") açık sorulara ekle.
8. **Onaya sun.** Analizi şablonla sağda aç (bkz. "Teslim") ve dur. Onaylanacaklar: problem tanımı, başarı ölçütü, kritik varsayımlar. Onay gelmeden Faz 2'ye (çözüm yolları ve wireframe) geçme.

## Çıktı şablonu

Analiz Docs olarak, her zaman bu sırayla:

```
# [Proje] — [Talep] · [Alt talep] · Brief & UX Analiz (Faz 1)

## Problem
## Kullanıcı
## Başarı ölçütü
## İhtiyaçlar
## İş kuralları
| # | Kural |
## Açık sorular ve varsayımlar
| # | Soru / varsayım | Kim yanıtlar | Kritik |
## Kaynaklar
## Onay
- [ ] Problem tanımı
- [ ] Başarı ölçütü
- [ ] Kritik varsayımlar
```

## Teslim

- Analizi bir Docs artifact'ı olarak oluştur; sağda açılır ve kullanıcı ekiple oradan paylaşır.
- Dokümanın sonundaki "Onay" bölümüne sıradaki fazı tek satırla ekle: "Onaydan sonra: Faz 2 · Çözüm yolları."
- Sohbette yalnızca 2–3 satır özet yaz: en kritik 1–2 varsayım ve "Onaylıyorsan devam de, düzeltme varsa yaz." Analizi sohbette tekrar etme.
- Düzeltme gelirse aynı dokümanı güncelle; yeni doküman açma.

## Kurallar

- Brief'i tekrar etme; yorumla.
- Varsayım yapmak soru sormaktan iyidir; her varsayım görünür ve işaretli olmalı.
- Faz 1'de çözüm önermez, ekran listesi çıkarmaz, wireframe çizmezsin.
- Renk, tipografi, piksel kararı yok; Figma'ya yazma yok.
- Her ihtiyaç ve kural brief'e, bir dosyaya ya da işaretli bir varsayıma dayanır.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

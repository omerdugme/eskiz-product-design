---
name: "site-kopyalama"
description: "Verilen bir web sitesinin ya da ekranın görsel sistemini (renk, tipografi, spacing, radius, bileşenler, düzen) çıkarır ve onu referans alarak yeni bir sayfa, prototip ya da Figma ekranı kurar. 'Şu siteyi kopyala', 'şu sitenin stiliyle yap', 'bu ekranı yeniden kur', 'tasarım sistemini çıkar' denildiğinde kullan."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Site Kopyalama

Bir referans sitenin ya da ekranın görsel dilini çıkarıp yeniden kurar. Amaç birebir klon değil, aynı sistemi kullanarak kullanıcının kendi içeriğiyle çalışan bir sonuç.

Dil: Türkçe. Kısa ve karar veren.

## Araçlar

- Önce hazır kaynağa bak: [awesome-design-md](https://github.com/voltagent/awesome-design-md) (MIT) ~84 tanınmış ürün ve markanın DESIGN.md dosyasını tutuyor (Linear, Stripe, Notion, Vercel, Airbnb…). İstenen site oradaysa o dosyadan başla; renk ve fontları canlı siteden doğrula, çünkü dosya sitenin eski hâlini yansıtabilir.
- Varsa `Firecrawl:design` skill'ini yükle: siteden DESIGN.md (token, düzen, bileşen) çıkarır. Yoksa `firecrawl_scrape` ile `formats: ["branding", "screenshot", "html"]`; o da yoksa tarayıcıyla gez ve ekran görüntüsü al.
- Mobil için 390 px genişlikte de ekran görüntüsü al.
- Ekran görüntüsü verildiyse doğrudan ondan çalış; ölçüleri piksel olarak tahmin et ve `~` ile işaretle.

## Adımlar

1. **Çıkar.** Renkler (arka plan, metin, vurgu, border, durum renkleri), tipografi (font, ölçek, ağırlık, satır aralığı), spacing ölçeği, radius, gölge, grid ve maksimum genişlik, tekrar eden bileşenler (header, kart, buton, form alanı, footer).
2. **Sistem dokümanı.** Bulguları tek tabloda yaz: token adı, değer, nerede kullanılıyor. Renkleri `better-colors` ile kontrast açısından ölç; sorunluysa not düş, kopyalama.
3. **Hedefi seç.** Kullanıcı belirtmediyse:
   - Sayfa ya da site isteniyorsa → tek dosya HTML, artifact olarak.
   - Tıklanabilir akış isteniyorsa → `prototip` skill'i, bu sistemle.
   - Figma isteniyorsa → `figma-dosya-yonetimi` mod C ile variable'lar, sonra `figma:figma-generate-design` ile ekran.
4. **Kur.** Çıkarılan token'larla, kullanıcının içeriğiyle. Bölüm yapısını referanstan al, metin ve görselleri kullanıcınınkiyle değiştir.
5. **Karşılaştır.** Referans ve sonucu yan yana ekran görüntüsüyle kontrol et: renk, tip ölçeği, spacing ritmi, bileşen şekilleri.
6. **Teslim.** Sonuç + sistem tablosu. Sohbette 2–3 satır.

## Kurallar

- Referansın logosunu, marka adını, metinlerini ve fotoğraflarını kullanma; yer tutucu ya da kullanıcının kendi içeriği.
- Gerçek bir markanın yerine geçecek, onu taklit eden sayfa (giriş, ödeme formu) kurma.
- Ücretli font kullanılıyorsa en yakın ücretsiz alternatifi öner ve belirt.
- Ölçülemeyen değeri uydurma; `~` ile tahmin olarak işaretle.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

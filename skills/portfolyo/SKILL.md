---
name: "portfolyo"
description: "Tasarımcı portfolyosu için iki iş yapar: (1) referans sitelerden yola çıkıp oyuncaklı, etkileşimli portfolyo bölümleri (hero, proje listesi, hakkımda) kodlar; (2) bir portfolyoyu (Behance, site, PDF) güçlü/zayıf/geliştirilebilir taraflarıyla değerlendirir. 'Portfolyo hero'su yap', 'şu sitedeki gibi olsun', 'portfolyomu değerlendir' denildiğinde kullan."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Portfolyo

Dil: Türkçe. Kısa geri bildirim döngüleriyle ilerle; kullanıcı yön verir, sen hızlı sürüm çıkarırsın.

## Mod A · Portfolyo bölümü yapma

### İlke: Süs değil, amaç

Her fikir şu üç sorudan en az birine cevap vermeli: Ziyaretçi kimin sitesinde olduğunu anlıyor mu? Ne iş yaptığını anlıyor mu? İşlere gidiyor mu? Cevap vermeyen efekt çıkar. Kullanıcının adından ya da soyadından anlam üretme; kullanıcı açıkça istemedikçe isim sadece isimdir.

### Adımlar

1. **Referansları al.** Kullanıcı beğendiği 1–3 siteyi verir. Yoksa tek soru: "Beğendiğin bir portfolyo var mı?" Hiç yoksa ton sor (sade, oyuncaklı, editoryal) ve devam et.
2. **Referansı çözümle.** Sayfayı `firecrawl_scrape` (`formats: ["html", "screenshot", "branding"]`) ya da tarayıcıyla aç; HTML/CSS'ten gerçekte ne olduğunu bul, ekran görüntüsünden tahmin etme. Çıkar: tipografi (font, boyut, ağırlık, harf aralığı), renk, düzen, görsel işleme (kesilmiş portre, degrade, grayscale), etkileşim (imleç, hover, scroll, idle animasyon), arka plan dokusu. Bulguları kısa bir tabloyla göster.
3. **İlk sürüm.** Tek dosya HTML, artifact olarak. Ücretli font yerine en yakın ücretsiz alternatif (ör. Helvetica Now → Inter Tight) ve bunu belirt.
4. **Kullanıcının fotoğrafı.** Fotoğraf verilirse arka planı `rembg` ile temizle (`pip install rembg`), gerekiyorsa grayscale yap, kenarı degradeyle arka plana erit. Fotoğrafı base64 olarak gömmek yerine ayrı dosya olarak artifact'a ekle.
5. **Etkileşim.** Web Animations API ya da CSS; canvas/SVG ile grafik. Oyuncaklı ama ölçülü: idle animasyonlar yavaş ve seyrek, `prefers-reduced-motion`'da durur. Hareket kuralları için `emil-design-eng`, cila için `make-interfaces-feel-better`.
6. **Referansla karşılaştır.** Kullanıcı isterse referansla yan yana ekran görüntüsü al, farkları madde madde yaz ve kapat.
7. **Eksik içerik.** Alt başlık, sosyal hesaplar, proje metinleri yoksa `[METİN]` yer tutucusu koy ve sohbette tek satırla iste.

### Kurallar

- Lorem ipsum yok; gerçek metin ya da işaretli yer tutucu.
- Mobilde (390 px) de çalışır; hero tek ekrana sığar.
- Referansın görsellerini, logosunu ve metnini kopyalama; dili ve sistemi al.
- Geri bildirim "olmadı" ise savunma yapma: neden olmadığını tek cümleyle kabul et, yeni yön öner.

## Mod B · Portfolyo değerlendirme

1. Portfolyoyu aç (site, Behance, PDF). Giriş isteyen sayfaya erişemezsen söyle ve görebildiğinle sınırlı değerlendir.
2. Çıktı:
   - **Güçlü taraflar:** 3–5 madde, kanıtla.
   - **Zayıf taraflar:** 3–5 madde; işe alan birinin gözünden.
   - **Geliştirilebilir alanlar:** her biri için somut aksiyon ("Case study'de problem → süreç → sonuç → metrik sırası").
   - **Öncelik:** ilk yapılacak 3 iş.
3. Kontrol edilecekler: ilk 5 saniyede kim/ne iş, case study derinliği (problem, rol, süreç, sonuç, metrik), araç ve yetkinlik görünürlüğü (Figma vb.), görsel tutarlılık, mobil, iletişim yolu.
4. Ton: dürüst ama yapıcı; kişiyi değil işi değerlendir.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

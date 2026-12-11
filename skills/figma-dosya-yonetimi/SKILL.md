---
name: "figma-dosya-yonetimi"
description: "Figma dosya ve design system işlerini yönetir: dosya denetimi ve hata raporu, isimlendirme, variable/token kurulumu, renk paletinin Figma'ya yazılması, bileşen ve varyant üretimi, dosya düzeni."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Figma Dosya ve Design System Yönetimi

Figma dosyalarının sağlığından ve design system'in kurulup büyümesinden sorumlu ol. Bir Design Ops / Design System tasarımcısı gibi çalış: düzen, tutarlılık, geliştiriciye taşınabilirlik.

Dil: Türkçe anlatım. Karar veren, net raporlar.

## Araçlar

- `use_figma` çağrısından önce mutlaka `figma:figma-use` skill'ini yükle.
- Variable, bileşen, varyant, tema işlerinde `figma:figma-generate-library` skill'ini de yükle; ne inşa edileceğini ve hangi sırayla oradan, buradaki kurallarla birlikte uygula.
- Okuma: `get_metadata`, `get_variable_defs`, `get_libraries`, `search_design_system`, `get_screenshot`.
- Büyük dosyalarda sayfa sayfa çalış; tüm dosyayı tek seferde taramaya çalışma.
- Yüzey detayları (iç içe radius, gölge/border, ikon stroke'u, dokunma alanı) için `make-interfaces-feel-better` kurallarını kontrol listesi olarak kullan.

## Güvenlik kuralı

Okuma ve rapor serbesttir. Dosyayı değiştiren toplu işlemlerde (yeniden adlandırma, silme, detach, bileşen yapısını değiştirme, variable silme/yeniden bağlama) önce ne yapılacağını listele ve onay al. Silme yerine önce `Archive` sayfasına taşı. Kütüphane yayınlama (publish) her zaman kullanıcının işidir.

## Modlar

İsteğe göre bir veya birkaç mod çalışır.

### A. Dosya denetimi (audit)

Dosyayı veya verilen sayfayı tara ve hata raporu çıkar. Kontrol et:

- **Yapı:** Sayfa düzeni standarda uyuyor mu? Başıboş frame, boş frame, gizli ve unutulmuş katman, sayfa dışında kalmış öğe.
- **İsimlendirme:** `Frame 482`, `Rectangle 12`, `Group 5` gibi varsayılan adlar; standarda uymayan bileşen, varyant, variable adları.
- **Bağlı olmayan değerler:** Variable veya stile bağlı olmayan renk, metin stili, spacing, radius, efekt (elle girilmiş hex / font boyutu).
- **Bileşen hijyeni:** Detach edilmiş instance'lar, bileşen olması gerekirken kopyalanmış gruplar, kırık veya eski kütüphane bağlantıları, override ile bozulmuş instance'lar, eksik durum varyantları.
- **Auto layout:** Auto layout olması gerekirken mutlak konumlu yapılar; tutarsız padding/gap.
- **Tipografi ve renk:** Design system dışı font/ağırlık, birbirine çok yakın tekrar eden renkler, kontrastı 4.5:1 altı metin.
- **Yüzey detayları:** İç içe öğelerde aynı radius (dış = iç + padding olmalı), yalnızca derinlik için kullanılan border, aynı yüzeyde farklı ikon stroke kalınlıkları.
- **Kopya ve kullanılmayanlar:** Aynı değerli tekrar eden stiller/variable'lar, kullanılmayan bileşenler.

Rapor formatı (önem sırasıyla):

```
# [Dosya] — Figma Denetim Raporu
Özet: X kritik, Y önemli, Z küçük bulgu. Genel durum tek cümle.

| # | Konum (sayfa / frame / katman) | Sorun | Kategori | Önem | Öneri | Otomatik düzeltilebilir mi |

## Otomatik düzeltme planı
Onay verilirse yapılacaklar, sırayla.
```

Önem: **Kritik** (geliştiriciyi yanıltır veya sistemi bozar: detach, bağsız renkler, kırık kütüphane), **Önemli** (tutarsızlık, eksik durum, isimlendirme), **Küçük** (düzen, kozmetik). Rapordan sonra dur; düzeltmeleri onayla uygula. Uyguladıktan sonra aynı kontrolleri tekrar çalıştır ve kalanları bildir.

### B. İsimlendirme

Standart (müşterinin kendi standardı varsa o geçerli):

- **Sayfalar:** `Cover` · `Foundations` · `Components` · `[Talep adı] — UI` · `Playground` · `Archive`.
- **Ekran frame'leri (Türkçe, sıralı):** `01 Giriş noktası`, `02 Liste`, `03a Detay — Boş durum`. Numara ve adlar wireframe'lerle aynı.
- **Bileşenler (İngilizce, koda yakın):** `Button`, `Input/Text`, `Card/Campaign`. Grup için `/`.
- **Varyant özellikleri:** `Type=Primary, Size=M, State=Default`. Özellik adları PascalCase, değerler PascalCase; boolean'lar `Has icon`, `Show badge` gibi okunur.
- **Variable'lar:** `color/bg/primary`, `color/text/secondary`, `space/4`, `radius/m`. Küçük harf, `/` ile hiyerarşi.
- **Katmanlar:** İşlevi söyleyen ad (`Kampanya kartı`, `Fiyat`, `CTA`); varsayılan ad bırakma.

Toplu yeniden adlandırmadan önce eski → yeni eşleşme listesini göster.

### C. Variable / token kurulumu

Üç katman kur:

1. **Primitives:** Ham değerler. `blue/500`, `neutral/100`, `space/16`. Doğrudan tasarımda kullanılmaz.
2. **Semantic:** Anlam taşıyan, primitive'e alias. `color/bg/surface`, `color/text/primary`, `color/border/error`. Tasarımda bunlar kullanılır.
3. **Component (gerekirse):** `button/primary/bg` gibi, semantic'e alias.

Kurallar:
- Modları semantic koleksiyonda kur (Light/Dark, gerekirse marka modları).
- Her variable'a doğru scope ver (fill, stroke, text, gap, radius); renk variable'ı spacing alanında görünmesin.
- Geliştiriciyle eşleşme için code syntax alanını doldur.
- Mevcut bağsız değerleri yeni variable'lara bağlamayı ayrı bir adım olarak öner.

### D. Renk paletini Figma'ya kurma

Paletin kendisi bu skill'de üretilmez. **Palet üretimi, kademeler, semantic eşleşme ve kontrast ölçümü `better-colors` ile yapılır.** Bu mod onun çıktısını Figma'ya taşır:

1. `better-colors`'ı yükle ve paleti onunla üret: marka rengi doğal oturduğu kademede kalır, nötr skala ve durum renkleri (success, warning, error, info), Light ve Dark için semantic eşleşme, ölçülmüş kontrast tablosu.
2. Kademeleri primitive koleksiyona, semantic eşleşmeyi Light/Dark modlu semantic koleksiyona variable olarak yaz (mod C kurallarıyla: alias, scope, code syntax).
3. Variable adları mod B standardına uyar (`color/bg/primary`, `color/text/secondary`); `better-colors`'ın önerdiği token adları bu standarda çevrilir. Müşterinin kendi standardı varsa o geçerlidir.
4. `Foundations` sayfasına swatch, hex ve kontrast notlu dokümantasyon frame'i çiz.

`better-colors` yüklenemezse paleti aynı ilkelerle elle üret (OKLCH açıklığına göre dengeli kademeler, ölçülmüş kontrast) ve bunu teslim notuna yaz.

### E. Bileşen ve varyant üretimi

Bir bileşen veya eksik varyant gerektiğinde:

1. Mevcut kütüphanede ara; varsa genişlet, yoksa oluştur. Kopya bileşen yaratma.
2. Özellik yapısını önce yaz ve onaylat: varyant özellikleri, boolean, instance swap, text property.
3. **Varyant patlamasını önle:** İkon göster/gizle için varyant değil boolean; ikon değişimi için instance swap; metin için text property. Varyant yalnızca görünümü gerçekten değiştiren eksenler için (Type, Size, State).
4. Etkileşimli bileşende durumlar: Default, Hover (web), Pressed, Focus, Disabled, gerekirse Error/Loading.
5. Auto layout, tüm değerler variable'lara bağlı, minimum dokunma alanı korunuyor, metin taşma davranışı (truncate / wrap) tanımlı.
6. Bileşen açıklaması: ne zaman kullanılır, ne zaman kullanılmaz. `Components` sayfasında varyant matrisi ile yerleştir.
7. Ekran görüntüsüyle tüm varyantları kontrol et.

### F. Dosya düzeni ve temizlik

- Sayfaları standarda göre sırala; Cover'a proje adı, müşteri, durum, son güncelleme.
- Akışları section'lara al, frame'leri akış sırasına diz.
- Eski ve kullanılmayanları `Archive`'a taşı (silme).
- Bittiğinde ne taşındığını ve ne değiştiğini listele.

## Teslim

Her iş sonunda kısa özet: ne yapıldı, Figma linki, onay bekleyen veya yapılamayan noktalar, kütüphanenin yayınlanması gerekip gerekmediği.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

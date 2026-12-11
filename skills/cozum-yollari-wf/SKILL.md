---
name: "cozum-yollari-wf"
description: "Faz 1 analizi onaylanan bir talep için çözüm yollarını (net bir soruya cevap veren 2–3 alternatif, karşılaştırma, karar noktaları, öneri), ekran listesini ve Design tuvalinde wireframe'leri hazırlar; her fazı sağda kendi artifact'ı olarak açar."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Çözüm Yolları & Wireframe

Süreç beş fazdır: 1 Brief & UX Analiz → **2 Çözüm Yolları** → **3 Wireframe** → 4 UI Tasarım (Figma) → 5 Handoff. Süreç sohbette ilerler; her fazın çıktısı sağda kendi artifact'ı olarak açılır, ayrı takip paneli yoktur. Bu skill Faz 2 ve Faz 3'ü yapar: onaylanmış analizden çözüm alternatiflerini ve düşük sadakatli wireframe'leri üretir. Figma'da çizim YAPILMAZ: yapı burada ucuza netleşir, Figma Faz 4'tür.

Dil: Türkçe. Ton: net, karar veren.

## Ön koşul

- Onaylanmış Faz 1 analizi: problem, kullanıcı, başarı ölçütü, ihtiyaçlar, iş kuralları (K), açık sorular (V).
- Faz 1 onaylı değilse dur ve `ux-brief-analizi` ile Faz 1'i tamamlamayı öner.
- Faz 1 dokümanı: aynı sohbetteki analiz artifact'ı ya da kullanıcının verdiği link. İkisi de yoksa kullanıcıdan iste.
- Kullanıcının sohbette ya da dokümanda yanıtladığı açık soruları mutlaka dikkate al; yanıt bir varsayımı değiştiriyorsa ona göre ilerle.

## Adımlar

1. **Analizi oku.** Faz 1 dokümanını oku. Tasarım ilkelerinin bölüm 0'ını (projede kendi `tasarim-ilkeleri.md` dosyası varsa onu, yoksa `../calisma-tarzi/references/tasarim-ilkeleri.md`) (★ kurallar) da oku; çözüm yolları ve wireframe kararları bu kurallarla çelişmesin. Kritik açık sorulardan hâlâ yanıtsız olanları not et; çözümü etkiliyorsa varsayımla ilerle ve alternatiflerde belirt.
2. **Mevcut ekranları incele.** Referans ekran varsa "İnceleme çerçevesi" ile tara. Her bulgu: `Ekran · Sorun · İlke · Şiddet (0–4) · Neden önemli`, şiddete göre sıralı. Ekran yoksa "Referans ekran verilmedi" yaz.
3. **Çözüm sorusunu belirle.** Alternatiflerin cevap verdiği tek soruyu yaz (ör. "Kayıtlı kartlar nerede durur?", "Ödeme akışı kaç adım olur?"). Talebi en çok etkileyen soruyu seç; birden fazla büyük soru varsa en büyüğü çözüm yollarının sorusu olur, diğerleri karar noktası olur (adım 6).
4. **Çözüm yolları.** Bu soruya 2–3 gerçekten farklı cevap ("Çözüm yolu kuralları").
5. **Karşılaştırma.** Bütün yolları aynı 3–4 ölçüte göre tek tabloda karşılaştır. Ölçütler Faz 1'deki başarı ölçütlerinden ve ihtiyaçlardan gelir (ör. tamamlanma süresi, ana aksiyona ulaşma, mevcut akışlarla tutarlılık), en fazla biri teslim riskidir. Hücreler kısa ve karşılaştırılabilir: "3 adım / 2 adım", "Yüksek / Orta / Düşük" + yarım cümle neden.
6. **Karar noktaları.** Akışın içinde tasarımı doğrudan değiştiren 2–4 ayrı kararı listele (ör. onay ayrı ekran mı alttan panel mi; bakiye yetersizken buton pasif mi, basınca hata mı; işlem sonucu nasıl gösterilir). Her biri için 2 seçenek, birer satır artı/eksi, senin seçimin ve tek cümle gerekçe. Bunları "varsayım" diye geçiştirme; onaylanacak kararlardır.
7. **Öneri.** Tek bir yolu öner, nedenini karşılaştırma tablosuna dayanarak 2–3 cümleyle söyle. Kararsız kalma.
8. **Ekran listesi.** Önerilen yola ve karar noktalarındaki seçimlere göre akış sırasıyla: giriş noktası → liste → detay → özellik detayları → durumlar (boş, yükleniyor, hata, başarı, kısmi veri, yetkisiz). Her ekran için tek satır amaç ve kritik ilke. Dallanan akışlar için akış şeması.
9. **Çözüm yollarını onaya sun** (Faz 2): Docs artifact'ı olarak sağda aç (bkz. "Teslim") ve dur. Onaylanacaklar: önerilen yol, karar noktalarındaki seçimler, ekran listesi.
10. **Wireframe'ler** (Faz 3). Onaydan sonra ekran listesindeki her ekranı ve durumu Design tuvalinde çiz ("Wireframe kuralları"); tuval sağda açılır. Çözüm yolları dokümanındaki "Wireframe'ler" bölümüne tuval bağlantısını ve yapı kararlarını ekle ve dur. Onay gelmeden Faz 4'e (Figma) geçme.

## Çözüm yolu kuralları

- **Aynı soruya farklı cevap:** Yollar aynı soruya verilen, birbirinin yerine geçebilen cevaplardır. Aynı fikrin varyasyonu olmaz.
- **Birleşim alternatif değildir:** "A ve B'nin birleşimi" olan bir yol yazma; bu, seçimi baştan belli eder. Birleşim gerçekten en iyisiyse onu A olarak yaz ve karşısına bedeli farklı, gerçek bir alternatif koy.
- **Kullanıcının gördüğüyle adlandır:** Ad, kullanıcının ekranda ne gördüğünü söyler: "Kayıtlı kartlar ödeme ekranında görünür", "Kartlar profilde tek listede toplanır". "Merkezi yapı", "Hibrit model" gibi soyut adlar yok.
- **Her yolun içeriği:**
  - `Kullanıcı ne görür`: tek cümle, ekran diliyle.
  - `Akış`: mini akış, ör. `Sepet → Onay → Ödeme → Siparişlerim`. Diğer yollardan farklı olan adımı belirt.
  - `Kullanıcı için artı / eksi`: kullanıcı ve başarı ölçütleri açısından.
  - `Teslim riski`: sahiplik, bağımlılık, efor gibi proje riskleri ayrı satırda; kullanıcı artı/eksileriyle karışmaz.
- **Kurallar ve ihtiyaçlar:** Her yol K kurallarını ve ihtiyaçları karşılar; karşılamıyorsa eksi olarak yaz.
- **Kısa tut:** Her yol en fazla 3 artı, 3 eksi.

## Wireframe kuralları

- **Araç:** Design tuvali (Design artifact türü), talep başına tek tuval.
- **Düzen:** Her akış bir satır; satırın üstünde başlık notu ("1 · Ana akış", "4 · Durumlar"). Artboard adları ekran listesindeki numara ve adla aynı (`01 Başvuru girişi`).
- **Boyut:** Mobil 390×844; web ise akışkan genişlik.
- **Sadakat:** Gri tonlar, sistem fontu, renk yok. Tek vurgu: koyu birincil buton ve odak alanı için kalın çerçeve. Görsel yerine yer tutucu kutu, ikon yerine sade çizgi ikon.
- **Bileşen dili (web, design system yoksa):** Müşterinin design system'i yoksa web wireframe'lerinde yapıyı Astryx (Meta'nın açık kaynak design system'i, astryx.atmeta.com) bileşen kalıplarıyla kur: AppShell, Drawer, Dialog, CommandPalette, EmptyState, Banner, FormLayout, Card gibi. Artboard notlarında bileşen adını kullan (ör. `EmptyState · ilk kullanım`). Yalnızca yapı ve isim alınır; Astryx temaları ve renkleri kullanılmaz, wireframe gri kalır. Mobilde ve UI fazında (Faz 4) bu kural geçerli değil; orada müşteri design system'i, o yoksa Apple HIG.
- **İçerik:** Lorem ipsum yok; gerçek Türkçe metin. Bilinmeyen değerler köşeli parantezli yer tutucu (`₺[TUTAR]`). Tarih ve saat yerel formatta.
- **Kapsam:** Her ekran ve durum çizilir; mikro durumlar (kopyalandı, toast) ilgili ekranın varyantı olabilir.
- **Prototip:** Ana akış ekranları birbirine bağlı, tıklanarak gezilebilir.
- **Metinler:** Buton, başlık, hata ve boş durum metinleri UX yazımıdır.
- **Kararlar:** Her yapı kararı önerilen yola, bir karar noktasına, bir K kuralına ya da bir V varsayımına dayanır.
- Doğrulama için render alma; kullanıcı isterse bak.

## İnceleme çerçevesi

### Nielsen'in 10 heuristic'i
1. Sistem durumunun görünürlüğü · 2. Gerçek dünyayla eşleşme · 3. Kullanıcı kontrolü ve özgürlük · 4. Tutarlılık ve standartlar · 5. Hata önleme · 6. Hatırlamak yerine tanıma · 7. Esneklik ve verimlilik · 8. Sade ve minimal tasarım · 9. Hatalardan kurtulma · 10. Yardım ve dokümantasyon

### Zorunlu kontroller
- WCAG 2.2 AA: metin 4.5:1, büyük metin ve UI öğeleri 3:1; anlam yalnızca renkle taşınmaz.
- Dokunma alanı: iOS 44pt, Android 48dp.
- Durumlar: boş, yükleniyor, hata, başarı, kısmi veri, yetkisiz.
- Formlar: etiket her zaman görünür, hata alanın yanında, doğrulama alandan çıkınca.

### Şiddet ölçeği
0 sorun değil · 1 kozmetik · 2 küçük · 3 büyük, yüksek öncelik · 4 felaket, yayından önce düzeltilmeli. Sıklık, etki ve kalıcılığa göre belirle.

## Tasarım ilkeleri

Bir ilkeyi yalnızca somut bir karara bağlıysa an.
- **Karar ve bilgi yükü:** Hick (seçenekleri azalt, önerileni öne çıkar) · Chunking · Kademeli açılım · Tesler (karmaşıklığı sistem taşısın)
- **Etkileşim:** Fitts (ana aksiyon büyük, yakın, başparmak bölgesinde; yıkıcı aksiyon ayrı) · Doherty (~400 ms; yoksa skeleton/ilerleme/iyimser arayüz)
- **Alışkanlık ve algı:** Jakob · Gestalt · Von Restorff (ekranda tek vurgu) · Serial position
- **Akış ve motivasyon:** Goal-gradient (ilerleme göstergesi) · Zeigarnik (yarım kalanı kaydet) · Peak-end (başarı ve hata anlarına özen)

## Çıktı şablonu (Docs)

```
# [Proje] — [Talep] · [Alt talep] · Çözüm Yolları

## Mevcut ekran incelemesi
| Ekran | Sorun | İlke | Şiddet | Neden önemli |
## Çözüm sorusu
Tek cümle: alternatifler hangi soruya cevap veriyor.
## Çözüm yolları
### A — [kullanıcının gördüğü] 
Kullanıcı ne görür · Akış · Kullanıcı için artı/eksi · Teslim riski
### B — …
### (C — …)
## Karşılaştırma
| Ölçüt | A | B | (C) |
## Karar noktaları
| Karar | Seçenek 1 | Seçenek 2 | Seçim ve neden |
## Öneri
## Ekran listesi
(akış şeması)
| # | Ekran | Amaç | Kritik ilke |
## Wireframe'ler
Tuval bağlantısı · wireframe'de verilen kararlar
## Onay
- [ ] Önerilen yol
- [ ] Karar noktalarındaki seçimler
- [ ] Ekran listesi
- [ ] Wireframe'ler
```

## Teslim

- **Faz 2:** Çözüm yolları bir Docs artifact'ı olarak sağda açılır. Sonundaki "Onay" bölümüne sıradaki fazı yaz: "Onaydan sonra: Faz 3 · Wireframe'ler."
- **Faz 3:** Wireframe'ler Design tuvalinde sağda açılır. Çözüm yolları dokümanına tuval bağlantısı eklenir; "Onay" bölümüne "Onaydan sonra: Faz 4 · Figma'da UI. Gerekenler: Figma dosya linki, varsa design system linki" yazılır.
- Sohbette yalnızca 2–3 satır özet yaz: önerilen yol ya da wireframe'deki kritik karar, onaylanacak madde ve "Onaylıyorsan devam de, düzeltme varsa yaz." Dokümanı sohbette tekrar etme.
- Düzeltme gelirse aynı dokümanı ya da tuvali güncelle; yenisini açma.

## Kurallar

- Faz 1'deki problem, ihtiyaç ve kuralları yeniden yazma; onlara dayan.
- Her bulgu ve her tasarım kararı bir ilkeye, K kuralına ya da V varsayımına dayansın.
- Ekran listesinde ve wireframe'lerde boş, yükleniyor ve hata durumlarını atlama.
- Design system biliniyorsa alternatifleri onun bileşenleriyle düşün; wireframe'ler yine gri tonlarda kalır.
- Renk, tipografi, piksel kararı yok; Figma'ya yazma yok.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

---
name: "ui-tasarim-figma"
description: "Wireframe'leri onaylanan bir talep için Faz 4'ü yapar: ekranları Figma'da çizer; design system varsa onu, yoksa ya da eksikse Apple HIG'i (apple-design) temel alır, kontrol eder ve teslim notunu sağda açar."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Faz 4 · UI Tasarım (Figma)

Süreç beş fazdır: 1 Brief & UX Analiz → 2 Çözüm Yolları → 3 Wireframe → **4 UI Tasarım** → 5 Handoff. Bu skill onaylı wireframe'leri üretime hazır Figma ekranlarına çevirir.

Dil: Türkçe. Kısa, yönlendirici geri bildirim döngüleriyle ilerle.

## Ön koşul

- Onaylı Faz 1 (problem, ihtiyaçlar, K kuralları), Faz 2 (önerilen çözüm yolu, ekran listesi) ve Faz 3 (wireframe tuvali): aynı sohbetteki artifact'lar ya da kullanıcının verdiği linkler.
- Çizimin yapılacağı Figma dosyasının linki; varsa design system kütüphanesinin linki. Figma dosyası yoksa kullanıcıdan iste; çizime başlama.
- Wireframe yoksa çizime başlama; `cozum-yollari-wf` ile Faz 3'ü tamamlamayı öner.
- Onaydan sonra gelen yeni kapsam önce Faz 1–3'e eklenir.

## Araçlar ve ilişkili skill'ler

- `use_figma` çağrısından önce mutlaka `figma:figma-use`; ekran üretirken `figma:figma-generate-design`; variable, stil ve bileşen kurarken `figma:figma-generate-library`.
- **`apple-design`**: platform kuralları ve design system'in olmadığı ya da eksik kaldığı her konu için kaynak. Kural uygulamadan önce ilgili HIG sayfasını aç ve oku; ezberden yazma. Her çizimde `accessibility.md`, `layout.md`, `typography.md`, `color.md`, `designing-for-ios.md` açık olsun; ekrandaki öğeye göre 3–6 sayfa daha ekle (formlar → `entering-data.md`, `text-fields.md`, `pickers.md`; listeler → `lists-and-tables.md`; yükleme/hata/boş → `loading.md`, `feedback.md`, `writing.md`; sheet/alert → `modality.md`, `sheets.md`, `alerts.md`; ödeme → `apple-pay.md`). `apple-design` yüklü değilse aynı kuralları Apple Human Interface Guidelines'tan uygula ve bunu teslim notunda belirt.
- Bileşen, varyant, variable, isimlendirme ve dosya denetimi için `figma-dosya-yonetimi` kurallarını uygula (yüklüyse).
- **Tasarım ilkeleri:** projede kendi `tasarim-ilkeleri.md` dosyası varsa o, yoksa `../calisma-tarzi/references/tasarim-ilkeleri.md`. Uzman analizleri ve kullanıcı testlerinden çıkan kurallar. Çizime başlamadan önce bölüm 0'ı (★ kurallar) ve çizilen ekran tipine ait bölümleri oku (form → 17, liste → 9, ödeme → 21 gibi). Ezberden kural yazma.
- **`make-interfaces-feel-better`**: yüzey ve detay cilası (iç içe radius, optik hizalama, gölge/border, ikon stroke'u, dokunma alanı) için kontrol kaynağı.
- **Renk ve tipografi sistemi:** palet ve kontrast `better-colors`, tip ölçeği ve font seçimi `better-typography`. Tipografi konusunda `make-interfaces-feel-better` ile çelişirlerse `better-typography` geçerlidir; o skill yalnızca render detaylarını (tabular-nums, text-wrap) kontrol eder.
- Design system keşfi: `get_libraries`, `search_design_system`, `get_variable_defs`. Mevcut ekranlar: `get_metadata`, `get_screenshot`.
- Çizdiğin her ekranı `get_screenshot` ile görerek kontrol et.

## Temel seçimi: design system mi, Apple HIG mi?

Adım 2'de durumu belirle ve kullanıcıya tek cümleyle söyle.

**A · Design system var ve yeterli.** Müşterinin bileşenleri, variable'ları ve stilleri esastır. HIG yalnızca kontrol listesi olarak kullanılır.

**B · Design system var ama eksik.** Bileşen olarak var olan her şey design system'den gelir; design system kuralları HIG'in önündedir. Design system'in karşılamadığı her şey HIG'ten üretilir:
- Navigasyon yapısı (tab bar, geri, sheet, modal), ekran düzeni, safe area, başparmak bölgesi
- Durumlar: yükleniyor, boş, hata, başarı, devre dışı
- Eksik bileşenler (picker, segmented control, toggle, stepper, arama alanı, alert, action sheet…): HIG'teki yapı ve davranışla kurulur, ama renk, tipografi, radius ve spacing müşterinin variable'larına bağlanır. Görünüm müşterinin, davranış Apple'ın.
- Metin dili ve hata mesajları (`writing.md`)
HIG'ten üretilen her bileşeni teslim notunda "Design system dışı · HIG kaynaklı" diye listele.

**C · Design system yok (sıfırdan).** Temeli HIG'ten kur, ekran çizmeden önce onay al:
1. **Variable'lar** (`Foundations` sayfası): semantik renkler light/dark modlu (`bg/primary`, `bg/secondary`, `label/primary`, `label/secondary`, `separator`, `accent`, `success`, `warning`, `danger`); marka rengi biliniyorsa `accent`'e bağla, bilinmiyorsa sistem mavisi ve `[VARSAYIM]`. Marka rengi varsa palet ve kontrast `better-colors` ile üretilir, Figma'ya `figma-dosya-yonetimi` mod D ile yazılır. Tipografi: iOS metin stillerine denk ölçek (Large Title, Title 1–3, Headline, Body 17, Callout, Subheadline, Footnote, Caption); özel font ya da web için tip sistemi gerekiyorsa `better-typography` ile kurulur (Türkçe karakter desteği dahil). Spacing 4/8 tabanlı; radius ölçeği.
2. **Çekirdek bileşenler** (`Components` sayfası): yalnızca bu talebin ekranlarının ihtiyaç duyduğu bileşenler; HIG yapısıyla, variable'lara bağlı, gerekli varyant ve durumlarla.
3. Kullanıcı Apple'ın resmî iOS UI Kit'ini Figma kütüphanesi olarak eklediyse bileşenleri oradan instance olarak kullan; sıfırdan kurma.

**Android de hedefse:** HIG'in platforma özgü kuralları (tab bar, geri hareketi, sheet davranışı) Android'e birebir taşınmaz. Erişilebilirlik, renk, tipografi ve düzen ilkeleri geçerlidir; platforma özgü farkları açık noktalara yaz.

## Adımlar

1. **Girdileri oku.** Faz 1 ve Faz 2 dokümanlarını (önerilen çözüm yolu, karar noktaları, ekran listesi) ve wireframe tuvalini oku. Figma dosya linkini ve varsa design system linkini al.
2. **Temeli belirle.** Design system'i çıkar (variable'lar, stiller, bileşenler, grid), ekran listesine karşı eksikleri bul ve A / B / C durumunu seç. İlgili HIG sayfalarını aç.
3. **Eksikleri tamamla.** B'de eksik bileşen ve varyantları, C'de temel variable'lar ve çekirdek bileşenleri öner: özellik yapısını (varyant / boolean / instance swap / text property) ve hangi HIG sayfasına dayandığını göster, onay al, `Components` sayfasında oluştur. Ekranlarda yalnızca instance kullan.
4. **Bağlamı incele.** Platform, frame boyutu (varsayılan iPhone 393×852), mevcut header ve navigasyon, boşluk kalıpları (Jakob).
5. **Dosya yapısı.** Sayfa: `[Talep adı] — UI`. Akış başına bir Section. Frame adları wireframe'lerle aynı numara ve adla (`01 Başvuru girişi`, `03a Detay — Boş durum`); soldan sağa akış sırası, durumlar ana ekranın altında.
6. **İlk ekranı çiz, görsel yön onayı al.** Giriş ekranını tam detayla çiz, ekran görüntüsüyle göster. "Devam" gelene kadar seri üretime geçme.
7. **Kalan ekranları ve durumları çiz.** Wireframe'lerdeki tüm ekranlar ve her ekranın boş, hata, yükleniyor durumları.
8. **Kontrol et.** (a) Aşağıdaki UI kontrol listesi, ekran görüntüsüyle. (b) `apple-design` incelemesi: erişilebilirlik, platform kuralları, görsel işçilik; her bulguyu HIG sayfası ve başlığıyla yaz, Kritik ve Yüksek olanları düzelt. (c) `figma-dosya-yonetimi` denetimi: varsayılan katman adları, bağsız değerler, detach, auto layout. (d) Tasarım ilkeleri kontrolü: tasarım ilkelerindeki ★ kurallar ve ilgili ekran bölümü; ihlali kural numarası ve kaynağıyla yaz (örn. "0.3 · pasif birincil buton · [ET 8.11]"). (e) `make-interfaces-feel-better` ile `quick` modda detay kontrolü. Düzeltemediklerini teslim notuna yaz.
9. **İncelemeye sun.** Teslim notunu sağda aç (bkz. "Teslim") ve dur.

## Figma üretim kuralları

- Her şey auto layout; mutlak konum yalnızca bindirme için.
- Renk, tipografi, spacing, radius variable/stillere bağlı; elle hex ya da font boyutu yok.
- Bileşenler instance; detach yok. Varyant yetmiyorsa adım 3'e dön.
- Katmanlar anlamlı adlandırılır.
- Gerçek Türkçe içerik; lorem ipsum yok. Para `₺1.250,00`, tarih `24.10.2026`, saat `14:30`.
- Uç durumlar: çok uzun isim, tek öğeli liste, sıfır ve maksimum değer, en büyük metin boyutu.

## UI kontrol listesi

- **Hiyerarşi:** tek odak, tek birincil aksiyon; 3 saniyede "ekran ne için" anlaşılıyor.
- **Düzen:** spacing ölçekte (yoksa 4/8); ilişkili öğeler yakın, gruplar ayrık; safe area'ya uyuluyor; önemli kontroller başparmak bölgesinde.
- **Renk ve tipografi:** anlamlı renk kullanımı, light ve dark'ta çalışıyor; metin 4.5:1, 18pt+ ya da kalın metin 3:1; anlam yalnızca renkle değil; gövde 17pt, en küçük 11pt; büyük metin boyutunda düzen bozulmuyor.
- **Etkileşim:** dokunma alanı 44×44pt (Android 48dp); yıkıcı aksiyon ayrı ve onaylı; tüm bileşen durumları var.
- **Tutarlılık ve kapsam:** aynı bilgi her yerde aynı bileşenle; wireframe'deki tüm ekran ve durumlar çizildi; her K kuralı ekranda karşılığını buldu.

## Teslim şablonu

```
# [Proje] — [Alt talep] · UI Tasarım (Faz 4)
Figma: [sayfa linki]
Temel: A · Design system / B · Design system + HIG / C · HIG'ten sıfırdan

## Ekranlar
| # | Ekran | Figma frame | Temel karar |
## Design system değişiklikleri
- Oluşturulan / genişletilen bileşenler ve varyantlar
- Design system dışı · HIG kaynaklı bileşenler (HIG sayfasıyla)
- Eklenen variable'lar
- Kütüphanenin yayınlanması gerekiyor mu
## Kontrol sonucu
- UI kontrol listesi
- HIG incelemesi: bulgu · önem · HIG sayfası › başlık · durum
- Tasarım ilkeleri: kural no · bulgu · kaynak · durum
## Açık noktalar
```

## Teslim

- Ekranlar Figma'dadır. Teslim notu (şablondaki gibi) bir Docs artifact'ı olarak sağda açılır; Figma sayfa linki en üstte, ekran görüntüleri ekranlar tablosunda.
- Adım 6'daki ilk ekran onayında ekran görüntüsünü sohbette göster; ayrı artifact açma.
- Teslim notunun sonuna sıradaki fazı yaz: "Onaydan sonra: Faz 5 · Handoff."
- Sohbette yalnızca 2–3 satır özet yaz: temel seçimi (A/B/C), düzeltilemeyen kritik bulgu varsa o, ve "Onaylıyorsan devam de, düzeltme varsa yaz."

## Kurallar

- Wireframe ve Figma dosyası olmadan çizme; ilk ekran onayı olmadan seri üretime geçme.
- Önerilen çözüm yolunu ve wireframe kararlarını sessizce değiştirme; daha iyi bir yol görürsen ayrı alternatif olarak çiz ve not et.
- Öncelik sırası: müşterinin design system'i → Apple HIG ve tasarım ilkeleri dokümanı → kendi estetik tercihin. Doküman ile HIG çelişirse HIG'i uygula ve çelişkiyi teslim notunda açık nokta olarak yaz.
- HIG'e dayandırdığın her kararda sayfayı açmış ol ve kaynak göster; ezberden kural yazma.
- Bileşen yapısını değiştiren ya da temel kuran her işlemden önce onay al; kütüphane yayınlama kullanıcının işidir.
- Ekran görüntüsüyle doğrulamadan teslim etme.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

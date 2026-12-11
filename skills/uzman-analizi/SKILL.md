---
name: "uzman-analizi"
description: "Bir web sitesi, mobil web ya da mobil uygulama için Nielsen'in 10 heuristiğine dayalı uzman analizi yapar: akış bazlı bulgular, önem seviyesi, metrikler, öneriler ve benchmark. Sonuçtan çıkan kuralları tasarım ilkeleri dokümanına ekler."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Uzman Analizi (Heuristik Değerlendirme)

Standart uzman analizi formatını uygular. Amaç: incelenen kanallardaki kullanılabilirlik problemlerini akış bazında bulmak, önem sırasına koymak, her biri için çözüm önerisi ve benchmark sunmak.

Dil: Türkçe. Ton: tarafsız, gözleme dayalı, çözüm odaklı. Bulgu cümleleri "…sunulmaktadır", "…anlaşılmamaktadır" gibi rapor dilinde; öneriler "…olmalıdır", "…sunulmalıdır" kalıbında.

## Girdiler

- **Kapsam:** hangi ürün, hangi kanallar (masaüstü web, mobil web, mobil uygulama) ve hangi akışlar (ana sayfa, menü, listeleme, detay, arama, üyelik, sepet, ödeme, hesap; ya da ürüne özel akışlar: hasar, teklif, birikim, sağlık…).
- **Ekranlar:** canlı site URL'si, test hesabı, ekran görüntüleri, ekran kaydı ya da Figma linki.
- **Varsa:** Figma tasarımı ile canlı sürüm arasındaki farkları da bul (test hesabıyla canlı sürümü Figma tasarımıyla karşılaştır).

Kapsam ya da akış listesi verilmemişse ürün tipine göre standart akışları varsay, `[VARSAYIM]` ile yaz ve başla. Giriş gerektiren ekranlara erişim yoksa kullanıcıdan ekran görüntüsü iste; şifre girme.

## Araçlar

- **Canlı web:** tarayıcı aracıyla akışı gerçekten yürü; desktop ve mobil genişlikte (390 px) ekran görüntüsü al. Etkileşimleri (hover, menü kapanması, filtre, form hataları) dene; yalnızca statik görüntüye bakarak davranış bulgusu yazma.
- **Mobil uygulama:** kullanıcının verdiği ekran görüntüleri ve kayıtlar; Figma linki varsa `get_screenshot` ve `get_metadata`.
- **Ölçüm:** dokunma alanı, font boyutu, header yüksekliği gibi değerleri ölç ve bulguya px/pt olarak yaz ("header 36 px, ikon dokunma alanı ~21×21 px").
- **Benchmark:** web araması ile sektör içi ve sektör dışı iyi örnekleri bul (e-ticaret için Zalando, Oysho, Uniqlo gibi; sigorta için Allianz, Anadolu; finans için Garanti BBVA, Akbank gibi). Benchmark'ı markası ve hangi çözümü gösterdiğiyle yaz.
- **Tasarım ilkeleri dokümanı:** Projede kendi `tasarim-ilkeleri.md` dosyası varsa o, yoksa `../calisma-tarzi/references/tasarim-ilkeleri.md`. Analize başlamadan oku; bilinen kalıpları daha hızlı fark etmek için kontrol listesi olarak kullan. Ama yalnızca ekranda gerçekten gördüğünü bulgu yap.

## Metrikler

Her bulgu 1–3 metriğe bağlanır:

| Simge | Metrik | Tanım |
|---|---|---|
| 👁️ | Sistem Durumunun Görünürlüğü | Sistemin geri beslemeler ile kullanıcıyı neler olduğu konusunda haberdar etmesi |
| 🌍 | Gerçek Dünyaya Yakınlık | Sistemin dili ile kullanıcının dilinin uyumlu olması |
| 🕹 | Kullanıcı Kontrolü ve Özgürlüğü | Kullanıcının bir fonksiyonu kolayca kullanabilmesi ya da terk edebilmesi |
| 💎 | Kullanıcı Beklentilerini Karşılama | Arayüzün kullanıcının isteğini karşılar şekilde davranması |
| 🖼 | Estetik ve Minimalist Tasarım | Gerekenden fazla bilgi göstermemesi, önemli noktaları öne çıkarması |
| 🪄 | Esnek ve Verimli Kullanım | İhtiyacı öngörerek kısayollar sunması, bazı işlemleri kullanıcı adına yapması |
| 🧩 | Tutarlılık ve Standartlar | İç ve dış tutarlılık; tüm öğelerin aynı dili konuşması |
| 📣 | Bilgilendirme Yeterliliği | Fonksiyonların ve kısıtların doğru aktarılması |
| ⚠️ | Hata Engelleme | Hata olasılığının azaltılması ya da aksiyon öncesi onay alınması |
| 💾 | Hatırlamak Yerine Bilmek | Kısa süreli hafızaya yük bindirmeden aksiyonların görünür olması |

## Önem seviyeleri

- **Yüksek:** Kullanıcının zorlanmasına, akışı tamamlayamamasına ya da sayfadan ayrılmasına neden olabilir.
- **Orta:** Deneyimde ve akışta kesinti yaratır; düzeltilmesi gereken ikincil problemdir.
- **Düşük:** Akışı bozmaz ama kullanıcının aklında soru işareti bırakır.

Kullanıcının geçmiş deneyim ve tercihlerine dayanan gözlemlere önem seviyesi verilmez.

## Adımlar

1. **Kapsamı yaz.** Kanallar, akışlar, inceleme tarihi, test hesabı durumu. Varsayımları işaretle.
2. **Akışları yürü.** Her akışı kanal kanal gez; her ekranda tüm durumları dene (boş, hata, yükleniyor, giriş yapmamış kullanıcı, aktif ürünü olmayan kullanıcı, stokta olmayan ürün gibi).
3. **Bulguları yaz.** Her bulgu aşağıdaki yapıda. Bulgu numarası `akış.sıra` (1.1, 1.2 … 2.1). Aynı problem birden fazla kanalda varsa tek bulgu yaz ve kanalları belirt; kanala özgüyse kanal adını akış başlığına ekle ("Mobil Web – Ana Sayfa").
4. **Önerileri yaz.** Her bulgu için uygulanabilir bir öneri: ne değişmeli, nasıl, neden. Mümkünse somut metin ya da değer ver ("Ürünleri Gör", "min. 44×44 px", "Son 3 Ay").
5. **Benchmark ekle.** Öneri başına 1–2 örnek marka ve gösterdiği çözüm. Bulamazsan uydurma; "benchmark bulunamadı" yaz.
6. **Tekrarlayan hataları çıkar.** Birden fazla akışta görülen problemleri tema olarak grupla (örn. "Tutarsız navigasyon davranışları", "Input yapısı", "Uyarılar ve bilgilendirmeler").
7. **Bulgu kırılımını hesapla.** Toplam, Yüksek, Orta, Düşük sayıları; akış bazında dağılım. Sayıları gerçekten say.
8. **Genel değerlendirme yaz.** 3–6 ana tema; her tema için kullanıcı davranışı açısından ne gerektiği ve mevcut durumun ondan nasıl ayrıldığı.
9. **Kontrol et.** Her bulgunun bir ekran görüntüsü ya da somut bir gözlemi var mı; her önerinin bulguyla birebir eşleştiği; numaraların sıralı olduğu; sayıların tuttuğu.
10. **Tasarım ilkelerine işle.** Teslimden sonra kullanıcıya sor ya da istendiyse doğrudan yap: bulguları tasarım ilkelerinin "Yeni analiz geldiğinde" kurallarıyla genel kurallara çevir, kaynak etiketiyle ekle, tekrar eden kurallara ★ koy. Plugin'deki temel dosyayı değiştirme: projede `tasarim-ilkeleri.md` yoksa önce temel dosyayı projeye kopyala, güncellemeleri o kopyaya yaz. Dokümanı okumadan üzerine yazma; önce oku, birleştir, sonra yaz.

## Bulgu yapısı

```
### [Bulgu no] [Konu başlığı]
Akış: [Kanal – Akış] · [Akış alt başlığı: Navigasyon ve Erişim / Görsel Hiyerarşi ve İçerik Mimarisi / Etkileşim ve Geri Bildirim / Bilgi Mimarisi ve İçerik Kurgusu / Form Davranışı ve Geri Bildirim / …]
Önem: Yüksek | Orta | Düşük
Metrik: [simge + ad, 1–3 adet]

**Bulgu:** Ne gözlendi, nerede, kullanıcıya etkisi. 2–5 cümle. Ölçülebiliyorsa değer ver.
**Ekran:** [ekran görüntüsü ya da konum]

**Öneri:** Ne yapılmalı ve neden. 2–5 cümle, somut.
**Benchmark:** [Marka] — [gösterdiği çözüm]
```

## Çıktı

Varsayılan teslim bir Docs raporudur; kullanıcı sunum isterse Slides (bulgu ve öneri ayrı slaytlarda, sunumdaki gibi). Sıra:

```
# [Proje kodu] – [Ürün] Uzman Analizi
[Tarih] · Kanallar · Akışlar

## Neler yaptık?
Arayüz inceleme · Uzman analizi (Nielsen'in 10 heuristiği) · Benchmark çalışması · Önceliklendirilmiş öneriler

## Sunumu nasıl okumalı?
Bulgu yapısı, metrikler tablosu, önem seviyeleri

## Bulgu kırılımı
| Toplam | Yüksek | Orta | Düşük |
+ akış bazında dağılım

## Analiz özeti — tekrarlayan hatalar
Temalara göre gruplanmış maddeler

## Analiz çıktıları
### 1. [Akış]
#### 1.1 …
### 2. [Akış]
…

## Genel değerlendirme
Tema başına: kullanıcı ne ister · mevcut durum

## Kaynaklar
İncelenen URL'ler, test hesabı, tarih, benchmark kaynakları
```

## Kurallar

- Bulgu yalnızca gözleme dayanır; varsayımla bulgu yazma. Davranışı test edemediysen "test edilemedi" yaz.
- Bir bulgu = bir problem. İki problemi tek bulguda birleştirme; aynı problemi farklı yerlerde tekrar etme, tek bulguda konumları listele.
- Öneri, bulgunun doğrudan çözümüdür; genel tavsiye ("UX iyileştirilmeli") yazma.
- Benchmark uydurma; bulunmayan örneği yazma.
- Müşteri markasını eleştiren ton kullanma; gözlem ve etki dili kullan.
- Ekran görüntüsü olmayan bulguyu teslim etme; görüntü alınamadıysa konumu kesin yaz ve not düş.
- Rakip ya da kamuya açık sitelerde yalnızca gezin ve gözlemle; hesap açma, form gönderme, satın alma gibi işlemleri kullanıcı onayı olmadan yapma.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

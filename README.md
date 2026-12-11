# Eskiz

**Claude için ürün tasarımı skill'leri.** Brief'ten Figma'ya fazlı tasarım akışı, prototip, portfolyo, design system, UI kalitesi ve analizlerden çıkmış ~200 tasarım ilkesi. Tek plugin, tek kurulum.

Yazar: **Ömer Düğme** ([@omerdugme](https://github.com/omerdugme)) · Digital Product Designer, UI/UX Designer

## İçindekiler

| Alan | Ne yapar | Skill'ler |
|---|---|---|
| **UX akışı** | Brief → çözüm yolları → wireframe → Figma'da UI. Mevcut ürün için uzman analizi. | calisma-tarzi, ux-brief-analizi, cozum-yollari-wf, ui-tasarim-figma, uzman-analizi |
| **Tasarım ilkeleri** | Uzman analizleri ve kullanıcı testlerinden çıkmış ~200 kural; wireframe ve UI kararları bunlara göre kontrol edilir | calisma-tarzi içinde |
| **Prototip** | Tıklanabilir kod prototipi, site kopyalama, portfolyo yapma ve değerlendirme | prototip, site-kopyalama, portfolyo |
| **Figma ve design system** | Dosya denetimi, isimlendirme, variable/token, renk paleti, tipografi | figma-dosya-yonetimi, better-colors, better-typography |
| **UI kalitesi** | Apple HIG, UI cilası, animasyon, web arayüz kuralları, landing page yönü, diyagram | apple-design, make-interfaces-feel-better, emil-design-eng, web-design-guidelines, design-taste-frontend, diagram-design |
| **Düşünme araçları** | Fikri netleştirme, planı sorgulama, paydaşa soru formu, kod disiplini | idea-refine, interview-me, grilling, to-questionnaire, karpathy-guidelines |
| **Eğitim** | PM–tasarımcı eğitimi için linklerden atölyeye taşınabilir içgörü | pm-designer-training-research |
| **İçerik araştırma** | Video trendleri, transkript analizi, kanalların en iyi videoları | trend-kesfi, transkript-analizi, outlier-video-bulucu |

## Hızlı kurulum

Claude'da **Plugins** sayfasından şunları kur, ardından Figma ve Firecrawl'a kendi hesabınla giriş yap:

| | Ne | Türü |
|---|---|---|
| ✅ Zorunlu | **Eskiz** | Bu plugin |
| ✅ Zorunlu | **Figma** | Plugin (connector + skill'ler) |
| ✅ Zorunlu | **Firecrawl** | Plugin (connector + skill'ler) |
| ⭐ Önerilen | **Design** (Anthropic) | Plugin: handoff, erişilebilirlik ve kritik |
| ➕ İsteğe bağlı | Google Drive, Gmail, Slack | Connector: brief'ler oradaysa |

## Kurulum

### Claude uygulaması (claude.ai / masaüstü)

`releases` sayfasındaki `eskiz.plugin` dosyasını indirip uygulamada aç ve kur. Tek bir skill istersen `skills/<skill>` klasörünü zip'leyip Ayarlar → Skills'ten yükleyebilirsin.

### Claude Code

```
/plugin marketplace add omerdugme/eskiz-product-design
/plugin install eskiz@eskiz
```

## Gerekenler

Skill'ler aşağıdaki bağlantılarla birebir aynı sonucu verir. Her biri kendi hesabınla bağlanır.

| Gereken | Hangi skill'ler için | Nasıl |
|---|---|---|
| **Figma connector** ve **Figma plugin'i** (figma-use, figma-generate-design, figma-generate-library) | ui-tasarim-figma, figma-dosya-yonetimi, uzman-analizi | Claude'da Connectors'tan Figma'yı bağla; Figma plugin'ini kur |
| **Firecrawl connector** ve **Firecrawl plugin'i** | içerik araştırma, site-kopyalama, uzman-analizi (benchmark) | Connectors'tan Firecrawl'ı bağla |
| **Docs ve Design artifact'ları** | UX akışı (her faz sağda doküman ya da tuval olarak açılır) | Claude uygulamasında hazır gelir; planına bağlı |
| **Tarayıcı** (Claude in Chrome ya da masaüstü uygulamasının tarayıcısı) | uzman-analizi (canlı siteyi gezme) | Chrome eklentisi ya da Claude masaüstü uygulaması |
| **İnternet erişimi (GitHub)** | better-colors, better-typography, diagram-design | Bu skill'ler kaynaklarını her kullanımda GitHub'dan sabit bir sürümle çeker |

Bir bağlantı yoksa skill çalışmaya devam eder, ama o adımı atlar ya da senden ekran görüntüsü ister.

## Kullandığım her şey

Birebir aynı ortamı kurmak için Eskiz'e ek olarak aşağıdakiler gerekir. Bunlar başkalarına ait ya da Claude'da hazır geldiği için repo'ya konmadı; kendi yerlerinden kurulur.

### Claude'un plugin dizininden kurulacak plugin'ler

| Plugin | Ne için | Kullanan skill'ler |
|---|---|---|
| **Figma** | Figma'ya çizim, design system, kod ↔ tasarım (figma-use, figma-generate-design, figma-generate-library, figma-design-to-code…) | ui-tasarim-figma, figma-dosya-yonetimi, prototip |
| **Firecrawl** | Web arama, sayfa okuma, site tasarım sistemi çıkarma, video transkripti | içerik araştırma, site-kopyalama, uzman-analizi |
| **Design** (Anthropic) | Tasarım kritiği, erişilebilirlik denetimi, UX metni, araştırma sentezi, handoff | Faz 5 · Handoff (design-handoff) |
| **Playwright** | Tarayıcı otomasyonu ve ekran görüntüsü | uzman-analizi, prototip kontrolü |

### Bağlantılar (Connectors)

Her biri kendi hesabınla bağlanır.

| Bağlantı | Ne için |
|---|---|
| **Figma** | Dosya okuma ve yazma — zorunlu (Faz 4, Figma araçları) |
| **Firecrawl** | Web araştırması — içerik ve analiz skill'leri için |
| **Framer** | Site yapımı ve yayınlama |
| **Google Drive, Docs, Sheets, Slides** | Brief, rapor ve sunum dosyalarını okuma ve düzenleme |
| **Gmail, Google Calendar** | Talep ve toplantı bilgisi |
| **Slack** | Talep ve geri bildirim takibi |
| **PostHog** | Ürün analitiği; uzman analizinde veriyle destek |

### Claude'da hazır gelenler

Ayrıca kurulmaz, ama açık olmaları gerekir:

- **Artifact türleri:** Docs (her fazın dokümanı), Design tuvali (wireframe), Slides, Sheets
- **Dosya skill'leri:** docx, pptx, xlsx, pdf
- **Araştırma:** deep-research, web araması
- **Tarayıcı:** Claude in Chrome ya da Claude masaüstü uygulamasının tarayıcısı (canlı site incelemesi)
- **Bilgisayar kullanımı:** Claude masaüstü uygulaması üzerinden
- **Diğer:** video-making, skill-creator, google-workspace

### Claude dışında kullandığım araçlar

- **Figma:** ana tasarım aracı
- **Gemini:** görsel üretimi ve render
- **Kodla render:** HTML/CSS, canvas, Lottie JSON animasyonları

## Nasıl kullanılır

Normal konuşur gibi iste; uygun skill kendiliğinden devreye girer:

- "Bu brief'i analiz et" → Faz 1
- "Onaylıyorum, devam" → Faz 2 çözüm yolları, sonra wireframe
- "Wireframe'leri şu Figma dosyasına çiz: <link>" → Faz 4
- "Şu sitenin mobil web'ine uzman analizi yap: <url>"
- "Wireframe'leri tıklanabilir prototip yap"
- "Şu sitenin stiliyle bir landing page kur: <url>"
- "Bu dosyayı denetle" / "Şu marka rengiyle palet kur"
- "Seyahat nişinde bu ay ne trend?"
- "Bu planı grill et" / "Bunu PM'e soru formu yap"
- "Bu linklerden eğitime ne alırım?"

Her faz sonunda Claude durur ve onay ister. Ton kısa ve karar veren; belirsiz noktalarda soru sormak yerine `[VARSAYIM]` ile işaretleyip devam eder. Kurallar `calisma-tarzi` skill'inde.

## Tasarım ilkeleri

`skills/calisma-tarzi/references/tasarim-ilkeleri.md`: e-ticaret ve sigorta alanındaki 3 uzman analizi ve 1 kullanıcı testinden (9 katılımcı) çıkmış ~200 kural. Nielsen'in 10 heuristiğine göre etiketli, ekran tiplerine göre bölümlenmiş; birden fazla çalışmada tekrar edenler ★ ile işaretli. Müşteri adları anonimleştirildi.

Wireframe ve UI kararları bu kurallara göre kontrol edilir. Kendi projende kural biriktirmek istersen dosyayı projene kopyala; uzman analizi yeni bulguları o kopyaya ekler.

## Lisans

© 2026 Ömer Düğme. Özgün skill'ler **CC BY-NC-ND 4.0** ile lisanslıdır:

- Kullanabilirsin, değiştirmeden ve yazar adıyla paylaşabilirsin.
- Değiştirilmiş ya da yeniden adlandırılmış bir sürümü yayınlayamaz, satamazsın.
- "Yazar: Ömer Düğme" satırını ve lisans notunu kaldıramazsın.

Ayrıntılar `LICENSE` dosyasında. Pakete dahil edilen başkalarının açık kaynak skill'leri kendi lisanslarıyla geçerlidir (`CREDITS.md`).

# Tasarım İlkeleri — Analiz ve Testlerden Çıkan Kurallar

_Ömer Düğme · CC BY-NC-ND 4.0_

Ekran çizerken kontrol listesi olarak kullan. Kurallar, uzman analizleri ve kullanıcı testlerindeki bulgu ve önerilerden genelleştirildi.

**Kaynak etiketleri**
- [ET 1.7]: E-ticaret uzman analizi (moda perakende; desktop, mobil web ve uygulama), bulgu 1.7
- [SH]: Sigorta hasar süreçleri uzman analizi (hasar ve rehber akışlar; desktop ve mobil web)
- [SL 🧪]: Sigorta teklif ve satın alma kullanıcı testi (9 katılımcı; teklif, form ve satın alma)
- [SM 2.20]: Sigorta mobil uygulama uzman analizi (sağlık ve birikim/BES akışları), bulgu 2.20
- ★: Birden fazla çalışmada çıkan, kanıtlanmış kural. 🧪: Kullanıcı davranışıyla doğrulanmış kural.

## Metrikler (Nielsen'in 10 heuristiği, ekip uyarlaması)

| Simge | Metrik | Kısa tanım |
|---|---|---|
| 👁️ | Sistem Durumunun Görünürlüğü | Kullanıcı sistemde ne olduğunu geri bildirimle bilir |
| 🌍 | Gerçek Dünyaya Yakınlık | Arayüzün dili kullanıcının diliyle örtüşür |
| 🕹 | Kullanıcı Kontrolü ve Özgürlüğü | Kullanıcı bir işlevi kolayca kullanır ya da terk eder |
| 💎 | Kullanıcı Beklentilerini Karşılama | Arayüz kullanıcının beklediği gibi davranır |
| 🖼 | Estetik ve Minimalist Tasarım | Gerekenden fazla bilgi yok, önemli olan öne çıkar |
| 🪄 | Esnek ve Verimli Kullanım | İhtiyacı öngören kısayollar ve otomatik işler |
| 🧩 | Tutarlılık ve Standartlar | İç ve dış tutarlılık, her öğe aynı dili konuşur |
| 📣 | Bilgilendirme Yeterliliği | İşlevler ve kısıtlar doğru aktarılır |
| ⚠️ | Hata Engelleme | Hata olasılığı azaltılır, kritik aksiyon öncesi onay alınır |
| 💾 | Hatırlamak Yerine Bilmek | Aksiyonlar görünür, kısa süreli hafızaya yük yok |

**Önem seviyeleri:** **Yüksek**: akış tamamlanamaz ya da kullanıcı sayfadan ayrılır. **Orta**: akışta kesinti yaratır, düzeltilmesi gereken ikincil sorundur. **Düşük**: akışı bozmaz ama kullanıcının aklında soru bırakır.

---

## 0. En çok tekrar eden kurallar (★)

1. **Buton etiketi, tıklayınca ne olacağını söylesin.** "Satın Al" temsilci aramasına, "Hemen Satın Al" ürün listesine, "Ödeme Yap" ödeme aracı seçimine gidiyorsa etiket yanlıştır. Doğrusu: "Temsilciyle Devam Et", "Ürünleri İncele", "Devam Et". "Evet/Hayır" ve "Ara" gibi genel etiketler yerine eylemin kendisini yaz: "Değişikliği Onayla / Vazgeç", "Destek hattını ara". 💎 [SL 🧪, SH, SM 1.16, 1.17, 2.19, 2.24, 2.62, ET 1.1]
2. **Aynı isim, aynı davranış; aynı içerik, aynı isim.** Menü, footer, kart ve sayfa başlığı aynı terimi kullansın ("Sağlık Harcaması Talebi" menüde başka, sayfada başka olmasın; "1 Yıllık" ile "12 Aylık" aynı uygulamada yan yana durmasın). 🧩 [ET 2.1, 2.5, 3.11, SH, SM 1.14]
3. **Birincil butonu pasif bırakma.** Basılınca eksik alanları error state ile göster ve oraya scroll et. 👁️ [ET 8.11, SH, SL 🧪]
   - *İstisna [SM 2.13, 2.37]:* Ön koşul tek bir alansa ve butonun hemen yanındaysa (örneğin karşılaştırmak için tarih seçmek) pasif buton kabul edilebilir; ama neden pasif olduğu yazmalı. Önceki yanıtlar dolu geliyorsa butonu aktif bırakmak yerine "Yanıtlarımı gözden geçirdim" onayı iste.
4. **Çok adımlı süreçte progress göstergesi olsun**: "Adım 2/4", "Soru 2/6" ve sırada ne olduğu. Etiketsiz, dekoratif bir çizgi olarak kalmasın. 👁️ [ET 8.1, SH, SL 🧪, SM 2.36]
5. **Sürpriz adım olmasın.** OTP, temsilci araması, form ya da sistem izni gibi adımlar önceden söylensin. 📣 [ET 6.3, 6.6, SL 🧪, SM 3.24]
6. **Kritik bilgi ve birincil görev ilk ekranda (fold) olsun.** Aksiyon bekleyen öğe (eksik evrak gibi) listenin en üstüne çıksın. 👁️ [ET 3.2, 4.5, SH, SL 🧪, SM 3.11]
7. **Tek kaynak doğruluk.** Kampanya, taksit, eşik ve açıklama her yerde aynı olsun. 🧩 [ET 3.6, 9.3, SL 🧪, SM 2.38]
8. **Seçimin etkisini anında göster.** Fiyat, taksit, puan, teminat ve yüzde değişince toplam hemen güncellensin. Slider sürüklenirken değer de görünsün. 👁️ [ET 8.6, SL 🧪, SM 2.49, 2.52]
9. **Geri ve kapat bağlama duyarlı olsun.** Kullanıcı nereden geldiyse oraya dönsün, seçimleri korunsun. Aynı ekranda hem geri hem kapat olmasın. 🕹 [ET 3.15, 8.3, 8.7, SH, SM 3.x Doküman]
10. **Jargonu açıkla ya da değiştir.** Marka, ürün ve teknik terimler kısa bir açıklama ya da tooltip alsın, mümkünse günlük dile çevrilsin ("Network Adı" → "Anlaşmalı Kurum", "Öncelikli Kart" → "Sözleşmeye Tanımlı Kart", "Adres Oluştur" → "Katkı Linki Oluştur"). 🌍 [ET 1.1, SH, SL 🧪, SM 2.18, 2.57, 2.59, 3.22]
11. **Kullanıcı niyeti bağlamda devam etsin.** Bir kategoriden başlayan aksiyon (menü ya da "Satın Al") tüm ürünlere değil, o bağlamın filtrelenmiş listesine gitsin. 🪄 [ET 3.1, SH, SM 1.19]
12. **Input başlığı her zaman görünür olsun.** Placeholder ya da yardımcı metin başlık yerine kullanılmasın; başlık yalnızca klavye açıkken görünmesin. 💾 [SM 1.9, 1.10, 2.20, ET 6.7, SL 🧪]

---

## 1. Genel kurallar (her ekran)

- **Dokunma alanı en az 44×44 px**, mobil header en az 48–56 px. ⚠️ [ET 1.7]
- **CTA metni en az 14–16 px.** 🖼 [ET 1.3, 1.7]
- **CTA, zemine göre kontrast garanti etsin.** 👁️ [ET 1.3]
- **Açık gri yalnızca pasif durum için kullanılsın.** Aktif buton, input ve radio'lar açık gri metinle tasarlanmasın; tasarlanırsa işlem yapılamıyor hissi verir. 👁️ [SM 1.2]
- **Etiket buton gibi görünmesin.** Bilgi etiketi (tag) birincil aksiyon rengini kullanmasın, nötr renkte olsun. 🧩 [SM 2.8]
- **Tıklanabilir öğe hover ya da press durumunda tepki versin.** 👁️ [SH]
- **Renk tek başına bilgi taşımasın.** 💾 [SH]
- **Buton hiyerarşisi:** Mobilde birincil buton en belirgin konumda olsun (alt sabit alanda, ikincilin altında). Tüm uygulamada aynı sıra kullanılsın. 🧩 [SM 1.18]
- **Aynı türdeki öğeler aynı görsel dili kullansın.** İkonlu ve ikonsuz butonlar bir arada olmasın. Kaydırma göstergesi (ok ya da nokta) tek tip olsun. Aynı işlevli kartlarda aynı bilgi aynı konumda dursun. 🧩 [SM 2.34, 2.50, 2.61, 3.x Kart]
- **İkon anlamı işlevle uyuşsun.** Ses dalgası ikonu sesli işlev, "+" ikonu miktar artırma çağrıştırır. 🌍 [SM 2.35, 2.51]
- **Tekrar eden ve boş bilgi kaldırılsın.** İçeriği olmayan başlık, seçilmiş filtrenin kartlarda tekrar yazılması, aynı açıklamanın her sekmede yinelenmesi olmasın. 🖼 [SM 1.6, 2.x Grafik, 3.23, 3.30]
- **Aynı türdeki ürün aynı işlem setini alsın.** İki benzer sözleşmede farklı hızlı işlemler çıkmasın. 🧩 [SM 3.x Hızlı İşlem]
- **★ Kanallar arası tutarlılık.** 🧩 [ET 1.10, 2.8, 9.6, SH]
- **Kullanıcının durumunu tanı** (üye, aktif ürünü var ya da yok). Aktif ürünü olmayan kullanıcı için işlev çalışmaya devam etsin; boş ve tepkisiz input gösterme. 👁️ [ET 9.2, SM 3.x Aktif Poliçe Yok]
- **Yardımcı metin gri ve küçük olmasın**; inputun içinde ya da hemen üstünde dursun. 📣 [SL 🧪, SM 1.11]
- **★ Kişisel veri maskeli görünsün**, "Göster" ile açılsın. Eşleşme doğrulamasında da maskeli göster (IBAN girince "A*** Y***" gibi). 🕹 [SL 🧪, ET 8.9, SM 3.29]
- **İşlemin faydasını söyle.** Giriş yapma, ara ödeme ya da benzer bir aksiyon neden yapılmalı, kısaca yaz ("…maksimum devlet katkısından faydalanın"). 💎 [ET 2.7, SM 2.23]
- **Dış kaynağa yönlendiren metin link de versin.** 📣 [SM 2.25]
- **Tarih ve periyotları somut yaz:** "Her ayın 10'u", "Son 3 Ay". "Ödeme Günü: 30" ya da "3 aylık" gibi belirsiz ifadeler kullanma. 🌍 [SM 1.13, 2.14]

## 2. Mesajlar, geri bildirim ve yükleme

- **Mesaj türü renk ve ikonla ayrışsın:** hata için kırmızı ❌, uyarı için sarı ⚠️, başarı için yeşil ✅, bilgi için mavi ℹ️. Her şeye mavi info ikonu koyma. 🧩 [SM 1.3]
- **Hata mesajı neyin yanlış gittiğini ve nasıl düzeltileceğini söylesin.** 📣 [SM 1.4, SL 🧪]
- **★ Başarı ekranı işlemin detayını göstersin** (tutar, kart, e-posta), başlık da doğru olanı söylesin ("Destek linkiniz oluşturuldu"). Tek ana aksiyona odaklansın. 👁️ [SM 1.4, 2.62, 2.63, ET 8.10]
- **Aksiyon gerektirmeyen bilgi toast olarak gösterilsin**, pop-up ile akış kesilmesin. 🪄 [SM 2.31]
- **Yükleme sırasında skeleton ve animasyon göster**; araya yönlendirme mesajı sokma. 💎 [SM 2.46]
- **Sistem izinleri (kamera, mikrofon, konum) ihtiyaç anında ve gerekçesiyle istensin.** Randevu almak için kameraya izin istenmesin; izin görüşmeden hemen önce istensin. 💎 [SM 3.24]
- **Uygulanan ayar görünür kalsın.** Aktifleştirilen bir araç ya da tercih ilgili kartta etiket taşısın, başlangıç tarihi ve süresi yazsın. 👁️ [SM 2.43, 2.44]
- **Geri alınabilirlik ve süre baştan söylensin.** Kalıcı ya da uzun süreli bir tercih uygulanmadan önce süresi, iptal koşulu ve nasıl çalıştığı yazsın; dönem seçilebilsin. 🕹 [SM 2.39, 2.42]

## 3. Ana sayfa ve kampanya alanları

- **★ Birincil görev fold'da olsun.** 👁️ [SL 🧪, SH]
- **Hızlı işlem modülü kaç adım süreceğini söylesin**; tüm ürünler eşit görünürlükte olsun. 📣 [SL 🧪]
- **Kampanya kapsamını, kime geçerli olduğunu ve koşulunu söylesin.** 📣 [ET 1.1, SL 🧪]
- **Modüller arasında net hiyerarşi kur.** 🖼 [ET 1.2]
- **Servis vaatleri kampanyadan ayrı bir modül olsun.** 🌍 [ET 1.4]
- **Görsel ile açılan içerik birebir eşleşsin.** 💎 [ET 1.5]
- **Fiyat etiketi bağlama göre değişsin.** 📣 [ET 1.6]
- **★ Yatay kaydırılabilir listelerde overflow ipucu ver.** 💾 [ET 1.9, SH]
- **Mobil webde uygulama yönlendirmesi üst seviyede olsun**; desktop'ta QR ile. 👁️ [ET 1.11, 9.5]
- **Kampanyalar sayfası ana navigasyondan erişilebilsin.** 👁️ [ET 9.8]
- **Yorumlar bağımsız bir kaynağa bağlansın.** 💎 [SL 🧪]

## 4. Navigasyon, menü ve konum

- **Menü etiketi niyeti anlatsın** ("Hasar İşlemleri"). 🌍 [SH]
- **Konum her an belli olsun**: sayfa başlığı, aktif menü, tıklanabilir breadcrumb. 👁️ [SH]
- **Dropdown açan başlık ile doğrudan link ayrışsın.** 🧩 [SH]
- **Her içerik tek bir yerde yer alsın.** Aynı seçenek iki kez listelenmesin; listelenecekse farkı adında belli olsun. 🧩 [ET 2.1, SH, SM 2.53, 2.54, 3.26]
- **Footer menüyle aynı bilgi mimarisini kullansın.** 🧩 [SH]
- **Mega menü hover'ı toleranslı olsun.** 🪄 [ET 2.2]
- **Mobilde menü kademeli olsun.** 🖼 [ET 2.6]
- **Her üst sekmede "Tüm X" girişi bulunsun.** 🧩 [ET 2.5]
- **Alt navigasyonda yalnızca kritik görevler olsun.** 🧩 [ET 2.8]
- **Görev sayfası ana sayfadan görsel olarak ayrışsın.** 🧩 [SH]
- **Sekmeler doğal sırayla dizilsin** (Geçmiş → Mevcut → Gelecek). Sayfa, içeriği olan en anlamlı sekmeyle açılsın. 🌍 [SM 2.55]
- **Birden fazla kayıt varsa (sözleşme, poliçe) aralarında geçiş yapılabilsin**; ilk kayda kilitlenme. 🕹 [SM 3.25]
- **Belgeler ayrı bir grupta toplansın** ("Sözleşme Dokümanları"); detay bilgileriyle karışmasın. 📣 [SM 3.x Doküman]

## 5. Akışlar ve seçim ekranları

- **Seçim ekranının başlığı ne seçildiğini söylesin** ("Fon Değişikliği Yapılacak Sözleşme"). Tek seçenek olsa bile başlık kalsın; kaydırma oku tek başına "seç" anlamı taşımaz. 📣 [SM 1.1, 1.5]
- **Seçenek mi, araç mı belli olsun.** Tek seçim yapılacaksa radio kullan ve gruba bir başlık ver. 💎 [SM 2.32]
- **Radio grubunda bir seçenek varsayılan olarak seçili gelsin.** ⚠️ [SM 1.7]
- **Önceki seçim sonraki ekranda yansısın**; başlık dinamik olsun. 👁️ [SH]
- **Seçilen bağlam kaybolmasın.** 🧩 [SH]
- **Akışa devam eden ve akıştan çıkaran seçenekler ayrışsın.** 🕹 [SH]
- **Benzer ürünler aynı akış iskeletini kullansın.** 🧩 [SH]
- **Ara karar ekranı ekleme.** 🪄 [SH]
- **Seçim zorunluysa nedenini söyle.** 📣 [SH]
- **Seçenekler senaryo diliyle yazılsın.** 🌍 [SH]
- **Buton durumu adımlar arasında tek kurala bağlı olsun.** 🧩 [SH]
- **Kapsam dışı kalan seçenek için nedenini yaz** ("Otomatik katılım sözleşmeleri bu işleme dahil değildir"). 📣 [SM 2.60]
- **Öneri ekranı düzenlenebilir gibi görünmesin.** Salt okunur öneri kartları pasif stilde olsun ve "Önerilen Dağılım" gibi bir başlık alsın. 👁️ [SM 2.40]
- **Akış uçtan uca tamamlanabilsin.** Paylaşılan link ya da kodun girileceği bir yer olsun; yarım kalan akış bırakma. 🧩 [SM 2.64]
- **Birden fazla öğe toplu seçilebilsin** (örneğin birkaç katkı payını tek seferde ödemek), teknik bir engel yoksa. 🪄 [SM 2.56]

## 6. Stresli ve acil anlar (hasar, arıza, destek)

- **Bilgi değil, aksiyon önce gelsin.** 🖼 [SH]
- **Anı ile sonrası ayrışsın.** 🌍 [SH]
- **Rehber gibi kurgula, form gibi değil.** 💎 [SH]
- **Sıra şöyle olsun: ne yapmalıyım → hangi belge gerekir → detaylar.** 🖼 [SH]
- **Niyete göre ayrışan aksiyonlar sun.** 🪄 [SH]
- **Sık işlemler için tek bir "Hızlı Erişim" alanı olsun.** 🪄 [SH]
- **İletişim kanalları eşit öncelikte ve tek yerde olsun.** 🕹 [SH]
- **Bilgi verilen yerde işlem de başlatılabilsin.** 🪄 [SH]
- **Güvence veren SSS bağlamın içinde olsun.** 📣 [SH]

## 7. Üyelik gerektiren aksiyonlar

- **Giriş durumu header'da görünsün.** 👁️ [ET 2.4]
- **Üye olmayanı sayfadan koparma**; yerinde bir panel aç. ⚠️ [ET 2.4, 3.7]

## 8. Ürün listeleme ve filtre

- **Sayfaya girince önce ürünler görünsün.** 🪄 [ET 3.2]
- **Kategori değiştirme ile filtreleme ayrı olsun.** 🧩 [ET 3.3, 3.4]
- **★ Filtre uygulandığı görünsün:** aktif filtre chip'leri, filtre butonunda bir nokta ya da sayaç, güncel sonuç sayısı. 👁️ [ET 3.5, SM 1.15]
- **Filtre başlığı neyi filtrelediğini söylesin** ("Dönem Seç"). 💎 [SM 2.27]
- **Filtre seçenekleri bağlamla çelişmesin.** "Anlaşmasız Kurumlar" seçilince anlaşmalı kurum seçenekleri çıkmasın. Bir türde gelen ek alan, benzer türlerde de gelsin. 💎 [SM 3.27, 3.28]
- **Mobilde filtre tam sayfa açılsın.** 🕹 [ET 3.14, 3.15]
- **Benzer iki aksiyon olmasın.** 💾 [ET 3.8]
- **Karttan sepete ekleme inline olsun.** 🪄 [ET 3.9]
- **Kart hiyerarşisi sabit olsun.** 🧩 [ET 3.10]

## 9. Listeler, hareketler ve durum etiketleri

- **Listede toplam kayıt sayısı yazsın** ("24 hareket"). 📣 [SM 2.30]
- **Her kayıt türünü ve ilgili belgeyi taşısın.** İşlem türü her ekranda görünsün; makbuz ya da dekont doğrudan kayıttan açılsın. 🪄 [SM 2.28, 2.29]
- **Durum etiketleri renkle ayrışsın ve aşamayı söylesin** ("Kontrolde" yerine "Değerlendiriliyor"). 👁️ [SM 3.9, 3.10]
- **Etiket metni statüyle uyumlu olsun.** Ödenmiş bir işlemde "Ödenecek Tutar" değil "Ödenen Tutar" yazsın. Ödeme planında her taksitin durumu (Ödendi ya da Ödenecek) görünsün. 📣 [SM 3.13, 3.x Ödeme Planı]
- **Aynı statüdeki detay sayfaları aynı bilgi yapısını kullansın.** 🧩 [SM 3.12]
- **Hak ve limitlerde toplam ile kalan birlikte gösterilsin** ("3 haktan 1 kaldı"). 👁️ [SM 2.47]

## 10. Grafikler ve veri gösterimi

- **Doğru grafik türü kullanılsın.** Zaman içindeki gelişim çizgi grafikle, dağılım pay grafiğiyle gösterilsin. Değerler veriyi doğru temsil etsin. 👁️ [SM 2.9]
- **Grafik başlığı içerikle uyuşsun.** 🧩 [SM 2.x Başlık]
- **Pay ve dilimlerde yüzde görünsün** (grafik üstünde ya da dokununca). 📣 [SM 2.x Gösterim]
- **Grafiği etkileyen kontrol (tarih, filtre) grafiğin üstünde dursun.** 🪄 [SM 2.10]
- **Karşılaştırmada fark gösterilsin**, ilgisiz toplamlar kaldırılsın. Farklı grafikler farklı renk paleti kullansın. 📣 [SM 2.11, 2.x Açıklama]
- **Her metriğin açıklaması olsun.** Bir metriğe info ikonu verip diğerine vermeme. 📣 [SM 2.x Açıklama]
- **Zaman bağlamı verilsin** (başlangıç tarihi, bülten tarihi ve periyodu). 📣 [SM 2.x Süre, 2.65]
- **İkincil fonksiyon (karşılaştır gibi) ilk ekranda bir butonla keşfedilebilir olsun.** 👁️ [SM 2.x Karşılaştırma]

## 11. Ürün detay

- **İlk fold tek bir karar alanı olsun.** 👁️ [ET 4.1, 4.3]
- **Varyantlar karar anında görünsün.** 💾 [ET 4.2]
- **Mobilde fiyat ilk ekranda görünsün.** 👁️ [ET 4.5]
- **Şablon her üründe aynı çalışsın.** 🧩 [ET 4.4]
- **Yardımcı kontroller ön koşula kilitlenmesin.** 🕹 [ET 4.6]

## 12. Teklif, paket ve kapsam (sigorta, abonelik, plan)

- **Kapsam değerle anlatılsın** (limit, süre, koşul). 📣 [SL 🧪]
- **Kapsamı örnek senaryolarla anlat.** 🌍 [SL 🧪]
- **Paket farkları "Bu pakette ek olarak…" diliyle yazılsın.** 📣 [SL 🧪, ET 9.4]
- **Birden fazla teklif varsa karşılaştırma tablosu olsun.** 💾 [SL 🧪]
- **Özelleştirme alanı açık olsun**; değiştirilemiyorsa nedeni yazsın. 🕹 [SL 🧪]
- **★ Kapsam değişince fiyat anında güncellensin.** 👁️ [SL 🧪, ET 8.6]
- **Teklif özeti fiyat ile değeri birlikte göstersin.** 📣 [SL 🧪]
- **Kampanya teklif ekranında fiyatla aynı seviyede görünsün.** 👁️ [SL 🧪]
- **"Teklif Al" mümkünse anında teklif göstersin.** 💎 [SL 🧪]

## 13. Arama

- **Focus alınca placeholder animasyonu dursun.** 🕹 [ET 5.1]
- **Kategori eşleşmeleri ile popüler aramalar ayrışsın.** 🧩 [ET 5.2]
- **Tek kategoriye kilitleme.** 🕹 [ET 5.3, 5.4]
- **Yazım hatası toleransı olsun.** ⚠️ [ET 5.5]

## 14. Stok dışı ürün

- **Stok dışı ürün sessizce kaybolmasın.** 👁️ [ET 5.6]
- **"Gelince Haber Ver" ürün detayda olsun.** ⚠️ [ET 5.7, 5.8]
- **İşlem sonrası buton durum değiştirsin.** 👁️ [ET 5.9]

## 15. Üyelik ve giriş

- **Niyet net olsun.** 📣 [ET 6.1]
- **Kayıt minimum bilgiyle başlasın.** 🪄 [ET 6.2]
- **★ Sonraki adımı önceden söyle.** 📣 [ET 6.3, 6.6, SL 🧪]
- **Sözleşme ve KVKK tek adımda geçilsin.** 🖼 [ET 6.4]
- **SSO hesabını tanı.** 💎 [ET 6.5]
- **OTP ekranı numarayı maskeli göstersin.** 👁️ [ET 8.9]

## 16. İzin ve onay metinleri

- **İzin metni onay cümlesiyle yazılsın.** 📣 [SL 🧪]
- **Her izin ayrı bir maddede ve amacıyla birlikte olsun.** 🕹 [SL 🧪]
- **İzin, "Beni Arayın" ile aynı alanda durmasın.** ⚠️ [SL 🧪]
- **Aranma isteğe bağlı olsun**, varsayılan yol online kalsın. 💎 [SL 🧪]

## 17. Formlar ve input'lar

- **★ Input başlığı her zaman görünür olsun.** Bkz. 0.12. 💾 [SM 1.9, 1.10, 2.20]
- **★ Input durumları net ayrışsın** (default, focus, dolu, error); kırmızı yalnızca hatada. 🧩 [ET 6.7, SL 🧪]
- **Başlık ile değer arasında yeterli boşluk olsun**; imleç başlığa değmesin. 🖼 [SM 2.21]
- **Veri türüne uygun klavye açılsın:** tam sayı için rakam klavyesi, numara için harfsiz numerik klavye, metin için standart klavye. ⚠️ [SM 1.12]
- **Sayısal girişte min ve max değer yazsın, mevcut değer inputun yanında dursun.** ⚠️ [SM 2.22]
- **★ Bağımlı alanlar sırayla açılsın** (İl → İlçe, Başlangıç → Bitiş tarihi); ikincil alan önce pasif başlasın. ⚠️ [ET 8.4, SM 1.8]
- **Tarih alanında takvim ikonu olsun** (dropdown oku değil), picker açılınca input görünür kalsın. 🌍 [SM 2.12, 3.18]
- **Zorunlu alan açıkça işaretlensin.** Az sayıda zorunlu alan varsa onlara "Zorunlu" yaz; alanların çoğu zorunluysa isteğe bağlı olanları işaretle. ⚠️ [SM 3.16]
- **Bir kez girilen bilgi tekrar sorulmasın.** 💾 [SL 🧪, ET 8.7]
- **Otomatik veri getirme kullanılsın** (T.C. kimlik, plaka). 🪄 [SL 🧪]
- **Tek oturumda tamamlanan modüler form tercih edilsin.** 🪄 [SL 🧪]
- **Belgeden okunacak bilgi için "nerede bulunur" görseli olsun.** 📣 [SL 🧪]
- **Dış sistem bağlantısı güven versin**, manuel yol da açıklansın. 💎 [SL 🧪]
- **Beyana dayalı formda bunu baştan söyle.** ⚠️ [SL 🧪]
- **Checkbox yeni bir alan açıyorsa o alana focus ver.** 👁️ [ET 8.8]

## 18. Belge ve görsel yükleme

- **Aynı işlevli yükleme alanları aynı tasarımı kullansın.** 🧩 [SM 3.15]
- **Dosya yüklenince alan kaybolmasın**; yüklenen dosya alanın içinde görünsün, bağlı inputlar hemen altına gelsin. 👁️ [SM 3.17]
- **Zorunlu belgeler belirtilsin**; "Diğer" gibi bir alan neyin yükleneceğini söylesin (reçete, hasta formu). 📣 [SM 3.16, 3.20]
- **Limit bilgisi ilgili alanın hemen yanında dursun**; ortak limitse grup başlığının altında. 🌍 [SM 3.19]
- **Yüklenen belgeler tek bir başlık altında toplansın.** 🧩 [SM 3.21]

## 19. Ödeme araçları ve kayıtlı kartlar

- **Kayıtlı kart banka logosu, kart sahibi ve kart adıyla tanınsın**; yalnızca son haneleri göstermek yetmez. ⚠️ [SM 2.26]
- **Ödeme yöntemi seçim ekranı tüm yöntemleri göstersin** (havale dahil). 🧩 [SM 2.16]
- **"Düzenle" düzenlenecek alanın yanında olsun**, metinle desteklensin ve görünür bir konumda dursun. 💎 [SM 2.15, 2.17]

## 20. Sepet

- **Sepetin üstünde yalnızca karar için kritik bilgi olsun.** 🖼 [ET 7.1]
- **Ürün ve adet sayısı aynı metrikle gösterilsin.** 🧩 [ET 7.2]
- **Tek bir "Sepeti Boşalt" aksiyonu olsun**, onaylı. ⚠️ [ET 7.3]
- **Sipariş özeti sade olsun.** 🖼 [ET 7.4]
- **Otomatik kampanya ile kupon ayrışsın.** 📣 [ET 7.5]
- **Kampanya ilerlemesini göster.** 👁️ [ET 8.5]
- **Paylaşımda kişisel bilgi varsayılan olarak kapalı olsun.** 🕹 [ET 7.6]
- **Boş sepet bir çıkış yolu sunsun.** 💎 [ET 7.7]

## 21. Ödeme

- **★ Checkout adımları progress göstergesi olarak görünsün.** 🧩 [ET 8.1, SL 🧪]
- **Teslimat tarihi takvim tarihiyle verilsin.** 📣 [ET 8.2]
- **Geri aksiyonu metinli olsun**, veri kaybı uyarısıyla. 🕹 [ET 8.3]
- **★ Taksit, puan ve indirim seçiminde toplam anında güncellensin.** 💾 [ET 8.6, SL 🧪]
- **Güven unsurları görünsün** (3D Secure, SSL, banka logoları). 💎 [SL 🧪]
- **Ödemeden önce son hali göster.** 📣 [SL 🧪]
- **Ödeme ekranındaki kampanya kısa ve koşullu olsun.** 📣 [SL 🧪]
- **Mağazadan teslimde hazır olma süresi seçimden önce görünsün.** 💾 [ET 8.7]

## 22. İşlem sonrası

- **Sonrasında ne olacağı net olsun** (kim, ne zaman, hangi kanal). 📣 [SL 🧪]
- **Satış sonrası insan teması güven verir.** 💎 [SL 🧪]
- **★ Onay ekranı detay göstersin ve tek ana aksiyona odaklansın.** Bkz. 2. 🖼 [ET 8.10, SM 1.4]

## 23. Hesap ve sadakat programı

- **Profil menüsünde sık bakılan bilgilerin özeti dursun.** 🪄 [ET 9.1]
- **Seviye farkları somut olsun.** 📣 [ET 9.4]
- **Puan ve hedef açıklanabilir olsun.** 👁️ [ET 9.7]
- **Kişiye tanımlı tüm faydalar tek merkezde toplansın.** 💾 [ET 9.10]
- **Kişiselleştirme bağlama uysun.** 💎 [ET 9.9]

---

## Kullanıcı davranışı notları [SL 🧪]

- **Fiyat karşılaştırma için önemli ama karar güven, marka ve kapsam netliğiyle veriliyor.**
- **Zorunlu ürün bir görev, isteğe bağlı ürün iç huzuru için alınıyor**; dil buna göre değişmeli.
- **Kullanıcıların bir kısmı acenteyi danışman olarak görüyor**; online kullanıcı hız ve kontrol istiyor.
- **Testte en iyi bulunan rakip**: az adım, otomatik veri getirme ve anında poliçe sunan oldu.

## Yeni analiz geldiğinde

1. Bulguları ilgili ekran başlığının altına genel kural olarak ekle, kaynağı köşeli parantezle yaz.
2. Aynı kural başka bir çalışmada da çıktıysa kaynağı mevcut maddeye ekle ve ★ koy. Üç ya da daha fazla kaynağa ulaşırsa bölüm 0'a al.
3. Çelişen öneri varsa ikisini de sakla: daha çok kaynağa dayananı kural, diğerini bağlamıyla birlikte istisna olarak yaz (örnek: 0.3).
4. Ürüne özel olanı çıkar, ilkeyi bırak. Kullanıcı testinden gelen bulguya 🧪 ekle.

_Kaynaklar: 4 çalışma, 2025–2026: e-ticaret uzman analizi (85 bulgu), sigorta hasar süreçleri uzman analizi (48 bulgu), sigorta teklif ve satın alma kullanıcı testi (9 katılımcı, 56 bulgu), sigorta mobil uygulama uzman analizi (sağlık ve birikim akışları). Müşteri adları gizlilik nedeniyle anonimleştirildi._

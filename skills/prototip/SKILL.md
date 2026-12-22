---
name: "prototip"
description: "Onaylı wireframe'lerden, Figma ekranlarından ya da tarif edilen bir akıştan tıklanabilir, kodla çalışan prototip (HTML/CSS/JS) üretir: ekranlar arası geçiş, durumlar, form davranışı, mikro etkileşim ve animasyon. 'Prototip yap', 'tıklanabilir hale getir', 'akışı gezilebilir yap', 'etkileşimi göster' denildiğinde kullan."
license: "CC BY-NC-ND 4.0 — © 2026 Ömer Düğme"
---

# Prototip

Tasarımı, kullanıcının tıklayıp gezebileceği gerçek bir prototipe çevirir. Amaç: akışı, durumları ve etkileşimi test edilebilir kılmak. Figma prototipinden farkı: gerçek form davranışı, gerçek durum geçişleri, gerçek animasyon.

Dil: Türkçe. Kısa geri bildirim döngüleriyle ilerle.

## Girdi ve sadakat

Girdiye göre sadakati seç ve kullanıcıya tek cümleyle söyle:

| Girdi | Sadakat |
|---|---|
| Onaylı wireframe tuvali (Faz 3) | Düşük: gri tonlar, sistem fontu. Akış ve durum testi için. |
| Figma ekranları (Faz 4) | Yüksek: Figma'daki renk, tipografi ve spacing birebir. `get_design_context`, `get_variable_defs`, `get_screenshot` ile oku (önce `figma:figma-design-to-code` skill'ini yükle). |
| Sadece tarif | Orta: makul bir sistem kur, `[VARSAYIM]` ile işaretle. |

Ekran listesi yoksa önce akışı 1 satırlık bir şemayla yaz (`Giriş → Liste → Detay → Onay → Başarı`) ve devam et.

## Adımlar

1. **Akışı ve durumları çıkar.** Ekranlar, ekranlar arası geçişler ve her ekranın durumları: boş, yükleniyor, hata, başarı, devre dışı. Ana akış (happy path) + en az bir hata akışı.
2. **Yapıyı kur.** Tek dosya HTML. Her ekran bir `<section data-screen="...">`; basit bir router (hash ya da state) ile geçiş. Geri butonu ve tarayıcı geri tuşu çalışır.
3. **Çerçeve.** Mobilse 390×844 cihaz çerçevesi ortada, masaüstünde de öyle görünür; web ise akışkan genişlik. Safe area ve başparmak bölgesine uy.
4. **Gerçek davranış.**
   - Formlar: etiket görünür, doğrulama alandan çıkınca, hata alanın yanında, gönderirken buton yükleniyor durumunda.
   - Listeler: gerçekçi Türkçe veri (8–15 kayıt), uzun isim ve boş liste varyantı.
   - Yükleme: 600–1200 ms sahte gecikme, skeleton ya da ilerleme göstergesi.
   - Para `₺1.250,00`, tarih `24.10.2026`, saat `14:30`.
5. **Etkileşim ve animasyon.** `emil-design-eng` kurallarıyla: yalnızca anlam taşıyan geçişler, 150–300 ms, ease-out; `prefers-reduced-motion` desteği. Dokunma geri bildirimi (pressed durumu) her tıklanabilir öğede. Gerekiyorsa Lottie JSON ile ikon/başarı animasyonu. Mobil prototipte bir etkileşimin (dokunma, kaydırma, sürükleme, carousel, sheet) nasıl hissettirmesi gerektiğinden emin değilsen [open-ui](https://github.com/21ar/open-ui)'da gerçek uygulamalardan kayıtlara bak: `AI.md` ve `guides/index.json` ile örneği bul, kaydın `DESIGN.md`'sindeki davranışı uyarla. Lisansı belirtilmemiş: yalnızca referans, kayıtları teslime koyma.
6. **Durum paneli.** Sağ üstte küçük, katlanabilir bir "Durumlar" menüsü: test eden kişi boş/hata/yükleniyor durumlarına ve ekranlara doğrudan atlayabilsin.
7. **Kontrol et.** Ana akışı baştan sona tıkla; her durum açılıyor mu, konsol hatası var mı, dokunma alanları 44×44 mü, metin kontrastı 4.5:1 mi. Yüzey detayları için `make-interfaces-feel-better`.
8. **Teslim.** Prototipi artifact olarak yayınla (sağda açılır, linkle paylaşılır). Sohbette 2–3 satır: ne çalışıyor, hangi durumlar var, test edilecek kritik nokta.

## Kurallar

- Tek dosya; dış bağımlılık yalnızca gerekiyorsa ve cdnjs/jsdelivr üzerinden.
- Lorem ipsum yok; UX metinleri gerçek.
- Wireframe ya da Figma kararlarını sessizce değiştirme; daha iyi bir etkileşim görürsen notta öner.
- Prototip üretim kodu değildir; temiz ama hızlı. Geliştirici handoff'u `design:design-handoff` işidir.
- Düzeltme gelirse aynı artifact'ı güncelle.

---
Yazar: Ömer Düğme · CC BY-NC-ND 4.0

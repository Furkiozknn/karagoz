# Değişiklik günlüğü

## v2.5 · Aralık 2026

Oynanış, sahneler, puanlama ve mevcut kayıtlar aynı; yeni anahtar yok (ilerleme kodu mevcut `arena.karagoz.*` anahtarlarını okur ve yazar).

### Yenilikler
- **Kademeli ipucu:** sahnedeki ilk ipucu basışı yalnızca bakılacak kuklayı/lambayı gösterir (nabız atan halka ve ad); hamle ve yıldız harcanmaz, "ipucusuz" yıldızı korunur. İkinci basış eskisi gibi oturtur ve bir yıldız götürür. Hareketi azalt açıkken halka sabit kalır. `?auto` botu etkilenmez.
- **Takılma önerisi:** ~90 sn oynanışta en iyi uyum artmazsa sahne başına bir kez kapanan bir ipucu çıkar (görünümü değiştir, ipucu, harita). Sahne atlama ya da kilit değişikliği yok.
- **İlerlemeyi kopyala / yapıştır:** Ayarlar'dan ilerleme metin koduna dönüştürülür (`KRG1.…`), başka cihazda ya da tarayıcı temizlendikten sonra yapıştırılarak yüklenir. Kod tip ve aralık denetiminden geçer; geçersizse ilerleme değişmez.

## v2.4 · Aralık 2026

Oynanış, sahneler, puanlama ve mevcut kayıtlar aynı; yeni özellikler ekleniyor, yeni kayıt anahtarları ayrı (`arena.karagoz.goal`, `arena.karagoz.tut`).

### Yenilikler
- **Hamle geri bildirimi:** her hamlede uyum çubuğunun altında `+N%` / `−N%` göstergesi, uyum arttıkça yükselen (azalınca alçalan) kısa bir nota ve %80'i geçince "Yaklaştın!" uyarısı. Hareketi azalt açıkken gösterge animasyonsuz çıkar; ses kapalıyken nota çalmaz.
- **Günlük hedef:** günde 3 sahne çöz (aynı sahneyi tekrar çözmek de sayılır). Ana ekranda ilerleme ve hedef serisi görünür; hedef tamamlanınca sonuç ekranında bildirim çıkar. Yerel gün esas alınır.
- **İlk dakika rehberi:** yeni kayıtta 1. sahnede iki kısa ipucu (klavye ya da dokunmatik anlatımıyla); yalnızca bir kez gösterilir.

## v2.3 · Aralık 2026

Oynanış, sahneler, puanlama ve mevcut kayıt verisi (`arena.karagoz.*`) aynı; eski kayıtlar bozulmadan açılır.

### Düzeltmeler
- **Günün Meydan Okuması klavye koruması:** günlük sahne sonuç ekranında `Enter` / `Space` / `N` tuşları artık kilitli sonraki sahneyi açmaz veya Final ekranını tetiklemez.
- **İki parmakla sürükleme / döndürme geçişi:** tek parmakla sürüklerken ikinci parmak ekrana konduğunda yapılan hamle artık kaybolmaz, geri alma geçmişine eklenir ve imleç takılı kalmaz.
- **Açılışta sessiz simgesi:** ses kapalı (`muted`) kayıtlıysa HUD ses düğmesi artık ilk dokunuştan önce de doğru simgeyi gösterir.
- **Toplam hamle kaydı:** oturum boyunca yapılan hamleler ilerleme kaydında (`arena.karagoz.save`) saklanır; Final ekranı tüm oturumların toplamını gösterir.
- **Klavye ve modal odak koruması:** Arena Erişilebilirlik penceresi açıkken oyun kısayolları arka planda çalışmaz; Perde Haritası `Esc` ile kapanır.
- **`?noassets` bayrağı ve tuval bağlamı:** `?noassets` artık `assets/3d/*.webp` yüklemelerini atlayıp prosedürel görünüme geçer; kukla pişirmede `willReadFrequently` bağlamı doğru oluşturulur.

### İyileştirmeler
- **Mobil yerleşim ve dokunma hedefleri:** Kukla Çarkı (`#gizmo`), seyirci aynası (`#preview`) ve zaman çizgisi tepsi yüksekliğine göre dinamik konumlanır; çok satırlı tepsilerde üst üste binmez. Çark sekme düğmeleri en az 44 px yüksekliğe çıkarıldı; masaüstünde pencere genişleyince çark düzgünce kapanır.
- **Erişilebilirlik:** Erişilebilirlik penceresindeki "Yazı boyutu" sürgüsü artık oyun arayüzü metinlerini ölçekler; `viewport` yakınlaştırma kilidi kaldırıldı ve ses düğmesine `aria-pressed` eklendi.
- **Düşük kalite ve ses verimliliği:** Düşük kalitede post-efekt geçişleri ve ek DPR döngüsü kapatıldı; sessiz veya müzik kapalıyken müzik zamanlayıcısı gereksiz Web Audio düğümü üretmez; alkış efekti daha az düğüm kullanır; birleştirilen 3D kaynak geometriler ve değiştirilen geçici sprite tuvalleri temizlenir.
- **Paylaşım kartı:** Open Graph ve Twitter kartı güncel `docs/card-3d.jpg` görselini kullanır.

## v2.2 · Kasım 2026

Oynanış, sahneler, adres ve kayıt verisi (`arena.karagoz.*`) aynı; eski kayıtla oyun olduğu gibi açılır.

### Yenilikler
- **Sahne rekorları:** her sahnede en az hamle sayın yerelde saklanır (`arena.karagoz.rec`). Sahne çözülünce sonuç ekranında "rekor" ya da "yeni rekor! (önceki N)" yazar, Perde Haritası'nda sahne düğmesinin ipucunda görünür. Günün Meydan Okuması rekora yazılmaz.
- **Titreşim:** telefonda sahne çözülünce kısa bir titreşim; Erişilebilirlik ayarındaki titreşim anahtarına uyar.
- **Yenilikler penceresi ve sürüm etiketi:** ana ekranda "v2.2 · Kasım 2026" düğmesi, Türkçe ve İngilizce yenilikler listesi; `Esc` ile kapanır.
- **"Diğer oyunlar" bağlantısı** ana ekranda (daha önce yalnız final ekranındaydı).

### Düzeltmeler
- Sayfada sekme simgesi (favicon) yoktu; eklendi.
- Tarayıcı çubuğu rengi (`theme-color`) eklendi.
- Sayfa açıklaması, Open Graph ve Twitter kartı İngilizceydi ve `lang="tr"` ile uyuşmuyordu; Türkçe yapıldı, paylaşım görseli için `twitter:image` ve görsel açıklaması eklendi.
- Kayıp adres için Türkçe `404.html` eklendi (oyuna ve merkez sayfaya bağlantılı).
- Dar telefonlarda "Günün Meydan Okuması" düğmesindeki seri yazısı kötü satır kırıyordu; düzeltildi.
- Ana ekran alt bağlantıları 36 px altı dokunma hedefindeydi; büyütüldü.

### Test
- `test/duman.mjs` duman testi eklendi (masaüstü 1366x768 ve telefon 390x844): sayfa açılışı, konsol hatası, oyun başlangıcı, etkileşim, duraklatma, taşma, rekor ve Yenilikler penceresi. Kullanım: `node test/duman.mjs` (bağımlılık: `playwright-core`, depoya eklenmez).

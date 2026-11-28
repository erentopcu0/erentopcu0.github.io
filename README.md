# RafLab · Görsel tarama demosu

Tamamen kurgusal örneklerle çalışan üç sayfalık, bağımlılıksız bir raf analizi demosu. Tarama düğmesi örnek koordinatlar üretir. Bir tanıma modeli çalıştırmaz ve fotoğrafları ağ üzerinden göndermez.

## Çalıştırma

- **GitHub Pages:** Bu klasörün içeriğini ayrı bir reponun köküne yükleyin. GitHub Pages kaynağı olarak ilgili dalın kökünü seçin. Giriş sayfası `index.html`.
- **Yerel:** Bu klasörde `python3 -m http.server 8000` komutunu çalıştırıp tarayıcıda `http://localhost:8000` adresini açın. Başlangıç JSON dosyaları HTTP üzerinden okunur.
- **CFML:** Klasörü CFML sunucusunda yayınlayıp `index.cfm` adresini açın. Üç CFM dosyası aynı HTML sayfalarını içerir.

## Veri ve kayıtlar

`datajson/` klasöründe bağımsız katalog, mağaza ve ziyaret başlangıç dosyaları bulunur. İlk açılıştan sonra ürünler, ziyaretler, yüklenen görseller, işaretler ve notlar aynı tarayıcıda IndexedDB ile saklanır. Bir tarayıcı profili, adres veya port değiştiğinde ayrı bir kayıt alanı kullanılır.

**JSON dışa aktar** güncel verinin tamamını `raf-lab-kayitlari.json` dosyası olarak kaydeder. Destekleyen tarayıcılarda dosyanın konumu seçilebilir. **JSON içe aktar** daha önce alınan yedeği geri yükler ve onaydan sonra o tarayıcının demo kayıtlarının yerine koyar. Yedek, eklediğiniz fotoğrafları da içerir.

GitHub Pages statik dosyalara çalışma sırasında yazamaz. Herkese aynı yeni başlangıç verisini göstermek için örnek JSON dosyalarını düzenleyip repoya yükleyin. GitHub'a yalnızca bu demo klasörünün içeriğini koyun.

## Deneme akışı

1. Ziyaretler sayfasındaki örnek ziyareti açın veya yeni ziyaret oluşturun.
2. Demo taramasını başlatın. Oluşturulan işaretleri fotoğraf üzerinde ve listede inceleyin.
3. Ürün veya raf işareti eklemek için ilgili modu seçip görsel üzerinde bir dikdörtgen çizin. İşaretleri düzenleyebilir, silebilir ve ziyaret notu ekleyebilirsiniz.
4. Ürünler sayfasında katalog kayıtlarını yönetin. Kullanılan bir ürünü silmek için önce ona ait işaretleri kaldırın.

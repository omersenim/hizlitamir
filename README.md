# Hızlı Tamir Teknik Servis

Telefon ve bilgisayar tamiri yapan küçük bir servis için hazırlanmış statik web sitesi. Ödev projesidir, adres ve telefon bilgileri örnektir.

Canlı adres: https://omersenim.github.io/hizlitamir/

## Sayfada neler var

- Arıza bildirim formu (cihaz, marka-model, arıza, ad soyad, telefon). Tüm alanlar zorunludur. Gönderilince bildirim e-posta uygulamasında hazır açılır ve teşekkür mesajı gösterilir.
- Sık yapılan işlerin fiyat, süre ve garanti tablosu
- Garanti şartları ve rozeti
- Müşteri yorumları
- Adres ve iletişim bilgileri

## Stil rehberi

Renkler `css/style.css` başında CSS değişkeni olarak tanımlıdır:

| Değişken | Renk | Kullanıldığı yer |
|---|---|---|
| `--ana` | #1d4ed8 | düğmeler, bağlantılar, yıldızlar |
| `--koyu` | #1e293b | yazılar, üst bölüm, alt bilgi |
| `--acik` | #f1f5f9 | açık gri bölüm zeminleri |
| `--vurgu` | #15803d | garanti rozeti, onay mesajı |
| `--uyari` | #b91c1c | form hataları, zorunlu alan yıldızı |

Yazı tipleri: başlıklar için `--font-baslik` (Georgia), metin için `--font-metin` (sistem yazı tipi). İnternetten font indirilmediği için ikisi de bilgisayarda hazır bulunan yazı tipleridir.

Zorluk: kullanıcılar aceleci, tedirgin ve her yaştan; yaşlı kullanıcılar ve renk körlüğü de hesaba katıldı. Bu yüzden yazı 16 px ve üstü, yazı-zemin kontrastı yüksek, düğmeler en az 44 px yüksekliğinde, hata mesajları sadece kırmızı renkle değil metinle de belirtiliyor.

## Erişilebilirlik raporu

Lighthouse erişilebilirlik puanı: 100 / 100 (performans, en iyi uygulamalar ve SEO de 100)

Düzeltilenler:

1. Açık gri yazıların kontrastı düşüktü, koyu renge çevrildi.
2. Klavyeyle gezerken bağlantı ve düğmelerde görünür odak çizgisi eklendi.
3. "Ana içeriğe geç" bağlantısı ve `main` alanı eklendi, yıldızlara `role="img"` ve açıklama verildi.

## Tasarım

Ana sayfa tasarımı Figma'da hazırlandı: https://www.figma.com/design/tXBLXTfJPSi58LFQqI0Hm4/

Kartlar bölümü tasarımdaki ölçülerle kodlandı (kart 292×150 px, aralık 24 px, köşe 8 px):

| Figma tasarımı | Sitedeki hali |
|---|---|
| ![Figma kartları](images/tasarim-kartlar.png) | ![Sitedeki kartlar](images/site-kartlar.png) |

## Grid Garden

![Grid Garden son ekran](images/grid-garden.jpeg)

## Çalıştırma

`index.html` dosyasını tarayıcıda açmak yeterlidir. MAMP kullanılıyorsa klasörü `htdocs/hizlitamir` içine koyup `http://localhost:8888/hizlitamir/` adresi açılır.

Dış kaynak (CDN, font, resim) kullanılmamıştır.

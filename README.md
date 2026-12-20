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

## İstem karşılaştırması

Siteye "Sık sorulan sorular" bölümü eklemek için iki istem yazıldı. İstemler ve kötü sonucun kodu `istem-denemesi/` klasöründe.

**Kötü istem**

> Siteme sık sorulan sorular bölümü ekle.

**İyi istem** (tam hâli `istem-denemesi/iyi-istem.txt`): sitenin ne olduğunu ve hedef kitleyi anlatıyor, 6 sorunun konusunu veriyor, mevcut sınıfları ve CSS değişkenlerini kullanmasını, JavaScript ve dış kaynak kullanmamasını, yazı boyutu, dokunma alanı ve kontrast değerlerini istiyor, çıktının sadece HTML ve CSS olmasını söylüyor.

Denetim listesi (her madde 1 puan):

| # | Kriter | Kötü istem | İyi istem (ilk hâli) | İyi istem (düzeltilmiş) |
|---|---|---|---|---|
| 1 | Mevcut sınıfları kullanıyor (`bolum`, `kap`, `h2`) | 0 | 1 | 1 |
| 2 | Renkler CSS değişkeninden, sabit renk yok | 0 | 1 | 1 |
| 3 | JavaScript ve dış kaynak yok | 0 | 1 | 1 |
| 4 | Anlamlı HTML (`details`/`summary`, tek `h1`) | 0 | 1 | 1 |
| 5 | Klavyeyle gezerken odak sitenin stiliyle görünüyor | 0 | 0 | 1 |
| 6 | Soru satırı en az 44 px, yazı en az 16 px | 0 | 0 | 1 |
| 7 | Kontrast en az 4.5:1 | 0 | 1 | 1 |
| 8 | 375 px genişlikte yatay taşma yok | 1 | 1 | 1 |
| 9 | Cevaplar açık ve güven veriyor | 0 | 1 | 1 |
| 10 | Sadece istenen parça, sayfanın yapısı bozulmuyor | 0 | 1 | 1 |
| | **Toplam** | **1 / 10** | **8 / 10** | **10 / 10** |

Kötü istemin kodunda sabit renkler (`lightblue`, `#999`, kontrast 1.86:1), `onclick` ile JavaScript, sayfada ikinci bir `h1`, 11 px yazı ve "Değişir.", "Evet var." gibi bilgi vermeyen cevaplar çıktı. Soruları klavyeyle açmak da mümkün değil.

## Denetim raporu

İyi istemin kodu `istem-denemesi/iyi-sonuc-ilk-hali.html` dosyasında duruyor. Siteye eklenip tarayıcıda ölçülünce bulunan hatalar:

| # | Hata | Etkisi | Düzeltme | Nasıl bulundu |
|---|---|---|---|---|
| 1 | CSS kuralları `.sss` diye yazılmış ama bölümde `sss` sınıfı yok, sadece `id` var | Hiçbir kural uygulanmadı: çerçeve yok, soru satırı 26 px, "+" simgesi yok | `<section>` etiketine `sss` sınıfı eklendi (soru satırı 26 px, düzeltince 50 px) | Tarayıcıda ölçüldü |
| 2 | Soru satırındaki odak çizgisi sitenin odak stilinden farklı: tarayıcının ince turuncu çizgisi (1 px) | Klavyeyle gezerken diğer bağlantılarla tutarsız, zor seçiliyor | `.sss summary:focus-visible` kuralı eklendi (3 px mavi) | Tab ile gezip ölçüldü |
| 3 | `list-style: none` Safari'deki üçgen işareti gizlemiyor | Safari'de "+" ile birlikte üçgen de görünebilir | `::-webkit-details-marker { display: none; }` eklendi | Kod incelemesi, Safari'de denenmedi |
| 4 | "+" ve "−" simgeleri ekran okuyucuya metin olarak okunabilir | Her soruda "artı" gibi gereksiz bir söz duyulabilir | `content: "+" / ""` ile simgeye boş alternatif metin verildi | Kod incelemesi, ekran okuyucuyla denenmedi |

Düzeltilmiş hâli sitede, `#sss` bölümünde. Bölüm eklenince art arda iki gri zemin oluşmasın diye form ve adres bölümlerinin zemin rengi değiştirildi, menüye "SSS" bağlantısı eklendi.

## Çalıştırma

`index.html` dosyasını tarayıcıda açmak yeterlidir. MAMP kullanılıyorsa klasörü `htdocs/hizlitamir` içine koyup `http://localhost:8888/hizlitamir/` adresi açılır.

Dış kaynak (CDN, font, resim) kullanılmamıştır.

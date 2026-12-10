<!-- guide.tr.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — kullanım kılavuzu

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html" selected>Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Görsellerde arayüzün İngilizce sürümü gösterilmektedir.*

*Kısa sürüm: [quick-start.tr.md](quick-start.tr.md)*

Green π, bir sitenin bütün sayfalarında aynı anda arama yapan bir Chrome uzantısıdır: görünen metne, HTML kaynağına, CSS seçiciye veya XPath'e göre arar.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## İçindekiler

1. [Nasıl çalışır](#nasıl-çalışır)
2. [Paneli açma](#paneli-açma)
3. [Panele genel bakış](#panele-genel-bakış)
4. [Site tarama](#site-tarama)
5. [Arama](#arama)
6. [Sonuçlarla çalışma](#sonuçlarla-çalışma)
7. [Sayfa menüsünden arama](#sayfa-menüsünden-arama)
8. [SEO denetimi](#seo-denetimi)
9. [Rapor ve kayıtlı sayfaları silme](#rapor-ve-kayıtlı-sayfaları-silme)
10. [Ayarlar](#ayarlar)
11. [Yararlı sorgular](#yararlı-sorgular)
12. [Gizlilik](#gizlilik)
13. [Bir sorun çıkarsa](#bir-sorun-çıkarsa)

## Nasıl çalışır

![Bir kez tarayın — dilediğiniz kadar arayın](images/how-it-works.svg)

1. **Tarama.** Uzantı sitenin site haritasını okur ve orada yer alan her sayfayı indirir.
2. **Kaydetme.** Sayfaların HTML'i cihazınızdaki tarayıcıda saklanır.
3. **Arama.** Her arama kayıtlı sayfalarda yapılır; bu yüzden hızlıdır ve siteyi yeniden yüklemez.

Sitenin içeriği değiştiğinde siteyi yeniden tarayın: yeni tarama kayıtlı sayfaların yerini alır.

## Paneli açma

Chrome araç çubuğundaki Green π simgesine tıklayın. Yan panel sayfanın yanında açılır. Simge görünmüyorsa Uzantılar menüsünü (yapboz simgesi) açın ve Green π'yi sabitleyin.

Uzantı varsayılan olarak İngilizcedir. Dili değiştirmek için panelin köşesindeki dişli düğmesine basın ve **Dil** listesinden dili seçin.

Diliniz listede yok mu ya da bir çeviride hata mı buldunuz? Green π'nin başka herhangi bir dile çevrilmesine yönelik önerilerinizi bekliyoruz: [lecosson@gmail.com](mailto:lecosson@gmail.com) adresine yazın.

Panel her zaman etkin sekmedeki siteyle çalışır. Başka bir sekmeye geçtiğinizde **Site** satırı da değişir.

## Panele genel bakış

![Yan panel](images/panel.svg)

| # | Bölüm | Ne işe yarar |
|---|-------|--------------|
| 1 | **İşlemler** | `Siteyi tara`, `SEO denetimi`, `Rapor`, `Günlüğü temizle`, `İşlemi durdur` |
| 2 | **Durum**, **Site**, **Son tarama**, **Taranan** | Uzantının o anda ne yaptığı, etkin sekmedeki site, sitenin ne zaman tarandığı ve kaç sayfanın kayıtlı olduğu |
| 3 | **Arama** | Arama türleri listesi, sorgu alanı ve `Ara` düğmesi |
| 4 | Konsol | İlerleme iletileri, bulunan sayfalar ve — sonuçlarla biten bir aramadan sonra — sonuç düğmeleri en sonda |
| 5 | Ayarlar | Köşedeki dişli düğmesi |

Dar panelde denetimler üstte, konsol alttadır. Paneli genişlettiğinizde yan yana dururlar.

Tarama veya arama sürerken denetimler devre dışıdır. Yalnızca `Günlüğü temizle` ve `İşlemi durdur` kullanılabilir.

## Site tarama

1. Sitenin herhangi bir sayfasını açın.
2. **Siteyi tara** düğmesine basın.

Uzantı `https://your-site/sitemap.xml` dosyasını okur, iç içe site haritalarını izler ve ardından sayfaları birer birer indirir. **Taranan** satırı ilerlemeyi gösterir, örneğin `57 / 128`. Konsolda her sayfa, en sonda da `✅ Tamamlandı, kaydedilen sayfa: 128 / 128` iletisi görünür.

Bilmenizde yarar var:

- **Yalnızca site haritasındaki sayfalar taranır.** Orada yer almayan bir sayfa kaydedilmez ve bulunamaz.
- **HTML, sunucunun gönderdiği hâliyle kaydedilir.** JavaScript'in tarayıcıda sonradan eklediği içerik kayıtta yoktur.
- **Yeni tarama, bu sitenin eski sayfalarının yerini alır.** Site haritası boşsa veya okunamıyorsa eski sayfalar korunur.
- **Tarama siteyi yormaz.** Sayfalar arasında bir bekleme vardır ([Ayarlar](#ayarlar) bölümüne bakın). Site "çok fazla istek" (HTTP 429) yanıtını verirse uzantı bekler ve yeniden dener. Yanıt gelmeyen istek 30 saniye sonra durdurulur.
- **Taramayı durdurabilirsiniz.** `İşlemi durdur` düğmesine basın. O ana kadar kaydedilen sayfalar kalır.
- Sıkıştırılmış site haritaları (`.xml.gz`) desteklenir.

## Arama

**Arama** etiketinin yanındaki listeden arama türünü seçin, sorguyu yazın ve Enter'a ya da `Ara` düğmesine basın.

![Arama türleri](images/search-types.svg)

| Tür | Nerede aranır | Örnek sorgu | Hangi sayfaları bulur |
|-----|---------------|-------------|-----------------------|
| **metin** | Sayfanın etiketsiz metni | `free shipping` | ziyaretçinin bu sözcükleri gördüğü sayfalar |
| **metin Regex** | Aynı metin, düzenli ifadeyle | `\d+ items? left` | metni kalıba uyan sayfalar |
| **kaynak** | Ham HTML: etiketler, öznitelikler, yorumlar, betikler | `gtm.js` | HTML'inde bu dize geçen sayfalar |
| **kaynak Regex** | Ham HTML, düzenli ifadeyle | `<meta name="robots"[^>]*noindex` | HTML'i kalıba uyan sayfalar |
| **CSS** | Öğeler, `document.querySelectorAll()` gibi | `img:not([alt])` | seçiciye uyan en az bir öğe bulunan sayfalar |
| **XPath** | Öğeler, XPath 1.0 ifadesiyle | `//h2[not(preceding::h1)]` | ifadenin en az bir düğüm seçtiği sayfalar |

Ayrıntılar:

- **metin** ve **kaynak** büyük-küçük harf ayırmaz: `Price` sorgusu `price` ve `PRICE` yazımlarını da bulur. Düzenli ifadeler de harf ayrımı yapmaz.
- **Sorgu siz yazarken denetlenir.** Hatalı bir CSS seçici, XPath ifadesi veya düzenli ifade kırmızıyla vurgulanır, açıklaması gösterilir ve arama başlamaz.
- **Türü değiştirdiğinizde sorgu alanda kalır.** Bir metin yazdınız ve onu kaynakta mı aramak istiyorsunuz? Türü değiştirmeniz yeterli.
- **Bulunan her sayfa konsolda iki satır kaplar**: bağlantı, altında da başlık ve parantez içinde eşleşme sayısı. Uzun bir bağlantı veya başlık üç noktayla kısaltılır. Bağlantıya tıkladığınızda sayfa yeni sekmede açılır. **metin** aramasından sonra açılan sayfa bulunan sözcüklere kaydırılır.
- **CSS ve XPath öğelerin kendisini gösterebilir.** Bu deneysel bir özelliktir, bkz. [Deneysel özellikler](#deneysel-özellikler). Açıkken arama satırının altında **Düğüm ara** kutusu görünür.
- **Arama sürerken paneli açık tutun.** Paneli kapatmak aramayı durdurur.

### Arama geçmişi

Bu arama türündeki önceki sorgularınızı görmek için sorgu alanına tıklayın; süzmek için yazmaya başlayın. Ok tuşlarıyla listede gezinir, Enter ile seçersiniz.

Tek bir sorguyu kaldırmak için satırındaki çarpıya tıklayın veya satırı vurgulayıp Shift+Delete'e basın. Hepsini kaldırmak için [Ayarlar](#ayarlar) bölümünü kullanın.

## Sonuçlarla çalışma

Arama bir şey bulduğunda, sonuç düğmeleri konsolun en sonunda, bulunan sayfaların altında görünür:

| Düğme | Ne yapar |
|-------|----------|
| `Tümünü aç (N)` | Bulunan her sayfayı yeni bir sekmede açar. 10'dan fazla sayfa varsa önce sorar. |
| `URL'leri kopyala` | Adresleri her satıra bir tane olacak şekilde kopyalar. |
| `Tabloyu kopyala` | Bir tablo kopyalar: başlık, eşleşme, adres. Bir belgeye veya hesap tablosuna yapıştırdığınızda tablo olarak kalır. |
| `CSV olarak indir` | `search-results.csv` dosyasını indirir. |
| `düğümleri kopyala` | Yalnızca **Düğüm ara** açıkken yapılan aramadan sonra: bulunan tüm sayfaların tüm düğümlerini her satıra bir tane olacak şekilde kopyalar. |
| `sonucu kopyala` | Yalnızca **Son işleme** açıkken yapılan aramadan sonra: kodunuzun sonucunu her satıra bir öğe olacak şekilde kopyalar. |

Bu düğmeler, bir sonraki arama, bir sonraki tarama, `Günlüğü temizle` düğmesine tıklama ya da başka bir siteye geçiş yapılana kadar konsolun en sonunda kalır.

## Deneysel özellikler

İki özellik deneyseldir. İkisi de varsayılan olarak kapalıdır. Bunları [Ayarlar](#ayarlar) bölümünde, **Deneysel özellikler** kısmından açın:

- **Düğüm ara** — arama satırının altındaki **Düğüm ara** kutusu, yalnızca CSS ve XPath için;
- **Son işleme** — **Son işleme** kutusu, yalnızca **Düğüm ara** açıkken etkinleştirilebilir. **Düğüm ara** kapatılırsa **Son işleme** de kapanır.

Deneysel özellikler sonraki sürümlerde değişebilir veya kaldırılabilir.

### Düğüm ara

**Düğüm ara** kutusu açıkken konsol, bulunan her sayfanın altında bulunan öğeleri (düğümleri) listeler:

- bir öğe kendi HTML'i olarak gösterilir, örneğin `<a href="/about">About</a>`;
- XPath için bir öznitelik değerini gösterir, örneğin `//a/@href` için `https://example.com`; bir metin düğümü ise metnini gösterir;
- her öğe tek satırdır; uzun bir öğe konsolda üç noktayla kısaltılır, ancak `düğümleri kopyala`, `Tabloyu kopyala` ve CSV dosyasında tam olarak gösterilir;
- konsol, bir sayfanın ilk 10 öğesini gösterir ve kaç tane daha olduğunu belirtir.

**Sınırlar — lütfen okuyun.** Bir arama çok sayıda düğüm bulabilir (örneğin büyük bir sayfada `div`), bu yüzden uzantı sonucu şu sınırlar içinde tutar:

- **sayfa başına en fazla 1000 düğüm** — sayfanın geri kalan düğümleri tutulmaz;
- **her düğüm en fazla 10000 karakter** — daha uzun bir düğüm üç noktayla kısaltılır;
- konsolda her sayfanın ilk 10 düğümü gösterilir; her biri 500 karaktere kırpılır.

Kutu açıkken `Tabloyu kopyala` ve CSV dosyası her düğüm için bir satır içerir ve sayfa verileri her satırda tekrar eder.

### Son işleme

**Son işleme**, arama her sayfayı denetledikten sonra bulunan bütün düğümleri tek seferde işleyen kendi JavaScript kodunuzu yazmanızı sağlar. Sonucu, düğümlerin listesinin yerini alır.

Metin alanına yalnızca fonksiyonun gövdesini yazın. Uzantı onu şöyle sarar:

```
function postprocess(found) {
    ...your code...
}
```

`found`, `{ url, node }` nesnelerinden oluşan bir dizidir: sayfanın adresi ve orada bulunan bir düğüm. Dizi, bulunan bütün sayfaların düğümlerini sayfaların sırasıyla içerir. Fonksiyonun döndürdüğü değer (`return`) sonuçtur. Dizi olmayan bir sonuç tek bir öğe sayılır.

Örnekler:

```
return found.map(({url, node}) => url + " " + node.outerHTML);
```

```
return [...new Set(found.map(({node}) => node.outerHTML))];
```

```
return found.map(({url}) => url);
```

Bilmeniz gerekenler:

- **Kod bir kez çalışır**: arama bittiğinde, tüm sayfaların düğümleri üzerinde.
- **Düğümleri değil, dizeleri karşılaştırın.** Aynı HTML'e sahip iki düğüm kod için iki ayrı nesnedir; bu yüzden düğümlerden oluşan bir `Set` yinelenenleri kaldırmaz. Bunun yerine `node.outerHTML` kullanın (bir öznitelik için `node.value`).
- **Sonuç, sayfa listesinden sonra gösterilir**: konsol sonucun ilk 10 satırını gösterir, `✅ Son işleme sonucu: N` satırı ise toplamı verir. `sonucu kopyala` tüm satırları kopyalar: her biri en fazla 10000 karakterli, en fazla 100000 satır.
- **Düğümler için Düğüm ara'daki aynı sınırlar geçerlidir**: sayfa başına en fazla 1000 düğüm.
- **Kod, siz yazarken denetlenir.** Sözdizimi hatası alanın altında gösterilir ve o hata varken arama başlamaz.
- **Kodun çalışması sırasındaki bir hata** (örneğin `found[0].node.foo.bar`) aramayı durdurur ve konsolda gösterilir.
- **Kod en fazla 30 saniye çalışabilir.** Daha uzun süren çalışma bir iletiyle durdurulur.
- **Bellek.** Bulunan her sayfanın düğümleri, arama bitene kadar bellekte tutulur. Neredeyse her sayfayla eşleşen bir sorgu içeren çok büyük bir sitede bu çok bellek kullanabilir; böyle bir durumda daha dar bir sorgu kullanın.
- **Kod ağa erişemez.** Uzantının ayrı bir sayfasında çalışır; internete de siteye de erişimi yoktur.

## Sayfa menüsünden arama

![Sayfanın bağlam menüsünden arama](images/context-menu.svg)

Taranmış bir sitenin sayfasında sağ tıklayın:

| Neye sağ tıklanır | Menü öğesi | Ne aranır |
|-------------------|------------|-----------|
| Seçili bir metne | `Bu sitede "…" ara` | Metin, **metin** aramasıyla |
| Bir bağlantıya | `Buraya bağlantı veren sayfaları bul` | Bağlantının adresi, **kaynak** aramasıyla |
| Bir görsele | `Bu görselin geçtiği sayfaları bul` | Görselin adresi, **kaynak** aramasıyla |

Panel açılır, arama türü ve sorgu doldurulur ve arama başlar. Aynı siteye giden bir bağlantıda yalnızca yol aranır (`/about`), çünkü aynı bağlantı HTML'de farklı biçimlerde yazılmış olabilir.

## SEO denetimi

Geçerli sitenin taranan tüm sayfalarını yaygın sorunlar açısından tek seferde denetlemek için **SEO denetimi** düğmesine basın. Hiçbir şey indirilmez: denetim, son taramada kaydedilen sayfaları okur.

Konsolda her denetim için, sorunun bulunduğu sayfa sayısını gösteren bir satır görünür:

- başlık yok, boş veya 60 karakterden uzun;
- meta açıklama yok veya boş;
- H1 başlığı yok ya da birden fazla;
- sayfa dizine eklemeye kapalı (noindex);
- canonical bağlantısı, sayfa dili (`html lang`) veya viewport meta etiketi yok;
- alt metni olmayan görseller, metni olmayan bağlantılar, `http://` üzerinden yüklenen kaynaklar.

Satırdaki `sayfaları göster` düğmesi o sorun için normal aramayı çalıştırır: sayfalar konsolda görünür; konsolun sonundaki düğmelerle onları açabilir, kopyalayabilir veya dışa aktarabilirsiniz. Denetimin sorgusu arama alanına yazılır; böylece nasıl çalıştığını görebilir ve değiştirebilirsiniz.

## Rapor ve kayıtlı sayfaları silme

Kayıtlı bütün siteleri görmek için **Rapor** düğmesine basın: sitenin adresi, sayfa sayısı ve son taramanın tarihi gösterilir.

Her satır `✕ sil` düğmesiyle başlar. Bu düğme o sitenin kayıtlı sayfalarını cihazınızdan siler.

## Ayarlar

Panelin köşesindeki dişli düğmesi ayarları açar:

- **Dil** — panelin, sayfa menüsündeki öğelerin ve panelden açıldığında bu kılavuzun dili. Varsayılan dil İngilizcedir.
- **Taramada sayfalar arası bekleme (ms)** — sayfalar arasındaki bekleme süresi. Varsayılan değer 100'dür. Site yavaşsa veya istekleri reddetmeye başlarsa bu değeri artırın.
- **Tarama bitince bildir** — tarama bittiğinde bir sistem bildirimi gösterir. Chrome, bu ayarı açtığınızda bir kez izninizi ister.
- **Karşılama mesajını gizle** — panel açıldığında hızlı başlangıç metni artık konsola yazdırılmaz. Hızlı başlangıç metninin altındaki **Bu mesajı bir daha gösterme** düğmesi de aynı işi yapar.
- **Arama geçmişi** — `temizle` düğmesi hatırlanan bütün sorguları kaldırır.
- **Deneysel özellikler** — [Düğüm ara ve Son işleme](#deneysel-özellikler) anahtarları. İkisi de varsayılan olarak kapalıdır.
- Bu kılavuzun, Gizlilik politikasının ve değişiklik listesinin bağlantıları.

## Yararlı sorgular

**İçerik**

| Görev | Tür | Sorgu |
|-------|-----|-------|
| Eski bir ürün adının geçtiği sayfalar | metin | `Old Name` |
| Herhangi bir biçimde telefon numarası içeren sayfalar | metin Regex | `\+?\d[\d\s().-]{8,}\d` |
| Yanlışlıkla "lorem ipsum" kalmış sayfalar | metin | `lorem ipsum` |

**SEO**

| Görev | Tür | Sorgu |
|-------|-----|-------|
| Alternatif metni olmayan görseller | CSS | `img:not([alt])` |
| Dizine eklenmeye kapatılmış sayfalar | CSS | `meta[name="robots"][content*="noindex"]` |
| Birden fazla h1 bulunan sayfalar | XPath | `//h1[2]` |
| h2 başlığının ilk h1'den önce geldiği sayfalar | XPath | `//h2[not(preceding::h1)]` |
| `rel` olmadan yeni sekmede açılan bağlantılar | CSS | `a[target="_blank"]:not([rel])` |

**Geliştirme ve test**

| Görev | Tür | Sorgu |
|-------|-----|-------|
| Belirli bir betiği yükleyen sayfalar | kaynak | `analytics.js` |
| Hâlâ eski bir CSS sınıfını kullanan sayfalar | CSS | `.old-banner` |
| Satır içi stil kullanan sayfalar | CSS | `[style]` |
| Belirli bir sayfaya bağlantı veren sayfalar | kaynak | `/old-page` |
| action özniteliği olmayan formlar | CSS | `form:not([action])` |

## Gizlilik

Kayıtlı sayfalar, arama geçmişi ve ayarlar yalnızca tarayıcınızda saklanır. Uzantının sunucusu yoktur ve hiçbir yere hiçbir şey göndermez: yalnızca taradığınız sitenin sayfalarını indirir.

Ayrıntılar: [Gizlilik politikası](https://lecosson.github.io/001-green-pi-policy/) (İngilizce). Her sürümdeki yenilikler: [Yenilikler](https://lecosson.github.io/002-green-pi-changes/) (İngilizce).

## Bir sorun çıkarsa

| Ne görüyorsunuz | Ne yapmalı |
|-----------------|------------|
| `Bu site için taranmış sayfa yok, önce taramayı başlatın.` | `Siteyi tara` düğmesine basın, sonra yeniden arayın. |
| Tarama başlar başlamaz `❌ Yüklenemedi: HTTP 404` | Sitede `/sitemap.xml` yok. Böyle bir site şimdilik taranamaz. |
| `Taranacak bir şey yok, önceden kaydedilen sayfalar korunuyor` | Site haritasında hiç sayfa yok. |
| Bir sayfa var ama hiç bulunmuyor | Sayfa site haritasında yok ya da içeriği JavaScript ile ekleniyor. |
| **Site** satırı boş | Etkin sekme bir web sitesi değil (örneğin tarayıcının ayarlar sayfası). Sitenin bir sayfasını açın. |
| Sorgu alanı kırmızı | Seçicide, ifadede veya kalıpta hata var: alanın altındaki iletiyi okuyun. |
| `⚠ Meşgul: …` | Başka bir işlem sürüyor. Bitmesini bekleyin veya `İşlemi durdur` düğmesine basın. |
| Tarama sırasında çok sayıda `⚠ HTTP 429` satırı | Site istekleri sınırlıyor. [Ayarlar](#ayarlar) bölümünden beklemeyi artırın ve yeniden tarayın. |
| `❌ Son işleme kodu başarısız oldu: …` | Kodda bir hata var. İletide hangisi olduğu yazar. Kodu düzeltin ve yeniden arayın. |
| `❌ Son işleme kodu 30 s'den uzun sürdü ve durduruldu` | Kod çok uzun çalışıyor, genellikle hiç bitmeyen bir döngü. Basitleştirin. |
| Ayarlardaki **Son işleme** kutusu gri | Önce **Düğüm ara** seçeneğini açın. |

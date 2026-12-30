# Masal Kutusu

**Ozan Ali Bugaoğlu · Programlamaya Giriş · Final Projesi**

Masal Kutusu, sekiz Türk masalını bir araya getiren bir okuma ve dinleme sitesidir. Okur bir masal seçebilir, okurken karşılaştığı sözcüklerin anlamına bakabilir ve masalın sonunda kısa bir test çözebilir. Masalların hangi kelimelerle anlatıldığını merak edenler, kelime bulutlarını inceleyebilir ve iki masalı karşılaştırabilir.

## Siteyi açma

1. [Proje deposunda](https://github.com/ozanbuga/masal-kutusu-final) **Code → Download ZIP** seçeneğiyle tüm dosyaları indirin.
2. ZIP dosyasının tamamını bir klasöre çıkarın.
3. Çıkardığınız klasörde [masalkutusu.html](./masalkutusu.html) dosyasını Chrome veya başka bir güncel tarayıcıda açın.

Sekiz JPG dosyası ile `sesler` ve `grafikler` klasörlerini HTML dosyasının yanında tutun. Siteyi kullanmak için Python kurulumu veya Colab defterini yeniden çalıştırmak gerekmez. Vikisözlük’ten güncel tanım almak için internet bağlantısı gerekir.

**İsteğe bağlı yerel sunucu**  
Python kuruluysa proje klasöründe bir terminal açıp aşağıdaki komutu çalıştırabilirsiniz.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Ardından [Masal Kutusu’nu yerel sunucuda açın](http://127.0.0.1:8000/masalkutusu.html).

## Vizeden finale

Vize projesindeki sekiz masalı, görselleri, içindekiler menüsünü, başlık aramasını ve tür filtrelerini korudum. Finalde açılış ekranına bir kütüphane ekledim. Her kartta masalın görseli, kısa tanıtımı, türü ve tahmini okuma süresi yer alıyor. Böylece okur masalı açmadan önce seçim yapabiliyor.

Kitap sayfasını andıran krem zemin, bordo ayrıntılar, kilim motifleri ve Georgia yazı tipi yeni bölümlerde de devam ediyor. Küçük ekranlarda kartlar ve okuma alanı ekran genişliğine göre yeniden düzenleniyor.

| Bölüm | Kullanım |
| --- | --- |
| Kütüphane | Başlığa göre arama yapın, tür seçin veya **Bana bir masal seç** düğmesini kullanın. |
| Favoriler ve geçmiş | Kalp simgesiyle masal kaydedin. Favorileri, okuma geçmişini, okunanları ve henüz okunmayanları ayrı ayrı listeleyin. |
| Okuma | Kaldığınız yerden devam edin, okundu işaretini değiştirin veya filtrelenmiş listedeki önceki ve sonraki masala geçin. |
| Okuma ayarları | Yazı boyutunu, yazı tipini ve satır aralığını değiştirin. Kâğıt, Sepya ve Gece temalarını ya da tam ekranı deneyin. |
| Dinleme | **Dinle** düğmesiyle kaydı başlatın. Duraklatabilir, devam edebilir, zaman çubuğunda ileri geri gidebilir veya kaydı durdurabilirsiniz. |
| Sözlük | Altı çizili bir kelimeyi seçin ya da arama alanına başka bir sözcük yazın. |
| Masal sonu | Masaldan çıkarılacak dersi okuyun. Üç soruluk testi çözün, yanıtlarınıza ilişkin geri bildirimi ve puanınızı görün. Testi tekrar çözebilirsiniz. |
| Masalın dilini keşfet | Kelime ve cümle sayılarını, anahtar kelimeleri, grafikleri ve yorumları inceleyin. Görselleri büyütmek için üzerlerine tıklayın. |
| Karşılaştır | İki farklı masal seçerek uzunluklarını, kelime kullanımını ve karşılaştırma yorumunu inceleyin. |

Okuma ilerlemesi, favoriler ve ayarlar tarayıcının yerel depolama alanında (`localStorage`) tutulur. Kayıtlarınıza dönmek için aynı tarayıcıyı ve aynı açılış yöntemini kullanın. Tarayıcı verileri temizlendiğinde bu kayıtlar da silinebilir.

## Dosya yapısı

Depoda ana dizindeki 12 dosya, 17 SVG ve 9 MP3 ile birlikte toplam **38 dosya** bulunur.

| Dosya veya klasör | İçerik |
| --- | --- |
| [masalkutusu.html](./masalkutusu.html) | Masal metinleri, HTML sayfa yapısı, CSS stilleri, JavaScript işlevleri, SVG simgeler, sözlük bağlantısı ve gömülü analiz sonuçları |
| [Masal-Kutusu.ipynb](./Masal-Kutusu.ipynb) | Google Colab’da kullanılan Python kodları, masal metinleri, analiz çıktıları ve yorumlar |
| [masal-analizi.json](./masal-analizi.json) | Sayısal sonuçlar, grafikler, kelime bulutları, okuma süreleri ve 28 karşılaştırma |
| [README.md](./README.md) | Kurulum, kullanım ve proje açıklamaları |
| Ana dizindeki 8 JPG | Masalların kapak ve okuma sayfası görselleri |
| [grafikler/](./grafikler/) | Her masal için bir kelime sıklığı grafiği ve bir kelime bulutu, ayrıca tüm masallar için bir uzunluk grafiği |
| [sesler/](./sesler/) | Kadın anlatıcıyla yapay zekâ kullanılarak oluşturulan MP3 kayıtları |

### Masal ve dosya eşleştirmesi

Tablodaki numaralar ses kayıtlarında ve grafik dosyalarında aynı masalı gösterir. Örneğin Billur Köşk’ün grafiği `grafikler/2-grafik.svg`, kelime bulutu `grafikler/2-bulut.svg` dosyasındadır. Sekiz masalın uzunluklarını [genel.svg](./grafikler/genel.svg) birlikte gösterir.

| No | Masal | Görsel | Ses kaydı |
| --- | --- | --- | --- |
| 1 | Keloğlan ve Sihirli Tas | `keloglan.jpg` | `1.mp3` |
| 2 | Billur Köşk | `billur-kosk.jpg` | `2.mp3` |
| 3 | Nardaniye Hanım | `nardaniye.jpg` | `3.mp3` |
| 4 | Tembel Ahmet | `tembel-ahmet.jpg` | `4.mp3` ve `4-son.mp3` |
| 5 | Yedi Başlı Ejderha | `ejderha.jpg` | `5.mp3` |
| 6 | Sabır Taşı | `sabir-tasi.jpg` | `6.mp3` |
| 7 | Üç Turunçlar | `uc-turunclar.jpg` | `7.mp3` |
| 8 | Altın Bülbül | `altin-bulbul.jpg` | `8.mp3` |

**Tembel Ahmet** iki kayıt içerir. **Dinle** ile ilk kayıt açılır. Ekrandaki “Üç dilek” bölümünün ardından **Son bölümü dinle** düğmesi ikinci kaydı oynatır. Bu yüzden sekiz masal için dokuz MP3 bulunur.

## Google Colab ile metin analizi

[Masal-Kutusu.ipynb](./Masal-Kutusu.ipynb) dosyasını indirip [Google Colab](https://colab.research.google.com/) üzerinden yükleyin. Altı kod hücresini sırayla çalıştırın. Masal metinleri ilk hücrede yer alır. Ayrıca bir metin dosyası yüklemeniz gerekmez.

1. **Metinleri alma.** BeautifulSoup ile sekiz masalın HTML içindeki paragraf ve alıntılarını seçtim. Başlıkları, menüleri ve süre etiketlerini sayımın dışında tuttum.
2. **Temizleme ve sayım.** Python’un `re` modülüyle metinleri kelimelere ve cümlelere ayırdım. Türkçedeki I ve İ dönüşümlerini dikkate aldım. `Counter` ile tekrarları saydım, pandas ile sonuçları tabloya aktardım. Toplam kelime sayısına tüm sözcükleri dahil ettim. Sıklık ve anahtar kelime analizinde “bir”, “bu” ve “ve” gibi yaygın sözcükleri eledim.
3. **Anahtar kelimeler.** scikit-learn içindeki `TfidfVectorizer` ile her masal için beş anahtar kelime belirledim. TF-IDF, bir kelimenin o masalda ne kadar sık geçtiğini ve diğer masallara ne kadar yayıldığını birlikte değerlendirir.
4. **Görselleştirme.** Her masalda en sık kullanılan on kelimeyi çubuk grafikle gösterdim. WordCloud ile kelime bulutlarını, Python ile SVG grafiklerini oluşturdum. Tüm masalların uzunluklarını ortak bir grafikte karşılaştırdım.
5. **Yorumlama.** Öne çıkan sözcüklerin masaldaki sahnelerle ve anlatım biçimiyle ilişkisini inceledim.
6. **Karşılaştırma ve dışa aktarma.** `itertools.combinations` ile sekiz masaldan 28 farklı ikili karşılaştırma oluşturdum. Dakikada 150 kelime üzerinden tahmini okuma sürelerini saniye cinsinden hesapladım. Sonuçları `json` modülüyle `masal-analizi.json` dosyasına kaydettim.

### Sonuçlar sitede nasıl kullanılıyor?

Masal kartlarındaki süreler okurun seçim yapmasına yardımcı olur. Bu değerler metin uzunluğundan hesaplanır. Ses kayıtlarının oynatma süresi farklı olabilir. Okuma sayfasında **Masalın dilini keşfet** bölümü seçilen masalın sonuçlarını, **Karşılaştır** bölümü ise iki masalın verilerini birlikte gösterir.

Örneğin Keloğlan ve Sihirli Tas 162, Üç Turunçlar 131 kelimeden oluşur. Tembel Ahmet ve Sabır Taşı ise 150’şer kelime olmasına rağmen sırasıyla 120 ve 118 farklı kelime biçimi içerir. Çekim ekleri korunduğu için “tas” ve “tası” ayrı sayılır. Bu nedenle iki kelimelik fark tek başına bir masalın söz varlığının daha zengin olduğunu göstermez.

Analizler ve görseller Colab’da hazırlanır. Sitedeki JavaScript, HTML içindeki `colabVerisi` bölümüne kaydedilmiş JSON verisini okur. Metinler güncellenirse Colab defterindeki metinleri ve yorumları da güncellemek, hücreleri yeniden çalıştırmak ve yeni sonuçları JSON dosyasına, HTML içindeki `colabVerisi` alanına ve `grafikler` klasörüne aktarmak gerekir.

## Vikisözlük API entegrasyonu

Masallarda geçen sözcüklerin anlamına okuma ekranından ulaşılabilmesi için Türkçe Vikisözlük’ün MediaWiki API’sini kullandım.

**Denemek için** Billur Köşk’ü açıp ikinci paragraftaki **şehzade** kelimesine tıklayın. Ardından sözlükte **padişah** yazıp **Ara** düğmesine basın.

- **Masaldaki anlamı** seçili kelimeler için metnin bağlamına göre hazırlanmış kısa açıklamadır.
- **Vikisözlük** arama sırasında API’den alınan Türkçe tanımdır. Bağlama uygun karşılık bulunamadığında başka bir kullanım “Farklı bir anlam” etiketiyle gösterilebilir.

JavaScript’teki `kelimeAnlaminiGetir` fonksiyonu sözcüğü Türkçe küçük harfe dönüştürür ve `fetch` ile API’ye gönderir. Yanıt JSON olarak okunur. `turkceTanim` fonksiyonu `query.pages[0].extract` alanındaki metinden Türkçe açıklamayı seçer. Kullanıcı sözlük maddesinin tamamına kaynak bağlantısından ulaşabilir.

İsteği incelemek için tarayıcının geliştirici araçlarında **Network → Fetch/XHR** bölümünü açıp bir kelime arayın. `api.php` isteğinin **Preview** bölümünde dönen veriyi görebilirsiniz.

[Örnek API sorgusu](https://tr.wiktionary.org/w/api.php?action=query&format=json&formatversion=2&origin=*&prop=extracts&explaintext=1&titles=%C5%9Fehzade) · [Vikisözlük katkıda bulunanlar](https://tr.wiktionary.org/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

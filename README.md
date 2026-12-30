# Masal Kutusu
Ozan Ali Bugaoğlu · Programlamaya Giriş

Klasörü çıkartıp masalkutusu.html dosyasını açın. Sekiz JPG aynı dizinde kalmalı. CSS, JavaScript ve Colab sonuçları sayfaya gömülüdür. Okuma geçmişi ve favoriler tarayıcının yerel depolama iznine bağlıdır. Tutarlı bir adres için klasörde python -m http.server 8000 çalıştırıp http://localhost:8000/masalkutusu.html adresini de kullanabilirsiniz.

## Vizeden finale
Aynı sekiz article, yerel görseller, filtre nitelikleri, 768 px kırılımı ve kitap tipografisi korundu. Kütüphane ve yan menü aynı arama ve tür kontrollerini kullanıyor. Masal sonunda ders, test, okundu işareti ve analiz bulunur. Metnin sonuna gelindiğinde masal okundu olarak kaydedilir. Bu işaret elle de değiştirilebilir. Yalnızca %1–99 arası kayıtlar devam önerisinde görünür. Önceki ve sonraki masal düğmeleri seçili filtrelere uyar. Kaldığın yer, metin sonuna göre kaydırma yüzdesidir. Dinle düğmesi her masal için yerel MP3 kaydını açar. Altı masalın kaydı tamdır. Tembel Ahmet’te üç dilek metin olarak görünür ve Son bölümü dinle düğmesi 4-son.mp3 kaydını açar. Üç Turunçlar’ın son paragrafı ekranda okunur. Tüm kayıtlarda aynı kadın anlatıcı kullanıldı. Kayıtlar yapay zekâ ile seslendirildi. Tüm MP3 dosyalarını sesler klasöründe tutun. HTML audio öğesi oynatma, duraklatma ve zaman çubuğuyla ileri geri sarma işlemlerini yapar. Durdur düğmesi veya masal değişimi oynatıcıyı sıfırlar. Dokuz MP3 dosyasını sesler klasöründe tutun.

## Analiz
Masal-Kutusu.ipynb dosyasını Google Colab’a yükleyip bütün hücreleri çalıştırın. Defterde vizenin sekiz article bölümü yer alır. BeautifulSoup yalnızca p ve blockquote içeriğini alır. Metin değişirse ilk hücredeki HTML’yi güncelleyin. pandas, Counter, TF-IDF ve WordCloud ile üretilen sonuçlar masal-analizi.json dosyasına yazılır. Bu dosyanın içeriği HTML’de colabVerisi kimliğini taşıyan JSON bölümünde yer alır. Grafikler ayrıca grafikler klasöründe yer alır. SVG üretimi Colab’da yapılır. Site hazır çıktıları gösterir. Altıncı hücrede 28 farklı masal çifti için karşılaştırma metinleri ve dakikada 150 kelime varsayımıyla tahmini okuma süreleri hazırlanır. Site seçilen çifte ait sonucu doğrudan gösterir. Metinleri güncellerseniz beşinci hücredeki yorumları da yeni sonuçlarla karşılaştırın.

## Sözlük
Okurun metinden ayrılmadan eski sözcükleri anlayabilmesi için Türkçe Vikisözlük’ün MediaWiki API’sini seçtim. Kullanıcı, metindeki işaretli kelimelere dokunabilir veya kendi sözcüğünü yazabilir. Süre aşımında yerel açıklamalar korunur.

Billur Köşk’ü açıp Sözlük düğmesine veya altı çizili şehzade sözcüğüne basın. İnternet gerekir. fetch ile Türkçe Vikisözlük MediaWiki API’sine aranan kelime gönderilir. Gelen JSON içinden query.pages ve extract okunur. Türkçe tanımlar taranır. Birden fazla anlamı olan mükellef, tüy, kurban ve turunç için bağlama uygun sözcükler aranır. Masalda geçen anlam bulunamazsa başka bir kullanım “Farklı bir anlam” etiketiyle gösterilebilir. Örneğin “mükellef sofra” ifadesindeki özenle hazırlanmış anlamı ile sözlükteki yükümlü anlamını bu şekilde ayırıyorum. Sekiz seçili kelimenin “Masaldaki anlamı” açıklaması yerel olarak hazırlanmıştır. “Vikisözlük” etiketli tanım API yanıtından gelir. Sözlük bağlantısı kaynak maddeyi açar.

[Örnek sorgu](https://tr.wiktionary.org/w/api.php?action=query&format=json&formatversion=2&origin=*&prop=extracts&explaintext=1&titles=%C5%9Fehzade) · [Vikisözlük katkıda bulunanlar](https://tr.wiktionary.org/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Kontrol
Kütüphanede SABIR arayın. Anadolu Masalı filtresinde Sabır Taşı kalmalı. Bir masalı favoriye ekleyip yenileyin. Mobilde masalı açın, aşağı kaydırın, kütüphaneye dönüp devam edin. Testi hem doğru hem yanlış yanıtlarla tamamlayın. Karşılaştır bölümünde iki farklı masal seçin. İnternet kapalıyken kitap içeriği ve Colab grafikleri açılmalı.

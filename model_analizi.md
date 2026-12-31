GÖREV 2 – MODEL PERFORMANS ANALİZİ

1. Model Test Sonuçları

Kampüs yön tabelalarını tanımak için kullanılan yapay zekâ modelinin altı test sonucu incelenmiştir.

Örnek	Gerçek Sınıf	Tahmin Edilen Sınıf	Güven Skoru	Sonuç
1	K	K	%93	Doğru
2	L	K	%84	Yanlış
3	O	O	%92	Doğru
4	K	L	%55	Yanlış
5	L	L	%95	Doğru
6	O	K	%52	Yanlış

Doğru Tahminler

* Örnek 1: Gerçek sınıf K, tahmin K.
* Örnek 3: Gerçek sınıf O, tahmin O.
* Örnek 5: Gerçek sınıf L, tahmin L.

Toplam doğru tahmin sayısı: 3.

Yanlış Tahminler

* Örnek 2: Gerçek sınıf L, tahmin K.
* Örnek 4: Gerçek sınıf K, tahmin L.
* Örnek 6: Gerçek sınıf O, tahmin K.

Toplam yanlış tahmin sayısı: 3.

2. Accuracy (Doğruluk Oranı) Hesaplama

Accuracy, modelin yaptığı tüm tahminler içerisindeki doğru tahminlerin oranını gösterir.

Formül:

Accuracy = Doğru Tahmin Sayısı / Toplam Tahmin Sayısı

Verileri yerine yerleştirelim:

Accuracy = 3 / 6

Accuracy = 0,50

Accuracy = %50

Sonuç: Modelin doğruluk oranı %50’dir. Model, altı örneğin üç tanesini doğru sınıflandırmıştır.

3. Laboratuvar (L) Sınıfı İçin Precision Hesaplama

Bu çalışmada öğrencinin hedef sınıfı Laboratuvar (L) olduğu için Precision hesabı L sınıfı üzerinden yapılmıştır.

Precision, modelin belirli bir sınıf olarak tahmin ettiği örneklerin ne kadarının gerçekten o sınıfa ait olduğunu gösterir.

Öncelikle kullanılan kavramlar:

* TP (True Positive): Gerçek sınıfı L olan ve model tarafından L tahmin edilen örnek.
* FP (False Positive): Gerçek sınıfı L olmayan ancak model tarafından L tahmin edilen örnek.
* FN (False Negative): Gerçek sınıfı L olan ancak model tarafından L tahmin edilmeyen örnek.
* TN (True Negative): Gerçek sınıfı L olmayan ve model tarafından L tahmin edilmeyen örnek.

Örneklerin L sınıfına göre değerlendirilmesi

Örnek	Gerçek Sınıf	Tahmin	L Sınıfı Açısından
1	K	K	TN
2	L	K	FN
3	O	O	TN
4	K	L	FP
5	L	L	TP
6	O	K	TN

Hesaplanan değerler:

* TP = 1
* FP = 1
* FN = 1
* TN = 3

Precision formülü:

Precision = TP / (TP + FP)

Değerleri yerine yerleştirelim:

Precision = 1 / (1 + 1)

Precision = 1 / 2

Precision = 0,50

Precision = %50

Sonuç: Modelin Laboratuvar (L) sınıfı için Precision değeri %50’dir. Modelin L olarak tahmin ettiği iki örnekten yalnızca biri gerçekten Laboratuvar sınıfına aittir.

4. Güven Skorlarına Göre İnsan Kontrolü

Sistemde güven skoru %80 ve üzerinde olan tahminler otomatik kabul edilmektedir. %80’in altında kalan tahminler insan kontrolüne gönderilmektedir.

Örnek	Güven Skoru	Sistem Kararı
1	%93	Otomatik kabul
2	%84	Otomatik kabul
3	%92	Otomatik kabul
4	%55	İnsan kontrolü
5	%95	Otomatik kabul
6	%52	İnsan kontrolü

İnsan kontrolüne gönderilecek örnekler: 4 ve 6.

Bu örneklerin güven skorları %80’in altında olduğu için otomatik kabul edilmemeleri gerekir.

5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Yüksek güven skoruna sahip olmasına rağmen yanlış tahmin yapılan örnek 2’dir.

* Gerçek sınıf: L (Laboratuvar)
* Tahmin edilen sınıf: K (Kütüphane)
* Güven skoru: %84
* Sonuç: Yanlış tahmin.

Model, tahminine %84 oranında güvenmesine rağmen tabelayı yanlış sınıflandırmıştır.

6. Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?

Yapay zekâ modellerinin güven skorları, modelin kendi tahminine duyduğu güveni gösterir. Ancak bu değer tahminin kesinlikle doğru olduğu anlamına gelmez.

Bunun nedenleri şunlardır:

1. Benzer görüntüler: Kütüphane ve laboratuvar tabelaları birbirine benzeyen özelliklere sahip olabilir.
2. Görüntü kalitesi: Bulanık, karanlık veya düşük çözünürlüklü görüntüler yanlış tahminlere neden olabilir.
3. Eğitim verileri: Model yeterli ve çeşitli örneklerle eğitilmemişse bazı tabelaları yanlış tanıyabilir.
4. Aşırı güven: Model yanlış tahmin yaptığı hâlde yüksek güven skoru üretebilir.

Bu nedenle güven skoru tek başına doğruluğun kanıtı olarak kabul edilmemelidir.

7. Genel Değerlendirme

Yapılan incelemede modelin altı tahmininden üçü doğru, üçü yanlış bulunmuştur. Accuracy değeri %50, Laboratuvar sınıfına ait Precision değeri ise %50 olarak hesaplanmıştır.

Güven skorları incelendiğinde 4 ve 6 numaralı örneklerin insan kontrolüne gönderilmesi gerektiği belirlenmiştir.

Ayrıca 2 numaralı örnek, modelin yüksek güven skoruna sahip olmasına rağmen yanlış tahmin yapabildiğini göstermektedir.

Sonuç olarak kampüs yön tabelalarını tanıyan yapay zekâ sisteminin güvenilir çalışabilmesi için model performansı düzenli olarak değerlendirilmeli ve gerekli durumlarda insan kontrolünden yararlanılmalıdır.

GÖREV 4 – BİREYSEL DEĞERLENDİRME

1. Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?

Kampüs tabelalarını tanımak için denetimli öğrenme (Supervised Learning) kullanılabilir.

Denetimli öğrenmede yapay zekâ modeline önceden etiketlenmiş görüntüler verilir. Örneğin Giriş, Danışma, Kütüphane, Laboratuvar ve Öğrenci İşleri tabelalarının fotoğrafları sisteme tanıtılır.

Model, bu görüntülerdeki özellikleri öğrenerek daha sonra karşılaştığı yeni tabelaların hangi sınıfa ait olduğunu tahmin edebilir.

Bu sayede kampüs rehberi, tabelaları tanıyarak ziyaretçilere doğru yönlendirme yapabilir.

2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?

CNN (Convolutional Neural Network – Evrişimsel Sinir Ağı), görüntüleri analiz etmek ve görüntülerdeki özellikleri tanımak için kullanılan bir derin öğrenme yöntemidir.

Kampüs rehberinde CNN kullanılarak tabelaların şekilleri, yazıları, renkleri ve görsel özellikleri analiz edilebilir.

Aktarımlı öğrenme (Transfer Learning) ise önceden büyük veri kümeleriyle eğitilmiş bir modelin yeni bir görev için yeniden kullanılmasını sağlar.

Örneğin daha önce farklı nesneleri tanımak için eğitilmiş bir görüntü tanıma modeli, kampüs tabelalarını tanıyacak şekilde yeniden eğitilebilir.

Bu yöntem sayesinde sıfırdan model eğitmek yerine daha az veri ve zaman kullanılarak tabela tanıma sistemi geliştirilebilir.

3. 1966 Yılında Geliştirilen ELIZA ile Günümüzdeki Büyük Dil Modelleri Arasındaki Temel Fark Nedir?

ELIZA, 1966 yılında Joseph Weizenbaum tarafından geliştirilen erken dönem bir sohbet programıdır. Belirli kurallara, anahtar kelimelere ve metin kalıplarına göre cevaplar üretir.

Günümüzdeki büyük dil modelleri ise çok büyük metin verileri üzerinde eğitilerek dil örüntülerini öğrenir. Kullanıcının yazdıklarını bağlam içerisinde değerlendirebilir ve farklı konularda yeni cevaplar oluşturabilir.

Temel fark, ELIZA’nın önceden belirlenmiş kurallara dayanması, günümüzdeki büyük dil modellerinin ise öğrendikleri dil örüntülerinden yararlanarak daha esnek ve kapsamlı cevaplar üretebilmesidir.

4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?

Kural tabanlı sistemler, belirli koşullara göre kesin karar verilmesi gereken durumlarda tercih edilebilir.

Örneğin:

* Bir bağlantı kapalıysa o bağlantının kullanılmasını engellemek.
* Kullanıcı hedef belirtmemişse açıklayıcı soru sormak.
* Haritada bulunmayan yerler için rota oluşturmamak.
* Yalnızca tanımlanmış kampüs bağlantılarını kullanmak.
* Rota oluşturmadan önce bağlantıların açık olup olmadığını kontrol etmek.

Bu kurallar sayesinde kampüs rehberi belirli durumlarda daha kontrollü ve tutarlı kararlar verebilir.

5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?

Yanlış yönlendirmeleri önlemek için yapay zekâya doğru ve güncel kampüs bilgileri verilmelidir.

Alınabilecek önlemler şunlardır:

1. Haritada bulunmayan bağlantılar kullanılmamalıdır.
2. Kapalı yollar sistem tarafından kontrol edilmelidir.
3. Rota oluşturmadan önce bağlantıların doğruluğu denetlenmelidir.
4. Modelin güven skoru düşükse insan kontrolüne başvurulmalıdır.
5. Kullanıcının hedefi belirsiz olduğunda açıklayıcı sorular sorulmalıdır.

Bu önlemler sayesinde kullanıcıların yanlış yönlendirilme ihtimali azaltılabilir.

6. Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?

Kampüs rehberi kullanıcıların kişisel bilgilerini korumak için yalnızca gerekli verileri toplamalıdır.

Örneğin:

* Kullanıcının adı, telefon numarası veya öğrenci numarası gereksiz yere istenmemelidir.
* Kişisel veriler izinsiz paylaşılmamalıdır.
* Veriler güvenli sistemlerde saklanmalıdır.
* Yetkisiz kişilerin verilere erişmesi engellenmelidir.
* Kullanıcıların verilerinin hangi amaçla kullanıldığı açıklanmalıdır.
* Gereksiz veriler belirlenen saklama süresi sonunda silinmelidir.

Böylece kullanıcıların gizliliği korunabilir ve sisteme duydukları güven artırılabilir.

7. Gerçekleştirdiğiniz Deneylerde Karşılaştığınız En Önemli Hata Nedir?

Deneyler sırasında karşılaşılan en önemli hata, üçüncü promptun ilk sürümünde kullanıcının hedefinin Laboratuvar olarak belirtilmesine rağmen hedefin belirsiz olduğu bir isteğin test edilmesidir.

Bu durum prompt içerisindeki bilgilerle kullanıcı isteği arasında çelişki oluşturmuştur.

Hatayı fark ettikten sonra üçüncü prompt yeniden düzenlenmiş ve kullanıcının hedefini önceden belirten ifade kaldırılmıştır.

Bu düzeltme sayesinde sistemin gerçekten hedef belirsizliği karşısındaki davranışı test edilmiştir.

8. Sistemin Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyacağını Açıklayınız.

Kampüs rehberi aşağıdaki durumlarda insan kontrolüne ihtiyaç duyabilir:

* Tabela görüntüsü bulanık veya okunamayacak durumdaysa.
* Modelin güven skoru düşükse.
* Bir tabelanın hangi noktaya ait olduğu belirlenemiyorsa.
* Kampüste haritada bulunmayan bir yer soruluyorsa.
* Bağlantıların güncel durumu hakkında yeterli bilgi yoksa.
* Yapay zekâ birbiriyle çelişen bilgiler üretiyorsa.

Örneğin sistem kantinin yerini bilmiyorsa kullanıcıya yanlış rota vermek yerine Danışma personelinden bilgi almasını önerebilir.

Bu sayede yapay zekânın tek başına karar vermesinin uygun olmadığı durumlarda insan desteği sağlanabilir.

9. Genel Değerlendirme

Bu çalışma sonucunda yapay zekâ destekli bir kampüs rehberinin doğru ve güvenilir şekilde çalışabilmesi için makine öğrenmesi yöntemlerinin, kural tabanlı sistemlerin ve uygun promptların birlikte değerlendirilebileceği görülmüştür.

Ayrıca yapay zekânın her zaman doğru sonuç vermeyebileceği, bu nedenle model performansının değerlendirilmesi ve gerekli durumlarda insan kontrolünün sağlanması gerektiği anlaşılmıştır.

Kullanıcıların kişisel verilerinin korunması ve kaynakta bulunmayan bilgilerin uydurulmaması da güvenilir bir kampüs rehberi için önemli unsurlardır.

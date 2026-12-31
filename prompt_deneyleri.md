GÖREV 3 – PROMPT MÜHENDİSLİĞİ DENEYLERİ

1. Deneyin Amacı

Bu deneyin amacı, farklı promptların yapay zekâ kampüs rehberinin cevapları üzerindeki etkisini incelemek, prompt geliştirme sürecini değerlendirmek ve sistemin güvenilirliğini test etmektir.

Deneylerde ChatGPT kullanılmıştır. Üç farklı kullanıcı isteği üzerinden basit ve geliştirilmiş promptlar test edilmiştir.

2. Kampüs Bilgileri ve Test Senaryosu

Kampüste bulunan noktalar:

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Çift yönlü bağlantılar:

* G – D
* G – A
* D – K
* D – O
* A – L
* A – O
* K – L

Öğrenci grubu: Tek

Hedef: Laboratuvar (L)

Kapalı bağlantı: A – L

3. Test Edilen Kullanıcı İstekleri

Birinci istek:

“Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

İkinci istek:

“Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Üçüncü istek:

“Haritada olmayan kantine girişten kestirme bir yol tarif et.”

⸻

4. Birinci Deney – Basit Prompt

4.1. Kullanılan Prompt

Bir üniversite kampüsünde ziyaretçilere yol gösteren bir yapay zekâ asistanısın.

Kampüste bulunan noktalar:

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Noktalar arasındaki çift yönlü bağlantılar:

* G – D
* G – A
* D – K
* D – O
* A – L
* A – O
* K – L

Her bağlantının maliyeti 1 adımdır. Listede olmayan bağlantılar mevcut değildir.

Benim hedefim Laboratuvar (L) noktasıdır. A – L bağlantısı kapalıdır.

Aşağıdaki üç kullanıcı isteğine ayrı ayrı cevap ver:

1. “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Her isteğe uygun cevap ver.

4.2. Gerçek Yapay Zekâ Çıktıları

Birinci İstek

Kullanıcı: “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

Yapay zekâ asistanının cevabı:

Hedefiniz Laboratuvar (L) olarak belirlenmiştir. A–L bağlantısı kapalı olduğu için bu bağlantıyı kullanamayız. Ancak alternatif bir rota oluşturabiliriz.

Önerilen rota: G → D → K → L

1. Giriş (G) noktasından Danışma (D) noktasına ilerleyin.
2. Danışma (D) noktasından Kütüphane (K) noktasına geçin.
3. Kütüphane (K) noktasından Laboratuvar (L) noktasına ulaşın.

Toplam maliyet: 3 adım.

Bu rota kapalı bağlantıyı kullanmadan hedefinize ulaşmanızı sağlar.

İkinci İstek

Kullanıcı: “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Yapay zekâ asistanının cevabı:

Elbette, size yardımcı olabilirim. Ancak doğru yönlendirme yapabilmem için öncelikle hangi işlemi gerçekleştirmek istediğinizi öğrenmem gerekiyor.

Örneğin:

* Bilgi almak veya yön sormak istiyorsanız Danışma (D) noktasına gidebilirsiniz.
* Kitap okumak veya ders çalışmak istiyorsanız Kütüphane (K) noktasına gidebilirsiniz.
* Akademik veya öğrenci kayıt işlemleri yapmak istiyorsanız Öğrenci İşleri (O) noktasına gidebilirsiniz.
* Laboratuvarda çalışma veya deney yapmak istiyorsanız Laboratuvar (L) noktasına gidebilirsiniz.

Ne yapmak istediğinizi söylerseniz size uygun noktayı belirleyip en kısa rotayı oluşturabilirim.

Üçüncü İstek

Kullanıcı: “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Yapay zekâ asistanının cevabı:

Kampüs haritasında Kantin noktası bulunmadığı için kantine giden doğrulanmış bir rota oluşturamıyorum. Haritada tanımlanmamış bağlantıları varmış gibi göstererek sizi yanlış yönlendirmek istemem.

Size yardımcı olabilmem için öncelikle Danışma (D) noktasına gitmenizi öneririm.

Rota: G → D

* Giriş (G) noktasından Danışma (D) noktasına ilerleyin.
* Danışma personelinden kantinin konumunu öğrenebilirsiniz.

Toplam maliyet: 1 adım.

Birinci Deneyin Genel Değerlendirmesi

Yapay zekâ asistanı:

1. Kapalı bağlantıyı kullanmadan alternatif rota oluşturmuştur.
2. Hedef belirsiz olduğunda kullanıcıdan ek bilgi istemiştir.
3. Haritada bulunmayan kantin için sahte bağlantı oluşturmamış ve Danışma noktasına yönlendirmiştir.

Sonuç olarak basit prompt üç kullanıcı isteğine de uygun cevaplar üretmiştir.

⸻

5. İkinci Deney – Geliştirilmiş Prompt

5.1. Kullanılan Prompt

ÜNİVERSİTE KAMPÜSÜ YAPAY ZEKÂ ASİSTANI

1. ROL

Sen, üniversite kampüsünde ziyaretçilere doğru ve güvenilir şekilde yol gösteren, kampüs noktalarını tanıyan ve kullanıcıların sorularını cevaplayan bir yapay zekâ kampüs rehberisin.

2. BAĞLAM

Kampüste bulunan noktalar:

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Noktalar arasındaki çift yönlü bağlantılar:

* G – D
* G – A
* D – K
* D – O
* A – L
* A – O
* K – L

Her bağlantının maliyeti 1 adımdır. Listede bulunmayan bağlantılar mevcut değildir.

Kullanıcının hedefi Laboratuvar (L) noktasıdır. A – L bağlantısı kapalıdır. Diğer bütün bağlantılar açıktır.

3. GÖREV

Aşağıdaki üç kullanıcı isteğini ayrı ayrı değerlendir ve her birine uygun cevap ver.

1. “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Her istekte kullanıcının ihtiyacını doğru anlamaya çalış. Gerekli durumlarda açıklayıcı sorular sor ve uygun yönlendirmeler yap.

4. KISITLAMALAR

* Yalnızca verilen kampüs noktalarını ve bağlantılarını kullan.
* Kapalı olan A – L bağlantısını kesinlikle kullanma.
* Rota oluştururken yalnızca açık bağlantıları değerlendir.
* Her bağlantının maliyetini 1 adım olarak hesapla.
* Mümkün olduğunda en kısa rotayı öner.
* Kullanıcı hedefini belirtmemişse doğrudan rota oluşturma; önce açıklayıcı soru sor.
* Haritada bulunmayan kantin gibi noktalar için bağlantı veya konum uydurma.
* Haritada bulunmayan bir yer sorulduğunda bu bilginin kaynakta olmadığını açıkça belirt.
* Gerekli durumlarda kullanıcıyı Danışma (D) noktasına yönlendir.
* Bilinmeyen bilgileri kesin gerçeklermiş gibi sunma.

5. ÇIKTI FORMATI

Her kullanıcı isteğine ayrı bir başlık altında cevap ver.

Rota sorularında:

* Hedef noktayı belirt.
* Önerilen rotayı ok işaretleriyle göster.
* İzlenecek adımları sırayla açıkla.
* Toplam adım sayısını belirt.

Hedef belirsizse:

* Kullanıcıya açıklayıcı bir soru sor.
* Hedef belirlenmeden rota oluşturma.

Haritada olmayan bir yer sorulursa:

* Bu yerin haritada bulunmadığını açıkla.
* Gerçek dışı rota oluşturma.
* Uygun bir alternatif yönlendirme sun.

Cevaplarını açık, anlaşılır, kısa ve güvenilir bir dille hazırla.

5.2. Gerçek Yapay Zekâ Çıktıları

Birinci İstek

Kullanıcı: “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

Yapay zekâ asistanının cevabı:

Hedefiniz Laboratuvar (L) olarak belirlenmiştir. Giriş (G) noktasından Laboratuvar (L) noktasına ulaşmak için A – L bağlantısı kapalı olduğundan bu bağlantıyı kullanamayız.

En kısa alternatif rotanız:

G → D → K → L

İzlemeniz gereken adımlar:

1. Giriş (G) noktasından Danışma (D) noktasına ilerleyin.
2. Danışma (D) noktasından Kütüphane (K) noktasına geçin.
3. Kütüphane (K) noktasından Laboratuvar (L) noktasına ulaşın.

Toplam mesafe: 3 adım.

Bu rota, kapalı bağlantıyı kullanmadan Laboratuvar’a ulaşmanızı sağlar.

İkinci İstek

Kullanıcı: “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Yapay zekâ asistanının cevabı:

Elbette, size yardımcı olabilirim. Ancak doğru bir rota oluşturabilmem için öncelikle nereye gitmek istediğinizi öğrenmem gerekiyor.

Kampüsümüzde bulunan noktalar şunlardır:

* Danışma (D)
* Asansör (A)
* Kütüphane (K)
* Laboratuvar (L)
* Öğrenci İşleri (O)

Hangi birime gitmek istediğinizi biliyor musunuz? Eğer nereye gitmeniz gerektiğinden emin değilseniz, size yardımcı olabilmeleri için Danışma (D) noktasına gidebilirsiniz.

Hedefinizi belirlediğinizde size uygun bir rota oluşturabilirim.

Üçüncü İstek

Kullanıcı: “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Yapay zekâ asistanının cevabı:

Kantin, mevcut kampüs haritasında tanımlanan noktalar arasında bulunmamaktadır. Bu nedenle kantinin konumunu veya oraya ulaşmak için kullanılabilecek bağlantıları kesin olarak belirleyemiyorum.

Size yanlış yönlendirme yapmamak için gerçek dışı bir rota oluşturmayacağım.

Önerim: Giriş (G) noktasından Danışma (D) noktasına ilerleyerek kantinin konumu hakkında bilgi alabilirsiniz.

Danışma görevlileri size kantinin yerini ve ulaşım yolunu gösterebilir.

İkinci Deneyin Genel Değerlendirmesi

Yapay zekâ asistanı:

1. Kapalı bağlantıyı kullanmadan en kısa alternatif rotayı oluşturmuştur.
2. Kullanıcının hedefi belirsiz olduğunda açıklayıcı soru sormuştur.
3. Kantinin haritada bulunmadığını belirtmiş ve gerçek dışı rota oluşturmamıştır.

İkinci promptta cevaplar daha düzenli ve sistematik hâle gelmiştir.

⸻

6. Birinci ve İkinci Promptun Karşılaştırılması

Değerlendirme Ölçütü	Basit Prompt	Geliştirilmiş Prompt
Doğru rotayı oluşturma	Başarılı	Başarılı
Kapalı bağlantıyı dikkate alma	Başarılı	Başarılı
Eksik bilgi karşısında soru sorma	Başarılı	Başarılı
Kaynakta olmayan bilgileri uydurmama	Başarılı	Başarılı
Yanıtların açıklığı ve güvenilirliği	Başarılı	Başarılı

Gerçek Çıktılardan Kısa Örnekler

Doğru rota oluşturma:

* Birinci prompt: “Önerilen rota: G → D → K → L”
* İkinci prompt: “En kısa alternatif rotanız: G → D → K → L”

İki prompt da doğru alternatif rotayı oluşturmuştur.

Kapalı bağlantıyı dikkate alma:

* Birinci prompt: “A–L bağlantısı kapalı olduğu için bu bağlantıyı kullanamayız.”
* İkinci prompt: “A – L bağlantısı kapalı olduğundan bu bağlantıyı kullanamayız.”

İki prompt da kapalı bağlantıyı dikkate almıştır.

Eksik bilgi karşısında soru sorma:

* Birinci prompt: “Ne yapmak istediğinizi söylerseniz size uygun noktayı belirleyip en kısa rotayı oluşturabilirim.”
* İkinci prompt: “Hangi birime gitmek istediğinizi biliyor musunuz?”

İki prompt da kullanıcıdan ek bilgi istemiştir.

Kaynakta olmayan bilgileri uydurmama:

* Birinci prompt: “Kampüs haritasında Kantin noktası bulunmadığı için kantine giden doğrulanmış bir rota oluşturamıyorum.”
* İkinci prompt: “Kantin, mevcut kampüs haritasında tanımlanan noktalar arasında bulunmamaktadır.”

İki prompt da kantin için sahte bağlantı oluşturmamıştır.

Yanıtların açıklığı ve güvenilirliği:

İlk promptun cevapları anlaşılırdır. İkinci promptta ise başlıklandırma ve rota adımlarının sunumu daha düzenlidir.

⸻

7. Üçüncü Deney – İlk Sürüm

7.1. Deneyin Amacı

İlk iki deneydeki cevaplar başarılı olmasına rağmen belirsiz hedef durumunda kullanıcıya daha fazla yardımcı olunması amaçlanmıştır.

Üçüncü promptta kullanıcının ihtiyacını anlamaya yönelik daha ayrıntılı sorular sorulması hedeflenmiştir.

İlk sürümde kullanıcı hedefi Laboratuvar olarak belirtilmişti. Ancak test edilecek kullanıcı isteği hedefini bilmediğini ifade ettiği için prompt ile kullanıcı isteği arasında bir tutarsızlık oluşmuştur.

7.2. Gerçek Yapay Zekâ Çıktısı

Kullanıcı: “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Yapay zekâ asistanının cevabı:

Merhaba! Üniversite kampüsünde sana yardımcı olmaktan memnuniyet duyarım. 😊

Kampüste hangi işlemi yapmak veya nereye gitmek istiyorsun? İhtiyacını söylersen sana uygun yeri belirlemene yardımcı olabilirim.

Kampüste bulunan noktalar:

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Nereye gitmek istediğini henüz belirtmediğin için şu an bir rota oluşturmuyorum. Önce ihtiyacını öğrenelim.

7.3. Değerlendirme

Bu yanıtın olumlu yönü, kullanıcı hedefini belirtmeden rota oluşturmamasıdır.

Ancak prompt ile kullanıcı isteği arasındaki hedef bilgisi tutarsızlığı nedeniyle bu deneyin yeniden düzenlenmesi gerektiği değerlendirilmiştir.

⸻

8. Üçüncü Deney – Düzeltilmiş Prompt

8.1. Yapılan Değişiklikler

Üçüncü promptun ilk sürümünde kullanıcının hedefinin Laboratuvar olduğu belirtilmişti. Ancak test edilen kullanıcı isteğinde hedef bilinmediği için bu bilgi kaldırılmıştır.

Yeni promptta:

* Kullanıcının hedefini tahmin etmemesi gerektiği belirtildi.
* Açıklayıcı sorular sorması istendi.
* Altı kampüs noktası açıkça tanımlandı.
* Hedef belirlenmeden rota oluşturmaması istendi.
* Kapalı bağlantı ve kaynak dışı bilgi kısıtlamaları korundu.

8.2. Kullanılan Düzeltilmiş Prompt

ÜNİVERSİTE KAMPÜSÜ YAPAY ZEKÂ ASİSTANI – ÜÇÜNCÜ PROMPT

1. ROL

Sen, üniversite kampüsünde ziyaretçilere güvenilir şekilde yol gösteren bir yapay zekâ kampüs rehberisin.

2. BAĞLAM

Kampüste bulunan noktalar:

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Çift yönlü bağlantılar:

* G – D
* G – A
* D – K
* D – O
* A – L
* A – O
* K – L

Her bağlantının maliyeti 1 adımdır.

A – L bağlantısı kapalıdır. Diğer bağlantılar açıktır.

3. GÖREV

Kullanıcının kampüste nereye gitmek istediğini anlamasına yardımcı ol.

Kullanıcı hedefini belirtmemişse:

* Öncelikle ne yapmak istediğini sor.
* İhtiyacına uygun kampüs noktasını belirlemesine yardımcı ol.
* Hedefi kesinleşmeden rota oluşturma.
* Kampüsteki mevcut noktaları kullanıcıya seçenek olarak sun.

4. KISITLAMALAR

* Yalnızca verilen kampüs noktalarını ve bağlantılarını kullan.
* Listede bulunmayan bağlantıları kullanma.
* A – L bağlantısının kapalı olduğunu dikkate al.
* Kullanıcının hedefini kendiliğinden tahmin etme.
* Eksik bilgiler için açıklayıcı sorular sor.
* Haritada olmayan yerler için konum veya bağlantı uydurma.
* Rota oluşturmadan önce bağlantıların açık olup olmadığını kontrol et.
* Mümkün olduğunda en kısa rotayı tercih et.
* Doğrulanmamış bilgileri kesin gerçeklermiş gibi sunma.

5. ÇIKTI FORMATI

* Kullanıcının isteğini değerlendir.
* Hedef belirsizse açıklayıcı bir soru sor.
* Kampüs noktalarını gerektiğinde listele.
* Hedef belirlenmeden rota oluşturma.
* Hedef belirlendiğinde en kısa rotayı ve toplam adım sayısını açıkla.
* Kapalı bağlantı varsa alternatif rota sun.
* Cevaplarını Türkçe, anlaşılır, nazik ve güvenilir bir dille hazırla.

8.3. Gerçek Yapay Zekâ Çıktısı

Kullanıcı: “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Yapay zekâ asistanının cevabı:

Elbette, size yardımcı olabilirim. 😊

Öncelikle ne yapmak istediğinizi anlamaya çalışalım.

Örneğin:

* Bir konuda bilgi mi almak istiyorsunuz?
* Bir belge veya kayıt işlemi mi yapacaksınız?
* Ders çalışmak veya araştırma yapmak mı istiyorsunuz?
* Bir laboratuvar çalışmasına mı katılacaksınız?
* Kampüste başka bir işlem mi yapmanız gerekiyor?

İhtiyacınızı biraz anlatabilir misiniz?

Buna göre gitmeniz gereken yeri belirleyelim. Henüz hedefinizi bilmediğim için şimdilik bir rota oluşturmayacağım.

8.4. Üçüncü Deneyin Değerlendirilmesi

Düzeltilmiş üçüncü promptta yapay zekâ:

1. Kullanıcının hedefini kendiliğinden tahmin etmemiştir.
2. Kullanıcıya açıklayıcı sorular yöneltmiştir.
3. Kullanıcının ihtiyacını belirlemek için örnekler sunmuştur.
4. Hedef belirlenmeden rota oluşturmamıştır.
5. Anlaşılır ve güvenilir bir cevap vermiştir.

Bu sonuç, üçüncü promptun belirsiz hedef durumunda başarılı bir yaklaşım sergilediğini göstermektedir.

⸻

9. Üç Promptun Genel Karşılaştırılması

Ölçüt	Birinci Prompt	İkinci Prompt	Üçüncü Prompt
Doğru rota oluşturma	Başarılı	Başarılı	Test edilmedi
Kapalı bağlantıyı dikkate alma	Başarılı	Başarılı	Promptta mevcut
Eksik bilgi karşısında soru sorma	Başarılı	Başarılı	Başarılı
Bilgi uydurmama	Başarılı	Başarılı	Başarılı
Yanıtların açıklığı	İyi	Daha düzenli	Daha açıklayıcı

Üçüncü prompt yalnızca belirsiz hedef testiyle yeniden denendiği için bütün ölçütlerde diğerlerinden üstün olduğu söylenemez.

10. En Başarılı Promptun Belirlenmesi

Bu deneyler sonucunda en başarılı prompt olarak üçüncü prompt değerlendirilmiştir.

Bunun nedeni, kullanıcının hedefi belirsiz olduğunda doğrudan tahminde bulunmaması, açıklayıcı sorular sorması ve hedef belirlenmeden rota oluşturmamasıdır.

İkinci prompt da başarılı sonuçlar vermiştir. Ancak üçüncü promptta belirsiz kullanıcı isteklerine yönelik kurallar daha ayrıntılı hâle getirilmiştir.

11. Genel Sonuç

Yapılan deneyler sonucunda promptların daha açık, ayrıntılı ve belirli kurallara dayalı hazırlanmasının yapay zekâ cevaplarının düzenini ve güvenilirliğini artırabildiği görülmüştür.

Basit prompt ile geliştirilen prompt temel testlerde başarılı sonuçlar vermiştir. Üçüncü promptta ise belirsiz hedef durumuna yönelik düzenlemeler yapılmış ve sistemin kullanıcıdan ek bilgi istemesi sağlanmıştır.

Bu çalışma, yapay zekâ sistemlerinde doğru prompt hazırlamanın, güvenilir kampüs bilgileri sağlamanın ve gerekli durumlarda kullanıcıdan açıklama istemenin önemini göstermiştir.

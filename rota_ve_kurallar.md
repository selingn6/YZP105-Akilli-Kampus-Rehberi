GÖREV 1 – ROTA VE KARAR KURALLARI

1. Kampüs Bilgileri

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

Öğrenci senaryosu:

* Öğrenci grubu: Tek
* Başlangıç noktası: Giriş (G)
* Hedef noktası: Laboratuvar (L)
* Kapalı bağlantı: Asansör – Laboratuvar (A–L)

2. Tüm Bağlantılar Açıkken En Kısa Rota

Başlangıç noktası Giriş (G), hedef noktası Laboratuvar (L) olarak belirlenmiştir.

Tüm bağlantılar açıkken en kısa rota:

G → A → L

Adım hesabı:

1. Giriş (G) → Asansör (A): 1 adım.
2. Asansör (A) → Laboratuvar (L): 1 adım.

Toplam maliyet: 2 adım.

3. Kapalı Bağlantıya Göre Alternatif En Kısa Rota

Öğrenci senaryosunda A–L bağlantısı kapalıdır. Bu nedenle alternatif rota oluşturulurken bu bağlantı kullanılmamıştır.

Kullanılabilecek bağlantılar:

* G – D
* G – A
* D – K
* D – O
* A – O
* K – L

Kapalı bağlantı dikkate alındığında en kısa alternatif rota:

G → D → K → L

Adım hesabı:

1. Giriş (G) → Danışma (D): 1 adım.
2. Danışma (D) → Kütüphane (K): 1 adım.
3. Kütüphane (K) → Laboratuvar (L): 1 adım.

Toplam maliyet: 3 adım.

4. BFS ve DFS Algoritmalarının Karşılaştırılması

BFS (Breadth-First Search – Genişlik Öncelikli Arama)

BFS algoritması başlangıç noktasından başlayarak önce yakın komşuları, ardından bir sonraki seviyedeki noktaları inceler.

Ağırlıksız grafiklerde en kısa yolu bulmayı garanti eder. Bu nedenle bütün bağlantıların maliyeti eşit olduğunda uygun bir algoritmadır.

DFS (Depth-First Search – Derinlik Öncelikli Arama)

DFS algoritması bir yönde mümkün olduğunca derine ilerler. Ulaşabileceği yolun sonuna geldiğinde geri dönerek diğer bağlantıları inceler.

DFS her zaman en kısa yolu bulmayı garanti etmez. Bu nedenle en kısa rota bulma probleminde BFS kadar uygun değildir.

Karşılaştırma

Özellik	BFS	DFS
Arama yöntemi	Genişlik öncelikli	Derinlik öncelikli
Çalışma şekli	Seviye seviye ilerler	Bir yönde derinleşir
En kısa yolu bulma	Ağırlıksız grafikte garanti eder	Garanti etmez
Bu problem için uygunluk	Daha uygun	Daha az uygun

Sonuç

Bu kampüs probleminde BFS algoritması daha uygundur. Çünkü bütün bağlantıların maliyeti 1 adımdır. BFS, başlangıç noktasından itibaren seviyeleri sırayla inceleyerek hedefe ulaşan en kısa rotayı bulabilir.

DFS ise önce bir yolu derinlemesine takip ettiği için daha uzun bir rota bulabilir.

5. IF–THEN Karar Kuralları

Kural 1: Bağlantının Kapalı Olması

IF: Kullanıcının gitmek istediği rotada bulunan bir bağlantı kapalıysa,

THEN: Kapalı bağlantıyı kullanma ve açık bağlantıları değerlendirerek alternatif en kısa rotayı oluştur.

Senaryoda uygulanması:

Kullanıcı Giriş noktasından Laboratuvara gitmek istemektedir. Normal rotada A–L bağlantısı bulunmaktadır. Ancak bu bağlantı kapalıdır.

Sistem A–L bağlantısını kullanmadan G → D → K → L alternatif rotasını oluşturur. Böylece kullanıcı toplam 3 adımda Laboratuvara ulaşabilir.

Kural 2: Kullanıcının Hedef Belirtmemesi

IF: Kullanıcı gitmek istediği hedef noktayı belirtmemişse,

THEN: Kullanıcıya hangi noktaya gitmek istediğini veya hangi işlemi yapmak istediğini sor. Hedef belirlenmeden rota oluşturma.

Senaryoda uygulanması:

Kullanıcı “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.” dediğinde sistem doğrudan bir rota oluşturmaz.

Bunun yerine kullanıcının ihtiyacını anlamak için açıklayıcı bir soru sorar ve uygun kampüs noktasını belirlemesine yardımcı olur.

6. Genel Değerlendirme

Bu görevde kampüsün bağlantıları incelenmiş ve Laboratuvara ulaşmak için iki farklı rota belirlenmiştir.

Tüm bağlantılar açıkken en kısa rota G → A → L olup 2 adımdır. A–L bağlantısı kapatıldığında alternatif en kısa rota G → D → K → L olup 3 adımdır.

En kısa rotayı bulmak için BFS algoritmasının daha uygun olduğu sonucuna ulaşılmıştır. Ayrıca kapalı bağlantılar ve eksik hedef bilgisi için iki IF–THEN karar kuralı oluşturulmuştur.

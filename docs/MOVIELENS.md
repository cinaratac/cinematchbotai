# CineMatch için MovieLens kullanım rehberi

MovieLens, CineMatch öneri motorunun işbirlikçi filtreleme bileşenine başlangıçta ihtiyaç duyduğu geçmiş film puanlarını sağlar. Böylece motoru, CineMatch'te geniş bir kullanıcı geçmişi oluşmadan geliştirebilir ve geçmiş puanlarla sınayabiliriz. TMDB filmlerin içerik bilgilerini, Firestore ise CineMatch kullanıcılarının tercihlerini ve geri bildirimlerini sağlar. Bu akış, [proje yol haritasındaki](../README.md#yol-haritası) veri ve öneri motoru aşamasını açıklar. Örnek algoritma, eşikler ve veri sürümleri deneylerde kullanılabilecek başlangıç ayarlarıdır.

## Veri setini edinme

İlk geliştirme ve veri birleştirme denemelerinde `ml-latest-small` kullanılabilir. Bu sürüm, 610 kullanıcının 9.742 filme verdiği 100.836 puanı içerir. GroupLens bu paketi geliştirme için, sabit sürümleri ise raporlanan araştırma sonuçları için sunar. Tekrarlanabilir tez deneyinde `ml-25m` gibi sürümü sabit bir veri seti kullanıp veri sürümünü ve arşivin sağlama toplamını kaydedin. [Küçük sürümün indirme sayfası](https://grouplens.org/datasets/movielens/latest/) · [Küçük sürümün veri açıklaması](https://files.grouplens.org/datasets/movielens/ml-latest-small-README.html) · [MovieLens 25M](https://grouplens.org/datasets/movielens/25m/)

| Dosya | Temel alanlar | CineMatch'teki kullanım |
|---|---|---|
| `ratings.csv` | `userId`, `movieId`, `rating`, `timestamp` | Kullanıcıların 0,5–5 yıldız puanlarından komşuluk, film puanı ve popülerlik hesaplama. Zaman damgasıyla deney bölümlerini oluşturma. |
| `movies.csv` | `movieId`, `title`, `genres` | Film listesi, temel tür bilgisi ve eşleşme kontrolü. |
| `links.csv` | `movieId`, `imdbId`, `tmdbId` | MovieLens film kimliğini TMDB film kimliğine bağlama. |
| `tags.csv` | `userId`, `movieId`, `tag`, `timestamp` | Atmosfer ve tema için isteğe bağlı kullanıcı etiketleri. Temel puanlama akışı ilk üç dosyayla kurulabilir. |

Arşivi GroupLens'ten indirip yerelde açın. CSV dosyalarını UTF-8 olarak okuyun ve kimlik, puan aralığı ve zaman damgası doğrulamalarını yapın. Aynı kullanıcının aynı filme ait birden fazla kaydı gelirse ilgili zaman kesiti içindeki en güncel geçerli puanı kullanın. Deney çıktısına kullanılan sürümü, filtreleme sonrası satır sayısını ve işleme ayarlarını yazın. Dosya şemaları ve doğrulama talimatları sürümün kendi belgesinde yer alır. [MovieLens dosya şeması](https://files.grouplens.org/datasets/movielens/ml-25m-README.html)

MovieLens sürümlerinin kullanım koşullarını ayrı ayrı uygulayın. Örneğin 25M araştırma kullanımına izin verir, akademik yayında atıf ister ve yeniden dağıtım ile ticari kullanım için ayrı izin gerektirir. GitHub'da işleme kodunu, kurulum talimatlarını ve sentetik örnekleri paylaşın. Ham arşivleri ve lisans kapsamındaki veri çıktılarını uygun erişimle ayrı tutun. Uygulama TMDB verilerini kullandığında TMDB'nin kaynak gösterme koşulları da geçerlidir. [MovieLens 25M kullanım koşulları ve atıf](https://files.grouplens.org/datasets/movielens/ml-25m-README.html#usage-license) · [TMDB kullanım ve atıf koşulları](https://developer.themoviedb.org/docs/faq)

## Filmleri TMDB ile eşleştirme

1. `movies.csv` ile `links.csv` dosyalarını `movieId` üzerinden birleştirin. Örneğin MovieLens'te `movieId=1` olan *Toy Story* filmine TMDB'de `tmdbId=862` karşılık gelir. Kimlik eşleşmesi, aynı başlığa sahip farklı yapımları ayırmaya yardımcı olur. [MovieLens film kimlikleri](https://files.grouplens.org/datasets/movielens/ml-25m-README.html#links.csv)
2. Geçerli `tmdbId` değerleriyle TMDB film detaylarını bir hazırlık işi olarak alın. Katalog kaydında TMDB kimliği, başlık, türler, özet, süre ve yayın tarihi gibi alanları tutun. Film özetlerinden içerik benzerliği için vektörleri bu aşamada üretin. Sıralama sırasında yerel katalog ve önceden hesaplanmış vektörler sorgulanabilir. [TMDB film detayları uç noktası](https://developer.themoviedb.org/reference/movie-details)
3. `tmdbId` değeri eksik, birden fazla kayda karşılık gelen veya doğrulanamayan filmleri ayrı bir rapora yazın. Belirsiz eşleşmeler için IMDb kimliği veya başlık ve yıl birlikte kontrol edilebilir. Doğrulanmış eşleşmeler ortak katalogda kullanılır. TMDB'de bulunup MovieLens puanı olmayan filmler içerik puanıyla önerilebilir.
4. `ratings.csv` puanlarını doğrulanmış `movieId → tmdbId` eşlemesinden geçirerek aynı film kimliğine bağlayın. Firestore'daki favori filmler, izleme kayıtları ve puanlar da aynı `tmdbId` anahtarıyla işlenir. MovieLens `userId` ve CineMatch kullanıcı kimlikleri kendi sistemlerine aittir. İki veri kaynağının ortak noktası film kimliğidir.

Her veri hazırlama çalışmasında kaç filmin eşleştiğini, kaç puanın katalogda kullanılabildiğini ve kaç filmde süre veya özet alanı eksik olduğunu raporlayın. Veri kaybı, hem uygulamadaki aday listesini hem de karşılaştırmada kullanılan değerlendirme kataloğunu etkiler.

## İşbirlikçi puanı hesaplama

Başlangıç modeli olarak kullanıcı tabanlı en yakın komşu yöntemi kullanılabilir. Komşu, CineMatch kullanıcısıyla benzer film tercihleri gösteren anonim bir MovieLens kullanıcısıdır. Modeli hazırlarken MovieLens puanlarını seyrek bir kullanıcı–film matrisi ve filmden puanlayan kullanıcılara giden bir indeks olarak tutun. İndeks, profil filmlerini puanlayan kişilere doğrudan erişmeyi sağlar.

1. **Profili oluşturun.** CineMatch kullanıcısının yıldızlı film puanlarını, favorilerini ve açık beğeni tepkilerini ortak katalog kimliklerine dönüştürün. Yıldız puanı bulunan profillerde ortak filmlerdeki puan benzerliği hesaplanabilir. Sadece favori kayıtları varsa, MovieLens'te bu filmlere yüksek puan vermiş kişileri arayın. Salt izleme kaydı, izlenen filmi elemek için kullanılabilir.
2. **Komşuları bulun.** Örnek bir ilk yöntemde, iki kullanıcının ortak filmlerdeki puan farklarının mutlak ortalamasını `D` olarak hesaplayın ve benzerliği `1 − D / 4,5` olarak alın. Ortak film sayısı `n` ise bu benzerliği `n / (n + 5)` ile çarpmak, az sayıda ortak filme dayanan eşleşmelerin ağırlığını azaltır. Yıldızlı profilde örnek bir alt sınır üç ortak puanlı filmdir. Favori temelli profilde örnek komşuluk ağırlığı, aday kullanıcının en az dört yıldız verdiği favorilerin bütün profil favorilerine oranıdır. Pozitif ağırlıklı komşuları azalan sırada dizip örneğin ilk 30 kişiyi alın. Eşikleri ve komşu sayısını doğrulama sonuçlarıyla ayarlayın.
3. **Aday filmleri puanlayın.** Bir aday için o filmi puanlamış komşuların yıldızlarının ağırlıklı ortalamasını alın. İki komşu `0,75` ve `0,25` ağırlıklarıyla filme `4,5` ve `3,5` yıldız verdiyse tahmin `0,75 × 4,5 + 0,25 × 3,5 = 4,25` yıldızdır. `(4,25 − 0,5) / (5 − 0,5) ≈ 0,83` hesabıyla puan `0–1` ölçeğine gelir. Yeterli komşu veya aday puanı bulunamadığında içerik puanı devreye girer.

**Örnek.** CineMatch kullanıcısı *Interstellar* ve *Arrival* filmlerini favorilere eklediyse sistem bu filmleri yüksek puanlayan MovieLens kullanıcılarını bulabilir. Yeterli ortak tercih olduğunda o kişilerin puanladığı başka filmler daha yüksek işbirlikçi puan alabilir. Bu profil, süre ve tür gibi kullanıcının o an belirttiği koşullarla birlikte kullanılır.

## Yazılı sohbetten hibrit sıralamaya

1. LLM, “Interstellar gibi ama daha kısa ve biraz hüzünlü bir film öner” isteğinden referans filmi, süre koşulunu ve atmosfer tercihini çıkarır. Backend referans filmi katalogdaki TMDB kaydıyla eşleştirir ve filtreleri motorun girdisine dönüştürür.
2. Motor, katalogdan içerik benzerliği yüksek adayları alır. Referanstan kısa olma şartı ve izlenen filmleri çıkarma işlemi uygulanır. Süresi belirsiz kayıtlar için bu koşul doğrulanamadığından kayıtlar ilgili istekten çıkarılır. Atmosfer uyumu, katalog özellikleri veya uygun etiketler varsa içerik puanını etkiler.
3. Motor adayların içerik ve işbirlikçi puanlarını ortak ölçekte birleştirir. İki puan da varsa örnek hesap `0,60 × içerik + 0,40 × işbirlikçi` şeklindedir. İşbirlikçi puan eksikse içerik puanı kullanılır. Yeni kullanıcı bir referans ya da tür verdiyse içerik benzerliği başlangıç sinyalidir. Genel bir istek ve boş profilde, eğitim verisinden hesaplanan popülerlik sırası kullanılabilir.
4. Motor seçilen kayıtların TMDB kimliklerini ve hesaplanabilir gerekçelerini sohbet katmanına verir. LLM gerekçeyi doğal dille aktarır. Film sadece içerik benzerliğiyle seçildiyse açıklama o benzerliğe dayanır. Kullanıcının sonraki beğeni, beğenmeme ve izleme tepkileri Firestore'da ayrı sinyaller olarak tutulur.

## Çevrimdışı deney ve kullanıcı çalışması

MovieLens puanları, bilinen kullanıcı geçmişinden daha sonraki yüksek puanlı filmleri öngörme becerisini ölçmeye yarar. Tez deneyini tekrarlanabilir kılmak için aynı veri sürümü, aday kataloğu ve zaman ayırımıyla model sonuçlarını karşılaştırın.

1. **Zamana göre bölün.** `timestamp` alanıyla iki tarih sınırı belirleyin. İlk dönemi eğitim, orta dönemi doğrulama, son dönemi test için kullanın. Doğrulama tahminleri ilk sınırdaki, test tahminleri ikinci sınırdaki bilgilere dayanır. Ayarlar sabitlendikten sonra test tahmini için modeli ilk iki dönemle yeniden eğitebilirsiniz. Popülerlik sayıları ve komşuluk bilgileri de tahmin anına kadar erişilebilen puanlardan hesaplanır. Film kataloğunu deneyde sabitleyin ve tahmin anında henüz yayınlanmamış filmleri aday listesinden çıkarın.
2. **İlgili filmi tanımlayın.** Örneğin tutulan dönemde `rating >= 4,0` alan filmleri ilgili kabul edin. Kullanıcının daha önce puanladığı filmleri adaylardan çıkarın. Tutulan dönemde değerlendirilebilir ilgili filmi bulunmayan kullanıcıların ve katalog dışında kalan filmlerin sayılarını raporlayın. Eğitim geçmişi zayıf kullanıcıları ayrıca inceleyerek soğuk başlangıcın etkisini ölçebilirsiniz.
3. **Aynı koşullarda karşılaştırın.** Popülerlik, içerik tabanlı, işbirlikçi ve hibrit sıralamaları aynı katalog ve aynı kullanıcı geçmişiyle çalıştırın. Örneğin `K=5` ve `K=10` için `Precision@K` ilk K sıradaki ilgili film oranını, `NDCG@K` ise ilgili filmlerin üst sıralara ne kadar iyi yerleştiğini gösterir. Komşu sayısı, ortak film eşiği ve hibrit ağırlıkları doğrulama verisinde seçin. Son ayarları kaydedip test sonucunu bu ayarlarla raporlayın.
4. **Sohbet akışını ayrı ölçün.** “En fazla 100 dakika”, “şu filme benzer” ve “daha hüzünlü” gibi istekler için ortak senaryolar hazırlayın. Bu senaryolarda yalnız LLM, yalnız motor ve LLM destekli hibrit sistemi karşılaştırın. Yalnız motor için aynı kısıtları önceden yapılandırılmış alanlar olarak verin. Katalogda doğrulanamayan önerilerin oranını, filtrelere uyumu ve açıklamanın gerekçeye dayanmasını ölçün. Kullanıcı çalışmasında önerilerin yararlılığını ve açıklamaların anlaşılabilirliğini ayrıca değerlendirin.

Deney kaydına veri sürümünü ve sağlama toplamını, katalog tarihini, zaman sınırlarını, eşleşme sayılarını, ilgililik eşiğini, aday oluşturma kuralını, seçilen model ayarlarını ve ölçülen kullanıcı sayısını ekleyin. Böylece puanların hangi veri ve koşullarda elde edildiği izlenebilir.

## Toplantıda kısa anlatım

> MovieLens'teki anonim film puanlarından benzer zevkleri öğreniyoruz. `links.csv` sayesinde MovieLens filmlerini TMDB kataloğuyla eşleştiriyoruz. CineMatch kullanıcısının favorilerini Firestore'dan okuyup ortak film kimlikleri üzerinden bu geçmişe bağlıyoruz. Kullanıcı geçmişi az olduğunda sohbetten gelen tercih ve film içeriğiyle başlayabiliyoruz. Sıralamayı geçmişteki puanlarla, sohbet ve açıklama kalitesini de ayrı senaryolarla ölçüyoruz.

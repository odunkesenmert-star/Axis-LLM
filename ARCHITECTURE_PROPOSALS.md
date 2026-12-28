# Üç mimari aday | R0

**Öneri sırası.** A ile görevin zorluğunu ölçmek, B ile erişim hatasını yerelleştirmek, C'yi bu ikisine ve kesin artımlı bakıma karşı sınamak. Araştırma önceliğim B. Sorgulayıcıyı değiştirirken okuyucuyu sabit tutabilmek, başarısız bir deneyden bile bilgi sağlar. Bu sıra veya mimari seçimi onaylanmadı.

## Ortak sözleşme

$K_v$ sürümlü kayıtlar kümesi. Kayıt kimlik, dünya, özne, ilişki, nesne, işaret, bağlam, geçerlilik aralığı ve kaynak taşır. $q=(s,r_1,\ldots,r_h,z,t,c)$, başlangıçtan belirtilen ilişkilerle hedefe, verilen zaman ve bağlamda ulaşma iddiasıdır. Bileşik bir ilişki, dışarıdan bildirilen sonlu bir açılım taşıyabilir. Kurallar döngüsüzdür.

İki bit, son adımda olumlu ve açık olumsuz desteğin varlığını belirtir. Önceki adımlar yalnız olumlu kenarlardır. Dört sınıf destekli, çürütülmüş, bilinmiyor ve çelişkili. Olumsuz destek, sorgu için tanımlı ayrı işaretli yol anlamındadır. Bu özel semantik genel mantıksal değilleme değildir. Çıktı sınıf dağılımı, iki destek için kayıt izleri ve durma nedeni içerir. Bütçe bitişi ayrı işaretlenir.

Tüm adaylarda sınıf kaybı $L_y=-\log p(y|q,K_v)$, geçerli kanıt kayıtlarını işaretleyen yardımcı başlığın ikili çapraz entropisi $L_e$. İz etiketli ve etiketsiz koşullar ayrıdır. İlk karşılaştırmada yardımcı katsayılar sıfır, denetimli kolda 0,2. Sorgu izleri yalnız eğitim dünyalarından gelir. Dünya değişiminde kodlayıcı, indeks puanlayıcısı, normalizasyon istatistikleri ve kalibrasyon dahil tüm öğrenilen durum donar. Yeni kimlikler yerel yuvalar ve eşitlik ilişkileriyle gösterilir. Kalıcı varlık gömmesi yoktur.

$N$ kayıt, $n$ varlık, $R$ ilişki, $d$ genişlik, $L$ katman, $T$ adım, $k$ seçilen kayıt sayısı, $m$ adım başına aday sayısıdır. Aşağıdaki büyüklükler tek soru için yaklaşık ileri geçiştir. Ortak ham depo ve komşuluk indeksi $O(N+n)$, sabit genişlikli kayıt varsayılır. Eğitimde örnek sayısıyla çarpılan ileri ve geri geçişe optimizasyon ve indeks giderleri eklenir. Aktivasyon saklama hesabı yeniden hesaplama olmadan verilmiştir.

## A · Sabit erişim ve Transformer okuyucu

Başlangıç çevresinde katman sıralı tarama, yön ve ilişki uyumuna göre en fazla $k$ kayıt seçer. Eşitlikler etiketten bağımsız sabit sıralamayla kırılır. Tarayıcı hedefe erişim etiketi vermez. Soru, açılım ve kayıtların toplam uzunluğu $u$ simgedir.

$$H^0=E(q,K_v^{(k)}),\qquad H^{l+1}=F_l(H^l),\qquad p=\mathrm{softmax}(WH^L_q).$$

Öğrenilenler simge kodlayıcı, özdikkat blokları ve sınıf / kanıt başlıklarıdır. Geçici durum katman aktivasyonlarıdır. Ayrık taramaya gradyan gitmez. $L_A=L_y+\lambda L_e$. Çıkarım tek okuyucu geçişi ve kanıt işaretleme ile biter. Güncellemede indeks yenilenir, tüm soru tekrar okunur.

Parametre $O(Ld^2+Rd)$, süre taranan kayıtlar artı $O(L(u^2d+ud^2))$, eğitim aktivasyonu standart dikkatle $O(L(u^2+ud))$. Kısa ve seyrek dünyada öğrenilen aramayı geçebilir. Yoğun dallanma kanıtı kesebilir. Tarama çok iş yapıyorsa başarıyı okuyucuya atfetmemek için tüm küçük dünyayı veren ek kontrol gerekir.

## B · Ayrık sorgulayıcı ve bağımsız yinelemeli okuyucu

Sorgulayıcı $\phi$ başlangıçta soru, sonra kendi geçmişi ve görülen uçlardan bir özne, ilişki, işaret veya dur eylemi seçer. Sabit dizin geçerli kayıtları getirir. Okuyucu $\theta$ yalnız soru ve dönen kayıtları görür. Gizli sorgu vektörü paylaşılmaz.

$$a_t\sim\pi_\phi(\cdot|q,M_t),\quad D_t=I_v(a_t),\quad M_{t+1}=M_t\cup D_t,\quad h_{t+1}=\mathrm{GRU}_\theta(h_t,E_\theta(q,D_t)).$$

$M_t$ kayıt kimlikleri, boş sorgular ve arama sınırını da tutar. Sınıf başlığı $h_T$ üzerinden çalışır. Çıkarımda en olası geçerli eylem seçilir. Tekrarlar maskelenir. Dur, kayıt sınırı veya adım sınırı süreci bitirir.

$$L_B=L_y+\lambda L_e-\beta\sum_t\log\sum_{a\in A_t^*}\pi_\phi(a|q,M_t).$$

$A_t^*$ geçerli kanıtlardan birini ilerleten eylemler, yoklukta kalan kapsamı tarayan eylemlerdir. Ayrık erişim okuyucudan gradyan geçirmez. İzsiz kolda sorgulayıcı için beklenen $L_y+0{,}01T$ maliyetinin politika gradyanı, eğitim ortalaması taban değeriyle kullanılır. Yüksek varyans ayrı raporlanır. Eğitimde örneklenen yollar ile çıkarımdaki açgözlü seçim farklılaşabilir.

Sabit sayıda paylaşımlı blokla parametre $O(d^2+Rd)$, önceden kodlanmış adaylarla süre $O(T(md+d^2)+kd^2)$ ve indeks okumaları, aktivasyon $O(T(m+d)+kd)$. Depo değişince arama sıfırlanır. Geniş graflarda erken yanlış seçim geri dönüşü engeller. A tüm kanıt sığıyorsa, C birden çok eşzamanlı yol gerekliyse avantajlı olabilir.

## C · İki işaretli graf yayılımı ve sorgu kapsamı belleği

Neural LP ile artımlı görünüm bakımından esinlenen deneysel birleşim. Öğrenilen paylaşımlı denetleyici ilişki ağırlıklarını üretir. $A_{v,r}^{\pm}$ sabit seyrek komşuluk matrisleridir. $x_0$ başlangıç düğümünün birim satır vektörüdür.

$$\alpha_t=\mathrm{softmax}(g_\psi(q,t)),\qquad x_t^\pm=1-\exp\left(-\sum_r\alpha_{tr}x_{t-1}^+A_{v,r}^\pm\right).$$

$x_0^+=x_0$. Üstel dönüşüm eleman bazlıdır. Son hedefin iki skoru ve toplam yol kütlesi öğrenilen sınıf başlığına girer. Skorlar olasılık veya mantıksal doğruluk sayılmaz. Çalışma hafızası adım, düğüm, katkı veren kenarlar ve boş komşuluk okumalarını içerir. Sorgunun açılmış uzunluğu adım sayısını belirler.

$$L_C=L_y+\lambda L_e+\gamma\|p_{\rm artımlı}-p_{\rm tam}\|_1.$$

Gradyan seyrek çarpımdan ilişki ağırlıklarına ve başlığa gider. Kayıtlar, indeks ve geçersiz kılma kararı sabittir. Tutarlılık terimi yalnız eğitimde eşli dünyalarda ve yaklaşık önbellek varyantında denenir. Kesin sürümde sıfır olmalıdır. İzin açıklaması için en yüksek katkılı yollar ayrı doğrulanır.

**Ayırt edici müdahale.** Silmede kayıt kimliği, eklemede özne–ilişki–zaman kapsamı etkilenen yuvaları işaretler. Bunların sonraki bağımlıları yeniden hesaplanır. Aynı sonucun başka bir desteği korunabilir. Kural veya genel normalizasyon değişiminde tam hesaplamaya dönülür. Yalnız aynı sorunun sürüm çifti içinde bellek taşınır. Yumuşak dikkat tüm ilişkilere ağırlık verdiğinden kesin iz genişleyebilir. Eşikle budama ayrı, yaklaşık adaydır.

Parametre $O(d^2+Rd)$, tam süre $O(T(N+n+Rd+d^2))$, durum ve iz üst sınırı $O(T(n+N))$. Artımlı maliyet etkilenen adım-kenar sayısı ile ters dizin bakımına bağlıdır. Doygunluk, çok sayıda zayıf yanlış yol ve yüksek iz maliyeti risklidir. Kurallar tamamen biliniyorsa kesin sembolik çözüm daha ucuz ve güvenilir olabilir.

## Depo seçimi açık

Tablo geçerlilik filtresini, graf yol erişimini, sembolik kurallar kesin denetimi kolaylaştırır. Metin doğal çeşitlilik getirir ancak kaynak çözümleme hatasını ekler. Öğrenilebilir bellek yaklaşık benzerlik sağlar ancak silme ve kaynak kimliğini zorlaştırır. İlk karşılaştırmada aynı sürümlü kayıtların tablo ve graf görünümleri yeterlidir. Belirli ürün, veritabanı veya hazır model seçilmedi.

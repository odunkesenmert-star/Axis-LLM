# Ön deney protokolü | 0.1

28 Aralık 2026 · Onay öncesi öneri · Ölçülmüş sonuç yok

## 1. Görev ve bölme

[Adayların](ARCHITECTURE_PROPOSALS.md) dört sınıflı yol sorgusu kullanılır. Örnek bir dünya 32 varlık, 8 temel ilişki ve 128 işaretli kayıt içerir. Başlangıçta özne, ilişki ve nesne eşit olasılıkla seçilir, öz döngüler ve aynı işaretli tekrarlar atılır. İşaretler eşit olasılıklıdır. Ayrı kaynaklardan karşıt işaretlere izin verilir. Aynı zaman ve bağlamdaki geçerli kayıtlar sayılır. Ana koşul tek zaman ve bağlamdır.

Her dünya için 20 soru, sınıf başına beş örnek hedeflenir. Rastgele sorgu adayları bağımsız kesin çözücüyle etiketlenir. Yetersiz sınıfta kanıt yolu eklenerek dengelenen dünyalar ayrı tabaka olur. Kayıt sayısını korumak için aynı sayıda ilgisiz kayıt çıkarılır ve bütün etiketler tekrar denetlenir. Üretim denemeleri, reddedilen dünyalar ve sınıf dağılımları kaydedilir. Doğal sıklıklı, müdahalesiz ikinci kümede de rapor verilir. Sadece derece, uzunluk ve sıra gören kontrol dengeli kümede %30'u aşarsa veri tasarımı yeniden incelenir.

- Planlanan eğitim 1.000 dünya, doğrulama 100, her test ailesi 200 bağımsız dünya. Dünya bölme tohumları sırasıyla 101, 202 ve aile numarası artı 300. Eğitim tohumları 11, 23, 37, 53, 71. Önce 20 ayrı geliştirme dünyasıyla yapılabilirlik incelenir. Bunlar nihai puana girmez.
- Dünyalar bölmeden önce kimlik alanları ayrılır. Model yalnız her bölümde yeniden permüte edilmiş yerel kimlik görür. Dünya ve soru kopyaları, kimlikten arındırılmış kanıt şablonları ve tekrar oranları denetlenir. Aynı dünyanın tüm güncellemeleri aynı bölmede kalır. Aynı kuralın yeni olgulara uygulanması amaçlandığından ortak temel şablonlara yalnız aktarım kolunda izin verilir.
- Eğitim derinliği 1–3. Bileşim testine ayrılan sıralı ilişki çiftleri (1,2) ve (3,4) eğitim ve doğrulama sorgularında bulunmaz. Tekil ilişkiler görülür. Yeni kural testinde yeni bir takma adın açılımı soruda verilir. Gizli bir kuralı tahmin etme beklenmez. Boyut testi 64 varlık ve 256 kayıt kullanır. Derinlik, boyut ve bileşim önce ayrı değiştirilir.
- Veri sürümü, örnek kimlikleri, üretim kuralları, tohumlar ve bölme listeleri kilitlenir. Test etiketleri, arama izleri ve ideal cevaplar eğitim, ayar, erken durdurma ve indeks öğreniminden dışlanır. Test anında yalnız ilgili dünya erişime açılır. Gerçek metin kullanılmaz. Gelecekte kaynak, zaman ve yakın kopya grupları bölünmeden metin kabul edilmez.

## 2. Kontroller ve adalet

| Kol | Gördüğü bilgi | İşlev |
|---|---|---|
| P | Küçük Transformer eğitimde sabit dünya olgularını ve soru örneklerini görür, sınamada yalnız soru alır | Bilinen dünyada ezber ve değişim sonrası eski cevap eğilimi |
| A | Sabit getirici ve küçük Transformer | Standart dış bilgi referansı |
| B ve C | Aynı kayıtlar, farklı erişim | Ayrık arama ile yumuşak graf yayılımı |
| O | Aynı donmuş okuyucuya yeterli kanıt ve eşit sayıya tamamlayan ilgisiz kayıtlar | Erişim engeli kaldırılınca çıkarım |
| S | Tüm dünya ve kesin kurallar | Tam tarama, kesin artımlı destek sayımı ve etiket denetimi |

P için ayrı sabit dünya kolunda bütün öğrenenler aynı başlangıç olgularını ve soruları görür. Sonradan değişen olgulara erişemeyen P'nin kaybı bilgi yokluğuyla açıklanabilir. Bu fark tek başına mimari üstünlük sayılmaz. Ek P koluna güncellenen olgularla yeniden öğrenme bütçesi verilir ve maliyet ayrıca yazılır. Yeni dünyalarda tüm kayıtları bağlama alan A kontrolü bilgiye erişim farkını azaltır.

O koşulunda sınıf veya işaretlenmiş cevap verilmez. Çelişkide iki iz, yoklukta ilgili kapsamın eksiksiz komşulukları gerekir. Sıra karıştırılır. Kanıt sığmayan örnekler ayrıca tam kapsam koşulunda ölçülür. O ile normal koşul arasındaki fark dağılım değişiminden de doğabilir. C'nin tam taraması sınırlı erişimle aynı maliyet sayılmaz.

İlk eşleme aynı örnekler ve en fazla üç geçiş, ikinci eşleme eğitim FLOP farkı en fazla %5, üçüncü eşleme çıkarımda eşit kayıt okuma sınırı. Parametre farkı hedefi %10. Sağlanamayan eşlemeler açıkça belirtilir. Her kolda token, ara etiket sayısı, etkin/toplam parametre, gerçek adım, indeks yapımı ve güncelleme süresi, CPU/GPU zamanı, aktarım, RAM ve VRAM kaydedilir. Çarpma ve toplama iki FLOP sayılır. Ayrık indeks işlemleri için okunan kayıt ve bayt ayrıca gösterilir.

## 3. Önceden önerilen karar eşikleri

Birincil ölçüt H1. Diğerleri ayrı ikincil iddialardır. Eşikler mühendislik hedefidir, literatürden çıkmış evrensel sabitler değildir. Yüzde puan farkları eşli hesaplanır.

| Hipotez | Tek müdahale ve ölçüm | Destek koşulu |
|---|---|---|
| H1 Güncelleme | Aynı soru için tek kenar ekle veya sil. S'nin cevabı değiştirdiği çiftleri ve bağımsız kontrol sorularını ayır. | Değişen çiftlerde iki sürümü de doğru bilme ≥ %90 ve ilgisizlerde tahmin değişimi ≤ %2 |
| H2 Aktarım | Sabit ağırlıkla yeni kimlik ve yeni graf. Aynı dağılımda görülen dünyaların saklı sorularıyla kıyasla. | Yeni dünya doğruluğu ≥ %85 ve kayıp ≤ 5 puan |
| H3 Erişim | Aynı okuyucuda normal kayıtları O ile değiştir. | O doğruluğu ≥ %90 ve normalden kazancı ≥ 10 puansa erişim önemli darboğaz |
| H4 Genelleme | Derinlik 4–6, 7–8, saklı çift, yeni açılım ve büyük dünya ayrı | Her grupta ≥ %75 ve eşlenmiş kısa / tanıdık kontrole göre kayıp ≤ 15 puan |
| H5 Belirsizlik | Boş, eksik, çelişkili, süresi geçmiş ve ilgisiz kayıtlı koşullar | Bilinmiyor ve çelişki sınıflarında ayrı duyarlılık ≥ %85, bu iki grupta kesin tek taraflı cevap ≤ %5, çözülebilirlerde kapsama ≥ %80 |
| H6 Yerel düzeltme | Aynı soru ve sürümde tam, yalnız kayıt izli, kapsam izli ve kesin artımlı çözümü kıyasla | Tam sürümle gözlenen sıfır sınıf uyuşmazlığı ve tam hesaba göre ≥ %25 daha az kenar işlemi. Klasik yönteme üstünlük için ayrıca daha düşük uçtan uca süre gerekir. |
| H7 Uyarlama | Sabit ve öğrenilen durmayı aynı azami bütçede karşılaştır | Doğruluk kaybı ≤ 1 puan ve ortalama okuma tasarrufu ≥ %20 |

H1'de ekleme ve silme dengelenir. Alternatif kanıtın kaldığı bağımlı ama etiketi değişmeyen sorular üçüncü gruptur. H6'da yalnız önceki izde olmayan ekleme, son desteğin silinmesi ve çoklu destek ayrı raporlanır. Tam hesapla ara durum farkı, gereksiz yenilenen ve atlanan etkilenen yuvalar sayılır. H6 ileri aşamadır.

Her tohumun ham sonucu, ortalaması ve aralığı gösterilir. Tohum ve ardından dünya düzeyinde eşli yeniden örneklemeyle 10.000 tekrar, %95 aralık önerilir. Bir alt sınır hedefinde aralığın tamamı hedefte veya üstündeyse destek, tamamı altındaysa ret, kesişiyorsa belirsiz. Üst sınırda yön tersidir. Birleşik koşullarda tek kesin ihlal ret getirir. H6'da tek uyuşmazlık eşdeğerliği reddeder. Sıfır gözlenen hata evrensel kanıt değildir. İkincil sonuçlar keşifseldir. En iyi tohumu seçmek veya test sonrası eşiği değiştirmek yoktur.

## 4. Hata teşhisi ve ölçüm

| Kontrollü müdahale | Tanı için karşı olgu |
|---|---|
| Tek zorunlu kaydı depodan çıkar | Tam taramada da destek kayboluyorsa depoda eksik |
| Depoyu koru, kaydı getirilen kümeden çıkar | S tamda başarılı, altkümede başarısızsa erişim kaybı |
| Tarihi geçir, karşıt imzalı kayıt ekle veya kaynağı boz | Geçerlilik denetimi ve bağımsız üretici gerçeğini kıyasla |
| Doğru kanıtı sabitle, ara birleşimi değiştir | Aynı kanıtta S doğru, model ara durumu yanlışsa çıkarım kaybı |
| Doğru ara etiketi sabitle, çıktı eşlemesini değiştir | İç karar ve yayımlanan sınıf farklıysa ifade hatası |

Doğru/bozulmuş kanıt ile kesin/kasıtlı hatalı birleşim çaprazlanır. Hatalı birleşim ikinci adımda yanlış ilişki kullanır. Dört hücrede hem dış dünya gerçeği hem görülen kanıttan çıkan sonuç puanlanır. Tek yanlış kayıt güvenilir görünüyorsa modelin yanlışı tespit etmesi beklenmez. Çoklu hatalar birlikte kaydedilir. Ara karar bağımsız gözlenemiyorsa ifade ve çıkarım ayrımı tanımsızdır.

- Doğruluk tam sınıf eşleşmesidir. Tam çözüm ayrıca geçerli ve yeterli kanıt ile doğru durma gerektirir. Yokluk için tam kapsam kaydı aranır.
- Getirme kesinliği, dönen benzersiz kayıtların geçerli ispatlardan herhangi birinde yer alan oranıdır. Duyarlılık, geçerli asgari kanıt kümeleri içinde en yüksek kapsanan paydır. Çelişkide karşıt iki yol birlikte gerekir. Boş paydalar ayrı sayılır. Yeterli küme bulma oranı da verilir.
- Dört sınıflı Brier skoru kare olasılık hataları toplamının ortalaması, ECE on eşit genişlikte güven diliminin ağırlıklı mutlak farkıdır. Güven eşiği doğrulamada belirlenir. Çekimserlik, kapsama, cevaplananlarda hata ve bütçe tükenmesi ayrı raporlanır.
- Her defasında tek bileşen çıkarılır. A'da ilişki sıralaması, B'de iz denetimi, yinelemeli sorgu ve durma ayrı ayrı, C'de öğrenilen ilişki yerine bildirilen kesin ilişki, işaret ayrımı, kapsam izi ve yaklaşık tutarlılık cezası ayrı ayrı sınanır. Öğrenilen kısımlar aynı bütçeyle yeniden eğitilir. Durma için 2, 4 ve 8 adım sabit kontrolleri kullanılır.

## 5. Yerel kaynak sınırı

RTX 5080 16 GB ve 32 GB RAM için ilk öneri 1–4 milyon parametre, genişlik 128, 4 katmanlı başlangıç, en çok 512 simge, mikro parti 8, 8 sorgu ve 32 benzersiz kayıt. Tek belirteçle temsil edilemeyen kayıtlar için taşma sayılır. Grafın tümünü okuyan koşul ayrı tutulur. Yaklaşık 16 bayt/parametre varsayımıyla 4 milyon parametrenin ağırlık, gradyan ve optimizasyon durumu 64 MB olur. Aktivasyon, çalışma alanı, indeks ve ayırıcı maliyetleri buna dahil değildir.

Önerilen durdurma sınırı 12 GB tepe VRAM, 24 GB toplam RAM kullanımı veya ilk onaylı pilotta 30 dakika. Sonraki tam koşular için ölçümden sonra ayrı süre onayı gerekir. Gecikme için 20 ısınma ardından aynı 200 soruda tek örnek medyanı ve 95. yüzdelik, soğuk başlangıç ayrıca. Bunlar süre tahmini değildir. Veri denetimi tutmazsa, iki bağımsız kesin çözüm ayrışırsa veya sızıntı görülürse karşılaştırma geçersiz sayılır, ham sonuç korunur.

# Bilgi, erişim ve çıkarım | R0 literatür incelemesi

28 Aralık 2026 · Seçici tarama, 1993–2026

**Sonuç.** Değişebilir belleği eğitilmiş bir denetleyiciye bağlamak, graf üzerinde yol seçmek ve etkilenen sonuçları yeniden hesaplamak için ayrı ayrı güçlü öncüller var. Sınanmaya değer soru, bunların hangi birleşiminin aynı kaynak bütçesinde hem yeni dünyaya aktarımı hem de kanıtların güncelliğini koruduğudur.

## Okuma yöntemi

Yöntem adları, bilgi çatışması, çekimserlik, sistematik genelleme ve artımlı bakım üzerinden arXiv, yayıncı sayfaları, ACL Anthology, PMLR, NeurIPS ve yazar depoları tarandı. Mekanizması veya karşı örneği deney tasarımını değiştiren çalışmalar seçildi. İnceleme ağırlıkla birincil özetler, erişilen makale bölümleri ve depo belgelerine dayanır. Tüm tam metinler ve ekler incelenmedi. Sistematik derleme, tekrar deneyi veya yenilik taraması değildir.

Tablolarda **H** hakemli yayın kaydı, **Ö** incelenen arXiv ön baskısı ve ilk yükleme yılıdır. Ö etiketi daha sonra yayın yapılmadığı anlamına gelmez. Çok yazarlı kayıtlarda ilk yazar ve arkadaşları gösterildi. Bulgular yazarlara, son sütundaki değerlendirmeler bu projeye aittir. Depo açıklamaları teknik belgedir. Bağımsız teknik rapor veya pazarlama iddiası deney kanıtı olarak kullanılmadı.

## 1 · Bellek ve güncelleme

| Çalışma | Problem ve yöntem | Bildirilen sonuç | Sınır ve projedeki karşılığı |
|---|---|---|---|
| Gupta, Mumick ve Subrahmanian, 1993 H SIGMOD · [Maintaining Views Incrementally](https://www.cs.umd.edu/projects/hermes/publications/abstracts/mvi.html) | Taban kayıtları değişince türetilen görünümleri korumak için destek sayımı ve DRed | Özyinelemesiz durumda alternatif türetimler sayılabiliyor. DRed özyinelemeli durumda geniş bir kümeyi silip yeniden türetiyor. | Kesin kurallar varsayılır. C adayının klasik rakibi, yalnız tam hesaplamaya karşı kazanmak yetmez. |
| Weston, Chopra ve Bordes, 2014 Ö · [Memory Networks](https://arxiv.org/abs/1410.3916) | Soru yanıtlama için uzun süreli bellek ve öğrenilen çıkarım | Simülasyonda birden fazla destek cümlesini zincirleyebildi. | Destek seçimi denetimi avantaj olabilir. B'de ara etiket maliyeti ayrılmalı. |
| Graves, Wayne ve Danihelka, 2014 Ö · [Neural Turing Machines](https://arxiv.org/abs/1410.5401) | Dikkatle adreslenen yazılabilir bellekle algoritma öğrenme | Kopyalama, sıralama ve çağrışımsal hatırlamada ilk başarılar | Yumuşak adres kaynak kimliği garantilemez. Geçici bellek için örnek. |
| Graves vd., 2016 H Nature · [Hybrid computing using a neural network with dynamic external memory](https://www.nature.com/articles/nature20101) | DNC ile bellekte bağlantı ve gezinme öğrenimi | Rastgele graflardan ulaşım ve aile grafı gibi örneklere aktarım raporlandı. | Dinamik bellek bağımsız sürümlü depo sağlamaz. Graf aktarımı iddiasına yakın öncül. |
| Kirkpatrick vd., 2016 Ö · [Overcoming catastrophic forgetting in neural networks](https://arxiv.org/abs/1612.00796) | Ardışık görevlerde önemli ağırlık değişimlerini EWC ile cezalandırma | MNIST ve Atari görevlerinde önceki becerileri koruyabildi. | Görev koruma tekil olgu düzeltmesiyle eşdeğer değil. Yeniden eğitimli rakip için fikir. |
| Gu vd., 2024 H EMNLP · [Model Editing Harms General Abilities of Large Language Models: Regularization to the Rescue](https://aclanthology.org/2024.emnlp-main.934/) | Dört düzenleme yönteminin yan etkilerini ölçüp RECT ile değişimi sınırlama | İncelenen modellerde genel görev kayıpları görüldü, düzenlileştirme zararı azalttı. | Her düzenleme zararlı sayılamaz. Hedef başarısının yanında ilgisiz soruları ölç. |

## 2 · Metin getirme, dayanak ve güven

| Çalışma | Problem ve yöntem | Bildirilen sonuç | Sınır ve projedeki karşılığı |
|---|---|---|---|
| Guu vd., 2020 H ICML · [Retrieval Augmented Language Model Pre-Training](https://proceedings.mlr.press/v119/guu20a.html) | REALM, maskeli dil hedefinden gizli belge seçimi öğrenir. | Üç açık alan soru yanıtlama kıyaslamasında önceki yöntemleri geçti. | Büyük derlem etkisi ayrışmıyor. B için doğrudan sorgu etiketi gerektirmeyen rakip. |
| Lewis vd., 2020 H NeurIPS · [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://proceedings.neurips.cc/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) | Belgeyi dizi veya belirteç düzeyinde marjinalleştiren üretim | Üç açık alan soru görevinde dönemin en iyi sonuçlarını bildirdi. | Ön eğitimden kalan bilgi mevcut. Boş depo ve ters olgu müdahalesi gerekir. |
| Borgeaud vd., 2022 H ICML · [Improving Language Models by Retrieving from Trillions of Tokens](https://proceedings.mlr.press/v162/borgeaud22a.html) | RETRO, yakın metin parçalarına çapraz dikkat uygular. | The Pile üzerinde daha az parametreyle büyük modellerle karşılaştırılabilir performans | Trilyon ölçekli indeks ücretsiz değildir. Bellek ve erişim ayrı maliyetlerdir. |
| Gao vd., 2023 H EMNLP · [Enabling Large Language Models to Generate Text with Citations](https://aclanthology.org/2023.emnlp-main.398/) | ALCE ile atıf desteği ve yanıt kalitesini değerlendirme | ELI5'te en iyi sistemlerin bile yanıtlarının yaklaşık yarısında destek eksik kaldı. | Atıf bulunması doğruluk sağlamaz. Her çıkarımın öncüllerini sınamak gerekir. |
| Wang vd., 2025 H ACL · [Astute RAG: Overcoming Imperfect Retrieval Augmentation and Knowledge Conflicts for Large Language Models](https://aclanthology.org/2025.acl-long.1476/) | İç ve dış bilgiyi kaynağa göre yinelemeli uzlaştırma | Gemini ve Claude deneylerinde kusurlu getirmeye dayanıklılık arttı. | İç bilgi bazen yararlı olabilir. Sentetik dünyada dış kaynağın yetkisi deney varsayımıdır. |
| Won vd., 2026 H Findings EMNLP · [Sieve and Sage: Efficient Distraction Filtering for Reliable RALM Abstention](https://aclanthology.org/2026.findings-emnlp.2356/) | Kanıt yokluğunu dikkat dağıtan belgelerden ayıran ön filtre | İncelenen tek aşamalı tabanlara göre doğruluk ve hız kazançları | Getirilen kümede yokluk, depoda yokluğu ispatlamaz. İki durumu ayrı etiketle. |
| Guo vd., 2017 H ICML · [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a) | Güven ile doğruluk uyumsuzluğunu sıcaklık ölçekleme ile düzeltme | Birçok testte tek parametreli düzeltme etkiliydi. | Dağılım kaymasında garanti yok. Ayarı doğrulamada sabitle, OOD'de ayrıca ölç. |

## 3 · Muhakeme, planlama ve genelleme

| Çalışma | Problem ve yöntem | Bildirilen sonuç | Sınır ve projedeki karşılığı |
|---|---|---|---|
| Yang, Yang ve Cohen, 2017 H NeurIPS · [Differentiable Learning of Logical Rules for Knowledge Base Reasoning](https://proceedings.neurips.cc/paper_files/paper/2017/file/0e55666a4ad822e0e34299df3591d979-Paper.pdf) | Neural LP, ilişki işlemlerinin yapısını ve ağırlıklarını öğrenir. | Freebase ve WikiMovies dahil kıyaslarda iyileşme | Yumuşak yol toplamı mantıksal ispat değildir. C için doğrudan rakip. |
| Das vd., 2017 Ö · [Go for a Walk and Arrive at the Answer: Reasoning Over Paths in Knowledge Bases using Reinforcement Learning](https://arxiv.org/abs/1711.05851) | MINERVA, sorguya koşullu ayrık graf yürüyüşü öğrenir. | Birden çok veri kümesinde önceki yöntemleri geçti. | Doğru hedefe tesadüfi yol ulaşabilir. B'nin izini denetle. |
| Reed ve de Freitas, 2015 Ö · [Neural Programmer-Interpreters](https://arxiv.org/abs/1511.06279) | Ortak yinelemeli çekirdek ve alt program belleğiyle program edinme | Toplama, sıralama ve 3B nesne dönüşümlerini öğrendi. | Zengin yürütme izleri kullanıldı. Sadece son yanıtla öğrenme iddiasını desteklemez. |
| Tamar vd., 2016 H NeurIPS · [Value Iteration Networks](https://proceedings.neurips.cc/paper/2016/hash/c21002f464c5fc5bee3b98ced83963b8-Abstract.html) | Değer yinelemesini ağ içinde yaklaşık hesaplayarak planlama | Yeni ortamlarda karşılaştırılan politikalara göre daha iyi genelleme | Yerel geçiş yapısı avantaj sağlar. Grafın düzenini değiştirerek sına. |
| Vaswani vd., 2017 Ö · [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Dizi dönüşümü için özdikkat | Çeviri görevlerinde güçlü kalite ve paralel eğitim | Çeviri uzun kanıt zinciri ölçmez. A için güçlü ve basit başlangıç. |
| Graves, 2016 Ö · [Adaptive Computation Time for Recurrent Neural Networks](https://arxiv.org/abs/1603.08983) | Öğrenilen durma ve işlem cezası | Sentetik görevlerde uyarlama görüldü, karakter modellemede büyük kazanç çıkmadı. | Daha çok adımın değeri göreve bağlı. Sabit bütçeyle kıyasla. |
| Dehghani vd., 2018 Ö · [Universal Transformers](https://arxiv.org/abs/1807.03819) | Paylaşılan dönüşümü konum bazlı durmayla yineleme | Çeşitli algoritmik ve dil görevlerinde standart Transformer'ı geçti. | Paylaşım ve durma etkisini ayrı kaldır. Sınırsız derinliğe aktarım çıkmaz. |
| Lake ve Baroni, 2018 H ICML · [Generalization without Systematicity: On the Compositional Skills of Sequence-to-Sequence Recurrent Networks](https://proceedings.mlr.press/v80/lake18a.html) | SCAN'de bilinen parçaları yeni komutlarda birleştirme | Küçük dağılım farklarında başarı, sistematik bileşimlerde ağır kayıp | Tek bir rastgele bölme yanıltabilir. Kural bileşimlerini ayrı tut. |
| Tafjord, Dalvi ve Clark, 2021 H Findings ACL · [ProofWriter: Generating Implications, Proofs, and Abductive Statements over Natural Language](https://aclanthology.org/2021.findings-acl.317/) | Teoriden sonuç ve doğal dilde kanıt üretimi | Kontrollü teorilerde sonuçlarla birlikte destekleyen kanıtlar üretebildi. | Kontrollü dil ve hazır model avantajı var. İspat ile son etiketi ayrı puanla. |
| Veličković vd., 2022 H ICML · [The CLRS Algorithmic Reasoning Benchmark](https://proceedings.mlr.press/v162/velickovic22a) | Algoritmaların ara durumlarını ortak kıyaslama düzenine taşıma | Birden çok işlemciyi karşılaştıran görev ve referans sonuçları sundu. | Ara durum erişimi ek denetimdir. Boyut transferi ile yeni olgu transferini ayır. |

## Karşılaştırma matrisi

| Aile | Değişen durum | Öğrenme sinyali | En ayırt edici kontrol |
|---|---|---|---|
| EWC / düzenleme | Ağırlıklar | Yeni görev veya düzeltme | Eski beceri kaybı ve güncelleme maliyeti |
| NTM / DNC | Yazılabilir yuvalar | Görev kaybı | Oturum sıfırlama |
| REALM / RAG / RETRO | Metin indeksi | Dil veya yanıt | Ters olgu ve arama maliyeti |
| MINERVA / Neural LP | Graf | Yol ödülü veya sonuç | Geçerli alternatif yollar |
| NPI / ProofWriter | Program veya teori | İz veya kanıt | Ara denetimsiz eş |
| DRed / sayım | Türetilmiş kayıtlar | Öğrenme yok | Silme, ekleme, çoklu destek |

## Açık uygulamalar ve haklar

[DeepMind DNC](https://github.com/google-deepmind/dnc) TensorFlow tabanlı bellek örneği, [DeepMind CLRS](https://github.com/google-deepmind/clrs) kodlayıcı, graf işlemcisi ve çözücüyü ayıran JAX referansları içeriyor. İki depo sayfasında Apache-2.0 görülüyor. İnceleme README ve lisans göstergesi düzeyinde kaldı. Kod alınmadı, çalıştırılmadı. İleride yeniden kullanım öncesi sürüm, LICENSE, varsa NOTICE, değişiklik bildirimleri ve bağımlılıklar kontrol edilmeli. Ayrı veri paketleri, metinler ve ağırlıklar için bu inceleme kullanım izni doğrulamadı. İlk tasarım kendi sentetik kayıtlarını öngörüyor.

## Olası katkı ve açık sorular

En dar katkı adayı, ekleme ve silmelerde **öğrenilmiş erişimin kaçırdığı bağımlılıkları** tam tarama ve kesin artımlı bakıma karşı ölçen eşli deneydir. Yeni kenar daha önce okunmamış olabilir. Yalnız okunan kimliklerden oluşan iz bu değişimi yakalayamaz. Boş dönen sorguların kapsamını da saklamak hangi maliyetle işe yarar?

İkinci soru, aynı kanıt verildiğinde öğrenilen erişimin görünür kazancının sürüp sürmediğidir. Üçüncüsü, dış kaynağa uyum artarken yanlış kaynağa itaatin de artıp artmadığıdır. Bağımsız güven sinyali olmayan tek yanlış kaydı sistem her zaman ayıramaz. Bu tarama önerilen birleşimin literatürde bulunmadığını göstermiyor.

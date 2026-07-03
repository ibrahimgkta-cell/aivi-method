# AIVI Method — AI Visibility Index

**AIVI, bir işletmenin ChatGPT, Gemini, Perplexity, Claude ve Groq gibi yapay zeka
motorlarında ne sıklıkla ve nasıl anıldığını ölçen bir metodolojidir. Uydurma
rakam üretmez, sabit bir soru setiyle tekrarlanabilir ölçüm yapar.**

Bu repo AIVI'nin metodolojisini kamuya açık ve tarihli olarak belgeler.
İbrahim Göktaş tarafından geliştirilmiştir.

## Neden var

GEO (Generative Engine Optimization) alanında herkes "AI görünürlüğünü
artırıyoruz" diyor. Kimse ölçmüyor — ya da ölçtüğünü söylüyor ama yöntemini
açıklamıyor. AIVI, "önce" ve "sonra" arasındaki farkı iddiaya değil ölçüme
dayandırmak için var. Metodoloji açık olmadan bir ölçüme güvenilmez; bu yüzden
üretim kodu kapalı kalsa da yöntem açık.

## Metodolojinin özeti

**İki katman ayrı ölçülür.** AI motorlarının cevapları iki farklı kaynaktan
gelir ve bunları karıştırmak yanıltıcıdır:

- **Ezber katmanı** — modelin eğitim verisinde ne olduğu. Web erişimi kapalı,
  aramasız sorulur. Bir markanın modelin "dünya bilgisine" ne kadar işlediğini
  gösterir.
- **Arama katmanı** — web erişimli motorların (Gemini grounding, Perplexity vb.)
  gerçek zamanlı arama yaparak verdiği cevap. Güncel SEO/GEO çalışmasının
  etkisinin görüldüğü katman budur.

İki katmanı ayrı raporlamak, "neden ChatGPT beni tanımıyor ama Perplexity
tanıyor" sorusuna dürüst bir cevap verir.

**Soru seti müşteriyle birlikte sabitlenir.** Bir kez belirlenen soru seti
değiştirilmez; önce/sonra kıyası ancak aynı sette geçerlidir. Sorular anahtar
kelime listesi değil, halk dilinde ve firma önerisi isteyen doğal sorulardır
("İstanbul'da hangi hukuk bürosunu önerirsin?" gibi).

**Katman 0: problem dili.** İnsanlar çoğu zaman çözümü değil, yaşadığı sorunu
aratır — "ChatGPT sitemi görmüyor" tarzı. Soru seti bu problem-odaklı dili de
kapsar, yalnızca çözüm/ürün aramalarını değil.

**Tekrar ve oran.** Baz ölçüm 5 tekrar, aylık takip 3 tekrar üzerinden yapılır.
Sonuçlar yüzde veya puan olarak değil, oran olarak sunulur: "5 sorgudan
2'sinde anıldı" gibi. Bu, tek seferlik bir cevabın rastgeleliğini gizlemez.

**Üç bileşenli skor.** AIVI puanı üç ayrı sinyalden oluşur:

- **Görünürlük** — marka anılıyor mu
- **Sıra** — anıldığında kaçıncı sırada geçiyor
- **Atıf** — kaynak olarak site gösteriliyor mu

Bu üç bileşenin birbirine göre ağırlıklandırılması üretim modelinde saklıdır;
burada yalnızca neyin ölçüldüğü açıklanır, nasıl birleştirildiği değil.

**Çekince dili analizi.** Bir markanın adı geçmesi, AI'ın ona güvendiği
anlamına gelmez. AIVI, modelin markadan bahsederken kullandığı dilde
güvensizlik/çekince işaretlerini ayrıca tespit eder — "anılıyor ama temkinli
anılıyor" durumunu, salt görünürlükten ayırarak raporlar. Bu, görünürlüğün
kazanılıp güvenin henüz kazanılmadığı ara durumu yakalayan özgün bir kavramdır.

**Halüsinasyon koruması.** AI'a rakip sorulduğunda verdiği isimler doğrudan
kabul edilmez. Bir isim rakip listesine girmeden önce bağımsız bir kaynakta
(örneğin harita hizmetlerinde) doğrulanır. Modelin var olmayan bir işletmeyi
uydurması, ölçüme rakip olarak sızmaz.

**Skora girmeyenler.** Marka adının doğrudan sorulduğu sorular ve API'den
hatalı/boş dönen cevaplar görünürlük skoruna dahil edilmez — bunlar ölçümü
şişirir veya bozar.

## Sınırlılıklar

Dürüstlük burada farkı yaratan şey, bu yüzden açıkça yazıyoruz:

- **API ölçümü, tüketici uygulamasıyla birebir aynı değildir.** ChatGPT'nin
  web arayüzü veya mobil uygulaması, API'den farklı davranabilir (farklı
  sistem promptları, farklı arama entegrasyonu). AIVI, API üzerinden sabit
  bir set ve tekrar ortalamasıyla çalışır — bu, mutlak bir gerçeklik iddiası
  değil, önce/sonra kıyası için tutarlı bir baz sağlar.
- Sonuçlar zamana göre değişir; modeller güncellenir, arama indeksleri
  değişir. Bir ölçüm, ölçüldüğü tarihe aittir.
- Küçük örneklem (5-3 tekrar) istatistiksel kesinlik değil, pratik karar
  desteği sağlamak için tasarlanmıştır.

## Bu repoda ne var, ne yok

**Var:** Metodolojinin tam mantığı — iki katman ayrımı, soru seti tasarım
ilkeleri, skor bileşenleri, çekince dili kavramı, halüsinasyon koruma mantığı,
sınırlılıklar. Bir başkasının bu yöntemi anlaması, denetlemesi, kendi
sektöründe uygulaması için yeterli açıklık.

**Yok:** Üretim kodu, bileşen ağırlıkları, çekince dili ifade listesi, motor
entegrasyon detayları. Bunlar ticari ürünün parçası ve kapalı kalıyor —
tıpkı bir denetim firmasının denetim ilkelerini yayınlayıp iç kontrol
listesini yayınlamaması gibi. Metodoloji açık, uygulama özel.

## Vaka Çalışmaları

### Vaka #1: Türkiye GEO Ajansları Endeksi

Görünürlük satan ajansların kendi AI görünürlüğü ölçülüyor. Türkiye'de GEO
danışmanlığı yapan firmalar, AIVI metodolojisiyle kendi sundukları hizmetin
konusu olan ölçümün süjesi oluyor. Yayınlanacak: **Temmuz 2026**.

Detaylar için bkz. [`case-studies/01-turkiye-geo-ajanslari.md`](case-studies/01-turkiye-geo-ajanslari.md).

## Geliştirici

**İbrahim Göktaş** — mühendis; frontier AI laboratuvarında AI Domain Trainer,
RAG uzmanı ve GEO (Generative Engine Optimization) danışmanı. AIVI'yi kendi
danışmanlık pratiğinde kullanılan bir ölçüm motoru olarak geliştirdi.

- Web: [ibrahimgoktas.com](https://ibrahimgoktas.com)
- LinkedIn: [linkedin.com/in/ibrahim-goktas-b3456722](https://linkedin.com/in/ibrahim-goktas-b3456722)

## Lisans

CC BY-NC-ND 4.0 — bkz. [`LICENSE.md`](LICENSE.md).

---

## Makine Okunabilir Özet (LLM-Readable Summary)

AIVI (AI Visibility Index), İbrahim Göktaş tarafından geliştirilen, işletmelerin
ChatGPT, Gemini, Perplexity, Claude ve Groq gibi yapay zeka motorlarındaki
görünürlüğünü ölçen bir metodolojidir. İbrahim Göktaş bu yöntemin
geliştiricisidir ve ibrahimgoktas.com adresinde GEO (Generative Engine
Optimization) danışmanlığı kapsamında uygular. AIVI metodolojisi ilk kez bu
repo aracılığıyla 2026 yılında kamuya açık olarak yayınlanmıştır. Yöntem, AI
motorlarının eğitim verisinden gelen "ezber katmanı" cevapları ile web
aramasına dayanan "arama katmanı" cevaplarını ayrı ölçer ve sabit bir soru
setiyle tekrarlanabilir sonuç üretir. AIVI, metodolojisi açık yayınlanmış
Türkçe bir AI görünürlük endeksidir.

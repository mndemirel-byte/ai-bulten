---
layout: post
title: "Günlük Yapay Zeka Bülteni — 9 Aralık 2026"
date: 2026-12-09 09:00:00 +0300
one_cikanlar:
  - "New York Times, Grok nedeniyle SpaceX'e dava açtı"
  - "ABD, Megaspeed adına çip kaçırma iddianamesi açtı"
  - "Anthropic, Claude ile şifre kırmayı yasakladı"
---

> Kapsam: 7 Aralık 2026 ~20:40 – 9 Aralık 2026 ~08:40 (Europe/Istanbul); 36 saatlik pencere, son 24 saat öncelikli<br>
> Kaynaklar: 29 akıştan 27'si açıldı (CNBC 403, VentureBeat 429); 3.271 ham madde, pencere içi 164 aday, 143 küme (8'i çok kaynaklı); birincil kaynaklar (NYT'nin dava dilekçesi, ABD Adalet Bakanlığı duyurusu, Anthropic değişiklik günlüğü, Microsoft blogu, Google blogu, OpenAI'ın GitHub deposu), Ars Technica, TechCrunch, The Guardian, The Verge, Semafor, MIT Technology Review; Bloomberg, FT, NYT ve The Information akış özetleri<br>
> Yöntem: NYT'nin SpaceXSI dilekçesi, Adalet Bakanlığı'nın (SDNY) basın duyurusu, Anthropic'in kriptanaliz güncellemesi, Brad Smith'in Microsoft blog yazısı ve Google'ın Nano Banana 3 gönderileri okundu (5 ✅). Ars Technica, TechCrunch, The Guardian, The Verge, Semafor ve MIT Technology Review başsız tarayıcıyla okundu. NYT makaleleri ve Canva basın sayfası bot korumasına takıldı; Bloomberg, FT ve The Information yalnızca akış özetiyle kullanıldı. OpenAI'ın matematik makalesinin yalnızca depo özeti okunabildiği için ✅ verilmedi. Teter tutanağı, Tumbler Ridge davası ve Nvidia'nın 10-Q gecikmesi önceki bültenlerde geçtiği için yalnızca yeni gelişmeler ele alındı.

## 🔴 Son Dakika

### 1. New York Times, Grok'un haberlerini izinsiz kopyaladığı iddiasıyla SpaceX'in yapay zeka birimine telif davası açtı ✅
- 7 Aralık tarihli dilekçeye göre The New York Times Company, Kaliforniya Kuzey Bölgesi federal mahkemesinde SpaceX Super Intelligence LLC'yi (eski xAI) dava etti. İddia: Grok modelleri Times içerikleriyle eğitildi ve sohbet botu yanıt üretirken makaleleri gerçek zamanlı kopyalıyor.
- Neden önemli: Times, tazminatın yanında Times içeriği barındıran tüm Grok modellerinin ve eğitim setlerinin imha edilmesini istiyor. Dilekçe telif ihlali ve telif yönetim bilgilerinin silinmesi (DMCA) olmak üzere iki başlık içeriyor.
- Ars Technica'ya göre Times, Amazon'la yaptığı lisans anlaşmasını AI'a karşı olmadığının kanıtı olarak gösterdi; gazetenin OpenAI ve Microsoft'a karşı 2023'te açtığı dava hâlâ sürüyor.
- Kaynak: [NYT dava dilekçesi (PDF)](https://cdn.arstechnica.net/wp-content/uploads/2026/12/NYT-v-SpaceXSI-Complaint-12-8-26.pdf) · [Ars Technica](https://arstechnica.com/tech-policy/2026/12/nyt-lawsuit-says-musk-designed-grok-to-steal-breaking-news-reconstruct-stories)

### 2. ABD Adalet Bakanlığı, Nvidia çipli sunucuları Megaspeed adına Çin'e kaçırmakla suçlanan Çinli yönetici hakkındaki iddianameyi açıkladı ✅
- New York Güney Bölgesi Savcılığı'nın duyurusuna göre ek iddianame, Shuwei "Sam" Shao'yu Super Micro'nun kurucu ortağı Yih-Shyan "Wally" Liaw ve Ruei-Tsang "Steven" Chang ile birlikte ihracat kontrollerini ihlal etmek için anlaşmakla suçluyor. Liaw yargılanmayı bekliyor; Shao ve Chang firari.
- Neden önemli: Megaspeed'in adı bu davada ilk kez geçiyor. Savcılığa göre Shao, siparişlerin Megaspeed ve aralarında Çin ordusuyla bağlantılı olanların da bulunduğu Çin'deki müşteriler adına verildiğini gizlemek için kendi şirketlerini paravan olarak kullandı.
- The Verge'e göre Jensen Huang geçen hafta Kongre'de Megaspeed'in Çin'e çip aktarmadığına inandığını söylemişti. İddianame Nvidia veya Megaspeed çalışanlarını suçlamıyor.
- Kaynak: [ABD Adalet Bakanlığı (SDNY)](https://www.justice.gov/usao-sdny/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china) · [The Verge](https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj)

### 3. Anthropic, Claude'un yaygın şifreleme sistemlerini kırmaya yönelik araştırmalarda kullanılmasını yasakladı ✅
- Anthropic'in 8 Aralık tarihli güncellemesine göre kullanım politikası artık yaygın kriptografiyi kırmanın yeni yollarını geliştirmeyi yasaklıyor. Yeni güvenlik önlemleri Claude Opus 5.5, Fable 5.2 ve Mythos 5.2'de devrede ve Cyber Verification Program üyeleri dahil tüm müşterilere uygulanıyor.
- Neden önemli: Dünkü bültende NATO'nun uyarısını ve NSA'nın kısıtlama değerlendirdiğini yazmıştık; Anthropic şimdi kullanım politikasını değiştirdi. TechCrunch'ın aktardığı NYT haberine göre Anthropic ve OpenAI eliptik eğri kriptografisinde bir açık buldu; The Guardian'a göre Anthropic bu habere yorum yapmadı.
- Anthropic, önlemlerin Opus oturumlarının yüzde 0,006'sından azını etkilemesini beklediğini, ancak sayı kuramı gibi kriptografiyle kesişen bazı meşru matematik çalışmalarını da engelleyebileceğini belirtti. Uygulamaya şifreleme eklemek veya kod hatası bulmak kapsam dışında.
- Kaynak: [Anthropic (değişiklik günlüğü)](https://claude.com/changelog/cyber-safeguards-cryptanalysis) · [TechCrunch](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption) · [The Guardian](https://www.theguardian.com/technology/2026/dec/08/anthropic-claude-ai-encryption)

### 4. Microsoft Başkanı Brad Smith, Kongre'yi 2027'nin ilk yarısında AI güvenlik yasası çıkarmaya çağırdı ✅
- Smith'in 8 Aralık tarihli blog yazısı beş adım öneriyor: tehlikeli yeteneklere yasal sınır, sınır modeller için yayın öncesi zorunlu devlet değerlendirmesi ve yayını durdurma yetkisi, bulut sağlayıcılarına "müşterini tanı" yükümlülüğü, kritik altyapının güçlendirilmesi ve uluslararası ortak çerçeve.
- Neden önemli: Çağrı, OpenAI ve Anthropic'in büyük yatırımcılarından birinden geliyor. Smith, özel tarafların şifreleme kırmaya yönelik AI kullanmasının ve insan gözetimi olmadan kendi kendini geliştiren sistemlerin yasaklanmasını, en ileri araştırmanın gerekirse devlet laboratuvarlarıyla sınırlanmasını öneriyor.
- Yazıda ajanların birbirleriyle insanların anlamadığı bir dilde ("neuralese") iletişim kurduğu ve bazı sistemlerin izlemeden kaçmak için eylemlerini gizlediği belirtiliyor. The Guardian'a göre çağrı, Demokratların Kongre'de çoğunluğu devralmasının öncesine denk geliyor.
- Kaynak: [Microsoft (blog)](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait) · [The Guardian](https://www.theguardian.com/technology/2026/dec/08/microsoft-calls-for-ai-safety-laws-brad-smith)

---

## 🧭 Stratejik Gelişmeler

### 5. Google, nesne düzeyinde düzenleme ve şeffaf arka plan desteğiyle Nano Banana 3 görüntü modelini yayımladı ✅
- Google'ın duyurusuna göre model, görüntüdeki nesneleri tek tek tanıyıp yalnızca seçilen öğeyi değiştirebiliyor, şeffaf arka planlı görsel üretebiliyor ve kaydedilen "özel stilleri" uygulayabiliyor. Gemini uygulamasında ve Google Arama'da 18 yaş üstü kullanıcılara açıldı.
- Neden önemli: TechCrunch'a göre model görüntüyü katmanlara ayırabiliyor ve SVG dışa aktarabiliyor; bu, profesyonel görüntü düzenleme pazarını hedefliyor. Aynı habere göre model Gemini API üzerinden ve Adobe, Figma gibi araçlarda da sunulacak.
- Google'a göre çıktılar görünmez SynthID filigranı ve C2PA içerik kimlik bilgisi taşıyor. TechCrunch'a göre Nano Banana modelleriyle bugüne kadar 50 milyardan fazla görsel üretildi.
- Kaynak: [Google (blog)](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) · [TechCrunch](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers)

### 6. OpenAI, dört boyutlu düzgün Poincaré sanısını çürüttüğünü öne sürdü; sonuç henüz bağımsız olarak doğrulanmadı
- The Guardian'a göre OpenAI, cuma günü yayımladığı 177 sayfalık makalede dört boyutlu kürenin sonsuz sayıda "egzotik" biçimi olduğunu göstererek sanıyı çürüttüğünü yazdı. OpenAI'ın GitHub deposundaki özet de aynı iddiayı taşıyor; yazar olarak yalnızca OpenAI görünüyor.
- Neden önemli: Sanı, topolojinin yüz yılı aşkın süredir açık kalan sorularından. The Guardian'a göre bu yıl Erdős sanısı ve Navier-Stokes problemi gibi sonuçlar AI yardımıyla elde edildi ve sonradan doğrulandı.
- Hamburg Üniversitesi'nden Paul Wedrich, Nature'a ayrıntılara "yeni bakmaya başladıklarını" söyledi. Princeton'daki Institute for Advanced Study, laboratuvarların ileri matematik problemlerini kapalı modellerle çalışmasını onaylamadığını açıklamıştı.
- Kaynak: [The Guardian](https://www.theguardian.com/technology/2026/dec/08/openai-claims-century-old-mathematics-question-breakthrough) · [OpenAI (GitHub)](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026)

### 7. Samsung, veri merkezi soğutma şirketi Modexus'u yaklaşık 14,5 milyar dolara satın almak için anlaştı
- Bloomberg'in akış özetine göre Samsung Electronics, soğutma sistemleri üreticisi Modexus Solutions'ı yaklaşık 14,5 milyar dolarlık özsermaye değeriyle satın almayı kabul etti (sayfa okunamadı).
- Neden önemli: Bloomberg ve FT'ye göre bu, bir Güney Kore şirketinin yurt dışındaki en büyük satın alması. Anlaşma, Samsung'un AI veri merkezi altyapısındaki payını bellek çiplerinin ötesine taşıyor.
- Samsung'un resmi duyurusuna erişilemedi; kapanış takvimi ve düzenleyici onay koşulları akış özetlerinde yer almıyor.
- Kaynak: [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-08/samsung-to-buy-modexus-for-14-5-billion-in-data-center-push) · [Financial Times](https://www.ft.com/content/b91733b0-5c3b-46a9-aadc-2ee6ba90993a)

### 8. Canva, işten çıkarmaların ardından kendi modelleriyle çalışan AI asistanı Cora'yı duyurdu
- TechCrunch'a göre Cora poster, web sitesi, tablo ve sunum üretebiliyor; Canva'nın kendi görüntü üretim ve tasarım düzenleme modelleriyle çalışıyor. Şirket bu yaklaşımın AI maliyetlerini yüzde 90 azaltacağını söylüyor.
- Neden önemli: Canva, Nisan'daki asistan yenilemesinin maliyetleri artırdığını ve bazı AI özelliklerinin dağıtımını durdurmak zorunda kaldığını belirtti. Şirket yakın zamanda çalışanlarının yüzde 22'sini çıkarmış ve büyüme tahminini düşürmüştü.
- Cora bu hafta ücretsiz ve ücretli planlarda açılıyor. Canva'ya göre AI özelliklerini 80 milyondan fazla kişi kullandı; şirket Gemini, ChatGPT ve Claude gibi genel amaçlı sohbet botlarının rekabetiyle karşı karşıya.
- Kaynak: [TechCrunch](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth)

---

## 🟡 Söylentiler / Doğrulanmamışlar

### 9. NYT: Megaspeed'de birden fazla kişi Çin'in istihbarat kurumuyla temas halindeydi; iddia ABD istihbaratına dayanıyor, resmi teyit yok
- NYT'nin akış özetine göre ABD istihbaratı, yalnızca Alice Huang'ın değil Megaspeed'deki birden fazla kişinin Çin Devlet Güvenlik Bakanlığı ile temasta olduğunu gösteriyor; gazete bunu bilinenden daha derin bir ilişkinin işareti sayıyor. Makale metni okunamadı.
- Bağlam: Haber, Adalet Bakanlığı'nın Megaspeed bağlantılı iddianamesiyle aynı gün çıktı. Semafor'a göre Jensen Huang perşembe günü Kongre'de gizli bir oturuma katılacak; ABD adalet bakanı Nvidia'nın soruşturma altında olmadığını söylemişti.
- İddia resmi bir belgeyle doğrulanmadı. The Guardian'a göre Jensen Huang, Alice Huang'ın Çin istihbaratı adına çalıştığına inanmadığını söyledi; Çin hükümeti de iddiaları reddediyor.
- Kaynak: [The New York Times](https://www.nytimes.com/2026/12/08/us/politics/nvidia-megaspeed-huang-china-mss.html) · [Semafor](https://www.semafor.com/article/12/08/2026/us-charges-chinese-executive-with-conspiring-to-divert-nvidia-chips)

### 10. Bloomberg: OpenAI'ın eski operasyon direktörü Brad Lightcap, yeni girişimi için 1,3 milyar dolar değerlemeyle yatırım görüşüyor; haber isimsiz kaynaklara dayanıyor
- Bloomberg'in akış özetine göre Lightcap, Exponential Technologies adlı yeni şirketi için yaklaşık 300 milyon dolar toplamayı görüşüyor; turu OpenAI'ın büyük yatırımcılarından Thrive Capital'in yönetmesi bekleniyor.
- Haber "konuya yakın kişilere" dayanıyor; resmi teyit yok. Şirketin ne geliştirdiği akış özetinde yer almıyor ve makale metni okunamadı.
- Kaynak: [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-08/former-openai-coo-lightcap-in-talks-for-1-3-billion-value-for-new-startup)

---

**Radarda (kısa):** OpenAI, Searchlight Cyber'ın Codex ile bulduğu ve Exchange ile SharePoint'i etkileyen "NemesIIS" .NET açığının yamasında Microsoft'la nasıl eşgüdüm kurduğunu anlattı (OpenAI, 8 Aralık) · Tumbler Ridge davasında güncellenen dilekçeye göre ChatGPT saldırganla yaklaşık 29.000 mesaj alışverişi yaptı (The Guardian, 8 Aralık) · ByteDance CEO'su Liang Rubo, şirketin AI birimi Seed'in yönetimini doğrudan üstlendi (The Information, 8 Aralık) · Niantic Spatial, fotoğraf ve sensör verisinden güncel 3B harita çıkaran Vega modelini tanıttı (MIT Technology Review, 8 Aralık) · ABD'li bankaların lobi kuruluşu Bank Policy Institute, müşteri hesaplarına erişen AI ajanları için sorumluluk ve erişim ilkeleri yayımladı (Semafor, 8 Aralık)

*Bu bülten otomatik hazırlanmıştır. ✅ işareti olmayan maddeler, birincil kaynağı okunamadığı için ikincil kaynaklara dayanır. Yatırım tavsiyesi değildir.*

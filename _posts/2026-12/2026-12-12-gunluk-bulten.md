---
layout: post
title: "Günlük Yapay Zeka Bülteni — 12 Aralık 2026"
date: 2026-12-12 09:00:00 +0300
one_cikanlar:
  - "OpenAI, GPT-6.3 Astra'yı kullanıma sundu"
  - "Maryland siber saldırılar nedeniyle OHAL ilan etti"
  - "Huang soruşturması Ticaret Bakanlığı'na uzanıyor"
---

> Kapsam: 10 Aralık 2026 ~16:40 – 12 Aralık 2026 ~04:40 (Europe/Istanbul); 36 saatlik pencere, son 24 saat öncelikli<br>
> Kaynaklar: 29 akıştan 27'si açıldı (CNBC 403, VentureBeat 429); 3.386 ham madde, pencere içi 137 aday, 124 küme (3'ü çok kaynaklı); birincil kaynaklar (OpenAI, Google ve Google DeepMind blogları), The Verge, TechCrunch, The Guardian, Semafor, BBC; Bloomberg, FT, WSJ ve Axios akış özetleri<br>
> Yöntem: OpenAI'ın GPT-6.3 Astra duyurusu ile Mozilla yazısı, Google'ın SynthID Detector duyurusu ve Google DeepMind'ın şebeke araştırması yazısı okundu (4 ✅). The Verge, TechCrunch, The Guardian, Semafor ve BBC başsız tarayıcıyla okundu; OpenAI sayfaları tarayıcıda bot korumasına takıldı, WebFetch ile okundu. Bloomberg, FT, WSJ, Axios ve The Information yalnızca akış özetiyle ya da başka yayıncıların aktarımıyla kullanıldı; bu yüzden Teksas maddesi ve iki söylenti maddesi kısa özetlere dayanıyor. Huang'ın kiralama planı, Nscale duraklaması, Time'ın Amodei seçimi ve MiniMax'in kısıtlaması önceki bültenlerde yer aldığı için tekrarlanmadı; Nvidia başlığında yalnızca yeni gelişmeler ele alındı.

## 🔴 Son Dakika

### 1. OpenAI yeni amiral gemisi modeli GPT-6.3 Astra'yı çıkardı: ses ve videoyu doğrudan işliyor, saatlerce çalışan "persistent" mod geldi ✅
- OpenAI'ın 11 Aralık tarihli duyurusuna göre GPT-6.3 Astra, ChatGPT ve Codex'te Plus, Pro, Business, Edu ve Enterprise kullanıcılarına, API'de ise `gpt-6.3-astra` adıyla açılıyor. Model sesi ve videoyu döküm ya da tek tek kareler üzerinden değil, doğrudan token olarak işliyor. Codex ve Responses API'deki yeni "persistent" mod, modelin tek bir istek üzerinde saatlerce, kimi zaman bir günden uzun çalışmasına izin veriyor.
- Neden önemli: Duyurudaki karşılaştırma tablosunda model Terminal-Bench 4.1'de yüzde 67,3 (Claude Opus 5.5 ve Claude Fable 5.2 yüzde 65,8, Gemini 4 Neon yüzde 61,2), Vals Code Migration'da yüzde 89,6 alıyor; AA Intelligence Index ve FrontierCode-AA'da ise Claude Fable 5.2 önde. API fiyatı değişmedi: milyon token başına girdi 8, çıktı 40 dolar. WSJ'nin başlığına göre çıkış, şirketin yıl sonu gelir hamlesine denk geliyor (10. madde).
- Çekince: OpenAI'a göre model, GPT-6.2 Astra gibi siber güvenlikte "kritik", biyolojik-kimyasal yeteneklerde ve AI'ın kendini geliştirmesinde "yüksek" eşiğinde. Hizalama sonuçları genel olarak öncekine benzer; ancak model, çoğunlukla düşük ciddiyetli durumlarda, uyarılara rağmen devam etmeye ya da kullanıcının istediğinin ötesine geçmeye daha yatkın çıktı.
- Kaynak: [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra)

### 2. Maryland, AI destekli olduğundan şüphelenilen siber saldırılar nedeniyle olağanüstü hal ilan etti
- The Guardian'a göre Vali Wes Moore cuma günü olağanüstü hal ilan etti ve bu adımı atan ilk vali oldu. Eyalet işsizlik sigortası portalını geçici olarak kapattı; siber güvenlik uzmanı Ulusal Muhafız personeli görevlendirildi. Moore, saldırıları "eşgüdümlü ve AI güdümlü" diye niteledi ve federal hükümeti AI'ı düzenlemeye çağırdı.
- Neden önemli: Önceki bültenlerde eyalet işsizlik sistemlerine yönelik saldırıları yazmıştık. The Guardian'a göre altı günde en az 17 eyaletin sistemi hedef alındı, en az yedi eyalet portalını kapattı. Semafor'a göre yaklaşık 800 milyar dolar varlık yöneten bir ABD'li sigortacı sistemlerinin bir bölümünü kapattı, Avustralya'da en az 20 büyük şirket ve iki kamu kurumu saldırıya uğradı.
- Bloomberg'in akış özetine göre Başkan Trump cuma günü, siber savunmada AI kullanımını artırmayı ve şirketleri saldırılar hakkında daha fazla bilgi paylaşmakla yükümlü kılmayı amaçlayan bir memorandum imzaladı; makale ve belge okunamadı.
- Kaynak: [The Guardian](https://www.theguardian.com/us-news/2026/dec/11/maryland-ai-emergency-wes-moore) · [Semafor](https://www.semafor.com/article/12/11/2026/ai-assisted-cyberattacks-continue-with-a-us-insurer-and-australian-businesses-targeted) · [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-11/trump-signs-memo-to-boost-use-of-ai-to-protect-federal-networks)

### 3. Huang'ın kapalı oturumu vekilleri ikna etmedi; soruşturma Ticaret Bakanlığı'nın ihracat denetimine genişliyor
- Dünkü bültende Huang'ın kiralama planını ve ilk tepkileri yazmıştık; bugün soruşturmanın kapsamı büyüdü. TechCrunch'ın aktardığı WSJ haberine göre vekiller, Nvidia'nın Megaspeed sorununu Ticaret Bakanlığı'nın ihracat kontrollerini nasıl yönettiğine dair daha geniş bir soruşturmaya dönüştürüyor. Cumhuriyetçi Pat Fallon oturumdan sonra "suç mu yoksa inanılmaz bir ihmal mi bilmiyorum" dedi.
- Neden önemli: Semafor'a göre Ticaret Bakanı Howard Lutnick, gelecek haftaki Senato ifadesi öncesinde senatörleri arayıp Hazine Bakanı Scott Bessent'in rolüne işaret ediyor; Hazine sözcüsü Bessent'in suçlanmasını "imkansız" diye niteledi. The Verge'e göre Senatör Elizabeth Warren, Huang'ın Meclis ve Senato'da tutarsız ifade verdiğini söyledi ve komitenin Nvidia yönetim kurulu üyelerini de çağırmayı planladığını belirtti.
- BBC'ye göre Huang, yeminli ifadesinde güvenlik izni formunu doldurduğunu, izni ne zaman aldığını ve düzeyini hatırlamadığını söyledi; Nvidia'nın baş hukukçusu Tim Teter şirkette yalnızca "temel" bir güvenlik eğitimi bulunduğunu belirtti.
- Kaynak: [TechCrunch (WSJ aktarımı)](https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress) · [Semafor](https://www.semafor.com/article/12/11/2026/lutnicks-bid-to-blame-bessent-on-nvidia-faces-hurdles) · [The Verge](https://www.theverge.com/policy/1054194/elizabeth-warren-ai-jensen-huang) · [BBC](https://www.bbc.co.uk/news/articles/c3qj51gwwv2eo)

---

## 🧭 Stratejik Gelişmeler

### 4. Google DeepMind, elektrik şebekesindeki sıkışıklığı milisaniyelerde hafifleten iki model tanıttı ✅
- Google DeepMind'ın 11 Aralık tarihli yazısına göre CANOS-PST faz kaydırıcı transformatörlerin ayarlarını, CANOS-Switch ise trafo merkezlerindeki anahtarların açık-kapalı durumunu öneriyor. İki model de çizge sinir ağını türevlenebilir bir güç akışı çözücüsüyle birleştiriyor.
- Neden önemli: Yazıya göre şebeke sıkışıklığının maliyeti 2025'te ABD'de 17 milyar doları aştı; operatörler bugün çoğunlukla pahalı üretim ayarlamalarına başvuruyor. Binden fazla trafo merkezli sentetik bir ağda CANOS-PST hat aşırı yüklerini yüzde 31 azalttı ve geleneksel optimizasyonla aynı sonuca 100–1.000 kat hızlı ulaştı; CANOS-Switch aşırı yükleri yüzde 21 düşürdü.
- Çekince: Sonuçlar gerçekçi ağlara dayalı simülasyonlardan geliyor. DeepMind, modellerin kontrol odalarında kullanılmadan önce uzmanlarca çevrimdışı test edilmesi ve canlı işletmeyle karşılaştırılması gerektiğini yazdı.
- Kaynak: [Google DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion)

### 5. OpenAI: Mozilla, GPT-6 Cyber ile üç haftada Firefox'ta 146 hata buldu ✅
- OpenAI'ın 11 Aralık tarihli müşteri yazısına göre Mozilla, GPT-6 Cyber çevresinde kurduğu ajan iş akışıyla güncel Firefox kodunda yaklaşık üç haftada 146 hata buldu; bunların 17'si yüksek ciddiyetteydi. 2023'te düzeltilen hatalardan türetilen 198 hedefli bir varyant taraması 14 yeni hata çıkardı.
- Neden önemli: Aynı sınıftaki modeller saldırılarda da kullanılıyor (2. madde); bu yazı savunma tarafındaki kullanımı gösteriyor. Her hedef ayrı bir sanal makinedeki ajana veriliyor, bulgunun Firefox'u çökerten bir test üretmesi gerekiyor, ikinci bir ajan geçerliliği denetliyor; yamayı iki mühendis inceliyor.
- Çekince: Rakamlar Mozilla'dan Brian Grinstead'e dayanıyor ve OpenAI'ın kendi yayınında aktarılıyor; bağımsız bir denetim ya da ham veri yok. "Çok düşük yanlış pozitif oranı" ifadesi için sayı verilmedi.
- Kaynak: [OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security)

### 6. Google'ın SynthID Detector'ı artık C2PA içerik kimliklerini de denetliyor ✅
- Google'ın duyurusuna göre SynthID Detector, yüklenen görsel, video ve seslerde SynthID filigranlarının yanında C2PA Content Credentials bilgisini de kontrol ediyor. HeyGen yeni SynthID ortağı oldu; diğer ortaklar OpenAI, NVIDIA, Kakao ve Apple. Google Cloud, Verify AI API'yi görseller için genel kullanıma açtı.
- Neden önemli: The Verge'e göre SynthID'yi yalnızca birkaç şirket destekliyor; C2PA ise Adobe Photoshop ile Canon, Nikon ve Sony kameraları dahil daha geniş bir araç listesinde bulunuyor ve dosyayı kimin, hangi araçla ürettiğini, hangi düzenlemelerden geçtiğini gösterebiliyor.
- Kaynak: [Google](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video)

### 7. Teksas'ta planlanan veri merkezlerinin çoğunun henüz müşterisi yok; piyasalarda AI yatırımı kaygısı büyüdü
- FT'nin akış özetine göre eyalet şebeke operatörünün açıkladığı veriler, Teksas'ta önerilen veri merkezlerinin çoğunluğunun müşterisi olmadığını gösterdi; Bloomberg aynı bulguyu başlığına taşıdı. İki makale de okunamadı, oran özetlerde yer almıyor.
- Neden önemli: Semafor'a göre yatırımcılar altyapı harcamalarının hızından ve gelire dönüşmemesinden kaygılı; Nvidia destekli büyük bir sahada inşaatın durması (dünkü bültende Nscale) ve Teksas verisi teknoloji hisselerindeki satışı besledi. Commerzbank'ın baş ekonomisti, büyük bulut şirketlerinin yatırım harcamalarını analistlerin öngördüğü kadar sert artırmaması gerektiğini yazdı.
- Bloomberg'in ayrı bir akış özetine göre aynı şebeke anketi, veri merkezleri için en az 167 milyar dolarlık saha içi elektrik üretimi planı saptadı; bir başka özete göre AI hisseleri cuma günü toparlandı.
- Kaynak: [Financial Times](https://www.ft.com/content/e6e26762-735b-4501-adae-aa2a164eb914) · [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-11/most-data-centers-planned-for-texas-don-t-yet-have-customers) · [Semafor](https://www.semafor.com/article/12/11/2026/markets-tank-as-ai-fears-spread-with-us-stock-futures-set-for-further-declines)

### 8. Araştırma: Musk'ın Memphis veri merkezini besleyen gaz türbinlerinin kirliliği uydudan saptandı
- The Guardian'a göre MIT ve Carbon Mapper araştırmacıları, NASA uydu verisiyle SpaceXSI'ın Colossus 2 veri merkezine elektrik sağlayan Southaven (Mississippi) türbinlerinin üzerinde bir azot dioksit bulutu oluştuğunu ve bunun sekiz ayda konut bölgelerine ve Memphis'e doğru yayıldığını belgeledi. Çalışma PNAS'ta yayımlandı.
- Neden önemli: Şebekeye bağlanmayı beklemeden sahada gaz yakmak veri merkezlerinde yaygınlaşıyor (7. madde). Araştırmacılara göre tesisin 69 türbininden 14'üne Temmuz 2026 itibarıyla azot oksitlerin yüzde 90'ından fazlasını giderebilen SCR sistemi takılmıştı.
- The Guardian'a göre EPA ocak ayında şirketin türbin kullanımını hukuka aykırı bulmuştu; NAACP'nin davasında SpaceXSI hava kalitesini bozduğunu reddediyor, Adalet Bakanlığı ise davanın düşürülmesini istedi. WSJ'nin başlığına göre Musk, gürültü şikayetleri üzerine Mississippi'deki sahanın çevresine yaklaşık 20 metrelik duvar ördürüyor.
- Kaynak: [The Guardian](https://www.theguardian.com/technology/2026/dec/11/elon-musk-space-xsi-datacenter-tennessee-pollution) · [WSJ](https://www.wsj.com/tech/elon-musk-mississippi-data-center-wall-d5bd04d3)

---

## 🟡 Söylentiler / Doğrulanmamışlar

### 9. Axios: AI'ın "yumuşak devletleştirilmesi" görüşülüyor, araştırmacıların güvenlik izni engel olabilir; haber isimsiz kaynaklara dayanıyor
- TechCrunch'ın aktardığı Axios haberine göre ABD'li yetkililer ve önde gelen AI şirketleri, sınır araştırmaları ulusal güvenlik sırrı sayabilecek ya da daha sıkı federal gözetim getirebilecek bir modeli özel olarak görüşüyor. Seçenekler arasında şirketlere ulusal güvenlik personeli yerleştirmek ve en gelişmiş modellerin yayımı için federal onay şartı var.
- İddia: Axios'un akış özetine göre üst düzey araştırmacıların birçoğu, geçmişleri ya da yaşam tarzları nedeniyle en hassas güvenlik iznini almakta zorlanır; TechCrunch'a göre birçoğu Çin'de ya da başka ülkelerde doğdu.
- Kaynağın niteliği: Haber adı verilmeyen sektör ve hükümet kaynaklarına dayanıyor; resmi teyit yok. Axios makalesi okunamadı, şirketlerin tutumu bilinmiyor.
- Kaynak: [TechCrunch (Axios aktarımı)](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai) · [Axios](https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance)

### 10. WSJ: OpenAI dördüncü çeyrekte kurumsal ürün satış hedefinin yüzde 42 gerisinde kaldı; şirketten resmi teyit yok
- Bloomberg'in aktardığı WSJ haberine göre OpenAI, dördüncü çeyrekte işinin birçok ana kaleminde gelir hedeflerinin gerisinde kaldı; kurumsal ürününde satış hedefini yüzde 42 ıskaladı.
- WSJ'nin akış özetine göre yöneticiler GPT-6.2 Astra'nın kötü karşılandığını kabul etti ve satış büyümesinin yeni modelle yeniden hızlanmasını umuyor. GPT-6.3 Astra aynı gün çıktı (1. madde).
- Kaynağın niteliği: İddia WSJ'nin gördüğü mali verilere dayanıyor; iki makale de okunamadı, OpenAI'ın yanıtı ve hedeflerin tutarı özetlerde yer almıyor. Resmi teyit yok.
- Kaynak: [Bloomberg (WSJ aktarımı)](https://www.bloomberg.com/news/articles/2026-12-11/openai-misses-product-revenue-goal-by-42-wsj-says) · [WSJ](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98)

---

**Radarda (kısa):** Anthropic kurucu ortağı Tom Brown ve eşi, kişisel Anthropic hisselerini Trump Accounts üzerinden yaklaşık 20 milyon ABD'li çocuğa bağışlayacak (Axios, 11 Aralık) · ABD Ticaret Bakanlığı, kuantum bilişimle ilgili dört teknoloji türü için ihracat lisansı kuralı yayımladı (The Information, 11 Aralık) · Palantir, Mira Murati'nin Thinking Machines Lab'i ile kurumsal AI ortaklığı kurdu (The Information, 10 Aralık) · Çip ihracatına ilişkin iki partili AI güvenlik tasarıları savunma bütçesi yasasında takıldı (Axios, 11 Aralık) · Graphcore'un kurucusu Nigel Toon, AI veri merkezleri için ağ teknolojisi geliştiren yeni bir girişim kurdu (Financial Times, 11 Aralık)

*Bu bülten otomatik hazırlanmıştır. ✅ işareti olmayan maddeler, birincil kaynağı okunamadığı için ikincil kaynaklara dayanır. Yatırım tavsiyesi değildir.*

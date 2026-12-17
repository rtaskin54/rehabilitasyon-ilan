# Kurum listesine erişim: MEB açık verisi ve kamuya açık listeler

Araştırma bileti: #6 · Harita: #1 · Tarih: 17 Aralık 2026

**İşaretler:** **[Doğrulandı]**: birincil kaynakta bu araştırma sırasında görüldü (sayfa açıldı ya da mevzuat metni okundu). **[Yorum]**: kaynaklardan çıkarılan değerlendirme, hukuki görüş değildir. **[Doğrulanamadı]**: aranıp birincil kaynağı bulunamadı.

## Kısa cevap

1. **Ana kaynak MEB ÖÖKGM'nin kendi kurum listesi.** `ookgm.meb.gov.tr/kurumlar.php?tur=rehabilitasyon&il=<İL>` adresinde il il ÖERM listesi açık. Her kayıtta ilçe, kurum adı, adres, telefon ve eğitim programları var. **MEB kurum kodu, e-posta ve web sitesi yok.** Liste neredeyse güncel (bakılan sayfada "Güncelleme: 15/12/2026"). [Doğrulandı]
2. **data.gov.tr veya başka bir resmi kaynakta indirilebilir bir ÖERM veri seti bulunamadı.** [Doğrulanamadı] Erişim yalnızca HTML liste sayfaları üzerinden.
3. **Doğrulama için:** Kurum adı ile il/ilçe ikilisinin ÖÖKGM listesiyle karşılaştırılması pratik bir ilk süzgeç olur. Kurum kodu kamuya açık olmadığı için kodla otomatik doğrulama yapılamaz. MEB'in zorunlu tuttuğu **karekod** ikinci bir kanıt olabilir. [Yorum]
4. **İletişim için hukuk:** Kurum adı ve adresi tüzel kişiye ait bilgidir. Ancak listedeki telefonların bir kısmı **cep telefonu**; bu numara bir gerçek kişiye (kurucu veya müdür) aitse KVKK kapsamına girer. Ticari elektronik iletide (SMS, e-posta, telefonla tanıtım) **tacir veya esnaf olan alıcı** için önceden onay şartı yok, fakat ret hakkı ve İYS kuralları geçerli. [Doğrulandı: mevzuat metinleri; uygulamaya yansıması Yorum]
5. **Toplu kopyalama riski:** MEB sitelerinin `robots.txt` dosyası arşiv ve yapay zekâ botlarını engelliyor. Kurum listesi uç noktaları doğrudan istekleri reddedebiliyor. Google Haritalar şartları işletme adı ve adresinin kopyalanıp saklanmasını açıkça yasaklıyor. **Önerilen yol, listeyi elle ve ihtiyaç kadar kullanmak; portalda bir "MEB kurum listesi kopyası" tutmamak.** [Yorum]

## 1. Kaynaklar

### 1.1 MEB ÖÖKGM kurum listesi (birincil, en iyi kaynak)

- **Adres:** `https://ookgm.meb.gov.tr/kurumlar.php?tur=rehabilitasyon&il=DÜZCE` (il adı büyük harfle ve Türkçe karakterlerle yazılır). [Doğrulandı]
- **Kurum türü seçenekleri** (`tur`): Özel Okullar, Özel Mesleki Eğitim Merkezleri, **Özel Eğitim ve Rehabilitasyon Merkezleri (`rehabilitasyon`)**, Özel Muhtelif Kurslar, MTSK, Sosyal Etkinlik ve Gelişim Merkezleri, Özel Öğretim Kursları, Öğrenci Etkinlik Merkezleri, Sosyal Etkinlik Merkezleri, Özel Yurtlar, Çocuk Etkinlik ve Oyun Evi, Rehberlik ve Psikolojik Danışma Merkezi (`rpdm`), **Dil, Konuşma ve Ergoterapi Merkezi (`dkem`)**. [Doğrulandı] `dkem` ve `rpdm`, haritadaki "yakın kurum türleri" için ilgili olabilir. [Yorum]
- **Filtreler:** Kurum türü, il (81 il) ve eğitim programı. Programlar: zihinsel, bedensel, işitme yetersizliği, dil ve konuşma bozukluğu, otizm spektrum bozukluğu, öğrenme güçlüğü için destek eğitim programları; her biri "Bireysel" ve "Bireysel-Grup" olarak ayrı. [Doğrulandı]
- **Tablo sütunları:** sıra, İlçe, Kurum Adı, Adres, Telefon (`tel:` bağlantılı), Eğitim Programları. Sayfanın başında "N adet kurum bulundu" sayısı ve son güncelleme zamanı yazıyor. Örnek sayfa: Düzce, 11 kurum, "Güncelleme: 15/12/2026 15:46". [Doğrulandı: tek il sayfası örneklendi]
- **Bulunmayanlar:** MEB kurum kodu, e-posta, web sitesi, kurucu veya müdür adı, açılış tarihi, kontenjan. [Doğrulandı]
- **Biçim:** Sunucuda üretilen HTML tablo. CSV, JSON veya API sunulmuyor. [Doğrulandı: sayfada indirme bağlantısı yok]
- **Resmî niteliği:** MEB, velilerin bir kurumun Bakanlık onaylı olup olmadığını "Genel Müdürlüğün internet sitesi" üzerinden teyit edebileceğini duyurdu ([MEB haberi, 25.04.2026](https://www.meb.gov.tr/meb-izinsiz-faaliyet-gosteren-ozel-ogretim-kurumlarina-karsi-velileri-uyardi/haber/40549/tr)). Bu liste, Bakanlığın doğrulama için gösterdiği resmî kaynaktır. [Doğrulandı]

### 1.2 MEB "Okullar ve Diğer Kurumlar" rehberi

- **Adres:** `https://www.meb.gov.tr/baglantilar/okullar/index.php`. İl seçimi ve arama kutusu var. Kurum başına ad, `<host>.meb.k12.tr` sitesi, "okulumuz hakkında" ve harita bağlantısı gösteriyor. [Doğrulandı: sayfa kaynağı]
- Veri, `okullar_ajax.php` uç noktasından tarayıcı içinde yükleniyor. Doğrudan istek "Erişim yetkiniz yok!" yanıtı alıyor. Bu araştırmada erişim kısıtını aşmaya çalışılmadı. [Doğrulandı] Bu yüzden ÖERM'lerin bu rehberde yer alıp almadığı ve bulunan alanlar **doğrulanamadı**.
- [Yorum] Uç nokta otomatik erişime kapalı tutulduğu için, bu rehberin portala veri kaynağı olarak programla kullanılması uygun değil.

### 1.3 Karekod (MEBBİS üzerinden üretilen)

- Bakanlığa bağlı özel öğretim kurumlarının MEBBİS üzerinden oluşturulan karekodu bina girişinde bulundurması zorunlu. Karekod okutulduğunda kurumun adı, faaliyet alanı ve kurucusuna ilişkin bilgiler görünüyor. ([MEB, 25.04.2026](https://www.meb.gov.tr/meb-izinsiz-faaliyet-gosteren-ozel-ogretim-kurumlarina-karsi-velileri-uyardi/haber/40549/tr); uygulamanın başlangıcı: [Giresun MEM, 04.10.2023](https://giresun.meb.gov.tr/www/ozel-ogretim-kurumlarinda-karekod-uygulamasi-basladi/icerik/3890)) [Doğrulandı]
- Karekodun açtığı adresin biçimi (URL yapısı) bulunamadı. [Doğrulanamadı]
- [Yorum] Kurum doğrulamasında güçlü bir ikinci kanıt olabilir: kurum kaydında karekodun fotoğrafı veya karekod içeriği istenir, açılan MEB sayfası elle kontrol edilir. URL yapısı öğrenilirse (örneğin bir kurum hesabıyla test edilerek) yarı otomatik kontrol değerlendirilebilir.

### 1.4 data.gov.tr ve MEB istatistikleri

- data.gov.tr bu araştırma sırasında zaman aşımına uğradı; arama motorlarında da ÖERM listesi içeren bir veri seti çıkmadı. [Doğrulanamadı]
- MEB'in örgün eğitim istatistikleri okul sayılarını veriyor. ÖERM'ler için kurum düzeyinde açık veri bulunamadı ([2024-2025 istatistik duyurusu](https://www.meb.gov.tr/2024-2025-orgun-egitim-istatistikleri-aciklandi/haber/38473/tr)). [Doğrulandı: duyuru; ÖERM kırılımı bulunamadı]
- Yönetmelik, ÖERM'lere ilişkin verilerin MEB içinde "Özel Eğitim Modülü" adlı merkezî bir veri tabanında tutulduğunu belirtiyor. Bu modül kamuya açık değil. ([MEB Özel Eğitim Kurumları Yönetmeliği](https://www.lexpera.com.tr/mevzuat/yonetmelikler/milli-egitim-bakanligi-ozel-egitim-kurumlari-yonetmeligi-2)) [Doğrulandı: arama özeti üzerinden; tam metin okunmadı]

### 1.5 İl ve ilçe MEM siteleri

- İl ve ilçe MEM sitelerinde ayrı bir ÖERM listesi (xlsx/pdf) bulunamadı. Aramalar genel mevzuat ve haber sayfalarına çıktı. [Doğrulanamadı]
- [Yorum] ÖÖKGM listesi il bazında olduğu için MEM'lerden ayrıca liste istemeye gerek görünmüyor. Gerekirse 4982 sayılı Bilgi Edinme Kanunu ile il MEM'den liste istenebilir, ama yanıtta kişisel veriler çıkarılır.

### 1.6 e-Devlet

- MEB'in e-Devlet hizmetleri arasında kurum arama hizmeti yok. "Özel Öğretim Kurumları Hizmet Cetveli Belgesi Sorgulama/Doğrulama" ve "Özel Eğitim ve Rehabilitasyon Merkezi Kayıtlı Birey Bilgisi Sorgulama" var ([e-Devlet MEB hizmetleri](https://www.turkiye.gov.tr/milli-egitim-bakanligi)). [Doğrulandı: hizmet adları]
- [Yorum] Hizmet cetveli belgesi, ileride **Aday** tarafında (özel kurumdaki deneyimin belgelenmesi) işe yarayabilir. Kurum doğrulamasıyla ilgisi yok.

### 1.7 Dernek ve federasyonlar

- MEB, 2022'de "17 özel eğitim ve rehabilitasyon merkezinin bağlı bulunduğu dernek ve federasyon" temsilcileriyle görüştüğünü duyurdu ama isim vermedi ([MEB, 27.07.2022](https://www.meb.gov.tr/bakan-ozer-ozel-egitim-ve-rehabilitasyon-merkezlerinin-dernek-ve-federasyon-baskanlarini-kabul-etti/haber/27134/tr)). [Doğrulandı]
- Kamuya açık bir üye listesi bulunamadı. [Doğrulanamadı]
- [Yorum] Dernekler veri kaynağından çok **dağıtım ortağı** olarak değerli: duyuru, tanıtım ve güven. Kurucunun sektör ağıyla belirlenmesi gereken bir konu.

### 1.8 Üçüncü taraf rehberler ve Google Haritalar

- e-sehir.com gibi siteler il ve ilçe bazında ÖERM listeleri yayımlıyor. Bunlar resmî değil; kaynakları ve güncellikleri belirsiz. [Doğrulandı: sayfalar var] Bu sitelerin içeriğini kopyalamak, o sitenin veri tabanı hakkı ve kullanım şartları sorununu doğurur. [Yorum]
- **Google Maps Platform şartları 3.2.3(a)** Google Maps içeriğinin dışa aktarılmasını ve kazınmasını yasaklıyor. Yasak örnekleri arasında "copy and save business names, addresses" var. **3.2.3(d)(iii)** ise Maps hizmetlerinin bir "listings or directory service" içinde kullanılmasını yasaklıyor ([Google Maps Platform Terms](https://cloud.google.com/maps-platform/terms)). [Doğrulandı] Google Haritalar, kişinin elle arayıp tek tek iletişim kurması için kullanılabilir; liste üretmek için kullanılamaz. [Yorum]

## 2. Hukuki çerçeve

> Bu bölüm hukuki görüş değildir. Mevzuat metinleri birincil kaynaktan okundu; somut uygulama için bir avukata danışılmalıdır.

### 2.1 KVKK (6698)

- KVKK yalnızca **gerçek kişilere** ait verileri korur. Kurum unvanı ve adresi tüzel kişiye aitse kişisel veri değildir. Ancak gerçek kişi kurucu adı veya kurucunun cep telefonu kişisel veridir. [Yorum: Kanunun md. 3 tanımına dayanır]
- ÖÖKGM listesinde örneklenen kayıtlarda telefon olarak **cep numaraları** da var. [Doğrulandı] Bu numaralar büyük olasılıkla kurucu veya yöneticiye ait. [Yorum]
- "İlgili kişinin kendisi tarafından alenileştirilmiş olma" işleme şartı (md. 5/2-d) yalnızca **alenileştirme amacıyla sınırlı** uygulanıyor. Kurul, kişinin kendi sitesinde yayımladığı cep numarasının amaç dışında kullanılmasını incelemiştir ([Kurul kararı 2019/331](https://www.kvkk.gov.tr/Icerik/6623/2019-331)). [Doğrulandı: karar özeti; sonuç tam metinden teyit edilmedi] Ayrıca bu numara kişinin kendisi tarafından değil, MEB tarafından yayımlanıyor. [Yorum]
- **KVKK kamuoyu duyurusu (21.07.2026):** Üçüncü kişilerden elde edilen iletişim bilgileri, veri sorumlusuna bunları reklam ve pazarlama amacıyla işleme konusunda "doğrudan bir hukuki dayanak sağlamamaktadır". Aydınlatma, verinin elde edilmesinden itibaren makul sürede veya **ilk iletişimde** yapılmalıdır. Zımni davranış açık rıza sayılmaz ([KVKK duyurusu](https://www.kvkk.gov.tr/Icerik/8830/ucuncu-kisilerden-elde-edilen-kisisel-verilerin-reklam-ve-pazarlama-amacli-kullanilmasina-iliskin-kamuoyu-duyurusu)). [Doğrulandı]
- [Yorum] Pratik sonuçlar:
  - Kuruma kurum hattından ulaşmak ve kurum adına konuşmak daha az risklidir.
  - Kişisel cep numarasına toplu SMS veya otomatik arama yapılmamalı.
  - İlk temasta kim olunduğu, verinin nereden alındığı (MEB kurum listesi) ve nasıl itiraz edileceği söylenmeli.
  - Listeden alınan kişisel veri bir CRM'de birikecekse aydınlatma metni ve meşru menfaat değerlendirmesi hazırlanmalı.

### 2.2 Ticari elektronik ileti (6563 ve Yönetmelik)

- **Yönetmelik md. 6/3:** "Tacir veya esnaf olan alıcıların elektronik iletişim adreslerine gönderilen ticari elektronik iletiler için önceden onay alınması zorunlu değildir. Ancak tacir ve esnafların 9 uncu maddede yer alan reddetme hakkını kullanması halinde onayları alınmadan ticari elektronik ileti gönderilemez." ([Ticari İletişim ve Ticari Elektronik İletiler Hakkında Yönetmelik, RG 15.07.2015](https://resmigazete.gov.tr/eskiler/2015/07/20150715-4.htm); [Ticaret Bakanlığı özeti](https://ticaret.gov.tr/ic-ticaret/ticari-elektronik-iletiler/genel-bilgiler)) [Doğrulandı]
- **Tanım (md. 4):** Ticari elektronik ileti; telefon, çağrı merkezi, otomatik arama, e-posta, SMS gibi yollarla ticari amaçla gönderilen iletidir. Yani **telefonla tanıtım araması da kapsama girer.** [Doğrulandı]
- **Ret hakkı (md. 9):** Her iletide aynı kanaldan ücretsiz ret imkânı bulunmalı. Ret, alındıktan sonra **3 iş günü** içinde uygulanmalı. [Doğrulandı]
- **İYS:** 2020 değişikliğiyle tacir ve esnafa gönderimde de İYS kaydı ve ret kontrolü öngörülüyor (RG 04.01.2020, sayı 30998). [Doğrulanamadı: değişiklik metni birincil kaynaktan okunmadı, ikincil kaynaklarla tutarlı]
- [Yorum] **Belirsiz nokta:** Her ÖERM'nin "tacir" sayılıp sayılmadığı açık değil. Şirket olarak kurulan kurum tacirdir. Gerçek kişi kurucunun işlettiği kurumun durumu tartışmalı olabilir. Riski azaltmak için:
  - Erken aşamada toplu SMS veya e-posta yerine **birebir, kişisel temas** tercih edilmeli (telefon görüşmesi, ziyaret, kurucunun ağı).
  - Toplu gönderim yapılacaksa İYS'ye kayıt olunmalı, her iletiye ret bağlantısı konmalı ve ret listesi tutulmalı.
  - Portal içinde kurumdan **açık onay** alınmalı (kayıt sırasında ayrı bir onay kutusu).

### 2.3 Veri tabanı hakkı ve kullanım şartları

- **FSEK ek md. 8**, içeriğin elde edilmesine, doğrulanmasına veya sunulmasına esaslı yatırım yapan veri tabanı yapımcısını koruyor (AB 96/9 direktifi kaynaklı, sui generis hak). [Doğrulanamadı: madde metni birincil kaynaktan okunmadı; ikincil kaynaklara dayanıyor] Bu hak, veri tabanının esaslı bir bölümünün izinsiz çoğaltılmasına veya tekrar tekrar sistematik olarak çıkarılmasına karşı korur.
- MEB sitelerinde "Tüm Hakları Saklıdır" ibaresi var. "Gizlilik, Kullanım ve Telif Hakları" bağlantısı ise yalnızca "Sayfa Taşındı" sayfasına gidiyor; özel bir kullanım lisansı bulunamadı. [Doğrulandı]
- `ookgm.meb.gov.tr/robots.txt` ve `www.meb.gov.tr/robots.txt` dosyaları arşiv botlarını ve yapay zekâ veya kazıma botlarını (GPTBot, CCBot, Claude-Web, Bytespider vb.) tamamen engelliyor. [Doğrulandı]
- [Yorum] Kamu kurumunun yayımladığı veri üzerindeki sui generis hakkın kapsamı tartışmalı. Yine de üç işaret birlikte toplu kazıma ve yeniden yayımlamaya karşı: robots kuralları, AJAX uç noktasının doğrudan erişime kapalı olması ve "Tüm Hakları Saklıdır" ibaresi. **Portalda MEB listesinin bir kopyası yayımlanmamalı.** Kurumun kendi girdiği bilgiler tutulmalı, MEB listesi yalnızca doğrulama için tek tek ve elle (ya da kayıt anında tek sorguyla) kullanılmalı.

## 3. Haritaya etkileri (öneriler)

Tümü **[Yorum]**:

1. **İlk kurumlara ulaşma:**
   - Kurucu, ÖÖKGM listesini hedef illerde elle kullanarak küçük bir temas listesi çıkarabilir. İlk aşamada tek il veya birkaç il, onlarca kurum yeterli.
   - Temas birebir olmalı: telefon, ziyaret, tanıdık ağı.
   - İlk konuşmada kimlik, kaynak (MEB listesi) ve "bir daha aramamızı istemezseniz" seçeneği söylenmeli.
   - Toplu SMS ve e-posta kampanyası, İYS kaydı ve hukuki kontrol yapılmadan başlatılmamalı.
2. **Kurum doğrulama (MVP):**
   - Kayıtta kurum adı, il, ilçe ve kurum telefonu istenir.
   - Yönetici bunları ÖÖKGM listesinde **elle** eşleştirir. İsterseniz kayıt anında sistem, ilgili il sayfasında yalnızca tek bir sorgu yaparak eşleşme önerebilir; bu da ancak MEB'in otomatik erişim tutumu netleşince düşünülmeli.
   - Ek kanıt olarak karekod fotoğrafı, faaliyet izni belgesi veya listedeki telefona doğrulama araması istenir.
   - MEB kurum kodu kurumdan istenebilir (kurum kendi kodunu bilir), ama kamuya açık bir kaynakla otomatik doğrulanamaz.
3. **Veri modeli:** "MEB listesinde eşleşti", "eşleşme tarihi" ve "doğrulama yöntemi" alanları tutulur. Listenin kendisi saklanmaz.
4. **Yakın kurum türleri:** ÖÖKGM'de `dkem` (Dil, Konuşma ve Ergoterapi Merkezi) ve `rpdm` (Rehberlik ve Psikolojik Danışma Merkezi) ayrı türler. Haritada "yakın kurum türleri ilan verebilir" kararı verildiği için doğrulama akışı bu türleri de tanımalı.

## 4. Açık kalanlar

- Karekodun açtığı MEB sayfasının URL yapısı ve içeriği. Bir kurumun karekodu okutularak öğrenilebilir; kurucunun eski kurumundan veya ilk pilot kurumdan bakılabilir.
- MEB "Okullar ve Diğer Kurumlar" rehberinde ÖERM'lerin yer alıp almadığı (tarayıcıdan elle bakılmalı).
- İYS 2020 değişikliğinin tacir ve esnafa uygulanan tam metni ve gerçek kişi ÖERM'lerin "tacir/esnaf" niteliği. Avukat görüşü gerekir.
- MEB'e (ÖÖKGM) listeyi doğrulama amacıyla kullanmak için yazılı izin veya bir hizmet (API) talebi yapılması değerlendirilebilir. Bilgi edinme başvurusu (4982) bir seçenek.

## Kaynaklar

- ÖÖKGM kurum listesi (örnek): https://ookgm.meb.gov.tr/kurumlar.php?tur=rehabilitasyon&il=DÜZCE
- ÖÖKGM ana sayfa ve izinsiz eğitim ihbar formu: https://ookgm.meb.gov.tr/ · https://ookgm.meb.gov.tr/izinsizegitim.php
- ÖÖKGM robots.txt: https://ookgm.meb.gov.tr/robots.txt
- MEB Okullar ve Diğer Kurumlar: https://www.meb.gov.tr/baglantilar/okullar/index.php
- MEB, izinsiz kurumlar ve karekod uyarısı (25.04.2026): https://www.meb.gov.tr/meb-izinsiz-faaliyet-gosteren-ozel-ogretim-kurumlarina-karsi-velileri-uyardi/haber/40549/tr
- Giresun MEM, karekod uygulaması (04.10.2023): https://giresun.meb.gov.tr/www/ozel-ogretim-kurumlarinda-karekod-uygulamasi-basladi/icerik/3890
- MEB, dernek ve federasyon görüşmesi (27.07.2022): https://www.meb.gov.tr/bakan-ozer-ozel-egitim-ve-rehabilitasyon-merkezlerinin-dernek-ve-federasyon-baskanlarini-kabul-etti/haber/27134/tr
- e-Devlet MEB hizmetleri: https://www.turkiye.gov.tr/milli-egitim-bakanligi
- Ticari İletişim ve Ticari Elektronik İletiler Hakkında Yönetmelik (RG 15.07.2015): https://resmigazete.gov.tr/eskiler/2015/07/20150715-4.htm
- Ticaret Bakanlığı, ticari elektronik iletiler: https://ticaret.gov.tr/ic-ticaret/ticari-elektronik-iletiler/genel-bilgiler
- KVKK kamuoyu duyurusu (21.07.2026): https://www.kvkk.gov.tr/Icerik/8830/ucuncu-kisilerden-elde-edilen-kisisel-verilerin-reklam-ve-pazarlama-amacli-kullanilmasina-iliskin-kamuoyu-duyurusu
- KVKK Kurul kararı 2019/331: https://www.kvkk.gov.tr/Icerik/6623/2019-331
- Google Maps Platform Terms: https://cloud.google.com/maps-platform/terms

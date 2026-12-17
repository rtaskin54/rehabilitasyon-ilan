# Sabit hatta sesli doğrulama kodu: sağlayıcılar ve maliyet

Bilet: [#15](https://github.com/rtaskin54/rehabilitasyon-ilan/issues/15) · Bağlam: [#11 Kurum doğrulama yöntemi](https://github.com/rtaskin54/rehabilitasyon-ilan/issues/11)
Araştırma tarihi: 17 Aralık 2026. Fiyatlar sağlayıcı sayfalarından o gün okundu; değişebilir.

## Soru

MEB listesindeki kurum sabit hattını otomatik arayıp sesli doğrulama kodu okutmak için Türkiye'de hangi sağlayıcı kullanılabilir? Maliyet, API, kurulum şartları ne? Aynı sağlayıcıdan SMS doğrulama kodu (ek cep telefonu için) alınabilir mi? Bu arama İYS/6563, BTK veya KVKK açısından sorun çıkarır mı?

## Kısa cevap

- **En uygun: Netgsm "Sesli Mesaj" + Netgsm "OTP SMS".** Sabit ve cep hatlarını arıyor, gönderdiğimiz metni ücretsiz seslendiriyor (TTS), REST/HTTP API'si var, tuşlama destekliyor. Maliyet arama başına yaklaşık **0,64 TL** (2.500'lük paket; 30 sn'lik birim, vergiler dahil). Aynı hesaptan OTP SMS yaklaşık **0,32–0,40 TL/adet**. Aylık sabit ücret yok, paketler 1 yıl geçerli.
- **İkinci seçenek: Verimor.** Otomatik arama (IVR) API'si ve OTP SMS var, ama sesli arama için bulut santral aboneliği ve otomatik arama modülü gerekiyor (aylık en az ~727 TL + KDV + dakika). Düşük hacimde Netgsm'den pahalı.
- **İleti Merkezi:** Sesli ürün yok, yalnız SMS/OTP SMS.
- **Yabancı sağlayıcılar (Twilio, Vonage, Infobip, Sinch): önerilmez.** Türkiye'ye yurt dışından gelen aramada **Türk numarası arayan numara olarak gösterilemiyor**, kurum yabancı bir numaradan aranıyor (açılmama, dolandırıcılık şüphesi). Twilio Verify'ın sesli kanalında Türkçe yok; Türkiye mobil sonlandırması ~0,29 $/dk.
- **Hukuk:** Doğrulama araması, kullanıcının kendi kayıt isteğiyle tetiklenen ve hiçbir mal/hizmet tanıtmayan bir bildirim. Ticari elektronik ileti tanımına girmemesi kuvvetle muhtemel; girse bile Yönetmelik md. 6 (bildirim istisnası) ve alıcının tacir/esnaf olması (md. 6/3) nedeniyle önceden onay/İYS gerekmez. Şart: aramada tanıtım içeriği olmamalı. KVKK için dayanak md. 5/2 (c)/(f); aydınlatma metnine eklenmeli. Kesin görüş [#13 avukat](https://github.com/rtaskin54/rehabilitasyon-ilan/issues/13) sorusuna eklenebilir.

## Sağlayıcılar

### Netgsm (yerli, BTK lisanslı işletmeci)

**Sesli Mesaj ürünü**
- "Sesli kısa mesajlarınızı toplu olarak sabit veya GSM telefonlarına ileten Netgsm hizmetidir." ([ürün sayfası](https://www.netgsm.com.tr/sms/sesli-mesaj))
- Fiyat koşulları: "Sesli Mesaj ücretlendirme periyodu 30 saniyedir.", "Sabit ve cep telefonlarina sesli mesaj gönderebilirsiniz.", "Sesli Mesajınızda kullanacağınız metni dilerseniz Netgsm ücretsiz olarak seslendirmektedir.", paket 1 yıl geçerli. ([fiyat sayfası](https://www.netgsm.com.tr/fiyatlar/sesli-mesaj))
- Paketler (ÖİV %10 + KDV %20 dahil):

  | Paket | Fiyat (TL) | Birim (TL) |
  |---|---|---|
  | 2.500 | 1.591 | ~0,64 |
  | 5.000 | 3.036 | ~0,61 |
  | 10.000 | 5.785 | ~0,58 |
  | 50.000 | 14.922 | ~0,30 |
  | 100.000 | 28.189 | ~0,28 |
  | Standart tarife (paketsiz) | 0,954 / 30 sn | |

- **API** ([netgsm1/voicemail README](https://github.com/netgsm1/voicemail), Netgsm'in resmi paketi; asıl doküman [netgsm.com.tr/dokuman](https://www.netgsm.com.tr/dokuman/)):
  - "Basit" ve "dinamik" sesli mesaj başlatma; metin (`text`, `baslangictext`) Netgsm tarafında sese çevriliyor ya da yüklenmiş ses dosyası (`audioid`) çalınıyor. Dinamik modda parçalar sırayla dinletilebiliyor (ör. sabit giriş anonsu + metinle okunan kod).
  - Bir tuşlama destekleniyor (`key`, `keyinfo`): ör. "kodu tekrar dinlemek için 1'e basın".
  - `ringtime` 10–30 sn çalma süresi; `relationid` ile kendi kaydımızı eşleyebiliriz; durum raporlama ve webhook (`url`) var.
  - `filter`: İYS kontrolü yalnız ticari içerikli gönderimlerde kullanılıyor ("gönderilmediği taktirde İYS kontrolü uygulanmadan gönderilecektir"). Doğrulama araması için `filter=0`.
  - Dikkat: API kampanya mantığında (başlangıç/bitiş tarihi-saati, dakika çözünürlüğü, "en az 1 saat en fazla 21 saat" pencere). Tek numaraya anında arama yapılabiliyor ama **aramanın kaç saniyede düştüğü belgelenmemiş**; canlıya almadan önce test edilmeli.
  - Arayan numara: Netgsm abone numaranız (README'deki `gonderentelno`; fiyat sayfası geri arayanların ses kaydının abone numarasına düştüğünü söylüyor). Yani bir Netgsm sabit numarası (coğrafi ya da 0850) gerekir; kurum yerli bir numaradan aranır.
- **OTP SMS** ([fiyat sayfası](https://www.netgsm.com.tr/fiyatlar/otp-sms), vergiler dahil):
  - Yeni abonelere: 1.000 = 316 TL, 5.000 = 1.203 TL, 10.000 = 1.999 TL.
  - Standart: 1.000 = 400 TL, 5.000 = 1.625 TL, 10.000 = 2.790 TL, 50.000 = 13.354 TL, 100.000 = 17.940 TL.
  - Koşullar: yalnız API ile, tek boy, **Türkçe karakter yok**, tek tek gönderim, paket 1 yıl geçerli, yalnız yurt içi.
- **Kurulum:** Netgsm aboneliği ve numara. Abonelik belge şartları (şahıs/şirket) bu araştırmada birincil kaynaktan doğrulanamadı; başvuruda sorulmalı.

### Verimor (yerli, BTK STH lisanslı)

- Doğrulama için sesli arama açıkça anlatılıyor: "doğrulama kodu, sistem tarafından otomatik olarak aranarak kullanıcıya sesli anons şeklinde iletilir" ([sektör sayfası](https://www.verimor.com.tr/sektorler/dogrulama-guvenlik/)).
- API: Bulut Santral API'sinde "Otomatik Arama (IVR) Kampanyaları": liste arar, "anons veya kişiye özel mesaj okur", tuşlamayı bildirir ([API yetenekleri](https://docs.verimor.com.tr/developer/bulut-santral/api-yetenekleri), [otomatik arama rehberi](https://docs.verimor.com.tr/developer/bulut-santral/otomatik-arama)). Rehber ses dosyası yüklemeyi anlatıyor; kişiye özel metnin TTS ile okunması API referansında, ayrıntısı doğrulanmadı. Verimor'un OTP tarifi (recipe) yalnız SMS ([otp-dogrulama](https://docs.verimor.com.tr/developer/recipes/otp-dogrulama)).
- Maliyet ([bulut santral paketleri](https://www.verimor.com.tr/bulut-santral-paketleri/), [ses paketleri](https://www.verimor.com.tr/ses-paketleri/)):
  - Bulut santral en küçük paket MİNİ 478 TL/ay (KDV hariç).
  - Otomatik Arama / Sesli Mesaj modülü 249 TL/ay (standart).
  - Konuşma: paket dışı 0,990 TL/dk (vergiler dahil); paketlerde 60 sn (küçük) veya 6 sn (5.000 dk ve üzeri) periyot.
  - Yani sabit en az ~727 TL/ay + KDV + dakika. Hacim düşükken Netgsm'den belirgin pahalı.
- OTP SMS ([paketler](https://www.verimor.com.tr/otp-sms-paketleri/), vergiler dahil): aylık 1.000 = 299 TL; yıllık 1.000 = 369 TL; yeni abonelere 2.000 adet ücretsiz. "Kredi yalnızca teslim edilen OTP'ler için düşer."
- Abonelik belgeleri: şahıs işletmesi için sözleşme, kimlik, imza beyannamesi, vergi levhası, ikametgâh; bireysel hesap için yalnız abonelik sözleşmesi (e-Devlet onayı) ([belgeler](https://www.verimor.com.tr/makaleler/verimor-aboneligi-icin-gerekli-belgeler-nelerdir/)).

### İleti Merkezi

- Ürün menüsünde sesli arama/sesli mesaj yok; yalnız SMS, OTP SMS, İYS vb. ([OTP SMS sayfası](https://www.iletimerkezi.com/otp-sms)). Sesli doğrulama için elenir.

### Twilio Verify

- Fiyat: başarılı doğrulama başına 0,05 $ + kanal ücreti; sesli denemeler her durumda ücretlendirilir ([Verify fiyatları](https://www.twilio.com/en-us/user-authentication-identity/pricing/verify)).
- Türkiye'ye arama: sabit 0,0701 $/dk, mobil 0,2875 $/dk ([Voice fiyatları TR](https://www.twilio.com/en-us/voice/pricing/tr)).
- **Türkçe sesli şablon yok:** Türkçe yalnız SMS ve RCS kanalında listeleniyor ([desteklenen diller](https://www.twilio.com/docs/verify/supported-languages)).
- **Arayan numara:** "Calls to Turkey cannot have a Turkish caller ID or Anonymous caller ID." (Türk düzenleme şartı olarak) ([Türkiye ses kuralları](https://www.twilio.com/en-us/guidelines/tr/voice)). Kurum yabancı bir numaradan aranır.

### Vonage Verify

- Türkçe (`tr-tr`) sesli kanalda destekleniyor ([Verify v2 dilleri](https://developer.vonage.com/en/verify/guides/verify-v2-languages)).
- Fiyat sayfası otomatik erişime kapalı (403); Türkiye fiyatı doğrulanamadı. Yabancı arayan numara sorunu yurt dışından aranan her sağlayıcı için geçerli (bkz. Twilio kuralı).

### Infobip, Sinch

- Infobip sesli OTP ürünü var ([voice OTP](https://www.infobip.com/voice/otp)); arayan numaranın gösterimi "ülkedeki yeteneklere ve düzenlemelere bağlı" ([outbound calls dokümanı](https://www.infobip.com/docs/voice-and-video/outbound-calls)). Türkiye fiyatı açık değil (satış ekibi).
- Sinch "mobil ve sabit hatlar için" arama ile doğrulama sunuyor ([Sinch verification](https://sinch.com/pricing/verification/)); Türkiye fiyatı yayımlanmamış.
- İkisi de yabancı arayan numara sorununu taşıyor; ayrıca kişisel verinin yurt dışına aktarımı (KVKK md. 9) ek iş çıkarır.

## Karşılaştırma

| Sağlayıcı | Sabit hat | Türkçe TTS | Arama başına (yaklaşık) | Sabit aylık | Arayan numara | OTP SMS |
|---|---|---|---|---|---|---|
| Netgsm | Evet | Evet, ücretsiz | 0,58–0,64 TL (paket), 0,954 TL (paketsiz) | Yok | Netgsm yerli numaranız | 0,32–0,40 TL |
| Verimor | Belirtilmiş (sabit+mobil dakika) | Doğrulanmadı | dakika ~0,26–0,99 TL | ~727 TL + KDV | Yerli santral numaranız | 0,30–0,37 TL |
| İleti Merkezi | Sesli ürün yok | — | — | — | — | Var |
| Twilio Verify | Ses kanalı var | Hayır | 0,05 $ + ~0,07 $/dk | Yok | Yabancı numara | Var (TR fiyatı ayrı) |
| Vonage | Ses kanalı var | Evet | Doğrulanamadı | ? | Yabancı numara | Var |
| Infobip / Sinch | Var | Infobip doğrulanamadı | Satıştan | ? | Yabancı numara | Var |

## Hukuki çerçeve

**6563 ve Ticari İletişim ve Ticari Elektronik İletiler Hakkında Yönetmelik** ([Resmî Gazete 15.07.2015](https://resmigazete.gov.tr/eskiler/2015/07/20150715-4.htm); güncel konsolide metin mevzuat.gov.tr'de)
- Kapsam (md. 2/1): "mal ve hizmetlerini tanıtmak, pazarlamak ya da işletmesini tanıtmak … amacıyla … yapılan her türlü ticari iletişim".
- Tanım (md. 4/1-m): ticari elektronik ileti, "otomatik arama makineleri" dahil araçlarla "ticari amaçlarla gönderilen veri, ses ve görüntü içerikli iletiler".
- Onay (md. 5): tanıtım/pazarlama amaçlı iletiler için önceden onay gerekir.
- Onay gerektirmeyen durumlar (md. 6/2): "Devam eden abonelik, üyelik … bilgi güncelleme … veya benzeri durumlara ilişkin bildirimleri içeren iletiler" için önceden onay aranmaz; "Ancak bu tür bildirimlerde herhangi bir mal veya hizmet özendirilemez veya bunların tanıtımı yapılamaz."
- Tacir/esnaf alıcılar (md. 6/3): önceden onay zorunlu değil (ret hakkı kullanılmadıkça).
- Değerlendirme: Kurumun kendi başvurusuyla tetiklenen, yalnız kod okuyan arama tanıtım amacı taşımıyor; tanımın dışında kalması kuvvetle muhtemel. Kalsa bile md. 6/2 (üyelik bildirimi) ve md. 6/3 (alıcı tacir/esnaf) nedeniyle onay ve İYS sorgusu gerekmiyor. **Şart:** Arama metnine portal tanıtımı, kampanya, "ilan verin" gibi özendirme eklenmemeli. İYS yalnız ticari elektronik iletiler için; Netgsm API'sinde de İYS filtresi yalnız ticari gönderimde açılıyor.

**BTK / numara**
- Yerli işletmeci (Netgsm, Verimor) kullanınca arama kendi tahsisli numaramızdan çıkar; ayrıca numara tahsisi başvurusu gerekmez, işletmeci aboneliği yeter.
- Yurt dışından Türkiye'ye gelen aramada Türk numarası gösterilemiyor (Twilio'nun Türkiye kuralı, Türk düzenleme şartı olarak). Bu, yabancı sağlayıcıları fiilen eler.

**KVKK** ([6698 sayılı Kanun](https://www.mevzuat.gov.tr/MevzuatMetin/1.5.6698.pdf))
- Kurum sabit hattı çoğunlukla tüzel kişiye ait; şahıs işletmelerinde kişisel veri sayılabilir.
- Dayanak md. 5/2: (c) "Bir sözleşmenin kurulması veya ifasıyla doğrudan doğruya ilgili olması" (üyelik başvurusu) ve (f) meşru menfaat (taklidi önlemek). Aydınlatma metnine "kayıt doğrulaması için kurumun kayıtlı sabit hattı otomatik aranır" eklenmeli.
- Sağlayıcı veri işleyendir; yerli sağlayıcıda yurt dışına aktarım (md. 9) doğmaz.

## Tasarım notları (#11 akışı için)

- Metin örneği: "Merhaba, burası [portal adı]. Kurumunuz adına yapılan kayıt başvurusu için doğrulama kodunuz: 4, 7, 2, 9. Tekrar: 4, 7, 2, 9. Tekrar dinlemek için 1'e basın." Rakamları virgülle ayırmak TTS'in "dört bin yedi yüz…" diye okumasını önler (denenmeli).
- 25 sn altında tutmak tek ücret birimine (30 sn) sığdırır.
- Kötüye kullanıma karşı aynı hatta günlük arama sınırı (ör. 3) ve kurum başına bekleme süresi; aksi halde portal başkasının hattını rahatsız etmek için kullanılabilir.
- Kurumda telefona sekreter/santral bakıyorsa kod yetkiliye iletilir; tuşla tekrar dinleme ve kodu 10–15 dk geçerli tutmak işe yarar.
- Alternatif (araştırılmadı, not): Ters yön doğrulama. Kurum, kayıtlı sabit hattından portalın numarasını arar; gelen aramanın numarası webhook ile eşlenir. Arama maliyeti kuruma geçer ama arayan numara sahteciliğine açık.

## Açık sorular

- Netgsm API ile tek aramanın başlatılmasından telefonun çalmasına kadar geçen süre (test hesabıyla ölçülmeli).
- Netgsm'de cevapsız aramaların ücretlendirilip ücretlendirilmediği.
- Netgsm aboneliğinin şahıs/şirket belge şartları.
- Verimor otomatik arama kampanyasında kişiye özel metnin TTS ile okunması.

[English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/CHANGES.md) | **Türkçe**

# Spark'ta yenilikler

## 0.5.6 (28 Aralık 2026)

Bu sürüm Spark'ın penceresini ve arka plandaki hizmetini günceller, yeni bir kurulum dosyasıyla gelir.

### Kafeler

- **Biraz geç başlayan ekran kartı.** Bazı bilgisayarlarda Windows ekran kartını Spark'ın ilk bakışından bir iki dakika
  sonra başlatır. Kart çalıştığı halde Spark 18 dakikaya kadar "sürücü yok" demeyi sürdürüyordu. Artık doğru durumu
  gösterir. Bu bilgisayarlarda başka bir şey değişmez, Spark bu yüzden sürücü kurmaz.
- **Kafe sunucusunun sayfası güncel kalır.** Sayfa bir hatadan sonra da sunucunun durumunu okumayı sürdürür. Eskiden
  Spark yeniden başlatılana kadar eski durumda kalabiliyordu. "Diski değiştir" ve "Hesabı değiştir" artık düğme gibi
  görünür.

### Yeni kurulumlar

- **Yeni kurulumlarda her yerde Spark yazıyor.** Klasör artık `C:\Program Files\Kinesis Spark`; arka plan hizmeti ve onun
  Windows hesabı da Spark adını taşıyor. Spark'ın zaten kurulu olduğu bir bilgisayarda hiçbir şey değişmez: klasörünü
  ("Dynamo"), ayarlarını ve düğümünü korur, güncellemeleri eskisi gibi alır.
- **CafePlus, yalnızca yeni bir Windows imajı için.** Spark kasaya yazılacak iki yeni satır gösterir. Bu satırlar eski ve
  yeni imajlarda çalışır; eskilerini dilediğiniz zaman değiştirebilirsiniz.
- **Klasöre göre izin listesi**, virüs programınızda ya da kafe programınızda, `C:\Program Files\Dynamo` klasörünü gösterir.
  Yeni bir kurulum için `C:\Program Files\Kinesis Spark` klasörünü de ekleyin ya da Kinesis Network Inc. imzalı programlara
  izin verin.
- **0.5.6 ile yeni kurduğunuz bir Windows imajında bundan sonra yalnızca 0.5.6 ya da daha yeni kurulum dosyalarını
  kullanın**, Spark'ı oradan kaldırmış olsanız bile. Daha eski bir kurulum dosyası, yeni klasörde kalan kafe
  ayarlarınızı bulamaz ve bilgisayarlarınız hesabınıza ikinci kez, yeni bilgisayarlar olarak eklenir. Sakladığınız
  eski kurulum dosyalarını silin.

### Herkes

- **Çalışmayan Spark penceresi geri gelir.** Ender durumlarda pencere doğru görünüyor, ama düğmeleri Spark yeniden
  başlatılana kadar çalışmıyordu. Artık pencereyi kapatıp yeniden açmak yeterli. O sırada bir kurulum adımı sürüyorsa
  pencere adımın bitmesini bekler. Çalışan bir pencere yazdıklarınızı korur.

## 0.5.5 (28 Aralık 2026)

Bu sürüm Spark'ın penceresini ve arka plandaki hizmetini günceller, yeni bir kurulum dosyasıyla gelir.

### Kafeler

- **Windows imajında artık Linux yok.** Spark'ın Linux bölümü artık yalnızca oyun diskinden çalışır. İmaj daha küçük kalır,
  Linux bölümünün yeni sürümü de imaj değiştirilmeden bütün bilgisayarlara ulaşır. Yeni kurulumda önce kafenin
  sunucusuna Spark kurun.
- **İmajınız zaten kurulu mu? Bir şey yapmanız gerekmez.** Bilgisayarlarınız Linux'u zaten oyun diskinden kullanıyorsa
  öyle devam eder, imajdaki eski Linux artık kullanılmaz. Kullanmıyorsa imajı bir sonraki kurulumunuza kadar her şey
  olduğu gibi kalır.
- **Linux başlayamazsa Spark nedenini söyler ve denemeyi sürdürür.** Oyun diski geri gelince Spark kendiliğinden devam eder.
- **İmaj yeniden dolambaçsız kaydedilir.** Kurulum, siz kaydetmeden önce Linux'u bilgisayarda dener ve sorunun bilgisayarda
  mı yoksa oyun diskinde mi olduğunu söyler.
- **Windows'un çalıştıramadığı ekran kartı.** Kafe yazılımı NVIDIA sürücüsünü bazen eksik yükler. Spark artık bunu fark eder
  ve o kartta iş başlatmaz. Bu sürümle kurulmuş imajlarda, bilgisayar boşken sürücüyü bir kez yeniden kurmayı da dener.
- **Spark oyunun ortasında başlamaz.** Spark, kendi duraklatması bittiği anda, seyrek de olsa, müşteri oynarken bilgisayarı
  boş sanabiliyordu. Bu düzeltildi.
- **Kafenin sunucusundaki Spark penceresini kendisi günceller.** Bu, sürüm çıktıktan yaklaşık bir gün sonra ve pencereyi
  kimse kullanmıyorken olur. Sunucu yeniden başlatılmaz.
- **Hazırlık: Kinesis'ten yeniden başlatma.** Kinesis bir kafe bilgisayarını açıp kapatmanın yanında yeniden de
  başlatabilecek. Bunu bir kişi isterse kilit ekranında yarım dakika yeterlidir; bu yüzden ara veren bir müşterinin arası sona
  erebilir. Oturum açıkken, biri bilgisayarı kullanırken ya da kiralanmış bir uygulama çalışırken Spark yine reddeder. Bu,
  Kinesis kendi tarafında açana kadar etkin değildir.

### Ev bilgisayarları

- **Windows çok eskiyse kurulum bunu hemen söyler.** Spark için Windows 10 sürüm 2004 (derleme 19041) veya daha yenisi
  gerekir. Kurulum eskiden önce Windows'ta değişiklik yapıyor, sonra hatayla duruyordu. Artık bunu ilk ekranda söyler ve
  hiçbir şeyi değiştirmez. Spark'ın zaten çalıştığı bilgisayarlar bundan etkilenmez.

### Herkes

- **Tek bir hata artık Spark'ın tamamını durdurmaz.** Arka plandaki hizmetin bir bölümü hata verirse o bölüm kendiliğinden
  yeniden başlar, geri kalanı çalışmayı sürdürür. Hizmetin tamamını ara sıra durdurabilen bir hata da giderildi.
- **Spark'ın adı artık her yerde Spark.** Görev Yöneticisi'nde, Windows'un listelerinde ve iletilerde "Dynamo" yerine
  "Spark" yazar. Başka bir şey değişmez, klasörler yerinde kalır.

## 0.5.4 (27 Aralık 2026)

Bu sürüm Spark'ın penceresini ve arka plandaki hizmetini günceller, yeni bir kurulum dosyasıyla gelir.

### Kafeler

- **EveryCafe: Spark her tür oturumda kapalı kalır.** EveryCafe bazı oturumları farklı işaretler; bunlar büyük
  olasılıkla süresi belli olan oturumlardır. Spark böyle bir bilgisayarı boş sanıyor ve müşteri oynarken
  çalışabiliyordu. Artık açık olan her oturum Spark'ı kapalı tutar; bilgisayar ancak EveryCafe oturumu kapattığında
  yeniden boş sayılır.
- **Windows çalışırken kurulum artık yarıda kesilmez.** Spark'ın çalışması için kurulum, Windows'un bir bileşenini açar.
  Bazı bilgisayarlarda Windows bunun için 5 dakikadan uzun süreye ihtiyaç duyar ve Spark onu o anda durduruyordu. Artık
  Windows'a gereken süre tanınır. Ekran, Windows kendi dosyalarını onarırken bile çalışmanın sürdüğünü gösterir.
- **Bütün adımlar göz önünde.** Bilgisayarın kontrolü, Windows bileşeni, WSL, yeniden başlatma ve Spark'ın Linux bölümü
  ayrı satırlardadır. İndirmelerde ne kadarının geldiği, hızı ve kalan süre görünür. Dönen işaretler artık gerçekten
  döner.
- **Tek bağlantının yavaş kaldığı yerde daha hızlı indirme.** Kurulum WSL için birden çok bağlantı dener ve yalnızca işe
  yararsa kullanır. Yarıda kalan indirme kaldığı yerden devam eder.
- **Bir Windows imajı kullanılamıyorsa kurulum bunu söyler.** Bazı imajlarda Windows'un kendi dosyaları hasarlıdır. O
  zaman Windows, dosyaları eksik olduğu hâlde bileşenin açık olduğunu söyler. Kurulum artık WSL'i indirmeden önce
  dosyaların kendisini kontrol eder ve başka bir imaj kullanmanızı, bu imajı kaydetmemenizi söyler.
- **İmajınızda Windows güncellemeleri kapalı mı?** Bu genellikle sorun değildir. Kurulum, yalnızca Windows dosyalarını bu
  yüzden alamadıysa güncellemeleri açmanızı ister. Kaydetmeden önce ne zaman tekrar kapatabileceğinizi de söyler. Spark
  güncelleme ayarlarınızı kendisi hiçbir zaman değiştirmez.
- **Art arda yeniden başlatma yok.** Bazı imajlarda Windows, bilgisayar yeniden başlarken bu bileşeni tekrar kapatır.
  Kurulum artık bir yeniden başlatma daha istemek yerine bunu söyler.
- **Yeniden başlatınca değişiklikleri korumayan bilgisayarı** kurulum fark eder ve orada durur.
- **Kurulum kendiliğinden yeniden dener, işe yaramazsa durur.** Aynı hata üç kez olursa sade bir sayfa görürsünüz: ne
  olduğu, bu bilgisayarın adı, sürüm, saat ve bir kod. Yardım edebilmemiz için o sayfanın fotoğrafı yeterlidir.
- **Oyun diskindeki Linux internetsiz de başlar.** Bilgisayar, Kinesis sertifikasının iptal edilip edilmediğini
  soramıyorsa Spark onu artık bir dakika sonra başlatır. İmzanın geri kalan her şeyi yine doğru olmalıdır.
- **Spark uzun beklemeden durur.** 0.5.2'den beri Spark'ın bir kafe bilgisayarında durması seyrek de olsa 30 saniye
  sürebiliyordu. Bu düzeltildi.
- **Sunucuda dolu disk.** Yer açılınca Spark saatlerce beklemeden, bir sonraki bakışında devam eder.
- **Sunucu sayfası yalnızca bildiğini söyler.** Spark'ın sunucudaki hizmeti çalışmıyorsa sayfa tam olarak bunu yazar.
  CafePlus ayarları da sayfada kalır; gerektiğinde yeniden kopyalayabilirsiniz.
- **Eskiden kafe bilgisayarı olan sunucu.** Spark penceresi orada yeniden açılır, kısayolları geri gelir ve eski kafe
  bilgisayarı bölümü kapalı kalır. Biri yanlışlıkla bir kafe bilgisayarında **Kafe sunucusu**'nu seçerse kurulum bunu
  imaj kaydedilmeden önce söyler.
- **Hazırlık: Kinesis'ten bilgisayar açma ve kapatma.** Kinesis bir kafe bilgisayarını açabilir, Spark kimsenin
  kullanmadığından emin olduğunda da kapatabilir; bu, Kinesis kendi tarafında açana kadar etkin değildir.

### Ev bilgisayarları

- **Kaldırınca iz kalmaz.** Spark'ı kaldırdıktan sonra Windows, oturum açılışında onu başlatmaya çalışmaz.

### Herkes

- **Saatin yanındaki simge yalnızca doğru olanı söyler.** Menüsünde o anda bu bilgisayarda işe yarayanlar bulunur; Spark
  penceresi de duraklatması ya da takvimi olmayan bir bilgisayarda bunları göstermez.
- **Kurulum Spark'ı kendisi kapatır.** Kurma, güncelleme ve kaldırma, Spark penceresi açık olduğu için Windows'un
  kullanımdaki dosyalar sorusunda artık takılmaz. Kurulumu iptal ederseniz ya da kurulum başarısız olursa Spark geri gelir.
- **Günlüklerde daha az ad.** Bir bilgisayarın Kinesis'e gönderdiği günlüklerde, Windows'taki kişisel klasörünüzün adı,
  Spark'ın tanıdığı her yerde yoldan çıkarılır.

## 0.5.3 (25 Aralık 2026)

### Kafeler

- **Sunucu sayfası Spark'ın durumunu gösterir.** Sunucuda Spark'ı yeniden açtığınızda ilk satır her şeyin güncel olup
  olmadığını söyler. Altında sürüm, disk ve hesap, bunları değiştiren düğmelerle birlikte durur.
- **Kırmızı yalnızca size iş düştüğünde.** Yarıda kalan bir indirme, yaklaşık ne zaman devam edeceğiyle birlikte
  duraklatılmış görünür. Kırmızı satır, yapmanız gereken bir şey olduğunu gösterir; örneğin dolu bir disk.
- **Yalnızca kullanabileceğiniz diskler.** Kurulum artık gizli diskleri ve Spark için çok küçük olanları listelemez. Dolu
  bir oyun diski ise nedeniyle birlikte yine gösterilir.
- **Eskiden kafe bilgisayarı olan bir bilgisayar da sunucu olabilir.** Önceki bir kafe kurulumundan ayar kalmış bir
  bilgisayarda tek seçenek kafe bilgisayarıydı. Artık orada **Kafe sunucusu**'nu da seçebilirsiniz.
- **İkinci bir Windows imajı.** **Başka bir imaj kur** düğmesi kalktı. Onun yerine sunucu sayfasındaki indirme
  bağlantısını kullanın.

### Herkes

- **Windows'un onayı sormadan reddettiği bilgisayarlarda da kurulum çalışır.** Bazı bilgisayarlarda Windows, kimse
  **Evet**'e basamadan Spark'ı reddediyordu ve kurulum orada kalıyordu. Spark zaten yönetici olarak çalışıyorsa artık
  devam eder. Devam edemezse ne yapmanız gerektiğini söyler.
- **Spark artık gerçekten kendiliğinden açılır:** 0.5.2'de kurulum bitince **Launch**'a (başlat) basmanız gerekiyordu.
- **Bağlanmak daha kolay.** Ekrandaki adrese tıklayın, sayfa bu bilgisayarda açılır. Bağlantıyı başkasına göndermek için
  yanındaki kopyalama düğmesini kullanın.

## 0.5.2 (24 Aralık 2026)

### Kafeler

- **Spark önce sunucuya kurulur.** Kurulum dosyasını sunucuda çalıştırır, hesabınızı bağlar ve bilgisayarlarınızın
  oyunları açtığı diski seçersiniz. Sonra tek bir bilgisayarı süper modda kurup imajı kaydedersiniz. Hesap bağlantısını
  bilgisayarlara sunucu iletir.
- **Her bilgisayar için tek kurulum dosyası.** Sunucu, süper moddaki bilgisayar ve kendi Windows'u olan bilgisayar aynı
  dosyayı kullanır. Spark'ın ilk ekranı **Spark'ı nereye kuruyorsunuz?** diye sorar ve bu bilgisayarda ne bulduğunu
  gösterir.
- **Telefonunuzla bağlanın.** Ekrandaki QR kodunu okutun, oturum açın ve **Bağlan**'a tıklayın. Hesabın sahibi yanınızda
  değilse **Bağlantıyı kopyala**'ya tıklayıp bağlantıyı ona gönderin.
- **Kafe bilgisayarında çok daha az iş.** Sunucu **Kinesis\Spark Setup** dosyasını oyun diskine koyar; indirecek ya da
  taşıyacak bir şey kalmaz. Uzun kurulumun yerini üç kısa ekran aldı ve sunucuda seçtiğiniz disk seçili gelir.
- **Spark, imaja dokunmadan güncellenir.** Sunucu her yeni sürümü indirir, önce kendisi dener ve oyun diskine koyar.
  Bilgisayarlarınız onu bir sonraki yeniden başlatmada alır.
- **Spark'ın Linux bölümü de oyun diskinden gelir.** Onun güncellemeleri de artık sunucudan gelir; bunlar için imajı
  yeniden kaydetmezsiniz. Oyun diskindekini kullanamayan bir bilgisayar için imajda bir kopyası durur.
- **Spark zaten var mı? Üzerine kurun.** Asla önce kaldırmayın. Yeni kurulum dosyasını sunucuda, sonra süper moddaki tek
  bir bilgisayarda çalıştırın; bilgisayarlarınız hesabınızdaki yerini korur. Kurulum, önceki sürümlerin imajda bıraktığı
  eski dosyaları da temizler. Siz bunu yapana kadar bilgisayarlarınız eskisi gibi çalışır.
- **Ne zaman kaydedeceğiniz belli.** **İmajı kaydedin** kutusu, disksiz sisteminize göre yapılacaklarla birlikte yalnızca
  imaj hazır olunca çıkar. Ondan önce Spark henüz kaydetmemenizi söyler.
- **Kurulum sırasında yeniden başlatma.** Windows'un yeniden başlatılması gerektiğinde Spark, kafe programınızın
  açılmasını bekler, sonra kendiliğinden açılıp devam eder. Yeniden başlatmak sorunu çözmüyorsa bir daha istemek yerine
  bunu söyler.

### Ev bilgisayarları

- **Telefonunuzla bağlanın:** QR kodunu okutun ya da eskisi gibi sayfayı bilgisayarda açın.

### Herkes

- **Spark kendiliğinden açılır:** kurulum bitince ayrıca açmanız gerekmez.
- **Çökme bildirimleri.** Spark penceresi çökerse, düzeltebilmemiz için Kinesis'e hatayla ilgili kısa bir bilgi gider.
  Kullanıcı adınız, token'lar, e-posta adresleri ve klasör adlarınız önce çıkarılır.

## 0.5.1 (23 Aralık 2026)

Spark'ın arka plandaki hizmeti için küçük bir güncelleme. Kurulum dosyası 0.5.0 olarak kaldı.

### Kafeler

- **Kafe sunucusunda yanlış uyarı yok.** Sunucudaki Spark durumu, aslında yerinde olan bir Windows görevini eksik
  gösterebiliyordu.

## 0.5.0 (19 Aralık 2026)

### Kafeler

- **Kafe sunucusunda Spark'ın ilk sürümü.** Sunucu yeni Spark sürümlerini indirir, bilgisayarlarınız da onları ortak bir
  diskten başlatır; böylece güncelleme için imajı değiştirmek gerekmez. Ortak diski kullanamayan bilgisayar, imajdaki
  Spark'ı başlatır. Bunu kurmayan kafelerde hiçbir şey değişmez.
- **CCBoot (NetCafem): doğru ekran kartı sürücüsü.** Spark bazı bilgisayarlarda sürücü paketinin yanlış bölümünü
  seçebiliyordu ve ekran kartı kullanılamıyordu. Artık bilgisayardaki karta ait bölümü kuruyor.
- **Açılışta daha az kopyalama.** Spark yalnızca bilgisayardaki kartın gerektirdiği sürücü dosyalarını, her açılışta bir
  kez kopyalar.
- **Kurulum, Spark'ın kendi yüklemesini bekler.** Spark tam yüklenmediyse kurulum bunu söyler ve hiçbir adımı başlatmaz.
  Windows başka bir yüklemeyle meşgulse kurulum onun bitmesini bekler.

## 0.4.28 (17 Aralık 2026)

### Kafeler

- **CCBoot: Spark yeni CCBoot istemcisinin günlüğünü yeniden okuyor; müşteri açılışları doğrulanıyor, düzenleme
  açılışları reddediliyor.** CCBoot istemcisi 28 Kasım 2026'dan beri günlüğünü yeni bir biçimde yazıyor ve
  Spark onda hiç açılış bulamıyordu. Spark artık hem eski hem yeni biçimi okuyor.
- **Yalnızca iç değişiklik.** Kafe bilgisayarları artık daha önce Spark'ın telemetri sunucusundan aldıkları bir ayarı
  Kinesis portalından istiyor. Bilgisayarlarda hiçbir şey değişmiyor: Kinesis bir test için açmadıkça ayar kapalı kalır.
- **İmaj düzenlenirken asla.** Bu ayar kafe imajı düzenlenirken hiç devreye girmez ve Spark kaydedilen imajda ona ait
  hiçbir dosya bırakmaz.

## 0.4.27 (16 Aralık 2026)

### Kafeler

- **NetZone NxD: sürücü klasörü bağlantısı doğru okunuyor.** 0.4.26 NxD'nin sürücü klasörü bağlantısını
  hâlâ izleyemiyordu: Windows programlarının bu tür bağlantıları okuduğu standart yol NxD'nin yolunun başını kesiyordu;
  bu yüzden Spark "bağlantı izlenemedi" dedi. Spark artık bağlantıyı Windows'un sakladığı haliyle okuyor; bu, aynı
  türden gerçek bir bağlantı üzerinde denendi. Hem açılış görevinde hem de kafe kurulumu / doctor'da.
- **NetZone NxD: sürücüyü NxD verdiğinde başarısız bir kurulum yerine dürüst bir durum.** Bazı NxD imajları NVIDIA
  sürücüsünü bu bağlantı üzerinden NxD'nin kendi `B:` sürücüsünden alır. O klasör, Windows'un kurulum yapamadığı
  kırpılmış bir kopya ve Spark bu sürücüyü Linux ortamına vermenin kanıtlanmış bir yolunu henüz bulmadı. Bulana kadar bu
  bilgisayarlar yalnızca CPU ile çalışır ve bunu açıkça söyler ("Linux'ta henüz kullanılamıyor"); Spark hiçbir şey kurmaz
  ve bunu kaybolmuş bir GPU saymaz, bu yüzden bu bilgisayarları bunun için asla yeniden başlatmaz. NVIDIA sürücüsü imajda
  normal yoldan kurulu olan NxD imajları etkilenmez: orada Spark'ın bir şey kurmasına gerek yoktur (`DRV_NOT_NEEDED`) ve
  GPU, 0.4.26'daki gibi Linux'ta çalışır.
- **CCBoot: Spark açılış türünü okuyamadığında imaj güncellemesi artık sonsuza dek beklemiyor.** CCBoot günlüğünün
  Spark'a açılış hakkında bilgi vermediği bir kafede teknisyenin kendi oturumu müşteri oturumu sayılıyordu; Spark Linux
  ortamını okumuyor ve **Bu imajı güncelle** "Linux ortamı" satırında sonu gelmeden bekliyordu. Güncelleme artık ortamı
  okuyup devam ediyor. Bir güncellemeyi geçirmek için imajdaki Spark'ı asla kaldırmayın: kaldırma işlemi Linux ortamını
  siler. Yeni sürümü eskisinin üzerine kurun.
- **CCBoot: güncelleme, teknisyenin kendi kafe oturumu açıkken orada Linux ortamını da kuruyor.** Düzenleme açılışının
  doğrulanamadığı yerde, Linux ortamının kurulması gerektiğinde (yeni bir imaj ya da Linux ortamı bir kaldırmayla silinmiş
  bir imaj) düzenleme bilgisayarında açık olan kafe oturumu hâlâ müşteri oturumu sayılıyordu ve kurulum "dolu" satırında
  bekliyordu. Artık kafe kurulumu bu açılışta çalışırken Spark, Linux ortamını yalnızca bu kurulum için açık tutar;
  bilgisayar yine de iş almaz ve kurulum biter bitmez (çökerse yaklaşık 80 saniye içinde) dolu kuralı yeniden geçerli
  olur. Müşteri bilgisayarları ve önceki bir açılıştan kalanlar bugünkü gibi davranır. Kurulum yine de beklediğinde ekran
  kafe oturumunun açık olduğunu ve bilgisayarı kafe programından kilitlemenin kurulumu sürdürdüğünü söyler.

## 0.4.26 (14 Aralık 2026)

### Kafeler

- **NetZone NxD: ekran kartı sürücüsü yeniden kuruluyor.** Spark 0.4.25, NxD'nin NVIDIA sürücüsü için yaptığı klasör
  bağlantısını tanımıyordu (NxD bunu sürücü harfiyle değil, bir disk aygıt yoluyla yazıyor); bu yüzden kurulacak bir şey
  olmadığını söylüyor ve ekran kartı Spark'ın Linux ortamında kullanılamıyordu. Spark artık bu bağlantıyı NxD'nin `B:`
  sürücüsüne kadar izliyor ve NVIDIA'nın sürücüsünü tam olarak Windows'un yüklediği klasörden kuruyor; yine yalnızca
  doğrulanmış müşteri (normal mod) açılışlarında. Bağlantı izlenemezse Spark "gerekmiyor" demek yerine bunu açıkça söyler.

## 0.4.25 (14 Aralık 2026)

### Kafeler

- **NetZone NxD ("NXT") disksiz kafeler destekleniyor.** Spark 0.4.24, NetZone NxD ile açılan bir bilgisayara disksiz
  kafe kurulumunun ilk sayfasında "normal bir bilgisayar" diyor ve Devam'ı kapalı tutuyordu, çünkü NxD'nin sanal diski
  kendini NVMe disk olarak gösteriyor. Spark artık NxD'nin diskini ve NxD'nin kendisini tanıyor ve her açılışta NxD'nin
  kendi yanıtını okuyor: **süper mod** (imaj düzenleniyor) ya da **normal mod** (bir müşterinin açılışı). Bir
  bilgisayar yalnızca NxD'nin mod değeri normal mod dediğinde ve NxD'nin kendi açılış adımları da bunu doğruladığında
  müşteri bilgisayarı sayılır (emin olmak için iki kez okunur); NxD bunu açıkça söylemediğinde Spark o açılışta o
  bilgisayarda madenciliği başlatmaz ve nedenini bildirir. Böylece süper moddaki bir açılış asla müşteri bilgisayarı gibi
  çalışmaz.
- **NxD'de ekran kartı sürücüsü.** NxD her bilgisayara NVIDIA sürücüsünü her açılışta, Spark'ın Linux ortamının
  kullanamayacağı bir biçimde verir. LingWo CCBoot'ta olduğu gibi Spark bu sürücüyü her müşteri (normal mod) açılışında,
  NxD'nin yanıtı doğrulandıktan sonra düzgünce kurar; süper modda asla kurmaz, böylece sürücü hiçbir zaman imaja girmez.
- CCBoot kullanan kafeler 0.4.24'teki gibi çalışır.
- **Tek tek kafe bilgisayarları en yeni Spark'ı izleyebilir.** Bir kafe bilgisayarı her açılışta kafenin imajındaki
  Spark'ı başlatır ve kendini hiç güncellemez. Kinesis artık tek tek bilgisayarları (bir kafedeki bir deneme için)
  seçebilir; seçilen bilgisayar bunun yerine her açılışta yayımlanmış en yeni Spark hizmetini, bilgisayar daha açılış
  beklemesindeyken kurar, böylece müşteri için hiçbir şey değişmez; kafenin imajı düzenlenirken asla kurmaz, böylece imaj
  kendi Spark'ını korur. Kinesis'in sunucusu yalnızca "izle" ya da "izleme"
  der: kurulan her zaman yayımlanmış sürümdür, ev bilgisayarındakiyle aynı biçimde imzalı ve denetlenmiştir, asla daha
  eski bir sürüm değildir. Diğer bütün kafe bilgisayarları imajdaki Spark'ı eskisi gibi çalıştırır. Bir kafe bilgisayarı
  yeniden başlatıldığında her şeyi unuttuğu için seçilen bilgisayar sürümü (yaklaşık 12 MB) her açılışta indirir.
  Kafenin imajında 0.4.25 veya sonrası gerekir.
- **Birbirine benzeyen iki kafe bilgisayarı iki bilgisayar olarak kalır.** Bir kafedeki yeni bir bilgisayarın kimliği
  oradaki daha eski bir bilgisayarın kaydıyla aynı bilgileri paylaştığında Kinesis artık ikisini ayrı tutar ve yeni
  bilgisayar kendi anahtarını türetir; böylece iki bilgisayar hiçbir zaman tek bir node olmaz. Kafenin imajında 0.4.25
  gerekir.
- **Kinesis her kuruluşun kafe gizli anahtarını saklar.** Sıfırdan bir kafe kurulumu artık kuruluşun kafe gizli
  anahtarını Kinesis'ten geri yükler (ya da bir anahtar oluşturup saklaması için Kinesis'e verir); böylece yeniden
  kurulan bir imaj bilgisayarlarına yeni node'lar değil, zaten sahip oldukları node'ları verir. Kinesis'e
  ulaşılamadığında ya da token reddedildiğinde kurulum durur, nedenini söyler ve hiçbir şeyi değiştirmez. Zaten kurulu
  bir imajın güncellemesi yalnızca geri yükler, hiçbir zaman yeni anahtar oluşturmaz.

### Herkes

- **Kurulum Portal'da seçilen yöneticileri iletir.** Portal'ın kurulum komutu ya da bağlantısı bilgisayarı kimin
  yöneteceğini belirttiğinde Spark bu listeyi bilgisayarı kaydederken motora verir. Kafede liste yalnızca Portal'ın
  bağlantısından gelir.
- **GPU ayarı yerleşik ve kapalı.** Bu sürüm, Kinesis'in yalnızca deneme için seçtiği bilgisayarlarda açtığı GPU saat
  ve güç ayarını içerir; diğer bütün bilgisayarlarda hiçbir şey yapmaz ve ekran kartının ayarlarına hiç dokunmaz. Tek
  başına seçilen bir deneme bilgisayarı, programı müşteri oturumlarını bildirmeyen bir kafede de, açılışı oturduktan
  sonra açılabilir; bütün kafeler ve filonun geri kalanı katı kuralı korur.

## 0.4.24 (8 Aralık 2026)

### Kafeler

- **Kafe algılaması Spark Console'dan ayarlanır.** Bir kafe bilgisayarının boş mu yoksa bir müşterinin oturumunda mı
  olduğuna karar veren her ayar (kilit ekranından sonra Spark'ın Linux'u başlatmadan önce ne kadar beklediği,
  PanCafe'nin yan çubuğunun her ekran boyutunda nasıl göründüğü, sessiz kilidin işaretleri, bilgisayar başında müşteri
  sayılan şeyler, EveryCafe'nin günlük süreleri) artık konsolun kaydettiği mekân kataloğunun parçası; kafe programı
  başına ve kafe başına. Bir değişiklik çalışan bilgisayarlara yaklaşık yarım saat içinde ulaşır; yeni Spark sürümü ya
  da yeniden başlatma gerekmez. Değişiklik yapılmadıkça her ayar 0.4.23'te kullanılan değerde kalır; Spark'ın
  pencereleri nasıl okuduğu ise sonraki iki maddede anlatıldığı gibi değişti.
- **Yeniden başlatmadan sonraki ilk saniyelerden itibaren kafenin ayarları.** Her açılışta kafenin imajından başlayan
  bir kafe bilgisayarı (CCBoot, Deep Freeze), Spark bu ayarları istemeden önce bir dakika beklediği için ilk bir dakika
  ya da daha uzun süre kafenin ayarları olmadan çalışıyordu; ücretsiz PanCafe sessiz kilidini kullanan bir kafede boş
  bir bilgisayar bu sürede "Cafe customer" gösteriyor ve kazanamıyordu. Spark artık başlar başlamaz soruyor, ağ
  hazır olana kadar (en çok beş dakika) 10 saniyede bir yeniden soruyor ve ayarları aldıktan birkaç saniye sonra
  kullanıyor.
- **Yalnızca kontrol etmek değil, izlemek.** Spark kafe programının pencerelerini artık birkaç saniyede bir değil,
  Windows bir pencerenin değiştiğini bildirdiğinde okuyor. Sessiz kilitteki bir PanCafe'de açılan oturum, Windows bu
  değişikliği bildirirse PanCafe kilit penceresini değiştirdiği anda görülür; bu, Spark'ın kendi deneme penceresinde
  sınandı, henüz gerçek bir PanCafe'de değil, ve bildirim gelmezse aşağıdaki saniyelik kontrol onu yakalar. Windows
  izlemeye izin vermezse Spark eskisi gibi iki saniyede bir okur.
- **İzlemenin altında güvenlik kontrolleri.** PanCafe'nin kilit ekranı açıkken, sessiz kilidi sürerken ya da Spark
  PanCafe'nin pencerelerini hiç göremezken (önde bir Windows sorusu ya da Windows kilit ekranı varken), yani Spark'ın
  çalışıyor olabileceği zamanlarda Spark, Windows bir değişiklik bildirmese de PanCafe'nin bütün pencerelerini
  0.4.23'teki gibi 5 saniyede bir okur; sessiz kilitte ayrıca kilit penceresinin "en üstte kal" işaretine saniyede bir
  bakar. Böylece Windows'un bildirmediği bir değişiklik en geç yaklaşık 5 saniyede, PanCafe'nin bu işareti değiştirerek
  gösterdiği bir oturum açılışı ise yaklaşık bir saniyede görülür; 0.4.23'teki gibi. Bir müşterinin oturumu açıkken 5
  saniyelik kontrol yoktur: Spark PanCafe'nin pencerelerini Windows bir değişiklik bildirdiğinde okur (Spark'ın
  PanCafe'nin yan çubuğunu okuduğu kafelerde oradaki bir saatin değişmesi en çok 5 saniyede bir okumaya yol açabilir);
  orada gözden kaçan bir değişiklik yalnızca Spark'ın daha uzun süre durmasına yol açabilir. CafePlus da son okumasından 2 saniye sonra yeniden okunur. Kafeler değişikliklerin her zaman geldiğini
  gösterdiğinde Kinesis bu kontrollerin her birini Spark Console'dan kapatabilir.
- **Her bilgisayarın hangi ayarlarla çalıştığı** her kafe okumasıyla kaydedilir; konsoldaki bir değişikliğin etkisi
  telemetriden doğrulanabilir.
- **Donanım kimliği her yeniden başlatmada değişen bilgisayarlarda bilgisayar başına tek node.** Bazı kafe
  bilgisayarlarında bir şey her açılışta anakartın seri numarasını ya da UUID'sini değiştiriyor; bu yüzden her yeniden
  başlatma yeni bir node oluşturuyor, mekân token'ından bir kullanım harcıyor ve Portal'da eski bir kart bırakıyordu.
  Artık her açılışta kafe bilgisayarı, kendisi hakkında okuyabildiklerinin (önce ekran kartı, sonra ağ kartları ve
  anakart) tek yönlü kodlarını ve adını Kinesis sunucusuna bildirir; sunucu da ona hangi bilgisayar olduğunu söyler.
  Böylece seri numarası değişen bir bilgisayar tek node'da kalır. Böyle her bilgisayar bu sürümdeki ilk açılışında son
  bir kez yeni bir node alır ve onu korur. Kimlikleri hiç değişmeyen bilgisayarlar ve tüm ev bilgisayarları node'larını
  olduğu gibi korur. Ekran kartı sürücüsü her açılışta kurulan bir kafe bilgisayarı, sürücü kurulunca sunucuya yeniden
  bildirir. Sunucu zamanında yanıt vermezse bilgisayar eskisi gibi başlar.
  Her bilgisayar ayrıca her açılışta donanım kimliklerinin her biri için tek yönlü bir kod bildirir; böylece Kinesis,
  kimliklerin kendisi bilgisayardan hiç çıkmadan hangisinin değiştiğini görebilir. Bu bilgisayarların bu sürümden
  önce oluşturduğu fazladan node'lar Kinesis tarafında yeniden tek bilgisayarda toplanır; her kafe bilgisayarı bir kez
  sayılır.
- **Kafe yazılımı satırları yalnızca gereken yerde.** CafePlus için kurulumun kafe adımı artık kasadaki adımları
  sırasıyla veriyor: menü yolu, hangi satırın hangi kutuya girdiği, kaydetme ve doğru sonucun neye benzediği (kasadan
  açılan bir oturum Spark'ı yaklaşık 20 saniye içinde durdurur; kilitleme yaklaşık bir dakika içinde yeniden
  başlatır). PanCafe ve EveryCafe'de satır gösterilmez: Spark onların ekranını ya da kaydını okur, satırları
  girecek bir yer de yoktur. Spark'ın tanımadığı kafe yazılımları ise oturum açılışı ve bilgisayarın kilitlenmesi
  için satırları almaya devam eder; bu satırlar olmadan Spark orada müşteriler için hiç durmaz.
- **Kafe token'ının tarihi açıklandı.** Kurulum artık token'ın yanındaki tarihin ne anlama geldiğini söylüyor: yeni
  bilgisayarlar bu token ile o tarihe kadar katılabilir; daha önce katılanlar bu tarihten etkilenmez.
- **Yapıştırılan token için onay kutusu.** Kafe token'ını yapıştırdıktan sonra **Bu token'ın, kafenin kendi hesabında
  oluşturulmuş 1 yıllık kafe token'ı olduğunu onaylıyorum.** kutusunu işaretleyin. Kutu işaretlenene kadar **Bu
  token'la devam et** düğmesi kapalı kalır. Önceden bir açma kapama anahtarıydı.

### Herkes

- **Donanım hızlandırmalı GPU zamanlaması (HAGS) kurulumda açılır**; evde de kafe imajında da, NVIDIA ekran kartı
  olan ve HAGS'ın henüz açık olmadığı bilgisayarlarda. Kurulumun Windows özelliklerini açmak için zaten istediği
  yeniden başlatmayla, yoksa bir sonraki yeniden başlatmada devreye girer; kurulum bilgisayarı yalnızca bunun için
  yeniden başlatmaz.
- **NVIDIA 610.62 sürücüsü için artık uyarı yok.** Spark'ın sorun çıkardığı bilinen sürücüler listesindeydi, ama
  20'den fazla kafe bilgisayarı bu sürücüyle sorunsuz çalışıyor; liste artık boş. Spark 0.4.23 ve öncesi bu uyarıyı
  hâlâ gösterir; dikkate almanız gerekmez.

## 0.4.23 (2 Aralık 2026)

### Kafeler

- **Ücretsiz PanCafe, yan çubuk okunmadan.** Aynı kafelerde (0.4.22'deki gibi kafe kafe açılır) PanCafe'nin kilit
  ekranı açılışta ya da bir kilitten sonra kaybolduğunda kilit penceresi hâlâ açık oturum olmadığını gösteriyorsa,
  yalnızca yan çubuk kaldığı sürece bilgisayar boş sayılır. Bir müşteri giriş yaptığında bu birkaç saniye içinde değişir
  ve Spark durur; açılan bir program, bir PanCafe duyurusu ya da menüsü veya yan çubukta görünen bir oturum da onu hemen
  durdurur. Yeniden başlatmadan sonra Spark, dönen bir müşterinin oturumu yarım dakikada geri gelebildiği için Linux'u
  başlatmadan önce 45 sn bekler. Başka her yerde Spark 0.4.22'deki gibi çalışır.

## 0.4.22 (2 Aralık 2026)

### Kafeler

- **Ücretsiz PanCafe.** Kilit ekranı bilgisayar açıldıktan (ya da uzak masaüstü oturumu bittikten) birkaç saniye sonra
  kaybolan ve yalnızca PanCafe'nin yan çubuğunu bırakan ücretsiz PanCafe kullanan kafelerde Spark yan çubuğun kendisini
  okuyabilir: çubukta açık oturum yoksa bilgisayar boş sayılır. Spark Console'dan kafe kafe açılır; başka her yerde ve
  çubuğun okunamadığı her durumda Spark 0.4.21'deki gibi çalışır.
- **Kafe kaydında daha fazla ayrıntı.** Kafe yazılımının sürümü ve ekranda değişenler artık kaydedilir; sahadan gelen
  sorular telemetriden yanıtlanabilir.

## 0.4.21 (2 Aralık 2026)

### Kafeler

- **EveryCafe.** EveryCafe (Ülkem Net) kullanan kafeler, kafe kurulumunda onay ekranı ve kanca satırı olmadan
  tanınır. Spark EveryCafe'nin kendi oturum kaydını okur: müşteri oturumu açıldıktan (ya da personel bilgisayarda
  oturum açtıktan) yaklaşık 2 saniye sonra durur; oturum kapandıktan 5 saniye sonra bilgisayar boş görünür, 20
  saniye kapalı kaldığında Spark yeniden çalışır. EveryCafe
  çalışmıyorsa Spark kapalı kalır. Diğer kafe yazılımları eskisi gibi çalışır.
- **PanCafe kilit ekranı.** PanCafe'nin kilit ekranındaki bilgisayar 5 saniye sonra boş görünür, 20 saniye kilitli
  kaldığında Spark çalışmaya başlar; bu sürede geri dönen müşteri hiçbir şeyin başlamadığını görür.
- **Yeni node sorusu yok.** Daha önce hiç Spark olmamış bir imajın kurulumu artık yeni node'lar için durup sormaz;
  doğrudan devam eder. `--confirm-new-nodes` veren betikler çalışmaya devam eder (bu anahtar artık yok sayılır).

### Ev bilgisayarları

- **Spark'ın Linux diski için sürücüyü seçin.** Spark'ın Linux ortamı ve çalıştırdığı uygulamalar tek büyük bir
  dosyada durur. Bilgisayarınızda birden fazla sabit, dahili sürücü varsa kurulum artık hangisine kurulacağını sorar,
  her sürücünün boş alanını gösterir ve en geniş olanı belirtir. Başka birini seçmezseniz C: seçili kalır. Seçim
  kurulumda bir kez yapılır; Spark'ın zaten kurulu olduğu bir bilgisayarın diski C:'de kalır.
- **Daha yumuşak boş alan kontrolü.** Kurulum artık yalnızca seçilen sürücüde 15 GB'tan az boş alan varsa durur;
  15 ile 40 GB arasında uyarır ve yine de devam edebilirsiniz. Yalnızca seçilen sürücü sayılır.
- **Dolan sürücü yeni işi duraklatır.** Spark'ın Linux diskinin olduğu sürücüde boş alan 8 GB'ın altına düşünce
  Spark yeni iş almaz; 12 GB'ın üstüne çıkınca kendiliğinden yeniden başlar. Bu, diski C:'de kalan her ev bilgisayarı
  için de geçerlidir. Servis uygulamadan önce güncellenir; henüz güncellenmemiş uygulama, disk sistem sürücüsündeyse
  bunu İngilizce "Paused: the system drive is nearly full" olarak gösterir.

## 0.4.20

0.4.18'den bu yana her şey. (0.4.19 tek bir kafede denenen bir test sürümüydü, hiç yayımlanmadı.) Kurulu bilgisayarlar
kendiliğinden güncellenir; kafe imajı ise bir sonraki imaj güncellemesinde alır ([rehberin](README.tr.md) 3. ve 4.
adımları).

### Kafeler

- **Kaybolan ekran kartı tahminle değil, olduğu gibi ele alınır.** Windows'taki NVIDIA sürücüsü "GPU is lost"
  dediğinde (nvidia-smi) ya da kart Linux tarafında kaybolduğunda Spark bilgisayarı Kinesis'e sunmayı bırakır ve kendi Linux'unu bir kez yeniden başlatır. Kafe
  bilgisayarında Windows da yeniden başlatılabilir; ama yalnızca bilgisayarda kimse yokken (müşteri oturumu yok,
  Windows kilitli ya da oturum açan yok, son zamanlarda klavye veya fare kullanılmamış), herhangi bir tuş ya da fare
  hareketiyle iptal edilen 30 saniyelik bir uyarıdan sonra ve yalnızca Kinesis açtığı yerde; şimdilik her yerde kapalı. Kart geri gelince Spark
  bilgisayarı kendiliğinden yeniden sunar.
- **GPU donma izleyicisi kaldırıldı.** Donmayı güç ölçümlerinden tahmin ediyordu ve biten bir işi donma sanabiliyordu.
  Spark artık yalnızca kartın bildirdiğini kaydeder; yanlış "GPU dondu" ve "GPU düzeldi" uyarıları biter.
- **Orijinal CCBoot ve PanCafe Pro.** 0.4.17'den beri destekleniyor, şimdi daha hızlı: Spark PanCafe'nin kilit
  ekranını, bir sonraki 2 saniyelik kontrolünü beklemeden, Windows onu gösterdiği ya da gizlediği anda fark eder.
- **Açılış türü hemen okunur.** Orijinal CCBoot'ta Spark, bilgisayarın müşteri bilgisayarı olarak mı yoksa düzenleme
  (Super Client) modunda mı açıldığını artık hemen okur. CCBoot'un kaydı bunu söylediğinde müşteri
  bilgisayarları açılıştan hemen sonra çalışmaya başlar, 2,5 dakikalık bekleme olmadan.
- **Hesabınızda sürpriz yeni bilgisayar yok.** Daha önce hiç Spark olmamış bir imajda Spark'ı kurmak, kafedeki her bilgisayarı
  yeni bir node yapar; Spark bu yüzden artık önce sorar: **Devam et: her bilgisayar yeni bir node olsun**. Spark
  zaten kurulu olan bir imaj, eskisi gibi bilgisayarlarını korur.
- **Daha az uyarı.** PanCafe'nin isteğe bağlı iki satırı artık eksik diye bildirilmez; bilgisayarın durumu, içindeki bir alan alışılmadık olsa bile Kinesis'e ulaşır,
  bütünüyle reddedilmez.
- **CafePlus menü yolu.** Kurulum ekranı ve rehber artık **Ayarlar** > **Client Ayarları** > **Açma Kapama Scripti**
  yolunu gösterir.
- **Oyun duraklatması kafe bilgisayarında hiç uygulanmaz** (müşteri olduğunu kafe yazılımı zaten söyler).

### Ev bilgisayarları

- **Gösterge paneli kutuları gerçek değerleri gösterir**: işlemci, bellek ve ekran kartı, her biri tek satırda; bir
  değer okunamıyorsa nedeni yazar.
- **Yönetici onayından önce kontroller.** Kurulum önce bilgisayarı kontrol eder (ekran kartı, işlemci, bellek, boş
  disk alanı, sanallaştırma) ve siz onaylamadan önce Spark'ın Kinesis'e ne gönderdiğini söyler. Eski bir işlemci (AVX2'siz)
  kurulumu durdurmaz, yalnızca not düşülür.
- **Windows 10: uygulamalar ev ağınızdan uzak durur.** Windows 10'da Kinesis işleri yalnızca bu koruma yerindeyken
  çalışır.
- **Uyku ve kapatma.** Spark, bilgisayar uyumadan ya da kapanmadan önce işini duraklatır.
- **Oyun oynarken duraklatma (isteğe bağlı, varsayılan olarak kapalı).** Başka bir program ekran kartını kullanırken
  Spark duraklayabilir.
- **Zorunlu güncelleme hiçbir zaman bir oyunun üstüne açılmaz.**

### Herkes

- **Uygulamanın adı her yerde Spark**: Yüklü uygulamalar, kısayollar, Başlat menüsü, bildirim alanı (başlangıç
  girdisi **Spark Notification Area**) ve kurulum penceresi.
- **İmzalı kod.** Spark'ın kurduğu dosyalar Kinesis Network Inc. tarafından imzalıdır; Windows'un Akıllı Uygulama
  Denetimi bunların çalışmasına izin verir. Yeni bir sürümde Windows yine de "Windows bilgisayarınızı korudu"
  diyebilir: **Ek bilgi**'ye tıklayın, yayımcıyı kontrol edin, sonra **Yine de çalıştır**'a tıklayın.

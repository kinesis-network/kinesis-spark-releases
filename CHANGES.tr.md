[English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/CHANGES.md) | **Türkçe**

# Spark'ta yenilikler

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

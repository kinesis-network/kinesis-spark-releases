[English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/README.md) | **Türkçe**

# Kafenizdeki bilgisayarlarla kazanç sağlayın

Kinesis, kafenizdeki bilgisayarların ekran kartlarını, işlem gücüne ihtiyacı olanlara kiralar; ama yalnızca o bilgisayarda müşteri yokken. Bu saatler için siz kazanırsınız. Müşteri oturduğu anda iş durur ve bilgisayar tamamen müşterinin olur. Bunu her bilgisayarda yapan programın adı **Spark**.

Bilgisayarlarınızın ne kadar kazanabileceğini merak ediyor musunuz? [GPU kazanç hesaplayıcısını](https://kinesis.network/grid/join/gpu-calculator) deneyin.

Bu rehberle Spark'ı bütün kafeye kurarsınız: önce sunucuya, sonra tek bir bilgisayara. Bunu bir kez yaparsınız. Sonrasında Spark sunucu üzerinden kendini günceller.

* Kafenizde Spark zaten var mı? Önce [Spark'ı zaten kullanan kafeler](#sparkı-zaten-kullanan-kafeler) bölümünü okuyun.
* Sunucunuz yok mu ya da tek bir bilgisayara mı kuracaksınız? [Kendi Windows'u olan bilgisayar](#kendi-windowsu-olan-bilgisayar) bölümüne bakın.

## Başlamadan önce

* **Disksiz sistem.** Bilgisayarlarınız sunucudan, ortak bir Windows imajıyla açılıyor (CCBoot gibi) ve oyunları sunucudaki bir diskten çalıştırıyor. Bu rehberde o diske **oyun diski** diyoruz.
* **Sunucu.** Sunucunun Windows'una yönetici olarak girebiliyorsunuz ve sunucunun interneti var. Oyun diskinde en az 15 GB, C: sürücüsünde en az 1 GB boş yer gerekir.
* **İmaj.** Bir bilgisayarı süper modda açabiliyor, imajı kaydedip bilgisayarlara dağıtabiliyorsunuz. İmajda, güncellemeleri yüklenmiş Windows 11 22H2 ya da daha yeni bir sürüm olmalı.
* **Bilgisayarlar.** Her bilgisayarın BIOS'unda sanallaştırma açık (AMD'de SVM, Intel'de VT-x).
* **Ekran kartı sürücüsü.** Disksiz sisteminiz ekran kartı sürücüsünü bilgisayarlara kendisi vermiyorsa (örneğin orijinal CCBoot), imajda çalışan bir NVIDIA sürücüsü olmalı. Bu sürücünün desteklemediği bir ekran kartı varsa o bilgisayar ekran kartı olmadan çalışır.
* **Kafe yazılımınız.** [Aşağıdaki listeye](#desteklenen-kafe-yazılımları) bakın.

**Süper mod**, imajı değiştirip kaydedebildiğiniz moddur. CCBoot'taki adı **Super Client**'tır.

Spark'ın ekranları Türkçe ve İngilizcedir. İlk açılışta İngilizce gelir; sağ üstteki **TR** düğmesiyle Türkçeye geçin.

## Adım adım

### Sunucuda

1. **Kinesis hesabınızı hazırlayın.** Size gönderdiğimiz davet bağlantısını açın, kafenin kendi e-postasıyla kaydolun ya da oturum açın. Davetiniz yoksa **support@kinesis.network** adresine yazın. Bilgisayarlarınızı ve kazancınızı bu sitede, [portal.kinesis.network](https://portal.kinesis.network) adresinde görürsünüz. Menüde **Sağla**'ya (İngilizcesi **Provide**) tıklayın, şartları okuyun, kutuyu işaretleyin ve **Kabul et ve sağlamaya başla**'ya tıklayın.
2. **Kafe yazılımınızı ayarlayın.** [Aşağıdaki listeden](#desteklenen-kafe-yazılımları) kendi yazılımınızın sayfasını izleyin. CafePlus'ta kasa bilgisayarına iki satır eklersiniz; böylece CafePlus, müşteri oturduğunda ve kalktığında Spark'a haber verir. PanCafe ve EveryCafe'de eklenecek bir şey yoktur.
3. **Spark'ı sunucuya kurun.** Sunucuda **https://portal.kinesis.network/spark-latest-installer** adresini açın; en yeni kurulum dosyası iner. Dosyayı çalıştırın, lisansı kabul edin, **Install**'a (kur) tıklayın ve Windows onay isteyince evet deyin. "Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi**'ye tıklayın, yayımcının Kinesis Network Inc. olduğunu kontrol edin ve **Yine de çalıştır**'a tıklayın.
   Görmeniz gereken: Spark kendiliğinden açılır ve **Spark'ı nereye kuruyorsunuz?** diye sorar. (Açılmazsa kurulum penceresinde **Launch**'a (başlat) tıklayın.)
4. **Kafe sunucusu'nu seçin ve hesabınızı bağlayın.** Büyük seçenek olan **Kafe sunucusu**'nda **Devam**'a tıklayın. Büyük seçenek başka biriyse önce **Kafe sunucusu**'na tıklayın. Spark bir QR kodu gösterir: telefonunuzla okutun. Telefonunuz yanınızda değilse ekrandaki adrese tıklayın: sayfa sunucuda, kod yazılmış olarak açılır. Oturum açın, sayfadaki kodla Spark'taki kodun aynı olduğunu kontrol edin ve **Bağlan**'a tıklayın.
   Görmeniz gereken: Spark kendiliğinden sonraki ekrana geçer.
   <details><summary>Hesabın sahibi yanınızda değil mi?</summary>

   Adresin yanındaki kopyalama düğmesine (**Bağlantıyı kopyala**) tıklayıp bağlantıyı ona gönderin. Nerede olursa olsun onaylayabilir. Bu arada Spark'ı kapatabilirsiniz; yeniden açtığınızda bu adımdan devam eder.

   Size yardım eden birinin hesabını değil, kafenin **kendi** hesabını bağlayın: her bilgisayar burada bağladığınız hesaba katılır ve kazanç o hesaba gider.
   </details>
   <details><summary>Bu şekilde bağlanamıyor musunuz?</summary>

   Bunun yerine token kullanın. Herhangi bir bilgisayarda Kinesis hesabınıza girin ve **Sağla** > **Filo** > **Makine ekle** > **Windows** yolunu izleyin. **Zaten kurulu mu? Hazırlama token'ı alın** yazan küçük bağlantıya, sonra **Diskless mekân için token**'a, sonra **Devam**'a, sonra **Mekân token'ı oluştur**'a tıklayın ve token'ı kopyalayın. (Site İngilizceyse aynı yol: **Provide** > **Fleet** > **Add machines** > **Windows** > **Already installed? Get a provision token** > **Token for a diskless venue** > **Continue** > **Create venue token**.) Spark'ta **Bunun yerine token kullan**'a tıklayın, token'ı yapıştırın, onay kutusunu işaretleyin ve **Bu token'la devam et**'e tıklayın. Yeni bilgisayarlar bu token'la bir yıl boyunca katılabilir.

   İmajı hâlâ kullanılan bir kodun yanındaki **İptal et**'e (İngilizcesi **Revoke**) asla basmayın: henüz katılmamış bilgisayarlar artık katılamaz.
   </details>
5. **Oyun diskini seçin.** Spark **Kafe bilgisayarlarınız oyunları hangi diskten açıyor?** diye sorar. O diski seçip **Devam**'a tıklayın. Diski aklınızda tutun; kafe bilgisayarında da aynısını seçeceksiniz. Windows yeniden onay isterse evet deyin. Sonra bütün satırlara tik gelene kadar bekleyin. İlk indirme büyük olduğu için biraz sürebilir. Pencereyi kapatsanız da işlem kendiliğinden devam eder.
   Görmeniz gereken: **Her şey kuruldu. Bu pencereyi kapatabilirsiniz.**

### Tek bir bilgisayarda

6. **Spark Setup'ı süper modda çalıştırın.** Bir kafe bilgisayarını süper modda açın. Oyun diskine girip **Kinesis\Spark Setup** dosyasını çalıştırın. (Dosyayı göremiyorsanız 3. adımdaki indirme adresini kullanın.) Spark'ta **Süper moddaki kafe bilgisayarı** seçeneğinde **Devam**'a tıklayın. Bu bölüm birkaç dakika sürebilir. Spark **Windows'un yeniden başlatılması gerekiyor** derse **Şimdi yeniden başlat**'a tıklayın ve bilgisayarı yine süper modda açın: Spark kendiliğinden açılır ve kaldığı yerden devam eder.
   Ardından Spark diskleri gösterir. Sunucuda seçtiğiniz disk en üstte, seçili gelir: **Devam**'a tıklayın. Burada hesap bağlamazsınız; bağlantı sunucudan gelir.
7. **İmajı kaydedin.** Spark **İmajı henüz kaydetmeyin** derken kaydetmeyin. Yeşil **İmajı kaydedin** kutusu çıkınca yazanı yapın: **Bu bilgisayarı kapat**'a tıklayın, imajı disksiz sisteminizde kaydedin ve süper modu kapatın. Bilgisayarlarınızın iyi çalıştığını görene kadar önceki imajı saklayın.
8. **Bir bilgisayarı açıp kontrol edin.** Bir kafe bilgisayarını her zamanki gibi açın. Birkaç dakika içinde Kinesis hesabınızda **Sağla** > **Filo** altında, **Spark durumu** sekmesinde görünür. Kasadan o bilgisayarda müşteri oturumu açın: Spark yaklaşık 20 saniyede durur. Yeniden kilitleyin: Spark yaklaşık bir dakikada işe döner. Hepsi doğruysa diğer bilgisayarları da yeniden başlatın.

Bu kadar. Oyun diskindeki kurulum dosyası, işi bitince kendiliğinden silinir.

## Spark'ı zaten kullanan kafeler

**Eski Spark'ı asla önce kaldırmayın.** Yeni kurulum dosyasını eskisinin üzerine çalıştırın. Böylece bilgisayarlarınız hesabınızdaki yerini korur.

1. Sunucuda 3, 4 ve 5. adımları yapın. Bilgisayarlarınızın şu an bağlı olduğu **aynı hesabı** bağlayın.
2. Süper moddaki tek bir bilgisayarda 6, 7 ve 8. adımları yapın. Spark bu imajda zaten bulunduğunu ve her bilgisayarın kendi node'unu (hesabınızdaki yerini) koruyacağını söyler. **Devam**'a tıklayın. Spark, önceki sürümlerin imajda bıraktığı eski dosyaları da temizler.

CafePlus kullanıyorsanız kasa bilgisayarındaki iki satır olduğu gibi kalır.

## Kendi Windows'u olan bilgisayar

Sunucudan açılmayan bir bilgisayarda [aynı kurulum dosyasını](https://portal.kinesis.network/spark-latest-installer) o bilgisayarda çalıştırın. **Normal bilgisayar**'ı seçin, **Devam**'a tıklayın ve ekranları izleyin. Hesabınızı yine telefonunuzla bağlarsınız. Böyle birden fazla bilgisayarınız varsa bunu her birinde yapın.

## Desteklenen kafe yazılımları

<!-- Bakımcılar için: yeni bir kafe yazılımı eklemek için buraya bir satır ekleyin (aynı satırı README.md'ye de),
     ve hooks/cafeplus.md örneğindeki gibi hooks/<yazılım>.md ile hooks/<yazılım>.tr.md yazın.
     Bu README'de başka bir şeyin değişmesi gerekmez. -->

| Kafe yazılımı | Kurulum sayfası |
|---|---|
| AKINSOFT CafePlus | [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/cafeplus.tr.md) · [English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/cafeplus.md) |
| PanCafe Pro | [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/pancafe.tr.md) · [English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/pancafe.md) |
| EveryCafe | Yapılacak bir şey yok |

Başka bir kafe yazılımı mı kullanıyorsunuz? Spark o zaman müşteri oturumlarını kendisi göremez. Yazılımınız oturum açılınca ve bilgisayar kilitlenince bir komut çalıştırabiliyorsa Spark'ın son ekranda gösterdiği satırları ekleyin. **Bu satırlar olmadan Spark, müşteriler bilgisayarları kullanırken de çalışır.** **support@kinesis.network** adresine yazın, yardımcı olalım.

## Günlük işleyiş

* **Spark güncellemeleri sunucudan gelir.** Sunucu her yeni sürümü indirir, önce kendisi dener ve oyun diskine koyar. Bilgisayarlarınız yeni sürümü bir sonraki yeniden başlatmada alır. İmajı düzenlemeniz gerekmez. Sunucuyu açık ve internete bağlı tutun.
* **Linux bölümü de oyun diskinden gelir.** Spark işini kendine ait küçük bir Linux sisteminde yapar. Bilgisayarlarınız bunu artık oyun diskinden başlatır; böylece onun güncellemeleri de sunucudan gelir ve bunlar için imajı yeniden kaydetmezsiniz. Bir bilgisayar oyun diskini kullanamazsa Spark nedenini söyler ve disk kullanılabilir olunca kendiliğinden başlar.
* **Sunucunun durumunu görmek için** sunucuda Spark'ı açın. **Her şey güncel** ya da neyin eksik olduğu yazar; sürümü, diski ve hesabı da gösterir. **Diski değiştir** ve **Hesabı değiştir** de oradadır.
* **İkinci bir Windows imajınız mı var?** O imajla 6, 7 ve 8. adımları yapın. 6. adımda dosya yerine indirme bağlantısını kullanın (sunucudaki Spark'ta ve 3. adımda): ilk imaj tamamlanınca Spark dosyayı oyun diskinden kaldırır.
* **Süper modda yaptığınız oyun ve Windows güncellemeleri** için Spark'ta bir şey yapmanız gerekmez. Siz imajı düzenlerken Spark çalışmaz ve hesabınıza bilgisayar eklemez.
* **İmaja yeni bir NVIDIA sürücüsü kurduysanız**, kaydetmeden önce Windows+R'ye basın, aşağıdaki satırı yapıştırıp Enter'a basın, **Devam**'a tıklayın ve **İmajı kaydedin** yazısını bekleyin. Spark disksiz sisteminizi tanımadığını söylediyse bunu her kaydetmeden önce yapın.

  ```
  cmd /v /c "cd /d C:\Program Files&path Kinesis Spark;Dynamo;!PATH!&start Dynamo.Spark.Ui.exe --open"
  ```
* **Spark'ı kafe yazılımınızın yasaklı programlar ya da "sonlandırılacak programlar" listesine asla eklemeyin**: kafe yazılımı her bilgisayarda Spark'ı durdurur.

## Bir sorun çıkarsa

<details><summary>Spark "Süper mod kapalı" diyor</summary>

Bu durumda yaptıklarınız imaja kaydedilmez. Bilgisayarı süper modda açın, sonra Spark Setup'ı yeniden çalıştırın.
</details>

<details><summary>Kafe bilgisayarı sunucuda seçtiğiniz diski göstermiyor</summary>

Oyun diskinin süper modda bağlı olduğunu kontrol edin, sonra **Yeniden bak**'a tıklayın. Sunucudakinden farklı bir disk seçerseniz Spark bilgisayarlarınızda başlamaz.
</details>

<details><summary>Kafe bilgisayarını sunucudan önce kurdunuz</summary>

İmajda daha önce Spark yoktuysa sorun değil. Spark bu durumda hesabınızı o bilgisayarda bağlamanızı ister; 4. adımdaki gibi yapın. Spark söylediğinde imajı kaydedin. Sonra sunucuyu aynı hesapla ve aynı diskle kurun, bilgisayarları yeniden başlatın. İmajda zaten Spark vardıysa önce sunucuyu kurun, sonra 6, 7 ve 8. adımları yapın.
</details>

<details><summary>Bir bilgisayar hesabınızda görünmüyor</summary>

O bilgisayarda Başlat'a `cmd` yazın, **Komut İstemi**'ne sağ tıklayın ve **Yönetici olarak çalıştır**'ı seçin. Şu üç satırı çalıştırın:

```
cd /d "C:\Program Files" & path Kinesis Spark;Dynamo;%PATH%
Dynamo.Spark.WinService.exe status
Dynamo.Spark.WinService.exe venue doctor
```

Çıkan yazıları ve bilgisayarın adını **support@kinesis.network** adresine gönderin.
</details>

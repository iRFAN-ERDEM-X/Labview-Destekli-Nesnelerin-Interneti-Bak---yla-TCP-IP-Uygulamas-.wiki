# Raspberry Pi Yapılandırması ve LINX Kütüphanesinin Yüklenmesi
TCP/IP uygulaması raspberry pi bilgisayarı ile normal PC arasında gerçekleştirilmiştir. 
Labview yüklü PC mizden yani istemci olarak nitelendirdiğimiz taraftan sunucu tarafına bağlanmamız için ilk olarak RASPBERRY PI cihazımızın bağlı olduğu IP adresini öğrenmemiz lazım. Bunun için raspberry pi cihazımızı harici bir monitöre bağlıyoruz ve ortamda bulunan WIFI ağı üzerinden internete bağlantısını gerçekleştiriyoruz. Bağladıktan sonra bağlı olduğumuz IP adresini wifi simgesinin üzerine gelerek öğreniyoruz. 

Daha sonra referanslardan raspberry pi configuration sayfasına girerek interface kısmına gelip buradan SSH ve VNC yi aktif ediyoruz. Bunun sebebi raspberry pi cihazı ihe güvenli bir ağ bağlantısı sağlayıp kendi PC mizden raspberry pi cihazımızın kullanıcı arayüzüne ulaşıp cihazın uzaktan kontrolünü sağlamak. Daha sonra Labview in LINX kütüphanesini ekleme işlemini aşağıda yer alan görsellerde olduğu gibi gerçekleştiriyoruz.

# Labview Sunucu ve İstemci Tarafı Kodların Yazılması
* Labview uygulamasını açıyoruz. Ardından yeni boş bir proje oluşturuyoruz.
* Daha sonra açılan pencerede projemizin adını yazıp kaydediyoruz.
* Kaydedilen projemizin isminin üzerine gelerek sağ tıklayıp yeni bir cihaz ekle 	seçeneklerini seçip otomatik olarak görüntülenecek olan 
  internete 
  bağlı raspberry pi 	cihazımızı seçip projemize ekliyoruz.
* Projemize eklenen cihazımızın üzerine gelip sağ tıklayarak connect bağlantısına 	tıklayarak bilgisayarımız ile yerel ağ aracılığıyla 
  raspberry pi cihazımıza bağlanıyoruz.
* Daha sonra cihazımızın üzerine gelip sağ tıklayarak raspberry pi cihazımızda 	çalışacak kodumuz için yeni bir VI açıyoruz. 
* Raspberry pi kod tarafında front panel olmayacağı için sadece block diagramı 	bulunacak.
* Block diagramında ekrana sağ tıklayarak Data Communication sayfasından 	Protocols ve son olarak TCP kütüphanesinin bulunduğu palete giriş 
  yapıyoruz.
* Raspberry pi bağlantı dinleyici olarak çalışacağı için TCP Listen fonksiyonunu seçiyoruz. Bağlantı dinlenildiği anda bağlantı kurulacak
* Eklenen fonksiyonda portu 25 olarak belirliyoruz ve bu sayede IP adresimizde 25. Porta bağlanan her IP cihazı bizimle iletişim kurabilir.
* Daha sonra TCP komutlarını okuyacağımız TCP Read fonksiyonunu seçiyoruz ve en son connectionu kapama fonksiyonunu seçiyoruz.
* Daha sonra while döngüsü açarak bağlantı sağlandıktan sonra sürekli olarak dinleme yapacağız ve gelen verileri okuma işlemini gerçekleştireceğiz.
* Daha sonra sistemde hatanın olup olmama durumlarını belirleyip bu hata durumuna göre işlemler yaptırmak amacıyla Case Structer oluşturuyoruz.
* Daha sonra döngümüz için Time fonksiyonu seçip döngünün bir milisaniyede bir 	tekrarlanmasını sağlayarak CPU’nun gereksiz yorulmamasını sağlıyoruz.
* Şimdilik TCP ile işimiz bitti ve LINX kütüphanesiyle veri aktarımına geçebiliriz.
* Bu işlem için ekrana sağ tıklayarak MakerHub sayfasından LINX kütüphanesini seçiyoruz.
* Veri aktarımını açıp kapatacak Open ve Close fonksiyonlarını seçiyoruz. Veriyi alıp yazacak olan Write fonksiyonunu seçiyoruz.
* Daha sonra TCP Open tarafından gelen stringi numbera çevirmek için Decimal String to Number fonksiyonunu seçerek sisteme ekliyoruz. Sonra sayıyı 
  arraya dönüştüreceğimiz Num to Array fonksiyonunu seçerek Digital Write fonksiyonuna 	bağlantımızı yapıyoruz.
* Num array oluşturarak ledlerimizin bağlı olduğu kanalları yani pin numaralarını belirleyerek Digital Write fonksiyonuna bağlantımızı yapıyoruz.
* Raspberry pi kodumuzu kaydederek sunucu tarafındaki işlemi tamamlıyoruz.
* Daha sonra istemci tarafındaki kodumuzu oluşturmak için my computer sekmesine sağ tıklayıp yeni bir VI oluşturuyoruz.
* Hemen Hemen bir önceki sunucu tarafındaki aynı mantık ile kodumuzu yazacağız.
* İlk olarak Front Panelde ekrana sağ tıklayarak Boolean sayfasından butonlarımızı seçiyoruz.
* Block Diagramı sayfasında TCP Open Connection fonksiyonu kullanarak bir 	dinleyiciye bağlanacağız. Bu fonksiyon adres ve uzak bağlantı noktası 
  veya hizmet 	adıyla bir TCP ağ bağlantısı açar.
* Daha sonra TCP Write fonksiyonunu seçerek verileri TCP ağ bağlantısına yazma 	işlemini gerçekleştiriyoruz. Son olarak TCP Close fonksiyonunu seçerek 
  bağlantımızı 	kapatıyoruz.
* TCP Open Connection fonksiyonunda bağlanmak istediğimiz sunucunun yani raspberry pi cihazımızın IP adresini giriyoruz.
* Daha sonra bağlanmak istediğimiz port numarasını giriyoruz.
* While döngüsü ile gerekli bağlantılarımız gerçekleştiriyoruz.
* Oluşturmuş olduğumuz butonları while döngüsü içine alarak düzenliyoruz.
* Time fonksiyonu seçerek döngümüzün 20 milisaniyede bir çalışmasını sağlıyoruz.
* Sistemi durdurmak için stop butonu yerleştiriyoruz döngümüzün içerisine.
* Oluşturduğumuz üç butonu Build Array ile bir boyutlu dizi haline çeviriyoruz.
* Daha sonra bu diziyi Array to Num fonksiyonu ile sayıya dönüştürüyoruz. Bu sayede birinci ledi yakan butona basılırsa yani Red ledi yanarsa bir 
  gelir. Tüm ledlerin yanma durumuna göre 1 ile 7 arasında 3 bitlik bir değer gelir.
* Daha sonra elde edilen sayıyı stringe çevirip yollamak için Number to Decimal String fonksiyonunu seçiyoruz.
* Böylece istemci tarafındaki kodumuz tamamlanmış oldu.
* Artık sistemimizi çalıştırabiliriz.
# Yapılan Tüm İşlemlere Ait Görseller Aşağıda Verilmiştir
  Projeye ait görseller en kısa sürede yüklenecektir...
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/1624206792247.jpg)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/1624206792253.jpg)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/1624206792260.jpg)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/1624206792265.jpg)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/1624206792271.jpg)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_1.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_10.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_11.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_12.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_13.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_14.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_15.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_16.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_17.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_18.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_19.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_2.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_21.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_3.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_4.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_5.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_6.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_7.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_8.png)
![](https://github.com/iRFAN-ERDEM-X/Labview-Destekli-Nesnelerin-Interneti-Bak---yla-TCP-IP-Uygulamas-/blob/main/Ekran%20Fotolar%C4%B1/Screenshot_9.png)

## Web Mantığı Nedir Nasıl Çalışır  Yaşam Döngüsü (Life Cycle)
Web sitelerine ilk olarak girdiğinizde beyaz bir sayfa beklersiniz ve o beyaz sayfadan sonra yavaş yavaş tasarımlar gelemeye başlar bu ne peki bu ne oluyor ?

İlk Olarak Siteye Bir <b>Request</b> (İstek) Atıyorsunuz Sonrasında Sunucu (IIS) Size <b>Responce</b> (Yanıt) Veriyor Tasarımlar Gelmeye Başlıyor Ve Site Kullanılabilir Bir Hale Geliyor

![](https://i.ibb.co/KLkdLFQ/lifecycle.gif)


## PostBack Nedir ?
İstemci bir talepte bulunduğunda sayfa sunucuya postalanır ve belirtilen işlemler sunucuda yapıldıktan sonra sayfa tekrar kendisine yönlendirilirse bu işleme <b>PostBack</b>  adı verilir.



## Asp.Net Nedir ?
Öncelikle ASP ’nin açılımı Active Server Page olarak isimlendirilir. Açılımından da anlaşılacağı üzere, server taraflı bir web geliştirme teknolojisidir. Microsoft tarafından geliştirilmektedir. ASP.Net ile sadece Html tabanlı statik sayfalar değil, dinamik web sayfaları da oluşturabiliriz. 

## Asp.Net Hangi Platformlarda Çalışır ?
Asp.Net Web Platformunda Çalışmaktadır. Aynı zamanda WebApi gibi yöntemi ile mobil cihazlara api yazılıp o platformda da json dosyaları **Parse** edilerek kullanılabilir. 

## Asp.Net Hangi Geliştirme Platformunda Geliştirilir.
<b>Visual Studio </b> 2010 ve üstü - Son Sürüm Olan 2017 Tavsiye Edilir.

Sürüm Olarak <b>Visual Studio </b>'nun Sürümü Bulunmaktadır <b>Community,Professional</b> ve <b>Enterprise</b>

Community Ücretsiz olduğundan bunu kullanmanızı tavsiye ederim <b>Professional</b> ile çoğu işi yapmaktadır. Bir tek <b>CodeLens</b> özelliğini desteklememektedir.

## Asp.Net  Bir Programlama Dilimidir Hangi Diller İle Çalışır ?
Asp.net bir teknolojidir bir programlama dili değildir ve <b>C#</b> veya <b>Vb.Net</b> ile (<b>Backend</b>'i) yazılır. <b>Html Css Js</b> ile (<b>Tasarım</b>kısmı )desteklenir.
 
## Asp.Net.Mvc Nedir ?
MVC, uygulama geliştirmede (özellikle web uygulaması geliştirmede) önemli yere sahip mimari desenlerden biridir. Günümüzde MVC denince akla Microsoft’un geliştirdiği ASP.NET MVC Framework gelmektedir, oysa 1979 yılından beri (Microsoft 1975 yılında kurulmuştur) yazılım dünyasında yer almaktadır.

## Asp.Net'i Ne Ayaklandırır
Asp.Net 'i  IIS (Internet Information Services) ile ayaklandırıp debug ederiz ve IIS destekli hostinglerde canlıya alırız.


## Nedir Bu Mvc ?

<b>Model:</b> Veritabanına erişim, sınıflar(class),veritabanı ilişkileri gibi data ile ilgili işlemlerin yanısıra,<b> EntityFramework</b>, Linq tol Sql, NHibernate, Ado.Net gibi frameworkleri içerisinde bulunduran katmandır.  Kısacası data(veri) işlemleri bu katmanda gerçekleşir.

<b>View:</b> istemcinin gördüğü arayüzü içeren katmandır, genellikle Model katmanındaki verinin kullanılması ile oluşturulur. View katmanının Model ve Controller katmanlarından ayrılması ile arayüz değişikliklerinin uygulamanın diğer katmanlarını değiştirmeye gerek kalmadan yapılabilmesi sağlanmıştır. <b>Html Js Ve Css</b> ile güzel görüntüler ortaya çıkarılır

<b>Controller:</b> istemciden gelen isteği işlemek, Model ve View katmanları arasında köprü olmak gibi görevleri yerine getirir. Controller içerisinde bir veya daha fazla Action olabilir, genellikle her Action bir web sayfası üretmek için kullanılır.


![](https://i.ibb.co/7RN437R/MVCLife-Cycle.png)


MVC uzun yıllardır bir çok framework’te ve programlama dilinde kullanılmış (Java, PHP, vb.) ve olgunlaşmış bir desendir. ASP.NET MVC sayesinde .Net framework dilleri ile MVC pattern kullanılarak hızlı çalışan, test edilebilir, tekrar kullanılabilir parçaları olabilen web uygulamaları geliştirilebilmesi sağlanmıştır.

 

## Asp.Net.Mvc Projesi Nasıl Oluşturulur ?

![](https://i.ibb.co/3YrYyDx/1.jpg)

File => New Project'e bastıktan sonra  <b>Visual C# </b> Kısmından   <b>Asp.Net Web Application (.NetFramework) </b> 'ı seçiyoruz
Name kısmına ise belirlediğmiz proje adını Giriyoruz 

Solition kısmına genel bir isimlendirme veriyoruz. Ve daha sonra  <b>OK</b>'a basıyoruz.


![](https://i.ibb.co/28NgB2R/2.jpg)

Önümüze böyle bir pencere geliyor. Buradan  üstteki kutucuklardan <b>Empty</b> seçeneğini seçip
<b>Add folders And core references for: </b> kısmından ise <b>MVC</b> tikini işaretliyoruz.

![](https://i.ibb.co/fDqxb3B/3.jpg)

Gördüğünüz gibi projemizi oluşturmuş olduk.

![](https://i.ibb.co/S5KZb4w/4.jpg)

Gördüğünüz Gibi <b>Model View Controller</b>  klasörü açıldı.

Yukarıda yazdığım gibi ilk başta <b>Page</b>  oluşturmak için öncelikle bir <b>Controller</b>  oluşturmamız gerekiyor.
Bizim <b>Controller </b> klasörümüz gördüğünüz gibi boş controllere sağ tıklayarak 

![](https://i.ibb.co/QK4FsJs/1.jpg)

Controller Oluşturma: <b>Controller</b> Klasörü => <b>Sağ Tık</b>  => <b>Add</b>  => <b>Controller</b>

![](https://i.ibb.co/L0YT9ps/2.jpg)

<b>Mvc5 Controller-Empty</b>'i Seçip <b>Add</b>'a basıyoruz.

![](https://i.ibb.co/rfYNgw8/3.jpg)

DefaultController Olarak bir text alanı geldi bu sondaki  <b>Controller</b> ismi hep olmalı genelde default olarak Hep 
<b>HomeController</b> Olarak tanımlanır Home tanımlamazsanız ilk açılış sayfasında sıkıntı yaşarsınız birazdan o konuya değineceğim.

![](https://i.ibb.co/18HBVk1/4.jpg)

<b>Home</b> Controllerimizi Eklemiş Olduk

![](https://i.ibb.co/7gQz3cR/5.jpg)

Gördüğünüz gibi içerisinde <b>Index Action</b>'u var ve <b>Constructor</b>  <b>View</b> döndürüyor.
Şimdi <b>Index Action</b>'u  geldi ama bir <b>View</b>'ı yok yani şuanda projeyi derler isek hiç bir şey açılmayacak ve çalışmayacak o yüzden bir adet <b>View</b> boluşturmamız gerekiyor.

 ![](https://i.ibb.co/Bn3K0pS/6.jpg)
Action'ın başlangıcına sağ tıklayarak <b>Add View</b>'a tıklıyoruz 


![](https://i.ibb.co/jkYtNZV/7.jpg)
Daha sonrasında açılan ekranda ViewName kısmı <b>Action</b>'un ismini alıyor. Kesinlikle ellemiyoruz!!!

Template kısmınıda Ellemiyoruz.

Sonrasında <b>Use a Layout Page</b> kısmı otomatik tıklı geliyor onuda ellemiyoruz şuanda.

Şuanlık bizim <b>Action</b>'a sağ tıklayıp <b>Add View</b>'a tıklayıp <b>Add</b>'a tıklamamız yeterlidir.



![](https://i.ibb.co/1fYfzcH/8.jpg)

Gördüğünüz gibi html sayfa açıldı <b>View</b>'a gelmiş olduk ve burada C# kodu yazabiliriz şuanda şuanda bir derleyip sayfamızı görelim.

![](https://i.ibb.co/YttpDTv/9.jpg)

Üst kısımda <b>IIS Express </b> 'e tıklayıp bekliyoruz.

![](https://i.ibb.co/M9b3XJB/10.jpg)

Gördüğünüz gibi açıldı ve hazır bir <b>template</b> var bunu  projeyi oluştururken default olarak veriyor.

Üst kısımdaki <b>Url</b>'e bakarsanız <b>Home/Index</b> 

</b>Home Controllerin</b> <b>Index View</b>'ı gördüğünüz gibi



### Şimdi View içerisinde C# kodu ile şuanki saati görelim

![](https://i.ibb.co/TgnFyr2/11.jpg)

<b>@</b> ile başlayıp  <b>C# kodu</b> yazabiliriz

![](https://i.ibb.co/85NX5R9/12.jpg)

<b>{}</b>(Scop)açıp arasına <b>C#</b> kodunu yazıyoruz ve <b>html</b> arasına <b>@</b> koyup <b>degişkeni</b> adıyla çağırıyoruz gördüğünüz gibi çok basit ve kullanışlı.


### Şimdi Neden İlk açtığımız Controllerımız Adı Home Ben başka Bir İsim  İstiyorum Diyorsanız.

![](https://i.ibb.co/5Y093jn/13.jpg)

<b>App_Start</b> Klasörüne Geliyoruz. içerisine girerek çift tık ile <b>RouteConfig</b>'i açıyoruz.

![](https://i.ibb.co/zFNxFBc/14.jpg)

İşaretlediğim kısma <b>Controller</b>: çift tırnaklı kısma "Controller Adı" <b>Action</b>: çift  tırnaklı kısma "Action Adı" yazarsanız açılış sayfanız o belirlediğiniz sayfa olur. 

## Yazının Projesi 

[MvcGiris](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcGiris)

## Kaynakça:

https://webmaster.kitchen/nedir-bu-asp-net/

https://webmaster.kitchen/mvc-mimarisi-asp-net-mvc-nedir/

http://asp.sitesi.web.tr/asp-nedir.html

http://www.borakasmer.com/asp-net-mvc-nedir-ne-ise-yarar/

https://www.kodlamamerkezi.com/asp-net/asp-nette-postback-ispostback-ve-autopostback-kavramlari/
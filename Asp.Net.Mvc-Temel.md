## Web Mantığı Nedir Nasıl Çalışır  Yaşam Döngüsü (Life Cycle)
Web sitelerine ilk olarak girdiğinizde beyaz bir sayfa beklersiniz ve o beyaz sayfadan sonra yavaş yavaş tasarımlar gelemeye başlar bu ne peki bu ne oluyor ?

İlk Olarak Siteye Bir <b>Request</b> (İstek) Atıyorsunuz Sonrasında Sunucu (IIS) Size <b>Responce</b> (Yanıt) Veriyor Tasarımlar Gelmeye Başlıyor Ve Site Kullanılabilir Bir Hale Geliyor

![](https://i.ibb.co/KLkdLFQ/lifecycle.gif)


## PostBack Nedir ?
İstemci bir talepte bulunduğunda sayfa sunucuya postalanır ve belirtilen işlemler sunucuda yapıldıktan sonra sayfa tekrar kendisine yönlendirilirse bu işleme <b>PostBack</b>  adı verilir.



## Asp.Net Nedir ?
Öncelikle ASP ’nin açılımı Active Server Page olarak isimlendirilir. Açılımından da anlaşılacağı üzere, server taraflı bir web geliştirme teknolojisidir. Microsoft tarafından geliştirilmektedir. ASP.Net ile sadece Html tabanlı statik sayfalar değil, dinamik web sayfaları da oluşturabiliriz. 

## Asp.Net Hangi Platformlarda Çalışır ?
Asp.Net Web Platformunda Çalışmaktadır. 

## Asp.Net Hangi Geliştirme Platformunda Geliştirilir.
<b>Visual Studio </b> 2010 ve üstü - Son Sürüm Olan 2017 Tavsiye Edilir.

Sürüm Olarak <b>Visual Studio </b>'nun Sürümü Bulunmaktadır <b>Community,Professional</b> ve <b>Enterprise</b>

Community Ücretsiz olduğundan bunu kullanmanızı tavsiye ederim <b>Professional</b> ile çoğu işi yapmaktadır. Bir tek </>CodeLens</b> özelliğini desteklememektedir.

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

Gördüğünüz Gibi Model View Controller klasörü açıldı.

Kaynakça:

https://webmaster.kitchen/nedir-bu-asp-net/
https://webmaster.kitchen/mvc-mimarisi-asp-net-mvc-nedir/
http://asp.sitesi.web.tr/asp-nedir.html
http://www.borakasmer.com/asp-net-mvc-nedir-ne-ise-yarar/
https://www.kodlamamerkezi.com/asp-net/asp-nette-postback-ispostback-ve-autopostback-kavramlari/
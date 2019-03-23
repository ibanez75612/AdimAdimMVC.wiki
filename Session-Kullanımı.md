## Session Nedir ?

<b>Session</b> genel olarak küçük çaplı verileri tutmak için kullanılır.

<b>Session</b> server tarafında tutulan <b>Object</b> verilerin belirlenen süre kadar tutulup sonra dispoze(dışarı atma) yolu ile kullanılmasıdır. <b>Session</b> böyle karmaşık bir tabir gibi durabilir ama olayın içine girdikçe hiçte karmaşık gelmiyor. Genel olarak default 40 dakika sonra silinir.



## Session Nerelerde Kullanılır ?

 
Örnek verirsek bir siteye login (beni kaydet'i seçmediğinizi varsayıyorum) oldunuz ve orada vakit geçirdiniz sonra yemek yapmaya gittiniz veya işiniz çıktı tekrar geldiğinizde siteden logininiz düştüğünü göreceksiniz. sebebi default olarak bir sunucunun <b>Session</b> tutma süresi 40 dakikadır bazı siteler bunu 20 dakika gibi rakamlara düşürür çok fazla user var ise eğer sunucunun kaynakları aşırı kullanıma gireceği için yüklenme yapmaması önlem olarak <b>Session</b> süresini düşürürler.

<b>Session</b> Accessibledır örneğin <b>Viewbag</b> gibi sadece olduğu <b>Controller </b> ve <b>Action </b> içinde değil tüm <b>Controller</b> ve <b> Actionlarda </b> çağırılabilir.

Ayrıca Session Viewlarda @ ile çağırılı kullanılabilir.



## Session'a Nasıl Veri Aktarılır ?

Session Objectir her türlü veriyi içerisine alır 

Session aynı <b>Viewbag</b> gibi dinamiktir.  ancak <b>Viewbag</b> sadece olduğu <b>Action</b>'da çalışır.

<b> Session Tüm Controller Ve  Actionlarda Çalışır. </b>

Örnek Syntax:

` Session.Add("Sessionİsmi",degiskenAdı);`  ///Ekleme İşlemi

` Session.Remove("Sessionİsmi");` //silme işlemi 

`Session.Abandon();` tüm site içerisinde kullandığız <b>Sessionları</b> siler


## Örnek 1) 1 Adet Session Oluşturun Session'a O Anki Tarihi Ve Saati Atın Daha Sonra View da gösterin

![](https://i.ibb.co/pLW88cf/1.png)

Burada gördüğünüz parametre olarak  gibi ilk başta isim verdim ikinci kısımda ise  <b>Object degişken </b> istiyor. Tüm değişkenler object olduğundan her şeyi içerisine atabilirsiniz. 

Parametrelerini gösterdim <b>string</b> bir isim istiyor ve  <b>object bir value</b> istiyor

![](https://i.ibb.co/m0VP3zj/2.png)

<b>View da</b<  `@Session["Sessionİsmi"]` şeklinde çağırabilirsiniz
 
 
## Örnek 2) Bir Login Senaryosu Yapınız Ve Login Olan Kullanıcıyı Index Sayfasında Hoşgeldin Şeklinde Çağırınız.


Öncelikle Bir Adet Database Oluşturuyoruz

`Create Database SessionOrnek` Adlı Database oluşturdum.

`Use SessionOrnek`  Database'ini kullan demek istedim.

`Create table AppUser(AppUserId int identity Primary Key,UserName nvarchar(50),Password nvarchar(50),Email nvarchar(50),IsActive bit,IsDeleted bit)`

`insert into AppUser (UserName,Password,Email) values ('ibanez75612','12345','ibanez75612@gmail.com')` bir tanede user ekleyelim birazdan lazım olacak

Daha Sonra Model Oluşturuyoruz EntityFramework ile 

![](https://i.ibb.co/vLm2x11/3.png)

Gördüğünüz gibi tablomuzun model da görünümü


![](https://i.ibb.co/GJxFczT/4.png)

Html tasarımı yapmak için <b>View</b> döndüren <b>action'umu </b> açtım. 

Şimdi basit bir Html form yapacağım

![](https://i.ibb.co/9nnynKz/5.png)

Bootstrap ile güzel bir html tasarım oluşturduk ancak buton click yapınca çalışmayacak <b> Post Actionu'nu </b> yazdıktan sonra Html'e dönüp <b<Post Edeceği Actionu Ve Controlleri ekleyeceğiz. <b>

![](https://i.ibb.co/2jJNN2Q/6.png)

Tekrar Entitynin İnstances'ını alıp bir sorgu yazdım parametreden kullanıcı adı ve şifreyi alıp tablo ile karşılaştırdım eğer sorgudan kayıt dönüyorsa onu <b>Session'a </b> attım. Eğer kullanıcı adı ve şifre eşleşemez ise hata vermesi için <b>View da</b> göstermek için <b> Viewbag'e </b> hatayı yazdım.

<b> Şimdi View'a dönüp orada da  Viewbag'i  ve post edeceğim form'u ekleyeceğim </b>

![](https://i.ibb.co/M6VPkDY/7.png)

gördüğünüz gibi  <b> Viewbag'i </b> kontrol ettim var ise ekrana yazdırdım

sonrasında <b> formu Post Actionuna bağladım </b>

### Şimdi birde Layouta Session bilgisini ekleyelim

Eğer kullanıcı giriş yapmadıysa giriş yap yaptıysa ise hoş geldin şeklinde yazsın.

![](https://i.ibb.co/zF51Kb2/8.png)

<b> View => Share => layout.cshtml  </b> Açıyoruz.


![](https://i.ibb.co/VxjR9zv/9.png)

Layoutta Application Name'den sonra gördüğünüz gibi bir  if açtım <b>Session </b> varsa eğer bu kişinin login olduğunu bildigimizden bir adet appuser nesnesi oluşturuyoruz bu appuser ne derseniz model tablomuzun adında bir class oluşturdu ve bu model olduğu için bunu alıyoruz <b>Session </b> ile <b>cast </b> ediyoruz <b>cast </b>  etmezsek sessionu önceki örnekteki gibi çağırırsak çalışmaz çünkü model'da birden fazla veri olduğu için onu decrypt edemez o yüzden Appuser'e <b>Cast </b>  ettim ve daha sonra  `<h3>@user.UserName</h3>` ile veriyi çekmiş oldum.


 ![](https://i.ibb.co/51hd1pX/session.gif)

Resimde gördüğünüz gibi bir senaryo oldu ama eğer kullanıcı giriş yapmış ise onu direk anasayfaya gönderelim bug falan çıkamasın üzerimize

![](https://i.ibb.co/MD8kRgn/10.png)

gördüğünüz gibi getactionuna if ile session var ise direk anasayfaya git diyorum yok ise sayfayı göster ki kullanıcı giriş yapsın diyorum. 

### Okuduğunuz için teşekkürler ayrıca login actionu yerine register ismi vermişim dalgınlığıma gelmiş aslında ismi login olmalıydı

## Yazının Projesi

[MvcOrnek6SessionKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek6SessionKonusu)

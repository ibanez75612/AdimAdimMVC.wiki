## QueryString Nedir Ne İşe Yarar ? 

Sayfalar arası veri taşıma yollarından en kolayı olan <b>QueryString</b> yöntemi, URL üzerindeki stringler ile verileri taşımaya yarar. İnternette gezerken bir çok sitenin url adresleri garip harf ve sembollerle dolduğu dikkatinizi çekmiştir. İşte bu karakterler sunucu tarafında adrese eklenip sayfayla birlikte hareket eden <b>QueryString</b>'dir


## QueryString Genel Neden Kullanılır ?
<b>QueryString</b>'in kullanım amacı genel olarak 1 sayfada birden fazla duruma göre veri getirmek olarak kullanılır örnek Google da arama yaparken Url'i hiç göz gezdirdiniz mi ?

<b>Search?q=QueryString</b> gördüğünüz gibi  buradan sonra google arama yerine  yazdığım textide buraya çıkardı

Google arama kısmına girdiğiniz herhangi bir aramanızda o <b>Search?q=</b> den sonraki textide yaptığınız aramaya göre değiştirecek.  Genel olarak <b>Action</b> Parametre olarak burada <b>Google</b>'da q almış yani Parametre olarak <b>q </b> adında bir string değişken tanımlamışlar

![](https://i.ibb.co/qkHPRpq/1.jpg)

## Peki bu soru işareti nedir ?

Soru işareti Parametre olarak tanımladığınız bir değişkenin kullanımında kullanılır.
ilk olarak Domain Adı daha sonrasında   <b>Controller ve  Action</b> Adı ve sonrasında <b>Action</b>'da  Parametre olarak verdiğiniz değişkenin Adı örneğin Google'un yaptığı Google Search <b>Action</b>ununa q adında bir Parametre vermiş

![](https://i.ibb.co/W2L4vY3/2.jpg)

gördüğünüz gibi Google'ın kullandığı Action aslında kod olarak böyle ActionResult'tan sonra ki parantezlere () Parametre diyoruz ve Google'da <b>q </b>adında bir <b>string</b> değişken kullanmış.

## Örnek 

### Arama adında bir Controller oluşturun ve Parametre olarak "ara" kullansın daha sonrasında eğer ara Parametresi tht sonucunun bulursa Parametre alındı başka bir şey alırsa hatalı Parametre yazdıralım.


![](https://i.ibb.co/XV6KjJJ/3.jpg)

Örnekte gördüğünüz gibi  ara Parametresi bizim oluşturduğumuz bir değişken görevi görüyor içerisinde arama yaptım tht geçiyor ise if'e girecek geçmiyor ise girmeyecek ve bir <b>Viewbag<b>'e yazdırdım.

Şimdi <b>Arama</b> isimli <b>Action</b>'uma  <b>View</b> oluşturdum.

![](https://i.ibb.co/tZMyR6L/4.jpg)

<b>View</b>'da <b>ViewBag<b>'i <b>Scope(@)</b> ile çağırdım. Ve <b>Html</b> olarak <b>H1<b>'e yazdırdım.

Şimdi derleyip sonuçları görelim 

![](https://i.ibb.co/wQ6Fvkg/5.jpg)

Gördüğünüz gibi ekranda hatalı Parametere var urlde şuanda <b>QueryString </b> yok elimiz ile o url'e gidelim bakalım.

![](https://i.ibb.co/8KQrh8W/6.jpg)

İlk olarak soru işareti işe değişkenimizin ismini yazalım <b>ara?=</b> daha sonra yanına arama sonucu olarak "QueryString" Yazalım. yazdık hata verdi sebebi biz if içerisinde  "QueryString" text'i aramadığımız için hata verdi

![](https://i.ibb.co/9WwfZ0D/7.jpg)


Gördüğünüz gibi Parametre bulundu eşittir den sonra "tht" yazdığımızı anladı.


## Birden Fazla Parametre Kullanabilirmiyim ?

Birden fazla parametre kullanabilirsiniz onun kullanımı da <b> Localhost/Controlleradı/ActionAdı?değişken1&değişken2 </b> şeklinde yazılır.

### Örnek 2 Parametreden Oluşan Ve Parametre Olarak Nick Ve Yaş Alan Actionu Oluşturun  Eğer Nick Ve Yaş Parametresi Boş Değilse Onları View'a Yazdırın.

![](https://i.ibb.co/SrzkQj8/8.jpg)

Gördüğünüz gibi parametreye ilk değişkenin  yanına virgül ile ekleyerek yanına diğer parametreyi de yazmış oldum.

if ile boş değilse kontrolü yaptım eğer parametreler boş değilse Parametreden ne geliyorsa onu ekrana yazacağım. <b>View </b> oluşturdum ve <b>Viewbag</b>ile datayı <b>View</b>'a aktardım.


![](https://i.ibb.co/GnLQXLd/10.jpg)
<b>View</b>'da  if ile <b>Viewbag</b> result boş değilse yas ve nick <b>Viewbag</b>'ini sayfaya yazdırıyorum.


![](https://i.ibb.co/6FYnFRJ/9.jpg)
Gördüğünüz gibi derleyince patladı sebebi <b>İnt değişkenler </b> default olarak bir <b>değer</b> almalı almazlarsa <b>null </b> gelemeyeceği için patlarlar

![](https://i.ibb.co/FnxdQvH/11.jpg)

Gördüğünüz gibi yas değişkenine = ile değer atamış oldum ve 0 yaptım default olarak 0 olarak çalışacak

![](https://i.ibb.co/fpXmFbH/12.jpg)

Gördüğünüz gibi tekrardan parametre bulunamadı dedi if'e takılmış oldu şimdi elimizle parametreyi yazıp çalıştıralım

![](https://i.ibb.co/0rFrRBb/13.jpg)

Parametreyi elimle verdim  ve   &  ile ikinci Parametreyi de ekledim  

Kaynakça

http://www.csharpnedir.com/articles/read/?id=784&title=QueryString%20Kavram%C4%B1


## Yazının Projesi

[MvcOrnek3QueryString](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek3QueryString)



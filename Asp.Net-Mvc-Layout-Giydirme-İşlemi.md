## Layout Nedir ?

Layout projemiz boyunca kullanacağımız ekran tasarımlarının olduğu ana çerçeve kısmına denir. Temanın ana bölümleri alınarak projeye dahil edilir ve sonraki gerekli kısımlar parça parça sayfadaki ** View'a** göre eklenir.


## Layout Ne İşe Yarar ?

Layout projemizin kullanıcıya görünen kısmıdır teknik olarak bakarsak  **UI UX** kısmıdır. Html olarak oluşan tasarımı  kullanıcı etkileşimi ve güzel bir görünümde olması sağlanır. Kullanıcıya güzel ve şık bir tasarım uyarlayarak sunulur.



## Template'i Nereden İndirebiliriz ?

Html tasarımı satın alabiliriz yada sitelerden çekebiliriz bu işlem çok zor değil ama biraz yasa dışı olabilir ama html olan temalar **Httrack**  yardımı ile çekilebilir. Yada Google'dan free html template şeklinde arayarak tema bulabiliriz.

## Template Linki 

Ben bir tane işimizi görecek bir template buldum

[Eterna Template](https://github.com/furk4nyuksel/AdimAdimMVC/blob/master/Eterna.zip)

## Layout Page Nasıl Eklenir ?

Yeni bir proje oluşturduğunuzda size otomatik View => Shared klasörünün altında bir adet hazır bir page verir (herhangi bir **Actiona View** eklediğiniz de oluşturur) biz kendimize yeni bir layout page açıp onun üzerinden indirdiğimiz template ile birleştirip template'i giydirmiş olacağız.



İlk Olarak View Klasörüne Sağ Tıklıyoruz => Add=> New Item 'a Tıklıyoruz

![](https://i.ibb.co/0fpKrfH/1.png)


Daha sonra açılan sayfada ara kısmına layout yazarak aratıyoruz ve **Mvc5LayoutPage'i** seçiyoruz. İsim verebilirsiniz ben **_Template** ismini verdim ve Add tuşuna basarak eklemiş oldum.

![](https://i.ibb.co/PxRxJyR/2.jpg)

Gördüğünüz gibi bize  basit bir html sayfa verdi **@ViewBag.Title** ve **@RenderBody()** bulunuyor `ViewBag.Title` sayfa başlıkları için kullandığımız kısım `@RenderBody()` Tasarımın merkez kısmıdır oluşan **Viewlar** bu kısımın içerisindedir.

![](https://i.ibb.co/mCStTkB/3.jpg)


## Layout Nedir ?

Layout projemiz boyunca kullanacağımız ekran tasarımlarının olduğu ana çerçeve kısmına denir. Temanın ana bölümleri alınarak projeye dahil edilir ve sonraki gerekli kısımlar parça parça sayfadaki **View'a** göre eklenir.


## Layout Ne İşe Yarar ?

Layout projemizin kullanıcıya görünen kısmıdır. Teknik olarak bakarsak  **UI UX** kısmıdır. Html olarak oluşan tasarımı kullanıcı etkileşiminde ve güzel bir görünümde olması sağlanır. Kullanıcıya güzel ve şık bir tasarım uyarlayarak sunulur.

## Html Düzenlemede Yardımcı Kaynak Ne Kullanabiliriz?

Ben <a href="https://notepad-plus-plus.org/download/v7.6.4.html">NotePad++'ı</a> çok fazla kullanıyorum tema işlerinde html ile ilgili düzenlemeleri orada yapabilirsiniz. Zaten alt kısımdaki örnekte 1-2 yerde kullandım.

## Template'i Nereden İndirebiliriz?

Html tasarımı satın alabiliriz ya da sitelerden çekebiliriz. Bu işlem çok zor değil ama biraz yasa dışı olabilir. Html olan temalar **Httrack**  yardımı ile çekilebilir. Ya da Google'dan free html template şeklinde arayarak tema bulabiliriz.

## Template Linki 

Ben bir tane işimizi görecek bir template buldum:

[Eterna Template](https://github.com/furk4nyuksel/AdimAdimMVC/blob/master/Eterna.zip)

## Layout Page Nasıl Eklenir?

Yeni bir proje oluşturduğunuzda size otomatik View => Shared klasörünün altında bir adet hazır bir page verir (herhangi bir **Actiona View** eklediğiniz de oluşturur) Biz kendimize yeni bir layout page açıp onun üzerinden indirdiğimiz template ile birleştirip template'i giydirmiş olacağız.


İlk Olarak View Klasörüne Sağ Tıklıyoruz => Add=> New Item 'a Tıklıyoruz

![](https://i.ibb.co/0fpKrfH/1.png)


Daha sonra açılan sayfada ara kısmına layout yazarak aratıyoruz ve **Mvc5LayoutPage'i** seçiyoruz. İsim verebilirsiniz ben **_Template** ismini verdim ve Add tuşuna basarak eklemiş oldum.

![](https://i.ibb.co/PxRxJyR/2.jpg)

Gördüğünüz gibi bize  basit bir html sayfa verdi **@ViewBag.Title** ve **@RenderBody()** bulunuyor `ViewBag.Title` sayfa başlıkları için kullandığımız kısım `@RenderBody()` Tasarımın merkez kısmıdır oluşan **Viewlar** bu kısımın içerisindedir.

![](https://i.ibb.co/mCStTkB/3.jpg)

## Html Temizleme İşlemi

Şimdi sayfa oluşturduk ancak Html Template deki gereksiz şeyleri silip o halini bizim template'in içerisine atmamız gerekiyor.

404.html bizim işimizi görecektir içerisi yeterince boş şimdi oraya girip fazla olan yazıları silip orta alanı tamamen boşaltacağım.
![](https://i.ibb.co/YZWXFVY/4.jpg)


Sileceğim ve düzenleyeceğim kısımları buldum

![](https://i.ibb.co/vXCZ0Wh/5.jpg)

İç kısımlarını sildim ve container içerisine RenderBody() burası diye bir  yorum satırı bıraktım.

![](https://i.ibb.co/JyRT9zf/6.jpg)

Bulduğumuz tema da footer sabit olmadığından boşluk olmadığı için yukarı çıkmış. Bu çok büyük bir sıkıntı değil sayfalarımızda tasarım olacağı için o satır ekleme yaptıkça aşağı inecek ve düzgün gözükecektir.

![](https://i.ibb.co/Gsj3CZD/7.jpg)

## Tema Dosyalarını Projeye Atalım

Temanın çok fazla klasörü var ve bu 7 klasörü proje içerisine atarsak kafamız karışabilir fazlalık gibi durabilir bu klasörleri assets adında bir klasör altında toplayalım.

![](https://i.ibb.co/PYG22wn/8.jpg)


Tüm klasörleri `assets` klasörünün içerisine attım ve sürükleyip projemin içerisine gönderdim.

![](https://i.ibb.co/qBCPsSY/9.jpg)

### Şimdi html kısımını projemizin içerisine gönderelim

_template'in üzerine 404.html deki tüm  html kodları yapıştırıyoruz ve şimdi ilk olarak title'a girip ViewBag.Title kodunu ekleyeceğiz.

![](https://i.ibb.co/YXQz1wN/10.jpg)

Şimdi ise RenderBody'i yorum satırı olarak belirttiğimiz yere ekleyeceğiz.

![](https://i.ibb.co/2Wp8B56/11.jpg)

Aslında işlem bitti diyebiliriz ama şimdi de temanın css ve jslerini attığımız assets klasörüne bağlayıp olayı çözeceğiz.
**~** kullanarak yolu belirtiyoruz ve başlarına ~/assets/ yazıyoruz tek klasör de topladığımız için bu işlemi yapıyoruz.

**Bu işlemi css,jpg,png,js ile ilgili geçen tüm inline klasörlü alanlara uyguluyoruz**

![](https://i.ibb.co/tL4Bxv3/12.jpg)


## Sayfa Oluşturalım

**Home Controllerimizi** oluşturduktan sonra **Index Actionuna** **View** ekleyelim. Bu konuyu gif ile anlattım gördüğünüz gibi çok net bu sefer de oluşturduğumuz sayfayı seçtim boş bırakmadım ve tasarım sorunsuz bir şekilde geldi.

![](https://i.ibb.co/ZdYtS8T/optimizetlayout.gif)

## Sayfayı Nasıl Doldururuz ?

Tasarımdaki html kısımları htmlden çekip View'ımızda aynısı gibi kullanabiliriz.

## Örnek Index View'ına  Html Tasarım Ekleyelim

Temanın **index.html'ine** gidip işime yarayan kod parçasını alıp **View'a** atıp düzenleme yaptım ve gördüğünüz gibi orta kısım doldu bu şekilde ilerleyebilirsiniz.

![](https://i.ibb.co/ct6zjyM/layout2.gif)

## Yazının Projesi
[MvcOrnek13LayoutKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek13LayoutKonusu)



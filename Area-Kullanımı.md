## Area Nedir ?

Area proje içerisinde alt alan olarak geçer. Ana yapınızı **Model View Controller** => **Area'yı** ayrı bir klasör olarak düşünmeniz mümkündür. Aynı solition içerisinde **Area** klasörünün içerisinde de **Model View Controller** vardır. Ve o da aynı işleri yapar.
URL'den ulaşırken `siteismi.com/areaadı/Home/Index` şeklinde gidebiliriz.

## Area Nerelerde Kullanılır?

Sitenizi tamamladığınızı admin paneli yapacağınızı varsayalım. Admin panelini area bölümünde açabilirsiniz. Veya çok yönlü bir iş yapıyorsunuz. 3 parça halinde ilerliyorsa ana kısım normal alanda diğerleri area içerisinde olabilir.

## Area Kullanırken Routing İşlemi

**Html Helper** kullanıp **Area'ya** yönlendirirken her seferinde  **Attribute** kullanım **Area="Areaİsmi"** ek olarak yazmak zorundayız.

## Area Nasıl Oluşturulur ?

Projemize sağ tıklıyoruz Add => Area seçeneğini seçiyoruz.

 ![](https://i.ibb.co/f8NvLFM/2.jpg)

Bir isim vermemiz gerekiyor. Ben admin adına bir **Area** oluşturuyorum.

![](https://i.ibb.co/frQbsh1/3.jpg)

Gördüğünüz gibi **Area**   oluştu. Areas klasörünün içerisinde Admin adında klasör var içerisinde ise **Model View Controller** aynı yapı var. Kullanımı ötekisi ile aynı, bir tek routing işlemlerinde area **Attribute**'ü yazmak zorundasınız.

![](https://i.ibb.co/9WYLCXQ/4.jpg)


## Area'da Controller Kullanımı 

**Controller** klasörüne  sağ tıklayıp yeni bir **Controller** oluşturdum ve ismine klasik `Home` ismini verdim. **Index Action'una View** oluşturdum bir de normal **Controller'ımda** **Home Controller** ve Index Action'una  **View** oluşturuyorum.

## Projeyi Çalıştırıyorum 

Gördüğünüz gibi hata aldım. Sebebi 2 tane **Home Controller** ve 2 tane **Index Action'u** var. Bunlar çakışıyor ve bunu çözmek için `RouteConfig.cs'e` bir şeyler eklemem gerekiyor
![](https://i.ibb.co/fNcph7M/1.jpg)

Şimdi **Area** klasörümüz geldi ancak yapacak bir işlemimiz daha var. Solitiondaki AppStart Klasörünün içindeki `RouteConfig.cs`'e girip **NameSpace** eklememiz gerekiyor. string dizi şeklinde oluşturup içerisine ProjeAdı.Controller yazıyoruz.

![](https://i.ibb.co/HBp42xV/2.jpg)

## Projeyi Tekrar Çalıştıralım

Artık proje çalışıyor.

![](https://i.ibb.co/kBT5x8v/3.jpg)


## Örnek) Normal Home Controllerdan Area'daki Home Controller'a giden buton yapınız ve Areadaki Index View'ına Burası Area Yazınız.

**Area'daki Home Index'deki View'a **karışmaması için **Burası Area** diye Yazmış oldum

![](https://i.ibb.co/NWwX5PW/4.jpg)

 **Areadaki Home Controller'ın Index View'ına** gidip burası **Area** Yazdım. Şimdi normal **Home Controller'ım** da ki **Index View'ına** gidip **Area'ya** yönlendiren butonu yapacağım.

 **Html.ActionLink** ile eklemiş olduk Area olarak bir Attribute oluşturduk ve içerisine "Admin" yazmış olduk. Bu şekilde Area'ya gideceğini belirtmiş olduk.

![](https://i.ibb.co/gFszzKM/area.gif)


## Yazının Projesi

[MvcOrnek12AreaKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek12AreaKonusu)
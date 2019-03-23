## Area Nedir ?

Area proje içerisinde alt alan olarak geçer yani şöyle düşünün ana yapınız **Model View Controller** => **Area'yı** ayrı bir klasör olarak düşünün Aynı solition içerisinde **Area** Klasörünün içerisinde de **Model View Controller** vardır. Ve oda aynı işleri yapar urlden ulaşırken `siteismi.com/areaadı/Home/Index` şeklinde gidebiliriz.

## Area Nerelerde Kullanılır ?

Sitenizi tamamladınız admin paneli yapacaksınız admin panelini area bölümünde açabilirsiniz veya çok yönlü bir iş yapıyorsunuz 3 parça halinde ilerliyor ana kısım normal alanda diğerleri area içerisinde olabilir.

## Area Kullanırken Routing İşlemi

**Html Helper** kullanırken **Area'ya** yönlendirirken her seferinde  **Attribute** kullanım **Area="Areaİsmi"** ek olarak yazmak zorundayız.

## Area Nasıl Oluşturulur ?

Projemize Sağ Tıklıyoruz Add => Area Seçeneğini Seçiyoruz.

 ![](https://i.ibb.co/f8NvLFM/2.jpg)

Bir isim vermemiz gerekiyor ben admin adına bir **Area** oluşturuyorum

![](https://i.ibb.co/frQbsh1/3.jpg)

Gördüğünüz gibi **Area**   oluştu Areas klasörünün içerisinde Admin Adında klasör var içerisinde ise **Model View Controller** aynı yapı var kullanımı her şeyi ötekisi ile aynı bir tek routing işlemlerinde area **Attribute**'ü yazmak zorundasınız

![](https://i.ibb.co/9WYLCXQ/4.jpg)


## Areada Controller Kullanımı 

**Controller** klasörüne  sağ tıklayıp yeni bir **Controller** oluşturdum ve ismine klasik `Home` ismini verdim **Index Action'una View** Oluşturdum bir de normal **Controller'imda** **Home Controller** ve Index Action'una  **View** Oluşturuyorum.

## Proje'yi Çalıştırıyorum 

Gördüğünüz gibi hata aldım sebebi 2 tane **Home Controller** ve 2 tane I**ndex Action'u** var bunlar çakışıyor bunu çözmek için `RouteConfig.cs'e` bişeyler eklemem gerekiyor
![](https://i.ibb.co/fNcph7M/1.jpg)

Şimdi **Area** klasörümüz geldi ancak yapacak bir işlemimiz daha var  Solitiondaki AppStart Klasörünün içindeki `RouteConfig.cs`'e girip **NameSpace** eklememiz gerekiyor. string dizi şeklinde oluşturup içerisine ProjeAdı.Controller Yazıyoruz.

![](https://i.ibb.co/HBp42xV/2.jpg)

## Projeyi Tekrar Çalıştıralım

Artık proje çalışıyor...

![](https://i.ibb.co/kBT5x8v/3.jpg)


## Örnek) Normal Home Controllerdan Area'daki  Home Controller'a Giden Buton Yapınız Ve Areadaki Index View'ına Burası Area Yazınız.

**Area'daki Home   Index'deki  View'a **karışmaması için **Burası Area** diye Yazmış oldum

![](https://i.ibb.co/NWwX5PW/4.jpg)


 **Areadaki Home Controller'ın Index View'ına** gidip burası **Area** Yazdım. Şimdi normal **Home Controller'ım** da ki **Index View'ına** gidip **Area'ya** yönlendiren butonu yapacağım.

 **Html.ActionLink** ile eklemiş olduk Area olarak bir Attirbute oluşturduk ve içerisine "Admin" yazmış olduk bu şekilde area'ya gideceğini belirtmiş olduk

![](https://i.ibb.co/gFszzKM/area.gif)


## Yazının Projesi

[MvcOrnek12AreaKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek12AreaKonusu)
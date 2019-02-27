## Html Helper Nedir ?

Html helper Backend Developerların işlerini kolaylaştırmak için html'e fazla el sürülmemesi için tasarlanmıştır c# kodu yazar gibi @ ile @html. şeklinde razor syntaxında çağırmış oluyoruz ve böylece fazlasıyla html yazmaktan kurtuluyoruz.

## Html Helper Nerelerde Kullanılır ?

Bu konuyu yazmadan önceki konularda formu post ettirirken kullanmıştım hatırladığınız kadarıyla çok fazla view örneği vermedim ama bu konu herhalde orası için iş görecektir.

* Form Tagi 
* Html TextBox DropDown TextArea CheckBox Label.....
* Html <a>


## Örnek  Html Textbox Oluşturma

Gördüğünüz gibi html input ile birlikte bir textbox oluşturdum class olarak da bootstrap'ın form controlünü kullandım
![](https://i.ibb.co/F0KtvcR/2.jpg)

## Html Helperli Hali
Html helper yazarken 7 farklı parametre sunuyor bize en uygun olan bu gösterdiğim kısımlı olan

![](https://i.ibb.co/jyfKJTF/1.png)


## Html Helper İle Tamamlanmış Hali

Resimde gördüğünüz gibi ilk kısma isim verdim (name ve id otomatik yazıyor) ikinci kısımda value istiyor onuda string.empty diyerek boş gelsin dedim daha sonra html propertylerini yazdım placeholder class gibi şeyleri eklemiş oldum.

![](https://i.ibb.co/7RXxxqW/3.jpg)

<b>Not: yukarıda verdiğim örneklerde Html.Dropdown haricine kadar hepsi bir birine benzemektedir. Dropdown biraz karışık olduğundan farklı bir konuda yazılacaktır. </b>

## Hidden Kullanımı 
 
gördüğünüz gibi burada ilk html halini yazdım daha sonrasında ise razor syntaxıyla yazdım   parametre olarak ilk isim sonrasında ise value verdim ve bu kadar kolay
![](https://i.ibb.co/GVtqBJC/4.jpg)

## Url Action kullanımı  (Yönlendirme)

A href kullanırken hreft kısmında bir link vermemiz gerekiyor ve bu durumda burada bir takım sıkıntılar önünüze çıkabilir şu sorun var eğer siteniz tam olarak bi klasörün içinden hizmet veriyorsa hata alırsınız örnek xyz.com/Klasör/Home/Index düşünün a href link verirken siteyi başka bir yere taşısanız bile hata alacaksınız.

o yüzden burada `@Url.Action kullanarak olayı çözeceğiz`

![](https://i.ibb.co/VY4Y5bZ/5.jpg)




## Html Helper Nedir ?

Html helper Backend Developerların işlerini kolaylaştırmak için html'e fazla el sürülmemesi için tasarlanmıştır C# kodu yazar gibi **@** ile **@html.** şeklinde razor syntaxında çağırmış oluyoruz ve böylece fazlasıyla html yazmaktan kurtuluyoruz.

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

Resimde gördüğünüz gibi ilk kısma isim verdim (name ve id otomatik yazıyor) ikinci kısımda value istiyor onuda string.empty diyerek boş gelsin dedim daha sonra html attributelerini yazdım placeholder class gibi şeyleri eklemiş oldum.

![](https://i.ibb.co/7RXxxqW/3.jpg)

<b>Not: yukarıda verdiğim örneklerde Html.Dropdown haricine kadar hepsi bir birine benzemektedir. Dropdown biraz karışık olduğundan farklı bir konuda yazılacaktır. </b>

## Hidden Kullanımı 
 
gördüğünüz gibi burada ilk html halini yazdım daha sonrasında ise razor syntaxıyla yazdım   parametre olarak ilk isim sonrasında ise value verdim ve bu kadar kolay
![](https://i.ibb.co/GVtqBJC/4.jpg)

## Url Action kullanımı  (Yönlendirme)

A href kullanırken hreft kısmında bir link vermemiz gerekiyor ve bu durumda burada bir takım sıkıntılar önünüze çıkabilir şu sorun var eğer siteniz tam olarak bi klasörün içinden hizmet veriyorsa hata alırsınız örnek xyz.com/Klasör/Home/Index düşünün a href link verirken siteyi başka bir yere taşısanız bile hata alacaksınız.

o yüzden burada `@Url.Action kullanarak olayı çözeceğiz`

![](https://i.ibb.co/85D8GFT/5.jpg)

## Html.ActionLink Kullanımı 

Html.ActionLink htmldeki <a hreft> tagının bir bir kopyasıdır.

İlk olarak html halini yazdım class olarak buton classı verdim ki görünümü buton gibi olsun diye
Daha sonrasında ise razor syntaxlı olanı yazdım orada ilk kısma <a>Linke Git</a> şeklinde gözükecek olan text'i verdim ve gideceği **Action** ve gideceği **Controller**'i daha sonra da html attribute verdim yani class'ı eklemiş oldum.

![](https://i.ibb.co/98M87cM/6.jpg)

## Çoklu Html ActionLink Kullanımı

## Action Tarafı

Burada  birden fazla kullanmak istersen ne yapacağımızı göreceğiz örnek olarak bir tane SelectListİtem göstereceğim oda dropdown gibi düşünün text ve value değeri tutuyor bizde bunu **List** şeklide oluşturduk daha sonra for ile 500 kere döndüm daha sonrasında ise model'e göndermiş oldum.

Bir **Action** daha oluşturdum **List** item'da olan value kolonları onun id parametresine Html.ActionLink ile yönlenecek.

![](https://i.ibb.co/9pmH86M/7.jpg)

## View Tarafı 

Veriyi model olarak attığım için model ile çekiyorum ve **List** olarak **SelectListItem** tipinden alıyorum  daha sonra foreach ile modeli dönüyorum ve HtmlActionLinki oluşturuyorum adını modelden gelen text'i verdim ve daha sonra yukarıdaki açtığım GetData **Action**'una bağladım ve controlleride bağlamış oldum daha sonrasında ise parametre olarak id aldığı için id=item.value dedim daha sonrasında html attribute olarak buton class'ını vermiş oldum

![](https://i.ibb.co/xzP2myN/8.jpg)

## Görünümü 

Gördüğünüz gibi tıklayınca GetData actionuna gidecek ama ben onun **View**'ını yapmadım projenin linki alt kısımdadır.  

![](https://i.ibb.co/YXkBpJV/9.jpg)





## Yazının Projesi

[Html Helper Konusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek9HtmlHelperKonusu)
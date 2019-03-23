## Viewbag Nedir ?

<b>Viewbag</b> Asp.Net Mvc'de Dinamik olarak veri taşıma işi görür <b>Object</b>'dir içerisine her tipi alır

## Viewbag Ne İşe Yarar ?

<b>Viewbag</b> <b>Controller</b>'dan <b>View</b>'a veri gönderme işi yapar ancak bu olayı aynı <b>Action </b> ve <b>View</b> üzerinde yapar.

## Viewbag Hangi Senaryolarda Kullanılır ?

<b>Viewbag</b>  ile hata kontrolü yaptığınızda örneğin bir <b>if</b>'inizde Login başarılı diğerinde ise başarısız ise bunu sayfa içerisinde sonucunu gösterebilirsiniz kısaca <b>Controller</b>'dan ne gönderirseniz onu <b>View</b>'da kullanırsınız.

## Viewbag'in Controller'da  Kullanımı 

![](https://i.ibb.co/bv7TwMW/viewbag.gif)

Gif'de gördüğünüz gibi  <b>Viewbag</b> <b>Object</b> olduğu için içerisine her türlü veriyi atarız ve <b>dinamik</b> olduğu için isimlendirmeyi istediğimiz gibi yapabiliriz.

## Viewbag'in View'da Kullanımı 

![](https://i.ibb.co/RjqPb4k/viewbag2.gif)

Gif'de gördüğünüz gibi  <b>Scop(@)</b> ile <b>Viewbag.</b> yazıyorum hiç bir şey gelmiyor ancak dinamik olduğu için isimlere <b>Controller</b>'dan kesin olarak bakıyorum yanlış yazarsanız veri gelmez hatada vermez hiç bir şey olmamış gibi tepki verir.

## Konu Projesi

[MvcOrnek2ViewBag](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek2ViewBag)
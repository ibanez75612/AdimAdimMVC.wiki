## Html Helper İle DropDown Kullanım

Bu konuyu ayrı yazıyorum sebebi biraz karışık bir konu olması ve html helper konusuna yazsaydım belki çok fazla dikkat edilemeyecekti o yüzden bu konuyu ayrı yazmaya karar verdim.

## Yapılış Şekilleri Hakkında

Burada çok farklı şekilde mantık yürütebilirsiniz viewbag ile alıp datayı html ile optionları foreach ile dönerek de yapabilirsiniz ama çok mantıklı değil daha kolay olan html helper yöntemini göreceğiz daha basit tek satır kod ile halledeceğiz.

## Örnek Hakkında

Bu örneği yaparken Northwind database'i kullanacağız.

2 farklı şekilde datayı dropdown'a bağlayabiliriz 2 yöntemi de göstereceğim.

## Dropdown Çalışma Mantığı

`<select>`
  `<option value="1">Volvo</option>`
  `<option value="2">Saab</option>`
  `<option value="3">Mercedes</option>`
  `<option value="4">Audi</option>`
`</select>`

Yukarıdaki kodda gördüğünüz gibi **Value** alanı var bu alan genelde database den gelen tablonun Id kısmıdır birde markaların olduğu yerde **Text** alanı vardır buda tablodaki gelen verilerin name alanı olarak geçer.
Genel olarak özetler isek **Text** ve **Value** alanlarını doldurmamız gerekiyor

## Örnek 1 Categories tablosundaki verileri dropdown'da gösteriniz.

Gördüğünüz gibi datayı <b>ViewBag'e</b> attık ve <b>Controller</b> kısmında işimiz bitti.

![](https://i.ibb.co/q7mWf1P/1.jpg)

Şimdi <b>View</b>'a gideceğim ama önce burada önemli kısım tablomuzdaki çekeceğimiz alan TabloId'si (**Value**) ve Tablodaki bir String alan (**Text**)

**CategoryID  = Value Alanı Olacak** 
  
**CategoryName= Text Alanı Olacak**

![](https://i.ibb.co/6B8wLSD/2.jpg)


## View Kısmı

Burada kodun açıklamasını üstüne yazmaya çalıştım **SelectList**  dropdown gibi çalışır **Text alanı Value alanı** ve **SelectedValue** şeklinde veri alabiliyor bizde **viewbag**  ile datayı bastık daha sonrasında **Value alanını ve Text alanını** eklemiş oldum. 

![](https://i.ibb.co/BV4mbK6/3.jpg)


## Görünümü

Ekranda gördüğünüz gibi öğeleri denetledim ve **Value ve Text alanı** gözüküyor.

![](https://i.ibb.co/fHvy2vr/4.jpg)

## Örnek2 Aynı Örneği Biraz Daha  Controller Tarafında Ağırlıklı Olan Şekilde Yapacağız

Burada da **View** da tanımladığım **SelectList'i** **Controller** tarafında tanımlamış oldum. Yukarıdaki işlemin aynısını burada yaptım tek farkı datayı direkt olarak bağlamam oldu.

![](https://i.ibb.co/g61f9MD/5.jpg)


## Viewda Kullanımı

Burada da **ViewBag'e** as diyerek yani **ViewBag** aslında **SelectList'tir** demek istedim. ve diğeri ile aynı işlemleri yapmış oldum.

![](https://i.ibb.co/bPMxrg3/6.jpg)

## Görünümü

İki görünümde aynı gördüğünüz gibi hiçbir fark yok seçim sizin 1. örnekteki gibi veya 2. örnekteki gibi tercihe göre **Dropdown** oluşturabilirsiniz.

![](https://i.ibb.co/WDBHzcP/7.jpg)


## Yazının Projesi

[MvcOrnek10DropdownKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek10DropdownKonusu)

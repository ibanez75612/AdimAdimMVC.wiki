## Get İşlemleri Nedir ?

Get işlemi herhangi bir Database veya veri kaynağından alınan verilerin okuma ve  gösterme işlemi şeklinde isimlendirilir.

## Asp.Net Mvc'de Nasıl Get İşlemi Yaparız ?

Asp.Net Mvc'de  Genel olarak büyük dataları Model'a atarak <b>View</b> içerisinde parametre olarak göndeririz küçük yer kaplamayan datalar da ise  <b>Viewbag</b> kullanılır.

İlk olarak istenilen sql sorgusu <b>Linq</b> ile yazılır daha sonrasında <b>Action</b> da bir parametre alıyorsak onla filtreleriz ve o gelen veriyi ya model yoluyla <b>View</b> ile yollarız yada <b>Viewbag</b> ile gönderip işi çözmüş oluruz.

## Örnekler ile başlayalım öncelikle Northwind Db'yi Kurmamız Gerekiyor


[NortWindScript'i İndir](https://raw.githubusercontent.com/furk4nyuksel/AdimAdimMVC/master/Northwind.sql)

Bunu Database'e Execute Ediyoruz.

## Yeni Proje Oluşturup Northwind Scriptinin Modelini Oluşturalım


## Model Oluştururken Sadece Tabloları Seçin

![](https://i.ibb.co/GQNJ0bv/northwind.jpg)


## Örnek 1) Olarak Kategori Tablosunun Tümünü Getirin Ve Listeleyin

## Default Constructor Kullanımı 

İlk olarak her seferinde <b> Entitiy'nin instance'ını </b>almak yerine bir kere default Constructor'da alırsak her <b>action </b>için tekrar tekrar <b>instance </b> almamız gerekmez.
<b>Default Constructor </b>şöyle çalışır her <b>View'a </b>gidişinize otomatik olarak <b>instance</b> alır <b> ve Entity hiçbir zaman null olarak gelmez. </b>

![](https://i.ibb.co/Wyn25rw/ctor.gif)

## Actiondaki Verinin Gönderimi

Gördüğünüz gibi var bir değişken açtım ve içerisine  tüm tabloyu liste halinde aldım ve o değişkeni <b> return View'ın </b> içerisinde gönderdim.

![](https://i.ibb.co/27kWXkM/2.jpg)

## View'da kullanımı

Burada sayfanın üst kısmında başında  @  ile  küçük m harfi ile başlayan `@ model ` yazdık daha sonra yanına `Category `tablosunu liste halinde çektiğim için `@model List<Categories>` halinde yazmış oldum. tek kayıt döndürseydim (SingleOrDefault,LastorDefault,FirstOfDefault örnekleri)  `@model Categories` halinde yazacaktım.
![](https://i.ibb.co/xXjf6LC/Model.gif) 


## Verilerin Html'e Basılması

Burada ben table'a basmak istiyorum ve table işimi net bir şekilde görecektir. bir  html table'ında verileri gösterelim.

<b>Önemli Not: Foreach ile Model'i çağırırken `M`  harfi büyük olarak çağrılır küçük 'm' yazarsanız çalışmaz </b>

 
## Anlatım

ilk olarak foreach ile Model'i döndürdüm Modeli çekerken `Model` yazarak çektim daha sonra bir html ile tablo oluşturdum her data geldiğinde foreach ile yeni bir tablo açarak onları listelemiş oldum.

![](https://i.ibb.co/N77WkKS/table.gif)


## Parametreden Gelen Id'ye Göre Kategorileri Listeleyiniz

![](https://i.ibb.co/VtntnYR/3.jpg)

GetCategory adında bir <b>Action</b> Oluşturdum  ve parametre olarak <b>Id</b> aldırdım daha sonra o parametreden gelen değere göre sorgu atıyorum ve parametrede hata olmasın diye ilk değerini 0 verdim  <b>return View'in</b> içerisinde göndermiş oldum ön yüzde işim bitmiş oldu şimdi <b>View </b> oluşturalım.


![](https://i.ibb.co/G0qwMzY/4.jpg)
Burada gördüğünüz gibi modele direk Category tablosunu yazdım tek veri geldiği için burada <b> List şeklinde kullanılmaz</b> 

daha sonrasında` @Model.CategoryName` şeklinde veriyi çektim burada <b> foreach ile dönmüyoruz sebebi tek veri geldiği için döneceğimiz bir data yok </b>


## Kısa Özet

Bu konuda  <b>Controller</b> da aldığımız büyük dataları <b>View'ın </b> parametresine atıp model şeklinde çekmeyi öğrendik çoklu gelen datalarda </b>List<Tablo adı></b> şeklinde tekli gelen datalarda sadece tablo adının modelini çağırarak çekmiş olduk.

## Yazının Projesi

[MvcOrnek7GetKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek7GetKonusu)

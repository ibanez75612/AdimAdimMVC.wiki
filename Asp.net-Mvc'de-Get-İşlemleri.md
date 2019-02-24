## Get İşlemleri Nedir ?

Get işlemi herhangi bir Database veya veri kaynağından alınan verilerin okuma ve  gösterme işlemi şeklinde isimlendirilir.

## Asp.Net Mvc'de Nasıl Get İşlemi Yaparız ?

Asp.Net Mvc'de  Genel olarak büyük dataları Model'a atarak view içerisinde parametre olarak göndeririz küçük yer kaplamayan datalar da ise  <b>Viewbag</b> kullanılır.

İlk olarak istenilen sql sorgusu <b>Linq</b> ile yazılır daha sonrasında <b>action</b> da bir parametre alıyorsak onla filtreleriz ve o gelen veriyi ya model yoluyla view ile yollarız yada <b>viewbag</b> ile gönderip işi çözmüş oluruz.

## Örnekler ile başlayalım öncelikle Northwind Db'yi Kurmamız Gerekiyor


[NortWindScript'i İndir](https://raw.githubusercontent.com/furk4nyuksel/AdimAdimMVC/master/Northwind.sql)

Bunu Database'e Execute Ediyoruz.

## Yeni Proje Oluşturup Northwind Scriptinin Modelini Oluşturalım


## Model Oluştururken Sadece Tabloları Seçin

![](https://i.ibb.co/GQNJ0bv/northwind.jpg)


## Örnek 1) Olarak Kategori Tablosunun Tümünü Getirin Ve Listeleyin

## Default Constructor Kullanımı 

İlk olarak her seferinde <b> entitiy'nin instance'ını </b>almak yerine bir kere default Constructor'da alırsak her <b>action </b>için tekrar tekrar <b>instance </b> almamız gerekmez.
<b>Default Constructor </b>şöyle çalışır her <b>View'a </b>gidişinize otomatik olarak <b>instance</b> alır <b> ve entity hiçbir zaman null olarak gelmez. </b>

![](https://i.ibb.co/Wyn25rw/ctor.gif)

## Actiondaki Verinin Gönderimi

Gördüğünüz gibi var bir değişken açtım ve içerisine  tüm tabloyu liste halinde aldım ve o değişkeni <b> return view'ın </b> içerisinde gönderdim.

![](https://i.ibb.co/27kWXkM/2.jpg)

## View'da kullanımı

Burada sayfanın üst kısmında başında  @  ile  küçük m harfi ile başlayan `@ model ` yazdık daha sonra yanına `Category `tablosunu liste halinde çektiğim için `@model List<Categories>` halinde yazmış oldum. tek kayıt döndürseydim (SingleOrDefault,LastorDefault,FirstOfDefault örnekleri)  `@model Categories` halinde yazacaktım.
![](https://i.ibb.co/xXjf6LC/Model.gif) 


## Verilerin Html'e Basılması

Burada ben table'a basmak istiyorum ve table işimi net bir şekilde görecektir. bir  html table'ında verileri gösterelim.

<b>Önemli Not: Foreach ile Model'i çağırırken `M`  harfi büyük olarak çağrılır küçük m yazarsanız çalışmaz </b>

 
## Anlatım

ilk olarak foreach ile Model'i döndürdüm Modeli çekerken `Model` yazarak çektim daha sonra bir html ile tablo oluşturdum her data geldiğinde foreach ile yeni bir tablo açarak onları listelemiş oldum.

![](https://i.ibb.co/N77WkKS/table.gif)




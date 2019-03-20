## EntityFramework Nedir ? 
<b>EntityFramework</b> Microsoft tarafından geliştirilen .Net tabanlı bir <b>ORM</b> “Object Relational Mapping” aracıdır. Veritabanı ile köprü bir araçtır örneğin database'inizi oluşturdunuz ve o database'de bir çok tablo ve kolonları bulunmakta <b>EntityFramework</b> bu konuda Veritabanındaki tabloları class’lara, kolonları property’lere, kayıtları ise objelere dönüştürerek uygulamanın direkt olarak veritabanına erişmesine gerek kalmadan tüm veritabanı işlemlerini gerçekleştirir. Böylelikle hiç <b>sql</b> <b>query</b>si yazmayız ve bizim yazdıgımız <b>Linq</b> sorgularını alıp <b>Sql</b> <b>Query</b>'sine çevirir.

## Linq Nedir ?

<b>LINQ</b> kodlarımız içerisinde, farklı dil kullanmadan, çeşitli ortamlardaki verileri sorgulayıp, filtrelemek için kullanılır. Örneğin <b>Linq</b>'yu<b> Generic Collectionlar</b>da da kullanabilirsiniz.<b> Where Select Count Sum GroupBy</b> gibi birebir <b>Sql</b> ile aynı şeyleri sorgular.

## Bilinmesi Gereken

Bu konuya gelmeden Önce <b>Sql ve  Koleksiyon </b> konuları bitirilmeli yoksa buradan hiç bir şey anlamazsınız.

## EntityFramework Model Nedir ?
<b>EntityFrameWork</b>  kullanırken oluşturduğumuz database'in tabloları bulunur ve bu tabloları  <b>EntityFrameWork</b>  tabloların isimlerini <b>Classlara</b> çevirip her tablo kolonunu alıp <b>Property</b>'i oluşturur ve bu oluşuma <b>Model<b> denir.

## Model Nasıl Oluşturulur ?
Model oluşturmadan önce bir database'iniz  olamalı ve o database'deki ilk kolonda <b>Primary key</b>  olmak zorunda olmazsa <b>EntityFramework</b> tabloyu algılamaz.

Şimdi örneklerle gideceğiz ama önce bir database ve tablo oluşturalım 

`Create Database School`

`Use School`

`Create table Teacher (TeacherId int identity primary key,TeacherName nvarchar(50),CreateDate datetime,IsActive bit,IsDelete bit)`

![](https://i.ibb.co/8z01BKD/2.png)

Database yukarıdaki tabloyu ekledim ve execute ettiğimizi varsayıyorum şimdi bir console uygulamasından devam edeceğiz.



![](https://i.ibb.co/PWgJswV/1.png)

<b>Projemize sağ tıklıyoruz => Add => New Item </b>

![](https://i.ibb.co/c2kz1yP/3.png)
Daha sonra böyle bir ekran açılır ve buradan sol kısımdan <b>Datayı</b> seçiyoruz daha sonra <b>Ado.Net Entity Data Model </b>'i seçiyoruz ve Add'e basıyoruz.


![](https://i.ibb.co/ysqXMbb/4.png)

Daha sonra <b>New Connection'a</b> basıyoruz.

![](https://i.ibb.co/4gKqgcX/5.png)

Ve burada <b>ServerName</b> olan yere <b>Connection Name</b>'e sqldeki bağlandınız connection name'i yazıyoruz (genelde bilgisayar adı olur)


![](https://i.ibb.co/C0zQWtm/6.png)

Gördüğünüz gibi benim bilgisayarımın adı Dev ben Dev yazdım alt kısımda da oluşturduğumuz Database adını seçtim `School` Ok'a bastım.


![](https://i.ibb.co/2SKcQDF/7.png)

daha sonrasında böyle bir ekran geldi ve bu ekranda <b>dikkat</b> edeceğimiz yer <b>SchoolEntities</b> uzantılı kısımı bir yere not alıyoruz.

![](https://i.ibb.co/LRp5tRM/8.png)

Burada <b>EntityFramework 6.x </b> olanı seçiyoruz  yani güncel olan sürümü

![](https://i.ibb.co/YQW1nMm/9.png)

Daha sonra burada Table kısmından tablomuzu seçiyoruz ve alt kısımda 3 tane check kısmı çıkıyor ilk kısmı seçmiyoruz sebebi onu seçersek tablo adlarının sonuna  ek olarak <b>s</b> takısı ekliyor.  daha sonra Finish'e tıklıyoruz

![](https://i.ibb.co/CtQmH4P/10.png)

gördüğünüz gibi tablomu gösteren bir ekran geldi ve sağ tarafta bir model var.


![](https://i.ibb.co/CsPKT40/11.png)

<b>Solition</b> kısmındaki <b>Model'a</b> tıklayınca içinde Teacher.cs adlı bir class olduğunu göreceksiniz  ve içerisinde propertyler var tablo kolonlarımızın adıyla aynı ve sqldeki değişkenler C# a uygun olanlar ile eşleştirilmiş.

Ve  böylece <b>Modeli</b> oluşturmuş olduk.

## EntityFramework Nasıl Kullanılır ?

Ben size şimdilik hızlı kavramanız için <b>Console</b>'da göstereceğim. 

![](https://i.ibb.co/wKDP4vV/entitygif.gif)

Öncelikle nerede yazarsak yazalım <b>EntityFramework</b>'ün instance'ını almalıyız. Bunun ismi genel olarak <b>DatabaseAdı+Entities</b> gibi bir şey oluyor. yukarıdaki gift gibi modeli oluşturduktan sonra entites yazarak instance alıyoruz.

## Örnek  Model İle Nasıl Veri Eklerim ?

![](https://i.ibb.co/w0XhtzG/Entity-Add.gif)

Gördüğünüz gibi yukarıda bir `Teacher` tablosu oluşturmuştum bu tabloyu <b>EntityFramework</b> modeli Tablo için class yazmıştı bizde bu classı instance alıp içerisini koleksiyon gibi doldurduk daha sonra  `db.Teacher.Add(addTeacher)` halinde eklemiş olduk.

### Dikkat burada `Db.SaveChange()` yi unutursanız hiç bir şekilde Veri database'e gitmez..

<b> Şimdi Consolu Çalıştırıp Yazdığımız Modeli Ekleyelim </b>

![](https://i.ibb.co/Wgdg4dq/12.png)

Gördüğünüz gibi veri eklenmiş.

## EntityFramework İle Çoklu Veri Ekleme

![](https://i.ibb.co/w0XhtzG/Entity-Add.gif)

İlk Olarak 50 kere dönen for yazdım daha sonra tekrar aynı model yazıp instance aldım içerisini elimle doldurdum.
Daha sonrasında `TeacherName` kolonunu <b>Guid</b> (30 karakterli bir karışık karakterli ifade yazar) ile eklemiş olduk
`db.Teacher.Add(addTeacher) ` ile for her döndüğünde otomatik ekleyecek en son for bittiğinde ise `db.SaveChanges()` ile veritabanına kaydetmiş oluyoruz.

`db.SaveChanges() `'i for bittikten sonra yazma sebebimiz her dönüşünde veritabanına eklemesin komple işlem bittikten sonra eklemek istememiz.

## Örnek  EntityFramework İle Veriyi Nasıl Listeleriz ?

Buraya kadar gelip koleksiyon konusunu göz geçirmediyseniz buradan önce bir bakmanızı öneririm şimdi<b>List</b> olarak databaseden gelen ögretmenleri  listeleyip console ekranında göstereceğiz.

 
![](https://i.ibb.co/w0XhtzG/Entity-Add.gif)
 
Gif de gördüğünüz gibi `var ` tipinde bir değişken oluşturdum daha sonrasında o var'a `Linq `sorgusu yazdım. `db.TabloAdı().ToList()` şeklinde yazdım daha sonra `Foreach` ile dönüp `Console.WriteLine()` ile verileri ekrana yazmış oldum.

## Örnek EntityFramework  İle  Tekli Veriyi Nasıl Getiririz ?

Burada `SingleOrDefault(); ` 'u öğreneceğiz  `SingleOrDefault(); ` <b> veriyi tek bir şekilde getirmeye yarar tek sonuç getirir ya null yada veriyi döndürür </b>. 

![](https://i.ibb.co/9qZP93T/singleordefalt.gif)

Burada <b>Lambda</b> da kullanmış olduk ancak bunu koleksiyon konusunda anlatmıştım.

kodda gördüğünüz gibi sql sorgusu gibi 1 idli üyeyi çağırdım ve oda tek sonuç döndürüyor bu yüzden `Foreach`ile dönememe gerek yok

## Örnek EntityFramework İle Veri Güncellemek

![](https://i.ibb.co/DWBMth5/Update-Entity.gif)

Veri güncelleme mantığı aynı tek id ile eşleşen kaydı getirmekle aynı mantık  1 kayıt getiren bir sorgu yazıyoruz. daha sonrasında `var` olan değişkende `Query.TeacherName="Ayşe Hoca"` şeklinde değiştirmiş oluyoruz. Ve en son olarak `db.SaveChange()`'i unutmuyoruz.



##  Örnek  EntityFrameWork İle Veri Silmek

Genelde <b>EntityFramework</b>   ile veri silme işlemi yapılmaz sebebi bir birine bağlı olan verileri ileride sıkıntı çıkarması ancak size burada basit bir örnek göstermek istedim.

Burada aynı tek kayıt çeker gibi sorgumuzu yazdık daha sonra onu alıp ` db.TabloAdı.Remove(query);`  şeklinde yazdık            `db.SaveChanges();` ile database'e kayıt etmiş olduk ve kayıt gitti.

## EntityFramework İle Bağlantılı Tablodan Veri Çekme

Öncelikle Database'e yeni tablomuzu ekliyoruz bu tablu dersler tablosu olacak bunun içerisinde ders ekleyip derslerden dersi hangi hocanın verdiğini bulacağız. gördüğünüz gibi <b>refences</b> kullandım bunu bilmiyorsanız <b>Sql</b> tekrar konuma bir bakın.

## Sql Kodu:

`Create table Lessons (LessonsId int identity primary key, LessonsName nvarchar(50),TeacherId int references Teacher(TeacherId),IsActive bit, IsDeleted bit)`

![](https://i.ibb.co/kB3zR8z/13.png)

Zaman kaybetmemek adına  4 adet hızlıca zaman ekledim.

## Örnek Dersleri Hocaları İle Birlikte Sıralayınız.

Öncelikle tekrardan projemiz dönüp modeli güncellememiz gerekiyor çünkü yeni tablo ekledik ve bunun geçerli olması için Lesson classı olmalı bunu da şimdi güncelleyelim


![](https://i.ibb.co/Nt1MMZJ/update-Model.gif)

Gif'i takip ederek  tabloyu güncelleyebilirsiniz.


![](https://i.ibb.co/3kwtwfz/foreignkey.gif)

Şimdi burada yaptığımız senaryoda tüm `Lessons `tablosunu listeledik ve bu tabloyu `Foreach ` ile döndük daha sonra dönerek  ders adı olan `item.LessonsName ` kolonunu çağırdık aynı zaman da` item.Teacher.TeacherName` ile Teacher tablosundan Teacher.Name kolonunu çağırıp ekrana yazdık veriyi çağırmak tablo bağlı ise bu kadar basit.


## Örnek Foreach İle Dönmeden Bağlı Kayıt Getirmek

![](https://i.ibb.co/NYVG3Bs/singleforeign.gif)

Burada yapmamız gereken mevzu aynı `where `ile veriyi istenilen id'de olan veriyi getirmek daha sonra bağlı olduğu tablo ile . şeklide gidip  veriyi getirmek.


![](https://i.ibb.co/NYVG3Bs/singleforeign.gif)
 
## Yazının Projesi
[MvcOrnek4EntityFramework](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek4EntityFramework)


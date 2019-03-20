### Adım Adım Mvc Serisi Hakkında 
Bu Bölümümüzde Öncelikle Asp.Net Mvc’ye geçmeden önce T-Sql Ve Database Kavramından Biraz Bahsedeceğim Burada ne çok ileri nede çok basic şeyler göreceğiz internette bir çok eğitim var ben genel olarak bizim işime yarayan şeyleri yazacağım çok detay arıyorsanız veya anlamadıysanız konu başlığı ile google'da ararsanız milyonlarca örnekler var ben sadece fikrinizin olmasını istediğimden seriye bu konuyu da eklemiş oldum.

### Sql Nedir ?

SQL, verileri yönetmek ve tasarlamak için kullanılan bir veritabanı yönetim sistemidir. SQL, kendisi bir programlama dili olmamasına rağmen birçok kişi tarafından programlama dili olarak bilinir. SQL herhangi bir veri tabanı ortamında kullanılan bir alt dildir. SQL ile yalnızca veri tabanı üzerinde işlem yapılabilir. 

### Veri Nedir ?
Bilgisayara girilen, bilgisayar tarafından saklanabilen ve işlenebilen her şeye veri denir
Veri saklamak ve duruma göre o verileri filtreli ve organize etmek için Sql'i kullanırız.

### Konularda Bilmemiz Gereken Ana Başlıklar

1. <b> Database(Veritabanı) Oluşturma (Create Database)</b>
1. <b> Tablo Oluşturma Ve Kolon Ekleme İşlemleri (Insert Update AlterTable)</b>
1. <b> Select Sorguları (Sum,Avg,Count,Like) </b>
1. <b>  Foreign Key Kullanımı (Tablo Birleştirme)</b>
1. <b> Foreign Key Kullanımı</b>
1. <b>  Join’li Select Sorguları </b>
1. <b> Temel Silme Komutları (Drop)</b>

***

### Öncelikle Database Nedir Ve Mantığı Nedir ?
* Database sizin bilgisayar veya sunucunuz da sınırsız oluşturabileceğiniz bir veri deposu diyebiliriz.
* Databaseler <b>tablolar</b> ile çalışır ilk oluşturduğunuzda boş bir yapı olur ve hiç tablo oluşmaz daha sonrasında sizin belirlediğiniz düzene göre <b>tablolar</b> oluşturursunuz.
* Her proje için ayrı ayrı database açmalıyız her şeyi tek bir database de yönetemeyiz.Sebebi tablo isimleri çakışabilir daha eksik gidebilir  tablo isimleri kafanızı karıştırır vs  o yüzden her projenizde  yeni bir database açıp temiz şekilde tablo oluşturunuz.

***
### Buradan sonra örnekler ile  devam edeceğim

***

## Database Nasıl Oluşturulur ?
Sql Temel olarak ingilizce kelimelerden oluşur ingilizceniz temel seviyede ise pek zorlanacağınızı düşünmüyorum.

Sql Management studio'yu açtıktan sonra serverimize bağlıyoruz daha sonra üst menüden <b> New Query'e  </b> tıklıyoruz.


 ![](https://i.ibb.co/84kYVdW/2.jpg)

`Create Database [DatabaseAdı]` dedikten sonra 

Alt kısımda  <b>Use</b> ile hangi database i kullanacağımızı soruyor bizde

Bizde SqlDers adlı Database'i kullanacağım  diyerek Use yazıyoruz


Eğer Use yapmadan devam ederseniz yaptıgınız hiç bir değişiklik sizin db'e kayıt olmaz 

![](https://i.ibb.co/QCLR8TT/1.png)

Şimdi bu kodları server'a işleyelim bakalım. 

<b> Burada iki farklı  yöntem var </b>
* Execute Butonu
* F5 Tuşu

Peki Execute butonu nerde derseniz ?

![](https://i.ibb.co/frxr5d3/3.jpg)

Şimdi bu oluşturduğumuz tabloyu server'a işleyelim edelim.

![](https://i.ibb.co/Pj3vSsw/4.jpg)

Gördüğünüz gibi  <b>"Commands completed successfully."</b> yazısı çıkıyorsa işlem tamamlanmıştır.



## Database'i Nerede Görebilirim ?
Database sol menüde <b>Databases</b> klasörü görünümlü tree'nin içindedir + ye basarak tüm databaseleriniz görebilirsiniz.


 ![](https://i.ibb.co/zRBb6vG/6.jpg)


#Burada küçük bir hatırlatma
Her derleme sırasında <b>F5</b>'e veya <b>Execute</b> direk basarsanız hata verecektir.
O yüzden kodun üzerini mouse ile seçip işlemimizi yapıyoruz.

Örnek:

![](https://i.ibb.co/Z6tnyz0/7.jpg)


***

# Tablo  Nasıl Oluştururuz ?
## Tablo Syntaxı

`Create Table Tablo İsmi (KolonAdı1 [Değişken] [İlk kolon Benzersiz Olmalı],Kolon2 [Değişken] )`   Şeklinde Oluşturulur.

Burada Değişken Olarak <b> string'in <b> karşılığı Nvarchar(Karakter Sayısı) Kullanıyoruz.

Sql'de string diye bir şey yoktur ama nvarchar onla aynı işi görür.

Sonrasında Değişkenler C# da ki gibi başta değil burada ilk olarak değişken adları başa yazılır.

![](https://i.ibb.co/zGZZWkx/8.jpg)

bu örnek ile basit sade bir tablo oluşturmuş oldum ve maouse ile sadece derleyeceğim yeri seçmiş oldum

<h5> Yukarıdaki Örneği tam anlamadıysanız ki muhtemelen anlamamış olabilirsiniz konu biraz Mvc'ye dayalı olacağından buraları <b>Lite</b> olarak geçeceğim burada yaptığınız örnekler sizi daha da değiştirecektir. Youtube ve ya Googledan 'Mssql tablo oluşturma yazarak örnekler arayabilirsiniz.' </h5>
  
 Burada birazcık ileri sıçramayı düşünüyorum çünkü çok fazla detaya girdim burada bize gerekli olan şeyler her zaman ilk kolonların <b>Benzersiz</b> olması gerekmekte bu <b>Entityframework</b> açısından çok önemli o yüzden ilk kolon her zaman <b> Primary key ve Identity</b> almalı.

Kolon Sayısını Her Seferinde Otomatik Arttırmak İçin  <b>Identity</b> kullanmalıyız.

## Identity Nedir Ne İşe Yarar ? 
Burada Şöyle Bir mantık var İlk Kolon Genel Olarak Id ‘ismi alır ve Birincil Kolondur ve Id veri ekledikte her seferinde artar 1 den başlayıp 2 -3-4 şeklinde gidebilir istersek 2 şer 2 şer arttırabilirsiniz bir çok seçenek var burada bunu Identity İle Yaparız

## Primary Key Nedir Ne İşe Yarar ? 
Benzersiz Yapı Oluşturma <b> Primary Key </b>
Mesela kayıtlar 1-2-3-4 diye giderken bir anda 4—5—6-4 şeklinde gitmemeli benzersiz olmalı o yüzden primary key ekleyerek o kolon sadeleştiriyoruz. Olan bir id bir daha tekrar edemiyor.

## Tablo Oluşturmada Örnek Senaryo
 <h3> Tablo Oluştururken Öncelikle Yapacağımız Senaryoyu Düşünüyoruz 
Şuanki Senaryomda Kullanıcı Hesapları Tutabileceğim Bir AppUser Tablosuna İhtiyaç Var 
Ve Ben Burada Istediğim Zaman  Kullanıcıyı Aktif Veya Pasif Olarak Sınırlayabileceğim Bir Tablo İstiyorum </h3>

Öncelikle Sqlde <b>Bool</b> değişkeni yoktur onun yerine <b>Bit</b> vardır o da <b>True</b> ve <b>False</b> değilde <b>1  </b> veya <b>0</b> döndürür. <b> bunu bilelim!</b>

## Kod
 ![](https://i.ibb.co/kHmNMQr/9.jpg)

***

### Veri Ekleme İşlemleri (Insert Into)
Şimdiki Senaryoda Yukarı Oluşturduğumuz Tabloya Veri Ekleyelim

<b>Insert İnto</b> İle Sqlde Veri Girişi Yapabiliriz Bize İlk Olarak Girilecek Kolonların İsimlerini İster Daha Sonra İse <b>Value</b> den Sonra Kaydedilecek Verilerin Format'ını Girmemizi İster.

## Örnek Syntax
`insert into [TabloAdı] (EklenecekKolon1,EklenecekKolon2,EklenecekKolon3) values (EklenecekKolon1değeri,EklenecekKolon2değeri,EklenecekKolon3değeri)`

Resimde gördüğünüz gibi İnsert into cümleciği tablo ismi kolonlar  ve values ile 2. Parantezde veriler girilir ve tek tırnak ile string'lere değer verilir virgül ile diğer alana geçilir.

Tablomuza ekleme yaptık ilk olarak insert into ekledik daha sonra hangi kolonlara ekleme yapacaksak onları virgül,virgül  şeklinde yazdık daha sonra values ile elimizde tek tırnak ile degerleri verdik en son kolon isactive mevzusu olduğundan oraya 1 yazdım yani aktif üye eklemiş oldum.

![](https://i.ibb.co/NSPgSrZ/10.jpg)

***


## Select İşlemleri 

Verileri çağırmak için Sql'de <b> Select sorguları</b> kullanılır <b>Select</b>  tablodan belirlediğiniz koşul varsa koşula göre yoksa tüm veriyi getirir ve listeler 

### Örnek Şimdi Tüm Eklediğimiz Veriyi Tabloda Görelim

## Kod
![](https://i.ibb.co/rxG1Y6d/11.jpg)

Burada <b>Select</b> veri getirmek için kullanılır <b>*</b> ise tüm kolonları getir anlamını içermektedir

<b>From</b> ise tablo adını temsil eder.

### Örnek Tablodaki Tüm Kolonları Değilde Sadece UserName Kolonunu Getiriniz.

![](https://i.ibb.co/6rZ1w36/12.jpg)

Burada <b>Select</b>'den sonra sadece kolon adını yazıp <b>From </b>tablo adı şeklinde kullanmış olduk

### Örnek Şimdi Bir de Sadece Kullanıcı Adı ve Şifre kolonlarını Getirelim

![](https://i.ibb.co/f4LH3zQ/13.jpg)

Burada <b>Select</b>'den sonra virgül virgül  yazacağımız kolonu ekliyoruz ve <b>From</b> hep aynı tablo adını istiyor.

### Şimdi Filtreleme Örneklerine Geçeceğimiz İçin Tabloma Biraz Veri Ekliyorum Rastegele Bir Şekilde 

![](https://i.ibb.co/t2XMbJc/14.jpg)

### Örnek AppUser Tablosunda Aktif Olan Üyeleri Getiren Bir Sorgu Yazınız

Burada <b>Where</b> kullanacağız <b>Where</b> datayı koşullara göre <b>filtrelemeye</b> yarar bir nevi if'e benziyor diyebiliriz
## Kod Ve Ekran Çıktısı

<b>Where</b> ile <b>IsActive</b> Kolonu = 1 ise yani C# 'a göre <b>true</b>  olan kolonları getir demek istedik.

Gördüğünüz gibi kayıt sayısı düştü pasif olan üyeler listelenmedi.

![](https://i.ibb.co/n8jVzpN/15.jpg)

### Örnek AppUser Tablosunda  UserId si 1  İle 3 Arasında Olan Üyeleri Getiren Bir Sorgu Yazınız.

<b>C# daki</b> <b> && </b>Operatörü Sql'de <b> And </b> Olarak Yazılır
## Kod Ve Ekran Çıktısı

Sql'de Birden fazla koşul var ise and operatörü kullanılır C# da olsa && kullanırdık ama burada <b> And </b> ile kullanmalıyız.

![](https://i.ibb.co/pvBqhQN/16.jpg)

### Örnek AppUser Tablosunda Kaç Adet Kayıt Vardır ? Bunu Listeleyiniz

Burada <b>Count</b>'u kullanacağız <b>Count</b> <b>Sayma</b> İşlemi Yapar.

## Kod Ve Ekran Çıktısı

<b>Counttaki Yıldız Tüm Kolonları Sayması Anlamına Gelmektedir.</b>

![](https://i.ibb.co/hMJn3fz/17.jpg)

### Örnek AppUser Tablosunda Kaç Adet Kayıt Vardır Bulunuz Ayrıca Kolon İsimini Kolon Adı Olarak Değiştiriniz.

bir üstteki örnektede aynı işlemi yapmıştık ancak kolon adı <b>(No colmn name)</b> olarak gelmişti.

<b>As</b> kullanarak kolon ismini değiştireceğiz. As Sql'de gelen kayıtlardaki kolonların ismini değiştirmeye yarar.

## Kod Ve Ekran Çıktısı

![](https://i.ibb.co/hXd8Tbv/18.jpg)


## Alter Table Konusu (Tabloya güncelleme)

Alter Table tablolar hazırlandıktan sonra veri girilmiş bir tablonuz var ve yeni bir kolon eklemeniz gerekiyor ise bu durumda Alter Table kullanarak işinizi çözebilirsiniz.

### Alter Table Syntaxı

`Alter table [Tablo Adı ] Add  [Kolon Adı ]Değişken`

## Kod Ve Ekran Çıktısı

Kolonumuza Age adlı bir kolon ekledim ve bu kolon yeni bir <b>Select </b> sorgusu attığımda gelmiş oldu.

![](https://i.ibb.co/n6qBCSn/19.jpg)


## Update  Konusu

<b>Update</b> Sql'de tablo ya yazılan olan verinin üzerine yazarak eksi veri ile yeni veriyi değiştirir ve güncelleme işlem yapmış olur.

## Update Syntaxı

`Update [Tablo Adı]  Set [Değişecek Değer]   Where [Koşul] `

### Örnek Gördüğünüz gibi bu seferde yaş alanı boş kaldı boş olan alanları şimdi tüm yaş alanlarını 20'ye Güncelleyelim


## Kod Ve Ekran Çıktısı

Buradaki  <b> Where ISNull</b> kolonundaki <b>Age</b> kolonu boş ise koşulu anlamına gelir

Not <b> Update yaparken koşul(Where) olmak zorunda değildir </b>

Gördüğünüz Sorgunun Dönüşünde Tüm Kayıtların Age Kolonu 20 Oldu.


![](https://i.ibb.co/gJFQfkj/20.jpg)


## Örnek AppUser Tablosundaki Kişilerin Yaşların <b>Toplamını</b> Getiren Sorgumuzu Yazalım

Burada <b>Sum </b> Kullanıyoruz Sum  Kolondaki sayısal Değerlerin Toplamını Yapar.

Not * koysaydım oraya çalışmazdı çünkü her tabloda sayısal bir değer yok

## Kod Ve Ekran Çıktısı

Tüm kişilerin yaş toplamı 140 çıkmış <b>As</b> ile de kolon adını değiştirmiş olduk.

![](https://i.ibb.co/GWWFzh6/21.jpg)


## Örnek  AppUser Tablosundaki Kişilerin Yaşlarının Ortalamasını Alan Sorgumuzu Yazalım

Bu sorguda <b>Avg </b>kullanacağız <b> Avg Sum </b> ile aynı mantıkta çalışır.

## Kod Ve Ekran Çıktısı

<b> Sum </b>  ile aynı mantıkta çalışır işlevi farklıdır Ortalama almak için kullanılır

![](https://i.ibb.co/9snJZ95/23.jpg)


## Foreign Key Konusu (Tablo Birleştirme)

Sql'de bazı veriler tek bir tablodan oluşmaz ve 1 veri  N sayıda tablolar ile bir birine bağlı olabilir

Foreign key tabloları bağlamak için kullanılır.

Öğrenme sebebimiz Mvc'ye başladığımızda EntityFramework'ün nimetlerinde yararlanmak için.

### Örnek Senaryo
Bir adet şehir ve bir adet ilçe tablosu düşünün istenilen senaryo 2 tablonun oluşması ve bu tabloların bir birine ait verilerinin tek bir sorguda gösterilmesi.

## Not

Buradaki En Önemli Konu Id mevzusu dataların bir birine bağlı olup olmadığını Kolonlardaki ilk tanımladığımız <b> Primary Key Ve Identity </b> Olan Kolonların <b>Idleri</b> ile anlayacağız.


İlk Olarak Şehir Tablosunu oluşturuyorum

Gayet normal bir biçimde tablomu oluşturdum <b>İdentity ve Primary Key</b> kesinlikle kullanıyoruz kullanmazsak <b>Entityframework</b>'e alışkanlıklarımız yatmaz ve ileride sıkıntılar yaşarız.


### City (İl) Tablosu

![](https://i.ibb.co/1mP2yX7/24.jpg)

### County (İlçe) Tablosu 

Bu tabloyu oluştururken aynı şekilde başlıyoruz CountyName (İlçe Adı) Ve En Son normal CityId yazıp sonrasında <b>References</b> ile  City(Şehir) tablomuza bağlıyoruz ve  <b>References</b> deki parantezlerin içerisine Bağladınız tablonun kolonun yazıyorsunuz ben CityId'yi bağladım.

Ana mantık şuan burada pek anlamayabilirsiniz ama <b>EntityFramework</b>'e geçince daha fazla anlaşılacak City tablosunda County tablosundaki kolondan veri alabilir olacağız.


## Kod

Yukarıda </b>Entityframework<b> ile ilgili anlattım ancak  Sql'de  <b>References</b> yazmadan da bağlayabilirsiniz <b> Join </b> ile  de çözersiniz  ama ileride EntityFrameWork kullandığımızda çalışmayacak :)

![](https://i.ibb.co/nLb4gxV/25.jpg)



## City Ve County Tablolarına Veri Ekledik

![](https://i.ibb.co/qkxDhn1/27.jpg)

* Tablolarımıza   <b>City</b> ve </b>County</b> tablolarına dataları ekleyelim
 *İlk olarak </b>City </b>tablosuna eklemeler yaptım 3 adet Şehir ekledim 
* Sonrasında County tablolarına <b>CityId</b> lerine göre 1,2,3 diyerek ilçeler ekledim

## Join Konusu (Bağlantılı Tablolardan Veri Çekme)

<b>Join</b> aslında bir <b>Select</b> sorgusudur  tek farkı birden fazla bir birine bağlı tablolardaki  verileri 1 kerede getirip istenilen düzene göre gösterebilir hesaplamalar yaptırabilir. Normal bir <b>Select</b> sorgusu kadar özgürsünüz.

## Join Sytaxı

`SELECT GösterilenKolon`
`FROM TabloAdı1 JOIN TabloAdı2 `
`ON TabloAdı1.KolonAdı = TabloAdı2.KolonAdı;`


## Şimdi Örnekten Gittiğim İçin City Ve County Tablolarını Getirelim

## Kod Ve Ekran Çıktısı

Gördüğünüz gibi 2 tabloda geldi biz burada 2 tabloyu ayrı ayrı getirdik bu şekilde hiç bir işimize yaramayacak ve CityId 1 yazıyor onu CityName olarak değiştirmeliyiz.

Biz direk <b>Join</b> İle Şehir ve İlçe adını getiren bir sorgu yazalım.

![](https://i.ibb.co/pRj2NYv/28.jpg)


#Örnek Join Kullanarak City Ve County Tablolarını Birleştiriniz CityName ve CountyName Kolonlarını Getirerek Listeleyiniz


## Kod Ve Ekran Çıktısı

Burada Formdan Sonra As kullandık çünkü as ile tablo ismini kısalttık çok uzun isimli tablonuz olursa ileride sürekli aynı tablo ismini yazıp . . gitmek zor oluyor bu yöntemi çok kısa isimli tablolarda bile alışkanlıktan dolayı kullanırız.

<b>On</b> ile İdleri Eşleşen kayıtları belirledik bir nevi <b>Where</b> deki bu  buna eşitse mantığı ile aynı çalışır.

<b>Join</b> ile <b>City</b> tablosuna gittik ve <b> on</b> ile eşleşen <b>Id</b>leri bağladık <b>County</b> tablosunda olan <b>CityId</b> ile <b>City</b> tablosundaki <b>CityId</b>'sini bağlamış olduk. Ve <b>City</b> tablosundan<b>CityName</b>'i ve <b>County</b> tablosundan <b>CountyName</b>'i  çağırmış olduk.

![](https://i.ibb.co/jRC3vwX/29.jpg)


## Son Olarak Delete Konusu

Sqlde genel olarak her delete mevzusunda genel olarak <b>Drop</b> Terimi Kullanılır

Örnek Database Silmek  <b>Drop Database [Databaseİsmi] </b>

Örnek Tablo Silmek <b>Drop Table [Tabloİsmi] </b>

 
## Tablodan Bir Kolon Silmek

Genel olarak Sql'de hiç bir tablo silinmez onun yerine  <b>IsActive</b> Kolonu Pasif'e düşer çünkü her data kıymetlidir ve önemlidir. Biz bir de tablo birleştirme vs şeyler yaptığımız için hiç bir şekilde kolon silmemeliyiz. Silersek bir çok sorun ile karşılabiliriz idler eşleşmez vs vs projeniz kullanılamaz bir hale gelebilir.


### Delete From Syntaxı
`Delete From [Tablo İsmi] where KolonID=[SilinecekIdNumarası]`

##Kod

![](https://i.ibb.co/C999ngc/30.jpg)


 
Buraya Kadar Okuduğunuz İçin Teşekkürler Herhangi Bir Soruda İletişime Geçebilirsiniz.

## Yazının Projesi (Sql Scripti)

<a href="https://github.com/furk4nyuksel/AdimAdimMVC/blob/master/SqlKonusuScript.sql">Buradan </a> Bulabilirsiniz



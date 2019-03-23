## Partital View Nedir ?

Layouta bağlı olmayan sadece düz html olan bir **View** düşünün ve o **View'ı** da istediğiniz  yerde çağırıp kullanabiliyorsunuz.

## Partital View Mantıksal Olarak Nasıl Çalışır ?

Controller Action biçimi  Normal **View** ile aynıdır tek farkı *View** oluştururken bu ** Partital Viewdır** olan seçeneği seçmeniz ve **return View()** değilde **return PartitialView()** şeklide döndürmeniz gerekmektedir. **Partital View'de** Title Layout gibi şeyler bulunmaz zaten bulunursa bir anlamı kalmış olmuyor.


## Partital View Kullanımı 

Layoutumuzun her sayfasında kategorilerin gözükmesini istiyorsak bunu **Partital View** ile yapacağız. Home Controller Oluşturup **Index Actionunun** **View'ını**  oluşturun Layoutun  hazır şablonu kullanacağız.

İlk olarak Index View'ını oluşturdum ki sayfayı görebilelim ve layout olarak bir şey seçmedik default gelen layoutu kullanacağız.

![](https://i.ibb.co/BqZZG45/1.jpg)

## Örnek) Northwind Databaseden Kategori Tablosunu Çekip Partital View Olarak Göstereceğiz

**EntityFramework** Modeli oluşturup **Instance** Aldık.

![](https://i.ibb.co/vdCJ5tp/2.jpg)

PartitalCategory adında bir **Action**  oluşturdum ve **Action**'u **PartitalViewResult** olarak yazdım hem **Partital View** olarak yazdım ve dönerken de **View** değilde **Partital View** olarak döndürdüm. Ve Veriyi View'a yazar gibi databaseden Kategorileri Liste halince çekerek içerisine attım.

![](https://i.ibb.co/0Br6DfB/3.jpg)

Şimdi **Partital View** döndüren **Actionumuza View** ekleyelim.

Burada `Create as Partital View` Seçeneğini seçip tamamlıyoruz yani bu **Partital Viewdir** diyoruz. Gördüğünüz gibi html sayfası bomboş ne layout ne **Viewbag.Title** hiç bir şey yok.

![](https://i.ibb.co/M8sQPQk/partital.gif)

## Şimdi Gelen Kategorileri Ekrana Buton Olarak Basalım

Gördüğünüz gibi **Html Action** link koydum ama basınca **Home Index'e** gidecek siz **Kategoriye** ürün gösterecekseniz kullanacağınız **Action ve Controller'i** eklersiniz.

![](https://i.ibb.co/Ryrs3xg/4.jpg)

## Html Action Nedir ?

**Html Action**  yazdığınız **Partital Viewleri** çağırmak için kullanılır. İçerisinde **Parametre olarak Action Adı Ve Controller Adı** alır.

***


Şimdi Partial View'i Layout'a uygun bir yere yerleştirdim ve aynı zamanda **Home Index Actionun'a** da **Html Action** İle eklemiş olduk.

![](https://i.ibb.co/b77K7N1/partital2.gif)


## Ekran Çıktısı

**Partital View**'i hem Layout'a hem de **Index Actionu'na** ekleyince sonuç bu şekilde oldu.

![](https://i.ibb.co/6B9WRJ2/5.jpg)


## Yazının Projesi

[MvcOrnek14PartitialViewKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek14PartitialViewKonusu)

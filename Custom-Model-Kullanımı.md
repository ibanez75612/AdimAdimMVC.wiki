## Custom Model Nedir?
**Custom Model** **Generic Collection** gibi çalışan aynı zamanda içerisinde istediğimiz farklı türden değişkenleri içerisine koyabildiğimiz bir yapıdır.

## Custom Model Nerelerde Kullanılır?

**Custom Model** genel olarak modeldan **View'a** birden fazla tablo olan içeriği **Controller** da çekip **View'a** tek bir şekilde **Model** yoluyla kullanmak için kullanılır. **Viewbag** büyük verilerde yüksek performanslı çalışmayacağı için **Custom Model** yöntemine yöneliriz.

Genel olarak bakarsak **Custom Model** ile hayal gücü ve beynimizin yettiği yere kadar değişik yöntemler de kullanabiliriz.

## Daha Önceki Konular Hakkında

Daha önceki konularda **EntityFramework Modeli** oluştururken tabloya göre tipler belirlemişti bizde aynısını kendi kafamıza göre yapacağız.

## Örnek) AppUser Adında Bir Model Oluşturun Ve İçerisine Gerekli Propertyleri Ekleyin

## Nasıl Custom Model Oluşturulur?

**Projemizde Models klasöründe sağ tıklayıp =>Add =>Class..'a tıklıyoruz.**

![](https://i.ibb.co/bQ8c7Nc/1.jpg)


**Class'ı** seçip isim veriyoruz ben **AppUserModel** adında bir _Class_ oluşturdum.  Siz istediğiniz isimi verebilirsiniz genel olarak **Custom Model** yazarsak adının sonuna **Model** ekleriz ki bir daha kullandığımızda anlamamız için önemli.

![](https://i.ibb.co/Fn9Mv7R/2.jpg)

Oluşturuduğumuz **Class'a Property** ekleyip olayı bitireceğiz.

**prop** tab tab yazarak direkt bizde default bir **Property** oluşturmuş oldu. Bizde kendimize göre değiştirmiş oluyoruz.

![](https://i.ibb.co/HYGHnN4/Custom-Model.gif)

**Home Controller** oluşturdum ve oluşturduğum **modeli** çağırıp **instance** alacağım ancak alırken hata verdi çünkü sınıfı bulamadı **alt + enter** yaptıktan sonra ekran böyle çıktı bu **Model** klasöründen geliyor dedi bende tamam dedim ve artık **instance** alabileceğim bir hale gelmiş oldu. Ve en üstte **using** kısmına **using MvcOrnek11CustomModelKonusu.Models;** eklenmiş oldu.

![](https://i.ibb.co/dP68jCz/1.jpg)

## Instance Alıp Kullanalım

Gördüğünüz gibi sanki **EntityFramework** de nasıl instance alıp veri ekliyorsak burada da her şey aynı.

![](https://i.ibb.co/KqZyXXD/3.jpg)


## List Alıp Yukarıdaki Modeli İçerisine Ekleyelim.

List oluşturup tipini **AppUserModel** den aldım. Ve **AppUserModel** tipinde listeoluşturmuş oldum.

![](https://i.ibb.co/Tkh7Gnn/4.jpg)



## Örnek 2 Model İle Birden Fazla Tabloyu Tek Seferde Sayfada Listelemek

### Northwind database'ini EntityFramework Olarak Ekliyoruz

# Custom Model

GetManyTableModel adında bir class Oluşturuyoruz içerisinde **Property** olarak çekmek istediğim tabloların ismini list olarak yazdım.

![](https://i.ibb.co/j8cZfDJ/5.jpg)

## Action

Daha sonra GetAll adında bir action oluşturdum ve **database'imi Default Constructor ile instance'ını almış oldum**

Daha sonra oluşturduğum **GetManyTableModel'in** **instance'ını** aldım ve database'den gelen sorguları içerisine atıp **Model** olarak **View'a** gönderdim.

![](https://i.ibb.co/LtHt69M/6.jpg)


## View 

Viewda **Modeli** çağırırken **Model** klasörün içinde olduğundan `ProjeAdı.Model.ModelAdı` şeklinde ilerlemeliyiz... 
Oluşturduğumuz modeli çağırmış olduk.

![](https://i.ibb.co/BZh9779/7.jpg)

Daha sonra **Modele** attığımız verileri dönerek **foreach** ile bir **html** tablo oluşturup içine basıyoruz 3 tablo eklediğim için hepsini ayrı ayrı **foreachler** ile yazıyorum.

![](https://i.ibb.co/h76GB7t/10.jpg)

## Görünümü 

Gördüğünüz gibi **foreachler** ile dönerek 1 **Model** de 3 tablo getirerek ekrana bastık ve böylece bu konuyu tamamlamış olduk sadece bu örnekler ile değil de bu konu ile ilgili bir sürü çeşit çeşit örnek yapılabilir. Ben temel olarak anlatmaya çalıştım.

![](https://i.ibb.co/M7qJ7hJ/9.jpg)


## Yazının Projesi
[MvcOrnek11CustomModelKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek11CustomModelKonusu)

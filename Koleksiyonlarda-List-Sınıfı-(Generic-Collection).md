<Center> Asp.Net Mvc'de Genel Olarak Koleksiyonlar Çok Fazla  Kullanılmaktadır Adım Adım Mvc Konusunda Başlamadan Önce Biraz Koleksiyonlar İle Isınıp Yolumuza Başlıyor Olacağız</Center>

### Kısaca Koleksiyonlardan Bahsedeyim
 C# da koleksiyonlar çıktığından beri Dizi vs kullanım sayısı çok azaldı ve koleksiyonlar gerçekten çok pratik ve kolay bir şekilde iş çözüyor o yüzden ilk konumuz koleksiyonlardan başlıyorum. Buradaki amaç birazcık Entityframework’e biraz da Mvcdeki temp nesne tutarken ki kolaylığın uyumunu sağlamak için koleksiyonlardan başlıyoruz.

### Konuda Gösterim Aracı Olarak Console Application   Tercih Edilmiştir

### Yeterlilik
Bu Konu için Temel C# ve Dizilerden  haberdar olmanız gerekmektedir.

### Not
Başlamadan kısa bir not bu konuda çok fazla detaya inilmemiştir  ısınmak amacı ile liste tiplerinde işlemler yapılmıştır koleksiyonlar bunlarla kısıtlı değildir

### Koleksiyon Ve Dizi Farkları
Koleksiyonlar dizilere göre bize daha fazla özgürlük verir. Çünkü koleksiyonlar içinde her türden nesne tutabiliriz. Ayrıca koleksiyonların boyutu sabit değildir. Eleman eklendikçe boyut dinamik olarak artar. Koleksiyonlar bize bunun gibi benzer avantajlar da verir. Konuyu işledikçe bu avantajları göreceksiniz.
 
 
### Koleksiyonların Yazılış Syntax'ı 
![Koleksiyon Listesi](https://i.ibb.co/gSy4Qj5/1.jpg)

Listeler görüldüğü gibi belirlediğiniz değişkene göre o tip’de (Object) değerler alır 


### String Bir Listeye Nasıl Eleman Ekleriz ?
Add() Metodu Kullanarak içerisine alacağı türden objeyi veririz 

![Eleman Eklemek](https://i.ibb.co/7t3zYm0/2.jpg)

### Şimdi İse Örnekler İle Devam Edeceğiz


## Örnek1: Bir string List oluşturun ve o List'e 10 adet random karakterler ekleyin ve onları listeleyin
<p>Burada Guid Kullanacağız Guid default olarak 30 karakterli random sayı rakam oluşturur ve Microsoft aynı makina'da o kodu bir daha oluşturmaz garantisi vermektedir. </p> </br>
Guid sytanxı ters biraz şeklinde yazılır
 Guid.NewGuid().ToString() şeklide   </br>
 

![Random Nesne Ekleme](https://i.ibb.co/T15wJKx/3.jpg)

**Kısa Açıklaması**:
İlk olarak değişkeni tanımladım (İnstance Aldım).
For ile 10 kere döndüm ve listeme Add() diye Guid() ile ekleme yaptım


![ekran görüntüsü](https://i.ibb.co/vYx0JGq/4.jpg)



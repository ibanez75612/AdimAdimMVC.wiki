## Başlangıç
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
"Add()" Metodu Kullanarak içerisine alacağı türden objeyi veririz 

![Eleman Eklemek](https://i.ibb.co/7t3zYm0/2.jpg)

### Şimdi İse Örnekler İle Devam Edeceğiz


## Örnek1: Bir string List oluşturun ve o List'e 10 adet random karakterler ekleyin ve onları listeleyin
<p>Burada Guid Kullanacağız Guid default olarak 30 karakterli random sayı rakam oluşturur ve Microsoft aynı makina'da o kodu bir daha oluşturmaz garantisi vermektedir. </p> </br>
Guid sytanxı ters biraz şeklinde yazılır

 Guid.NewGuid().ToString() şeklide   </br>
 
Kod:
![Random Nesne Ekleme](https://i.ibb.co/T15wJKx/3.jpg)

**Kısa Açıklaması**:
İlk olarak değişkeni tanımladım (İnstance Aldım).
For ile 10 kere döndüm ve listeme Add()'in içerisine Guid() ile ekleme yaptım.

## Ekran Çıktısı
![ekran görüntüsü](https://i.ibb.co/vYx0JGq/4.jpg)


***

## Örnek2: İnteger Tipinde Bir Liste Oluşturunuz ve Oluşturduğunuz Eleman Listesinin Elemanlarını Ekranda Gösterin ve Eleman Sayısını Bulunuz. Ve Rastgele Gelen Sayıları  Toplayınız 

**Burada "Count()"  ve  "Sum()" Metodunu Kullanacağız.**
**Sql Bilen Arkadaşlar Buraları Çok İyi Anlayacaktır.
Bilmiyor İseniz de Sql Mantığını Kavramış Olacaksınız**
Görüldüğü Şekilde 
* İnteger türünde list oluşturdum random sayı üretmek için bir değişken tanımladım
* Foreach ile dönüp sayıları ekrana yazdırdım daha sonrada 
* Listenin adı ve Count yazıp sayısını aldım 
* Burada  toplama ve sayma işlemi yaparken "Lambda"'yı göreceğiz sakın korkmayın objeleri tek tek döndüre döndüre yazmak yerine sum içerisinde lambda ile  (s=>s) yazarak  sayıları toplayacak ve sayılar toplanıp sonuçları ekrana verecektir.
**Lambdayı Bir Çok Yerde Kullanmış Olacağız**
## Kod
![Count Sum Kullanımı](https://i.ibb.co/RCzfHZt/5.jpg)

## Ekran Çıktısı
![ekran çıktısı](https://i.ibb.co/GWfj9yH/6.jpg)


***

## Örnek3: String tipinde bir list oluşturun ve içerisine guid kullanarak random karakterler ekleyin Ve random karakterler arasında içerisinde “A” geçen karakterleri bulunuz.


Bu Senaryoda <b> "Where()" </b> ,  <b> "Contains"'i </b> ve <b>  "ToList()" </b>'i Öğreneceğiz 
Where genelde Sql'de kullanılır ve yazdığınız filtreleme işlemine göre size data getirir.
Burada da aynı işi yapacak
Contains ise Sql'de Like ile Aynı işi yapar içinde geçenleri arar

## Kod
![](https://i.ibb.co/827SdDK/7.jpg)

##  Ekran Çıktısı

![Contanis örneği](https://i.ibb.co/nsFqBKc/8.jpg)

***

## Örnek4: Bir String Koleksiyonuna 50 adet eleman ekleyiniz  ve bu eleman listelerinde sadece 30 tanesi ekranda gösteriniz  ve ilk 20 elemanı atlayınız.

Burada Kullanacağımız Metodlar
<b>"Skip()" </b> ve <b> "Take()" </b> 
Skip Atlama işine yarar Skip(20) Yazarsak ilk 20 Elemanı Atlar
Take kaç tane eleman alacağı söylenirse o kadar elemanı getirir. Take(30) dersek 30 eleman gelir.
## Kod
![take ve skip örneği](https://i.ibb.co/pdNwNRZ/9.jpg)
<b> not '#endregion' kısmına takılmayınız o kodları gizlerken kullandığım şey onu görmezden gelin kendi denemelerinizde yazmayınız </b>

## Ekran Çıktısı

![](https://i.ibb.co/rsGwh0j/10.jpg)


***


## Örnek5:Bir adet String Liste Oluşturup İçersine 2 adet eleman ekleyin ve elemanların içerisinde "Tht" Geçiyormu Diye Arayın eğer geçiyorsa ekrana "Tht Geçiyor" yazsın geçmiyorsa "Tht geçmiyor" yazsın

Kullanacağımız Metod "Any()"
Any Where ile sorgu yapıldıktan sonra eğer bir kayıt döndürüyorsa true yada false döndürür kayıt dönüyorsa  "true" dönmüyorsa "false" döndürür
 
<b>Ayrıca liste oluştururken İnstance parantezinden sonra süslü parantez {} ile virgül virgül giderek de eleman ekleyebiliriz. </b>
örnek <b> {“Tht”,”ibanez75612”} </b>

## Kod

![Any kullanımı](https://i.ibb.co/C7qv1Vk/11.jpg)

## Ekran Çıktısı

![sonuç](https://i.ibb.co/4P1q8yv/12.jpg)


##Örnek6: Şimdiki ise string bir Liste'ye 3 adet eleman ekleyiniz ve onları foreach ile dönmeden tek tek gösteriniz
 
<b>Listemizi oluşturduk instance sırasında eleman ekledik daha sonra dizilerdeki gibi elemanı çağırdık </b>
## Kod
![](https://i.ibb.co/k2kLjpn/18.jpg)

## Ekran Çıktısı 

![ekran çıktısı](https://i.ibb.co/0qm6X4T/19.jpg)



## Yazının Projesi

[KoleksiyonList](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/KoleksiyonList)
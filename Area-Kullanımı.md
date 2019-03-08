## Area Nedir ?

Area proje içerisinde alt alan olarak geçer yani şöyle düşünün ana yapınız **Model View Controller** => **Area'yı** ayrı bir klasör olarak düşünün Aynı solition içerisinde **Area** Klasörünün içerisinde de **Model View Controller** vardır. Ve oda aynı işleri yapar urlden ulaşırken `siteismi.com/areaadı/Home/Index` şeklinde gidebiliriz.

## Area Nerelerde Kullanılır ?

Sitenizi tamamladınız admin paneli yapacaksınız admin panelini area bölümünde açabilirsiniz veya çok yönlü bir iş yapıyorsunuz 3 parça halinde ilerliyor ana kısım normal alanda diğerleri area içerisinde olabilir.

## Area Kullanırken Routing İşlemi

**Html Helper** kullanırken **Area'ya** yönlendirirken her seferinde  **Attribute** kullanım **Area="Areaİsmi"** ek olarak yazmak zorundayız.

## Area Nasıl Oluşturulur ?

Projemize Sağ Tıklıyoruz Add => Area Seçeneğini Seçiyoruz.

 ![](https://i.ibb.co/f8NvLFM/2.jpg)

Bir isim vermemiz gerekiyor ben admin adına bir **Area** oluşturuyorum

![](https://i.ibb.co/frQbsh1/3.jpg)

Gördüğünüz gibi **Area**   oluştu Areas klasörünün içerisinde Admin Adında klasör var içerisinde ise **Model View Controller** aynı yapı var kullanımı her şeyi ötekisi ile aynı bir tek routing işlemlerinde area **Attribute**'ü yazmak zorundasınız
![](https://i.ibb.co/9WYLCXQ/4.jpg)


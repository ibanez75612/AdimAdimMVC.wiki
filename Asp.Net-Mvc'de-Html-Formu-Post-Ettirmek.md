## Post Etmek Nedir ?

Post işlemi örnekle açıklarsak bir siteye girdiğinizde kayıt ol kısmına geldiniz ve  verileri girdiniz daha sonra o verileri doğru girdikten sonra en altta kaydet ok gibi bir buton olur o butona basınca formda girdiğiniz veriler belirlediğiniz <b>Controller ve Action</b>'a gelir ve daha sonra kayıt işlemini modele atıp modeli db'ye gönderip kullanıcıyı kayıt edebilirsiniz.


## Post İşlemi Nasıl Olur ?

İlk olarak bir html form oluşturursunuz yani textboxların olduğu bir alan daha sonra o formun <b>Viewdaki</b> <b>Front End</b>(html) kısmını yazdıktan sonra post Action'u yapmamız gerekir. <b>Post Actionu</b> şu işe yarar kullanıcı formdaki verileri doldurduktan sonra kaydet butonuna basınca verilerin geleceği alandır. 

## Html Tasarımım Ve Butonun Post Etme Özelliğini Tanımlarken  Neye Dikkat Etmeliyim ?

Form tasarlarken  genelde <b>Bootsrap Css </b> kütüphanesini kullanırız. Bu bizi bir çok işlemden <b>Responsive </b> yapıda kayma derdin vs kurtarır. Örnek kullanıcının formdaki tüm alanları doldurmasını istiyorsanız eğer yapacağınız iş html içerisine Required koymaktır.


 `<input class="form-control" name="text" type="text" required>`

Daha önemlisi html'de post ederken bir textbox'un değerini almak istersek o textbox'a `name `vermeliyiz `name `vermezsek o veri gelmez ve parametre olarak actionumuz'a null bir değer gelir.


## Örnek Htmlde bir kullanıcı kayıt formu oluşturunuz. ve bu kayıt formunu bir database'e yazınız EntityFramework ile gelen formu kayıt ediniz.


## Öncelikle Veritabanını Çözerek İşe Başlayalım


`Create Database PostMvc` Database oluşturdum.

`Use PostMvc` PostMvc Database'ini kullan demek istedim.

`Create table AppUser(AppUserId int identity Primary Key,UserName nvarchar(50),Password nvarchar(50),Email nvarchar(50),IsActive bit,IsDeleted bit)`  tablomu <b>EntityFramework'e</b> uygun şekilde oluşturdum.


## Daha Sonra Projemi Oluşturup Modelimi Ekliyorum 






## Dikkat Edilmesi Gereken Konular

Öncelikle Html de <b>input text</b> alanlarını yaparken bunlara <b>Name<b> vermeliyiz o nameleri action parametresinde çekeceğiz ve kullanacağız. 

Diğer bir husus post ederken form taginin eklemeyi unutmayın biz Mvcnin Helperları ile @Html.BeginForm şeklinde yazıyoruz bunu yazmazsak form hiç bir şekilde </b>action</b>'a gitmez dolaşıp dururuz :)

## Modelimi Oluşturdum 

![](https://ibb.co/x8TwcYr)


## Şimdi Bir Controller Ve İçerisinde Action Oluşturacağım

Unutmadan Post işlemi için bize 2 adet  <b>action</b> gerekiyor  sebebi 1.Action kullanıcıya <b>View</b>'i yani  görüntüyü gösterecek 2.Action ise <b>Post</b> için kullanılacak.

![](https://i.ibb.co/ZzBy9ZL/2.jpg)

Şimdi burada  gördüğünüz gibi view döndüren bir Register <b>actionu</b> açtım. Ona bir de <b>view</b> açacağım.

<b>View'a </b> geldiğimde bir html tasarımı oluşturacağım bunu da <b>bootstrap</b>'ın yardımı ile hızlı bir şekilde hem güzel bir görüntü yakalayarak yapacağız.


![](https://i.ibb.co/zm3Xt2p/3.jpg)

Gördüğünüz gibi klasik html bilgim ile bootsrap'ın classlarını kullandım burada dikkat etmeniz gereken şey textboxların <b>namelerini </b> kesinlikle vermeyi unutmuyoruz bu nameleri vermezsek actionda formda yazdığınız şeyi yakalayamazsınız null gelir. 

Ayrıca <b>required</b> kullanma sebebim eğer boş geçilmesini istemediğim bir  alansa izin vermiyor butona basınca kullanıcı lütfen bu alanı doldurun tarzından yazı çıkıyor.

Son olarak butonun <b>type'ı submit </b> olmalı <b>submit</b> olmazsa o buton çalışmayacak ve hiç bir iş yapmayacaktır.


![](https://i.ibb.co/8PSfGPy/4.jpg)

Gördüğünüz üzere tasarımımız ortaya çıktı boostrap sayesinde gayet şık bir görüntü elde ettik hiçte bir şey yapamdık zaten default tasarımda boostrap hazır geldiği için biz bir şey yapmadan sadece kütüphaneleri çağırıp kullandık.

## Şimdi Post Actionumuzu Yazalım 

![](https://i.ibb.co/v1rGjV9/5.jpg)   
Gördüğünüz gibi <b>Post Actionu'nuna</b> parametre verdim oda  <b>inputlar daki textbox'un  nameleri </b> bunları birazdan kullanıp database'e kaydedeceğiz.

Burada <b>Post Actionu'nu</b>  açmadan önce ilk <b>action'ın </b> hemen üstüne <b>[HttpGet]</b> ekliyorum bunun sebebi şimdi açacağım <b>Post Action'u</b> ile aynı isimde koyacağım için post metodumun başına <b>[HttpPost]</b> 'u ekliyorum. Eğer   <b>[HttpGet]</b> ve   <b>[HttpPost]</b> 'u eklemeseydim site açılırken hata verecekti çünkü ikiside aynı hangi <b>actiona </b> gireyim gibi bir şey diyecekti.



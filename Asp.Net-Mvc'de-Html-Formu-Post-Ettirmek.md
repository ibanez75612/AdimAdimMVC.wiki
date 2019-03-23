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

Öncelikle Html de <b>input text</b> alanlarını yaparken bunlara <b>Name<b> vermeliyiz o nameleri Action parametresinde çekeceğiz ve kullanacağız. 

Diğer bir husus post ederken form taginin eklemeyi unutmayın biz Mvcnin Helperları ile @Html.BeginForm şeklinde yazıyoruz bunu yazmazsak form hiç bir şekilde </b>Action</b>'a gitmez dolaşıp dururuz :)

### Modelimi Oluşturdum 

![](https://ibb.co/x8TwcYr)


## Şimdi Bir Controller Ve İçerisinde Action Oluşturacağım

Unutmadan Post işlemi için bize 2 adet  <b>Action</b> gerekiyor  sebebi 1.Action kullanıcıya <b>View</b>'i yani  görüntüyü gösterecek 2.Action ise <b>Post</b> için kullanılacak.

![](https://i.ibb.co/ZzBy9ZL/2.jpg)

Şimdi burada  gördüğünüz gibi view döndüren bir Register <b>Actionu</b> açtım. Ona bir de <b>view</b> açacağım.

<b>View'a </b> geldiğimde bir html tasarımı oluşturacağım bunu da <b>bootstrap</b>'ın yardımı ile hızlı bir şekilde hem güzel bir görüntü yakalayarak yapacağız.


![](https://i.ibb.co/zm3Xt2p/3.jpg)

Gördüğünüz gibi klasik html bilgim ile bootsrap'ın classlarını kullandım burada dikkat etmeniz gereken şey textboxların <b>namelerini </b> kesinlikle vermeyi unutmuyoruz bu nameleri vermezsek <b>action</b> da formda yazdığınız şeyi yakalayamazsınız null gelir. 

Ayrıca <b>required</b> kullanma sebebim eğer boş geçilmesini istemediğim bir  alansa izin vermiyor butona basınca kullanıcı lütfen bu alanı doldurun tarzından yazı çıkıyor.

Son olarak butonun <b>type'ı submit </b> olmalı <b>submit</b> olmazsa o buton çalışmayacak ve hiç bir iş yapmayacaktır.


![](https://i.ibb.co/8PSfGPy/4.jpg)

Gördüğünüz üzere tasarımımız ortaya çıktı boostrap sayesinde gayet şık bir görüntü elde ettik hiçte bir şey yapmadık zaten default tasarımda boostrap hazır geldiği için biz bir şey yapmadan sadece kütüphaneleri çağırıp kullandık.

## Şimdi Post Actionumuzu Yazalım 

![](https://i.ibb.co/v1rGjV9/5.jpg)   
Gördüğünüz gibi <b>Post Actionu'nuna</b> parametre verdim oda  <b>inputlar daki textbox'un  nameleri </b> bunları birazdan kullanıp database'e kaydedeceğiz.

Burada <b>Post Actionu'nu</b>  açmadan önce ilk <b>Action'ın </b> hemen üstüne <b>[HttpGet]</b> ekliyorum bunun sebebi şimdi açacağım <b>Post Action'u</b> ile aynı isimde koyacağım için post metodumun başına <b>[HttpPost]</b> 'u ekliyorum. Eğer   <b>[HttpGet]</b> ve   <b>[HttpPost]</b> 'u eklemeseydim site açılırken hata verecekti çünkü ikiside aynı hangi <b>actiona </b> gireyim gibi bir şey diyecekti.


![](https://i.ibb.co/5cjPCNh/6.jpg)

Gördüğünüz gibi <b>EntityFramework</b> ile kaydetme işlemini yazdım inputtdaki verileri parametre olarak aldım <b> şimdi tekrardan html kısma gelip formu <b>Action<b>'a bağlayacağız. </b>


![](https://i.ibb.co/yF246NY/post.gif)

<b>View'a </b> döndüğümde <b>Register Actionu'muza Post</b> edebilmemiz için  <b>`@using (Html.BeginForm("Register", "Home", FormMethod.Post)) `  </b> yani Html.Helper ile form tagi oluşturmuş olduk.,



` <form action="~/Home/Register" method="post"></form>` bu şekilde de post ettirebilirdik ancak bu şekilde  html yazmış olacaktı olası domain değişme veya proje bir klasör ileri gittiğinde yolda bir sıkıntı olabilirdi ancak <b>Html.Beginform </b> da böyle bir sıkıntı olmaz

buarada her <b> Html helper</b> kullanırken using kullanılmaz <b>using </b>işlemi 1 kere çalış ve sonra bir daha sunucuda bellekte yer bırakma anlamına gelmektedir.

## Şimdi çalıştırıp debug yöntemi ile sonucu görelim.

![](https://i.ibb.co/H4g7Pjm/SAVEPOST.gif)

burada gördüğünüz gibi <b>inputtan Name'e </b>verilen isimleri parametrede string olarak çağırınca textboxa yazdığımız veriler gelmiş oluyor.

Ayrıca sayfa bir yere yönlendirdi oda çalışmadı yönlendirme işlemini yapan  `return RedirectToAction("Index","Home");`
Home Controllerin Index <b>Action<b>'una Gitti. bizde olmadığı içinde o indexin  <b> View'ı </b> hata vermiş oldu. boş bıraktığımızda <b>required'ın boş alandaki kısımıda hata verdiğini gördünüz  </b>  benim bilgisayarım İngilizce olduğu için hata İngilizce patladı :)

## Konun Projesi

[MvcOrnek5PostKonusu](https://github.com/furk4nyuksel/AdimAdimMVC/tree/master/MvcOrnek5PostKonusu)


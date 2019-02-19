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





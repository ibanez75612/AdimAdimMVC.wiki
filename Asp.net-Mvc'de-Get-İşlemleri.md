## Get İşlemleri Nedir ?

Get işlemi herhangi bir Database veya veri kaynağından alınan verilerin okuma ve  gösterme işlemi şeklinde isimlendirilir.

## Asp.Net Mvc'de Nasıl Get İşlemi Yaparız ?

Asp.Net Mvc'de  Genel olarak büyük dataları Model'a atarak view içerisinde parametre olarak göndeririz küçük yer kaplamayan datalar da ise  <b>Viewbag</b> kullanılır.

İlk olarak istenilen sql sorgusu <b>Linq</b> ile yazılır daha sonrasında <b>action</b> da bir parametre alıyorsak onla filtreleriz ve o gelen veriyi ya model yoluyla view ile yollarız yada viewbag ile gönderip işi çözmüş oluruz.

##
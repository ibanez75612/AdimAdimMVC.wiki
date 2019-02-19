## Session Nedir ?

<b>Session</b> server tarafında tutulan <b>Object</b> verilerin belirlenen süre kadar tutulup sonra dispoze(dışarı atma) yolu ile kullanılmasıdır. <b>Session</b> böyle karmaşık bir tabir gibi durabilir ama olayın içine girdikçe hiçte karmaşık gelmiyor. Genel olarak default 40 dakika sonra silinir.

## Session Nerelerde Kullanılır ?

<b>Session</b> genel olarak küçük çaplı verileri tutmak için kullanılır.

Örnek verirsek bir siteye login oldunuz ve orada vakit geçirdiniz sonra yemek yapmaya gittiniz veya işiniz çıktı tekrar geldiğinizde siteden logininiz düştüğünü göreceksiniz. sebebi default olarak bir sunucunun <b>Session</b> tutma süresi 40 dakikadır bazı siteler bunu 20 dakika gibi rakamlara düşürür çok fazla user var ise eğer sunucunun kaynakları aşırı kullanıma gireceği için yüklenme yapmaması önlem olarak <b>Session</b> süresini düşürürler.




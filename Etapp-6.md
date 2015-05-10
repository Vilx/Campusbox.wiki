# Etapp 6

### 1.5 Andmete surumine
Kui kasutaja lisab item-i, siis kõigil kasutajatel, kellel leht lahti, muutub lehe footer'is olev number vastavalt lisatud item-ite arvule. Leht kontrollib iga sekundi tagant ega andmebaasis pole toimunud muudatusi.

campusbox.js 
     $(document).ready(function(){
        setInterval(ajaxcall, 1000);
        setInterval(datapush, 1000);
     });
     function ajaxcall()...
     function datapush() {
        $.getJSON("item/json", function (data) {
           $('#items').html(data);
     });
     }

### 5.1 Automaattestid
### 5.2 Jõudlustestid
Jõudlustestideks kasutasime online stress teste, täpsemalt - http://loadimpact.com/.

5 minuti jooksul tõsteti virtuaalkasutajate arvu kuni 50-ni (keskmiselt iga kuue sekundi tagant lisati järgmine virutaalkasutaja). Kõik testid läksid läbi. 
Load time oli virtuaalkasutajate arvu tõustes üsna stabiilne. 

![](https://github.com/Vilx/Campusbox/blob/master/Tests/tabel.PNG?raw=true)

![](https://github.com/Vilx/Campusbox/blob/master/Tests/pages.PNG?raw=true)

![](https://github.com/Vilx/Campusbox/blob/master/Tests/urls.PNG?raw=true)



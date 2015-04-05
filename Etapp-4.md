# Etapp 4

### 1.3. Agregeeritud andmete esitamine
Item_model.php, meetod count_user_items($userid):

    public function count_user_items($userid) {
        $this->db->select('*');
        $this->db->from('item');
        $this->db->where('userid', $userid);
        return $this->db->count_all_results();
    }

### 3.2. Meldimise (log in) järel näidatakse lehte, millele kasutaja soovis minna

Rakenduse osad, kus see funktsionaalsus on realiseeritud: kasutaja profiilid ja uue asja lisamine.

Skeem: ei ole sisse logitud > mingi kasutaja profiil > log in > soovitud kasutaja profiil.

Skeem: ei ole sisse logitud > uue asja lisamine > log in > uue asja lisamine.

### 1.4. Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
disable_button.js:

    function disable_signup()
    {
        document.getElementById("signup").className += " disabled";
    }
    
    function disable_login()
    {
       document.getElementById("login").className += " disabled"; 
    }

### 2.2. AJAX kasutamine
clock.js

    $(document).ready(function(){
        setInterval(ajaxcall, 1000);
    });
    function ajaxcall(){
        $.ajax({
            url: 'resources/gettime.php',
            success: function(data) {
                data = data.split(':');
                $('#hours').html(data[0]);
                $('#minutes').html(data[1]);
                $('#seconds').html(data[2]);
            }
        });
    }


### Lisaks sellele:

* Üleminek täiesti uuele raamistikule CodeIgniter 3 (on väljas alates 30.03.2015)
* Uus Bootstrap kujundus
* Otsing!
* Andmebaas on turvalisem, sest parooli salvestamiseks kasutatakse PHP funktsiooni password_hash()
* Kastutaja registreerimise ja asja lisamise kuupäeva salvestatakse andmebaasi (seda infot praegu ei kasuta)
* Lisatud .htaccess fail, mis võimaldab kasutada addressi campusbox.cs.ut.ee/index.php/controller/method asemel addressi campusbox.cs.ut.ee/controller/method
* Lisatud favicon.ico
* Seostatud uus domeen campusbox.ga
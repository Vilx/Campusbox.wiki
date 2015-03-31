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

Kuhu võib nii minna: teise kasutaja profiilid ja uue asja lisamine.

### Lisaks sellele:

* Uus raamistik CodeIgniter 3
* Uus Bootstrap kujundus
* Otsing!


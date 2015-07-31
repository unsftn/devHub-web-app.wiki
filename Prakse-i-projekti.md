### Praksa
Entitet **praksa** se sastoji od sledećih atributa:<br>
&nbsp;&nbsp;&nbsp;-naziv (String, unique)<br>
&nbsp;&nbsp;&nbsp;-datumPocetka (Date)<br>
&nbsp;&nbsp;&nbsp;-datumKraja (Date)<br>
&nbsp;&nbsp;&nbsp;-tehnologije ([String])<br>
&nbsp;&nbsp;&nbsp;-projekti ([String])<br>
&nbsp;&nbsp;&nbsp;-mentori ([String])<br>
&nbsp;&nbsp;&nbsp;-ucesnici ([String])<br>
&nbsp;&nbsp;&nbsp;-kandidati ([String])<br>
&nbsp;&nbsp;&nbsp;-lokacija (String)<br><br>
**Potrebne dorade:** Atribut **projekti** je potrebno realizovati kao niz referenci na šemu Projekat. Atributi **mentori**, **ucesnici** i **kandidati** su za potrebe ispitivanja CRUD funkcionalnosti entiteta "praksa" realizovani kao nizovi String-ova. U kasnijem razvijanju modela, ove atribute bi trebalo realizovati kao nizove referenci na entitet "Osoba". U entitetu "Osoba" iz tog razloga treba omogućiti mehanizam za memorisanje svih uloga pojedinačne osobe u svim praksama.  **Validacija prilikom unosa i izmene nije odrađena!**<br><br>
**Dodavanje/izmena prakse:** Projekti prakse se biraju selektovanjem 0, 1 ili više stavki u odgovorajućoj listi u okviru forme za dodavanje/izmeni prakse. Mentori, učesnici i kandidati se dodaju pomoću posebne forme koja se nalazi na stranici za dodavanje/izmenu prakse. Kada se izvrši submit na toj formi, mentor/učesnik/kandidat se dodaje u odgovarajuću listu glavne forme za dodavanje prakse i potrebno ga je naknadno selektovati kako bi ga forma prihvatila kao mentora /učesnika /kandidata prakse.

### Projekat
Entitet **projekat** se sastoji od sledećih atributa:<br>
&nbsp;&nbsp;&nbsp;-naziv (String, unique)<br>
&nbsp;&nbsp;&nbsp;-opis (Date)<br>
&nbsp;&nbsp;&nbsp;-sadrzaj (Date)<br>
&nbsp;&nbsp;&nbsp;-mentori ([String])<br>
&nbsp;&nbsp;&nbsp;-ucesnici ([String])<br>
&nbsp;&nbsp;&nbsp;-datumPocetka (Date)<br>
&nbsp;&nbsp;&nbsp;-datumKraja (Date)<br>
&nbsp;&nbsp;&nbsp;-linkRepozitorijuma (String)<br>
&nbsp;&nbsp;&nbsp;-komentari ([String])<br>
&nbsp;&nbsp;&nbsp;-status (String)<br><br>
**Potrebne dorade:** Atributi **mentori** i **ucesnici** su za potrebe ispitivanja CRUD funkcionalnosti entiteta "projekat" realizovani kao nizovi String-ova. U kasnijem razvijanju modela, ove atribute bi trebalo realizovati kao nizove referenci na entitet "Osoba". U entitetu "Osoba" iz tog razloga treba omogućiti mehanizam za memorisanje svih uloga pojedinačne osobe u svim projektima.  **Validacija prilikom unosa i izmene nije odrađena!**<br><br>
**Dodavanje/izmena projekta:** Mentori i učesnici se dodaju pomoću posebne forme koja se nalazi na stranici za dodavanje/izmenu projekta. Kada se izvrši submit na toj formi, mentor/učesnik se dodaje u odgovarajuću listu glavne forme za dodavanje projekta i potrebno ga je naknadno selektovati kako bi ga forma prihvatila kao mentora /učesnika projekta.
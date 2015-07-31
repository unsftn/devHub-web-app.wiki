* Odrađen CRUD za sve entiete: journals, article, comment, files, document, tags.
* Odrađen public deo za dodavanje tagova.(`packages/custom/tags/public`).
* Odrađen public deo za dodavanje članka. 
  <br/> **Poznati problemi**: 
        <br/>1. Ne postoji validacija ni za jedno polje.
        <br/>2. Snimanje se vrši u redosledu file -> document -> article, nije napravljena zaštita u slučaju da dođe da prestanka rada u nekoj od tačaka. (Npr. brisanje fajla ako dokument nije uspešno sačuvan).
        <br/>3. Nije urađeno hijerarhijsko uređenje snimljenih fajlova(Npr. da se fajl smesti u okviru foldera sa nazivom osobe koja ga je uploadovala)
        <br/>4. Nije urađen public deo za prikaz dodatog članka i izmenu.
  <br/> **Korišćene tehnolgije**: 
        <br/>1. Za fajl upload je koriščen [multer](https://github.com/expressjs/multer) na serverskoj strani a [angular-file-upload](https://github.com/nervgh/angular-file-upload) na klijentskoj. 
        <br/>2. Snimanje se vrši u redosledu file -> document -> article, nije napravljena zaštita u slučaju da dođe da prestanka rada u nekoj od tačaka. (Npr. brisanje fajla ako dokument nije uspešno sačuvan).
        <br/>3. Nije urađeno hijerarhijsko uređenje snimljenih fajlova(Npr. da se fajl smesti u okviru foldera sa nazivom osobe koja ga je uploadovala)



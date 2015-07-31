* Odrađen CRUD za sve entiete: journals, article, comment, files, document, tags.
* Odrađen public deo za dodavanje tagova.(`packages/custom/tags/public`).
* Odrađen public deo za dodavanje članka. 
  <br/> **Poznati problemi**: 
        <br/>1. Ne postoji validacija ni za jedno polje.
        <br/>2. Snimanje se vrši u redosledu file -> document -> article, nije napravljena zaštita u slučaju da dođe da prestanka rada u nekoj od tačaka. (Npr. brisanje fajla ako dokument nije uspešno sačuvan).
        <br/>3. Nije urađeno hijerarhijsko uređenje snimljenih fajlova(Npr. da se fajl smesti u okviru foldera sa nazivom osobe koja ga je uploadovala)
        <br/>4. Nije urađen public deo za prikaz dodatog članka i izmenu.
        <br/>5. WYSIWYG textarea ne radi.
  <br/> **Korišćene tehnolgije**: 
        <br/>1. Za fajl upload je koriščen [multer](https://github.com/expressjs/multer) na serverskoj strani a [angular-file-upload](https://github.com/nervgh/angular-file-upload) na klijentskoj. 
        <br/> Problemi na koje sam nailazio prilikom korišćenja angular dependecy-ja: 
              <br/>*   U app.js je na primer neophodno uraditi sledeće:  <br/>`   Article.aggregateAsset('js', '../lib/ng-file-upload/ng-file-upload.min.js', {
        absolute: false,
        global: true
    });` čime će odgovorajući `<script>` biti uvučen u stranicu. Ono što nikako nisam mogao da nateram da proradi je metoda `Paket.angularDepndecies()`. Workaround koji sam primenio je sledeći: 
`angular.module('mean.article', ['ngFileUpload'])`. 
* Nije odrađen public(angular) deo ni ža šta više. Zbog testiranja u nekim modelima je za tip obeležja upotrebljen String umesto reference.
# Meetup-i i predavanja

Cilj je bio omogućiti sledeće funkcionalnosti:
 - dodavanje, izmena, brisanje i pregled meetup-a
 - dodavanje, izmena, brisanje i pregled predavanja.

### Implementirane funkcionalnosti

Meetup i lectures pakete moguće je pronaći u projektu - unutar packages/custom foldera. Unutar oba foldera postoji public folder koji sadrži public i server foldere. Public folder odnosi se na frontend, a server folder na backend deo. 

Od funkcionalnosti je implementirano dodavanje, izmena, brisanje i pregled meetup-a i predavanja.
- Klikom na stavku Lista predavanja i Lista meetup-a u liniji menija moguće je dobiti pregled za svako predavanje i meetup. Takođe, za svako predavanje ili meetup je moguća izmena ili brisanje. 
- Klikom na stavku Dodaj predavanje i Dodaj meetup u liniji menija moguće je dodati novo predavanje ili meetup.

Predavanje se sastoji od naziva, opisa, linka, ključnih reči, predavača i prihvaćeno ( odnosi se na to da li je dato predavanje prihvaćeno, tj. da li može da bude prezentovano na nekom meetup-u). Meetup se sastoji od naziva, datuma održavanja, lokacije, spiska predavanja koji su planirani za neki meetup i liste komentara. 


### Potrebno doraditi

Validacija, autorizacija i autentifikacija nisu realizovane. Takođe su modeli pojednostavljeni. Ono što je potrebno promeniti i doraditi što se tiče:

**1. Modela predavanja**
  - ključne reči (tags) već postoje u drugom delu projekta ( deo koji se odnosi na blogove i časopise ). Pošto za sada u modelu predavanja nije omogućen unos ključnih reči sa frontend strane, potrebno je omogućiti korisnicima da taguju predavanja. Sa backend strane je potrebno promeniti tip keywords, jer je zasad to polje predstavljeno kao niz stringova. 
 - upotrebiti model osobe koji već postoji u drugim delovima projekta (seminari, praksa), i implementirati dodavanje predavača. Zasad je ovo ostavljeno korisnicima da unose kao string.


**2. Modela meetup-a**
  - za lokaciju bi trebalo da bude omogućeno korišćenje google maps-a, međutim ovo još nije implementirano. Unos lokacije je realizovan kao unos stringa.
  - nije omogućeno dodavanje komentara. Za ovo bi bilo potrebno kreirati novi paket comments, koji bi čuvao informacije za datum komentarisanja, autora...
 





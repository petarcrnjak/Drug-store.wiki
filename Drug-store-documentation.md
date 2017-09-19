## 1. Opis zadatka

Zadatak ovog projekta je bio napraviti web aplikaciju za lijekarnu sa različitim funkcijama. Podržava više tipova korisnika i prema tome svaki tip korisnika može vidjeti samo ono što je za njega predviđeno. Idemo redom:

1) Neregistrirani korisnik- može vidjeti početnu stranicu, javne dokumente kao o_autoru i dokumentacija te za odabranu kategoriju 3 lijeka kojima akcija najprije završava.

2) Registrirani korisnik- postaje registracijom i aktivacijom korisničkog računa. Dobiva puno veće ovlasti samom registracijom. Omogućeno mu je rezerviranje lijekova, pregled svojih računa te zahtjev za novom lozinkom.

3) Moderator- osim funkija koje ima i registrirani korisnik dobiva duznosti kao sto su definiranje lijekova za određenu kategoriju, definiranje njihovih akcija,upravljanje rezervacijama i vidi statistiku tko je što označio da mu se sviđa ili ne sviđa.

4) Administrator- uz sve ovo nabrojano, on ima najveće ovlasti i može vidjeti sve. Bavi se otključavanjem ili blokiranjem korisničkih računa, upravljanjem virtualnim vremenom i vidi statistike.

 
## 2. Opis rješenja

Sve što je trebalo napraviti u ovom zadatku je napravljeno kako je to zadano u uputama. Kod nekih je stvari bilo dozvoljeno više slobode pa se tablica mogla kreirati na način da zadovoljavaju potrebe zadanog funkcioniranja aplikacije. Veći dio funkcionalnosti radi pri ćemu su moguće neke sitnije greške poput prikaza greški koje nebi trebale biti ispisane ili se nisu dogodile.

 
## 3. Bitne odrednice projektnog rješenja (ERA model)

Era model
![era model](https://github.com/petarcrnjak/Drug-store/blob/master/img/era.png)
 
## 4. Popis i opis skripata, mapa mjesta, navigacijski dijagram

Navigacijski dijagram
![Navigacijski dijagram](https://github.com/petarcrnjak/Drug-store/blob/master/img/dijagram.png)

### Popis skripti s opisom:

* aktivacija.php - Skripta koja se poziva kada korisnik aktivira korisnički račun putem linka koji mu je došao preko emaila.

* aplikativnaStatistika.php -skripta koja nam omogučava da vidimo pregled sviđanja i ne sviđanja po nekom korisniku ili po lijekovima.

* baza.class.php - ovdje se nalaze funkcije koje se koriste za upravljanje podacima iz baze podataka. Prvenstveno se radi o select, insert, update, delete.

* definiranjeLijekova.php - omogućuje da prvo izaberemo kategoriju te nakon toga mozemo unesti novi lijek i njegovu cijenu.

* definiranjeAkcija.php - ovdje nam je omoguceno da odabirom neke od kategorija lijekova upišemo njegov id, kolko će posto biti lijek snižen i do kojeg će dana akcija vrijediti. Na kraju se upisuje u bazu u tablicu akcije.

* Dislike.php Like.php -dvije identične skripte koje ze pozivaju kada korisnik stisne na poveznicu sviđa mi se ili ne sviđa mi se. Ona u bazu zapisuje koji korisnik je što označio.

* dnevnik.php - osnovna funkcija je da omogućuje biranje datuma te ispiše sve aktivnosti koje su se dogodile na aplikaciji poput prijava,registracija i sl. Može filtrirati i za pojedinog korisnika.

* dokumentacija.html - sadrži sve potrebe podatke o ovom projektnom zadatku. index.php - naslovna stranica projekta, pristupa se neovisno o tome kojem tipu korisnika spadate.

* moji_racuni.php - sadrži prikaz svih izdanih računa nekog korisnika.

* o_autoru.php - sadrži osnovne podatke o autoru ovog zadatka.

* odjava.php- skripta koja omogućuje odjavu te time možete vidjeti samo ono što je dostupno neregistriranim korisnicima.

* otkljucavanje.php - skripta koja omogucuje da za određenog korisnika postavimo da mu je korisnički račun otključan ili ga zaključamo. Samim time dolazi korisniku mail s porukom radnje koju smo obavili.

* pomak.php - skripta koja služi da odaberemo pomak za vračanje vremena ili unaprijed.

* postaviVrijeme.php - dohvati pomak vremena koji smo odredili i onda ga sprema u bazu i tada aplikacija radi na novom virtualnom vremenu.

* potvrdaRezervacije.php - omogućuje da se za određenu rezervaciju status potvrdi ili se pak ona odbije.

* prijava.php- sadrži mogućnost prijave koja ovisno o tipu korisnika koji posjedujete otvara mnoge mogućnosti aplikacije koje nisu svima dostupne.

* registracija.php - omogućuje da se registrirate i time steknete pravo registriranog korisnika.

* rezervacija.php-omogućuje rezerviranja određenog lijeka neke kategorije.

* ukljuciSmarthy.php - potrebna skripta koja omogućuje da možemo dohvatiti predloške koje smo definirali.

* zaboravljena.php-ako korisnik zaboravi svoju lozinku, upisom maila stize mu na mail nova generirana lozinka.

* pcrnjak.css - sadrzi podatke o prikazu elemenata na ekranu.

* korisnici.php- ispis svih korisnika iz baze

 
## 5. Popis i opis koristenih tehnologija i alata

Za ovaj projekt koristio sam tehnologije: HTML, CSS, PHP, JavaScript

 
## 6. Popis i opis vanjskih (tuđih) modula/biblioteka i njihovo korištenje u skriptama i sl.

Od vanjskih kodova poslužio sam se primjerima iz labosa za dohvat i upravljanje virtualnim vremenom te sam ga preradio na način koji odgovara mojem projektu. Ostalo sam sve sam u potpunosti izradio.
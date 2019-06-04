# 1. Specifikacija zahtjeva

## 1.1. Uvod

Sljedeća potpoglavlja predstavljaju detaljnu specifikaciju zahtjeva prema IEEE Std 830-1998. Software Requirements Specifications.

### 1.1.1. Svrha

Svrha ovog specifikacije zahtjeva je detaljan opis funkcionalnosti aplikacije, odnosno zahtjeva koje aplikacija Ceenema mora ispuniti prema svojim korisnicima. Ciljani korisnici aplikacije su djelatnici i korisnici usluga kina.

### 1.1.2. Djelokrug

Glavni cilj aplikacije Ceenema je pomoć u obavljanju usluga kina. Da bi kino što bolje funkcioniralo treba mu sustav koji će mu biti potpora poslovanju. U aplikaciji postoje 4 vrste uloga: administrator, djelatnik, registrirani i neregistrirani korisnik. Administrator, odnosno voditelj kina definira filmove i unosi ih u bazu, te raspoređuju djelatnike po blagajnama. Djelatnici mogu izdavati karte i prodavati proizvode npr. grickalice, sokove za što bolji ugođaj gledanja filma. Registrirani korisnici su u mogućnosti iskoristiti mnoge usluge i posebne pogodnosti koje kino nudi, poput rezervacija karata za filmove, rezervacija proslava u kinu ili slično. Neregistrirani korisnici su u mogućnosti jedino recenzirati filmove. 

### 1.1.3. Reference

Pri izradi tehničke dokumentacije, okvirno smo pratili **IEEE Std 830-1998.** predloženu praksu za pisanje specifikacija zahtjeva softvera.

### 1.1.4. Pregled

Specifikacija zahtjeva je organizirana u tri dijela: uvod, opis i specifični zahtjevi, te je rađena prema IEEE praksi za pisanje specifikacija zahtjeva softvera. Neke kategorije iz norme nisu sadržane jer nije bilo potrebe za opisivanjem zbog toga što je projekt već jednostavan.

## 1.2. Opis

### 1.2.1. Perspektiva proizvoda

Ceenema se izrađuje kao novi samostalni sustav bez zahtjeva za integracijom s nekim drugim sustavom. Za funkcioniranje aplikacije potrebna je prethodno izrađena baza podataka na koju će se pohranjivati i dohvatati podaci. Aplikacija je namijenjena za desktop računala, te se sastoji od formi na kojima se prikazuju podaci i informacije krajnjem korisniku te pomoću kojih korisnik vrši specifične radnje i unosi odgovarajuće podatke.

### 1.2.2. Funkcionalnosti aplikacije

Aplikacija Ceenema je namijenjena organiziranijem vođenju poslovanja kina i pruža korisniku lakše snalaženje kroz naše usluge. U ovom dijelu specifikacije naveden je popis funkcionalnosti koje bi trebale biti omogućene korisniku aplikacije:

* **Registracija novog korisnika** - korisnik se mora registrirati ukoliko želi rezervirati usluge kina, inače neregistirani korisnik može samo recenzirati filmove unosom broja karte, za zaposlenike korisničke račune izrađuje administrator. U registraciji korisnik navodi sve bitne podatke poput: ime, prezime, e-mail, korisničko ime i lozinka. Registracijom korisnik može rezervirati usluge kina, a djelatnik može provjeriti ispravnost rezervacije, prodati uslugu ili vidjeti popis svojih poslova.

* **Prijava u sustav** - korisnik se prijavljuje u aplikaciju tako da unese svoje korisničko ime i lozinku. Podaci moraju biti ispravni. Nakon prijave, otvara mu se glavni izbornik ovisno o ulogi koju korisnik ima.

* **Dodavanje i uređivanje filmova iz baze filmova** - administrator nove filmovi se dodaje u bazu, a ukoliko dođe do greške pri unosu filma, postoji mogućnost uređivanja i brisanja filma iz baze. U bazu se unose svi bitni podaci o filmu poput: naziva, žanra, trajanja filma i slično.

* **Kreiranje rasporeda prikazivanja filmova** - prema planu kina, administrator definira raspored prikazivanja filmova tako da unosi datum, vrijeme i dvoranu gdje će se film izvoditi. Registrirani korisnik ima mogućnost vidjeti termine prikazivanja filmova, te na temelju toga može rezervirati film.

* **Raspoređivanje djelatnika po radnim mjestima** - radna mjesta u kinu su promjenjiva, stoga djelatnik mora imati na uvid kada i gdje mora raditi. Djelatnike raspoređuje administrator tako da unosi radna mjesta, datum i vrijeme od kad i do kad radi na tom radnom mjestu.

* **Pregledavanje statistika prikazivanja filmova i prodaje** - administrator ima na uvid sve recenzije i ocjene koje je obavio neki korisnik. Može vidjeti prosječnu ocjenu pojedinog filma. Osim toga, ima na uvid statistiku prodanih proizvoda i usluga, gdje može vidjeti koji su proizvodi najprodavaniji u određenom vremenskom razdoblju.

* **Prodaja karata i grickalica i sokova** - usluga koju djelatnik na blagajni obavlja korisnicima kina, ukoliko korisnici nemaju rezerviranu kartu. Djelatnik navodi sve proizvode i usluge koje korisnik želi, te se na temelju toga stvara račun. Djelatnik može prodati kartu filma jedino ako u to vrijeme prikazivanja postoji još slobodnih mjesta u dvorani.

* **Rezerviranje filmova i usluga kina** - usluga koju registrirani korisnik obavlja ako želi rezervirati neki film ili uslugu. Rezervacijom, korisnik dobiva rezervacijski kod koji korisnik navodi prilikom plaćanja usluge. Djelatnik provjerava da li je kod ispravan.

* **Iskorištavanje posebnih pogodnosti** - omogućavanje posebnih pogodnosti za korisnike kina. Primjerice, određeni popust za umirovljenike ili studente, klub vjernosti gdje najvjerniji korisnici dobivaju popust pri plaćanju usluge, određeni dan u tjednu kada svi imaju popust pri kupnju ili slično. Posebne pogodnosti unosi administrator u bazu, a djelatnik ih postavlja prilikom prodaje računa.

* **Recenziranje filmova** - nakon što korisnik odgleda film, unosom broja karte može napisati recenziju koja se prikazuje drugim korisnicima prilikom njihove rezervacije filma. Također, recenzije su vidljive i administratoru u statistici filmova.

* **Odjava iz sustava** - odjava registriranog korisnika iz aplikacije gdje se korisnika vraća na početni izbornik.

* **F1 pomoć** - pomoć pri radu s aplikacijom je uvijek dostupna korisniku pritiskom na tipku F1.

### 1.2.3. Korisnici aplikacije

Korisnici naše aplikacije su voditelji kina, djelatnici u kinu, te korisnici usluga kina. Prema tome smo u aplikaciji definirali četiri uloge korisnika: neregistrirani korisnik, registrirani korisnik, administrator i djelatnik.
* **Neregistrirani korisnik** - korisnik usluga kina, može jedino recenzirati filmove
* **Registrirani korisnik** - korisnik usluga kina, može vidjeti popis filmova I rezervirati karte
* **Djelatnik** - radnik u kinu na blagajni, može prodati karte (ukoliko postoji još slobodnih mjesta), prodati grickalice i sokove i provjeriti ispravnost rezervirane karte
* **Administrator** - voditelj kina, raspoređuje djelatnike po radnim mjestima, unosi filmove u bazu i raspoređuje filmove po dvoranama gdje će se prikazivati, vidi statistiku filmova na temelju recenzija i posjećenosti i vidi statistiku prodanih proizvoda

### 1.2.4. Ograničenja

Kao ograničenja i moguće probleme u radu s aplikacijom navodimo to što je za rad aplikacije potrebna internetska veza zbog pristupa centralnom poslužitelju baze podataka. Aplikacija je programirana za rad s Windows operacijskim sustavom, preporuka je Windows 10. Da bi se aplikacija mogla pokrenuti potrebno je imati instaliran .NET 4.5 Framework. Aplikacija je namijenjena za hrvatsko tržište, jer je napisana isključivo na hrvatskom jeziku.

### 1.2.5. Pretpostavke i ovisnosti

Za rad je potrebna stabilna, brza i stalna internetska veza zbog potrebe pristupa bazi podataka.

## 1.3. Specifični zahtjevi

### 1.3.1. Prenosivost

Aplikacija se može lako prenositi te je instalacija moguća na svim računalima s instaliranim operacijskim sustavom Windows.

### 1.3.2. Dostupnost

Aplikacija je dostupna nakon prijave u sustav. Aplikaciju je moguće instalirati na sva računala koja imaju instaliran operacijski sustav Windows.

# 2. Dijagram slučajeva korištenja

Prije konkretnije razrade samog projekta, potrebno je definirati osnovne slučajeve korištenja koji se žele realizirati aplikacijom. Na taj način se ukratko prikazuje što će aplikacija raditi, tj. na koji način će ona komunicirati s okolinom, odnosno njenim korisnicima.

Analiziranjem korisničkih zahtjeva i definiranjem funkcionalnosti odredili smo sljedeće slučajeve korištenja:
* Prijavljivanje u sustav
* Recenziranje filmova
* Rezerviranje filmova i usluga
* Iskorištavanje posebnih pogodnosti
* Prodaja proizvoda i usluga
* Upravljanje katalogom filmova
* Upravljanje rasporedom prikazivanja filmova
* Raspoređivanje djelatnika
* Pregledavanje statistika

Dijagram slučaja korištenja nam prikazuje način funkcioniranja cjelokupne aplikacije. Aplikacija započinje prijavom u sustav te svaki korisnik ima svoje korisničko ime i lozinku kojom se prijavljuje te na dijagram prikazuje da ovisno o tipu korisnika odnosno dali je korisnik administrator, djelatnik ili korisnik usluga kina omogućuju se određene opcije svakom korisniku.

Dijagrami sa slike predstavlja grafičku reprezentaciju slučajeva korištenja.
[![](https://i.imgur.com/yCF7EFH.png)](https://i.imgur.com/yCF7EFH.png)

# 3. Dijagrami aktivnosti i slijeda

U ovom poglavlju će biti prikazani dijagrami aktivnosti i slijeda. Dijagrami aktivnosti prikazuju poslovnu logiku unutar svakog slučaja korištenja i korake koje slijedi korisnik kada se slučaj korištenja realizira.Dijagrami slijeda prikazuju dinamičku suradnju između određenog broja objekata, odnosno prikazuju slijed poruka koje se šalju između objekata, te interakciju između objekata. Sastoje se od objekata prikazanih sa vertikalnom linijom života. Vrijeme prolazi silazno u dijagramu i dijagram prikazuje izmjenu poruka između objekata u vremenu prema slijedu funkcija. Poruke su prikazane strelicama između vertikalnih linija života.

## 3.1. Prodaja proizvoda i usluga

U glavnoj formi, nakon što djelatnik odabere opciju za prodaju proizvoda i usluga, inicijalizira se i prikazuje forma za prodaju proizvoda i usluga filmova. Odmah na početku se dohvaćaju podaci iz baze podataka: ime i prezime blagajnika koji prodaje uslugu i moguće popuste koje korisnik može ostvariti. Ukoliko korisnik kina ima rezervaciju, tada djelatnik unosi broj rezervacije. Ako broj rezervacije postoji u bazi, dohvaćaju se stavke koje je korisnik rezervirao i spremaju se u tablicu. Ako je broj rezervacije nepostojeći, ispisuje se poruka o pogrešnoj rezervaciji. Inače, ako korisnik nema rezervaciju, djelatnik mu može prodati proizvod i uslugu tako da unese naziv ili šifru stavke, te je spremanjem zapiše u tablicu. Nakon što djelatnik unese sve željene stavke, spremanjem računa se u bazi podataka kreira novi račun i spremaju se sve stavke tog računa.

[![](https://i.imgur.com/PFQ4VA1.png)](https://i.imgur.com/PFQ4VA1.png)

## 3.2. Rezerviranje filmova i usluga

U glavnoj formi, nakon što korisnik odabere opciju za rezerviranjem filmova i usluga, inicijalizira se i prikazuje forma za rezervaciju filmova i usluga. Prije toga se iz baze dohvaćaju sve moguće usluge i filmovi koje korisnik ima pravo rezervirati. Korisnik odabire usluge koje želi rezervirati, te spremanjem se one unose u bazu, a korisniku se ispiše poruka o uspješnoj rezervaciji. Nakon što se obavi rezervacija, forma se dealocira, te se korisnik vraća na glavnu formu.

[![](https://i.imgur.com/7BYfqEc.png)](https://i.imgur.com/7BYfqEc.png)

## 3.3. Recenziranje filmova

U glavnoj formi, nakon što korisnik odabere opciju za recenziranjem filmova, inicijalizira se i prikazuje forma za recenziju filmova. Korisnik može recenzirati film jedino ako ga je pogledao, dakle mora unijeti broj karte. Aplikacija provjerava da li je broj karte ispravan, tako što proslijedi broj karte u bazu. Ako broj karte nije valjan, korisnika se vraća na ponovni unos broja karte, inače korisnik ima pravo unijeti recenziju. Unosom recenzije, podaci se pohranjuju u bazu, te se ispisuje poruka o uspješnom recenziranju. Nakon što se obavi recenziranje, forma se dealocira, te se korisik vraća na glavnu formu.

[![](https://i.imgur.com/Bs7vOFp.png)](https://i.imgur.com/Bs7vOFp.png)

## 3.4. Pregledavanje statistika

Administrator može pregledavati statistike prodaje proizvoda i filmova. Opcijama za prikaz tih statistika se pristupa s dvije različite lokacije, no logika rada je ista. Nakon što se korisnik ulogira kao administrator, prilikom ažuriranja i pregleda trenutnih proizvoda i filmova može odabrati opciju za pregled statistike. Priliom odabira, najprije se inicijaliziraju forme za prikaz svih statistika s dohvaćanjem podataka iz baze za sve proizvode, odnosno sve filmove, te se takve forme prikazuju. Administrator tada može odabrati specifični proidvod ili film i unijeti razdoblje za koje želi prikaz, te se tada inicijaliziraju nove forme za specifične prikaze s podacima iz baze za specifični film ili proizvod, te se takvi izvještaji prikazuju. Iz toga se primjerice mogu vidjeti najprodavaniji proizvodi i filmovi i razdoblja s najvećom prodajom. Prilikom odabira novih opcija prikaza ili izlaska iz pregleda statistike, forme se dealociraju. 

[![](https://i.imgur.com/ZP4wRdG.png)](https://i.imgur.com/ZP4wRdG.png)


# 4. ERA model

Glavna svrha korištenja baza podataka jest trajno bilježenje svih potrebnih podataka koji su potrebni ili korisni za ispravan rad aplikacije. Na slici je prikazan ERA model koji opisuje našu problemsku domenu. Sastoji se od ukupno četrnaest tablica, od čega ih se devet odnosi na glavne entitete koji svi unutar svoje sheme sadrže jedinstveni identifikator, te su tako identifikacijski neovisni od ostalih tablica.

Kod tablica sa izvedenim entitetima, svi vanjski ključevi su postavljeni na cascade, tako da se promjenom ili brisanjem atributa u entitetskim tablicama iste promjene provode i na izvedenim tablicama. Kod svake tablice je navedena njena shema gdje su označeni primarni i vanjski ključevi, te tablice na koje vanjski ključevi vode.

[![](https://i.imgur.com/LL0LPGr.png)](https://i.imgur.com/LL0LPGr.png)

Neregistrirani korisnik može napraviti recenziju filma na temelju skenirane karte za određeni film  koju je prethodno kupio na blagajni. Na tome staju mogućnosti za ne registritanog korisnika. Registrirani korisnik može napraviti rezervaciju filma. U slučaju da je dvorana popunjena, karta za taj film u tom terminu se više ne može rezervirati. 

Iz recenzija se na temelju karata registriranih korisnika prati njihova aktivnost iz  koje se mogu ostvariti posebne pogodnosti poput popusta koje se prilikom kupnje novih karata mogu iskoristiti na blagajni i bilježe se kao stavka računa prilikom kupnje proizvoda ili usluga. Iz recenzija filmova se također prati statistika prikazivanja u koju se bilježi koji korisnik je za koji film u kojem terminu dao koju ocjenu. Uvid u statistiku ima admin koji iz toga može isčitati koji su filmovi najposjećeniji, te koje dvorane i koji termini su najaktualniji među kojim korisnicima. 

Administrator može ažurirati tablicu filmova, što znači dodati novi film ili uklonoti neki za koji je odlučeno da prikazivanje prestaje. Osim toga, raspoređuje koji film se kada prikazuje u kojoj dvorani i koji djelatnici tada čuvaju dvoranu. Kada se pojavi novi djelatnik, admin ga bilježi u sustav i određuje mu radno vrijeme. Admin može pristupiti i statistici prodanih proizvoda u kojoj su zabilježeni  svi prodani proizvodi i usluge, vrijeme prodaje, te cijene i količine. Iz toga je vidljivo kako bi se trebale obnavljati zalihe za koji proizvod ili koji film bi bilo dobro najviše prikazivati. 

Na stavku računa se prilikom svake kupovine proizvoda bilježe svi kupljeni proizvodi i usluge, a to su karte, pogodnosti, hrana i piće. U slučaju iskorištavanja posebne pogodnosti registriranog korisnika, to se isto bilježi na stavku računa, kao i sve cijene i količine koje su prodane. Naposlijetku se sve stavke zapisuju na račun gdje su navedeni ukupni iznos i vrijeme izdavanja. Djelatnici osim toga modu raditi i u dvoranama kao čuvari ili čistači, a njihovo raspoređivanje obavlja admin. 

# 5. Dijagram klasa

[![](https://i.imgur.com/mtsLAkU.png)](https://i.imgur.com/mtsLAkU.png)

# 6. Ostali implementacijski artefakti
## Wireframe

![Početni zaslon](https://i.imgur.com/AOZdwXk.png)

Slika 1. Početni zaslon


![Neregistrirani korisnik](https://i.imgur.com/9rZsfzB.png)

Slika 2. Neregistrirani korisnik može recenzirati filmove


![Registracija novog korisnika](https://i.imgur.com/w5Ujsei.png)

Slika 3. Registracija novog korisnika


![Prijava korisnika](https://i.imgur.com/bzTf8G2.png)

Slika 4. Prijava korisnika


![Upravljanje filmova i definiranje prikazivanja](https://i.imgur.com/Sua6SjM.png)

Slika 5. Upravljanje filmovima i definiranje prikazivanja (administrator)


![Definiranje posebnih pogodnosti](https://i.imgur.com/GI6lm70.png)

Slika 6. Definiranje posebnih pogodnosti (administrator)


![Mogućnosti koje djelatnik ima u aplikaciji](https://i.imgur.com/giRR097.png)

Slika 7. Mogućnosti koje djelatnik ima u aplikaciji


![Rezervacija usluga (registrirani korisnik)](https://i.imgur.com/kS4LERJ.png)

Slika 8. Rezervacija usluga (registrirani korisnik)

# 7. Podaci o testiranju

* Klasa Film

Kod klase Film smo testirali kako se ponašaju metode ProvjeriPostojanjeFilma() i ProvjeriPostojanjeFilmaPremaNazivu().

Metoda ProvjeriPostojanjeFilma() provjerava da li se prema zadanom ID u bazi podataka postoji film koji ima taj ID. Metoda će vratiti 0 ako ne postoji ili 1 ako postoji. Testirali smo da li će metoda vratiti 0 ako proslijedimo film koji ne postoji. Metoda je uspješno vratila 0 kao rezultat.

Metoda ProvjeriPostojanjeFilmaPremaNazivu() provjerava da li se prema zadanom nazivu u bazi podataka postoji film čiji naziv filma poklapa s tim dijelom. Metoda će vratiti broj pronađenih filmova. Testirali smo da li će metoda vratiti broj veći od 0 ako proslijedimo neki postojeći naziv filma. Metoda je uspješno vratila broj veći od 0 kao rezultat.

***

* Klasa Prijava

Kod klase Prijava smo testirali kako se ponaša metoda ProvjeriIspravnost().

Metoda ProvjeriIspravnost() provjerava da li prema zadanom korisničkom imenu i lozinci u bazi podataka postoji korisnik s tim imenom i lozinkom. Metoda će vratiti 0 ako ne postoji ili 1 ako postoji. Testirali smo da li će metoda vratiti 1 ako proslijedimo korisnika s pravilnim korisničkim imenom i lozinkom. Metoda je uspješno vratila 1 kao rezultat. Također, testirali smo da li će metoda vratiti 0 ako proslijedimo korisnika s pogrešnim korisničkim imenom i lozinkom. Metoda je uspješno vratila 0 kao rezultat.

***

* Klasa Proizvod

Kod klase Proizvod smo testirali kako se ponaša metoda ProvjeriPostojanjeProizvoda() i ProvjeriPostojanjeProizvodaPremaNazivu().

Metoda ProvjeriPostojanjeProizvoda() provjerava da li se prema zadanom ID u bazi podataka postoji proizvod koji ima taj ID. Metoda će vratiti 0 ako ne postoji ili 1 ako postoji. Testirali smo da li će metoda vratiti 0 ako proslijedimo film koji ne postoji. Metoda je uspješno vratila 0 kao rezultat.

Metoda ProvjeriPostojanjeProizvodaPremaNazivu() provjerava da li se prema zadanom nazivu u bazi podataka postoji proizvod čiji naziv proizvoda poklapa s tim dijelom. Metoda će vratiti broj pronađenih proizvoda. Testirali smo da li će metoda vratiti broj veći od 0 ako proslijedimo neki postojeći naziv proizvoda. Metoda je uspješno vratila broj veći od 0 kao rezultat.

***

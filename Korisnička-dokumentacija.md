# Početni izbornik

![](https://i.imgur.com/lpcHUWz.png)

Na slici se nalazi prikaz početnog zaslona prilikom pokretanja aplikacije. Na raspolaganju su tri mogućnosti: prijava, registracija i mogućnost recenziranja filmova. Klikom na gumb "Prijava" otvara se izbornik za prijavu u aplikaciju. Klikom na gumb "Registracija" otvara se forma za registraciju novog korisnika. Registracijom, korisnik dobiva ulogu korisnika kina koji može rezervirati karte. Registraciju novog djelatnika obavlja administrator. Klikom na gumb "Recenzija filma" otvara se izbornik za recenziju filma.Iz aplikacije se izlazi pritiskom na kućicu "X" koja se nalazi u gornjem desnom kutu ili pritiskom tipke ALT+F4 na tipkovnici. 

### Obavijest pri pokretanju aplikacije

![](https://i.imgur.com/GGwrihr.png)

Aplikacija Ceenema zahtjeva pristup internetskoj vezi zbog dohvaćanja i spremanja podataka u bazu podataka koja se nalazi na serveru. Stoga, aplikacija neće pravilno raditi bez stabilne internetske veze. Ukoliko pri pokretanju aplikacije se otkrije da nema internetske veze, ispisati će se obavijest kao na slici i odmah će se ugasiti aplikacija. 

## Prijava korisnika u sustav

![](https://i.imgur.com/4osvjir.png)

Prijava se obavlja tako da korisnik unese valjano korisničko ime i lozinku. Važno je da korisnik pritom unese ispravno korisničko ime i lozinku, inače će mu se ispisati greška i neće se moći prijaviti u sustav. Klikom na gumb "Prijavi se", aplikacija provjerava da li u bazi postoji korisnik pod unesenim korisničkim imenom i lozinkom, te na temelju uloge koju korisnik ima u aplikaciji otvara se početni izbornik. Klikom na gumb "Odustani", korisnik se vraća u prethodni glavni izbornik. 

## Registracija novog korisnika

![](https://i.imgur.com/prqvlGQ.png)

Na slici je prikazana forma za registraciju korisnika kina u sustav. Korisnik mora unijeti sve elemente koje se od njega traži: ime, prezime, korisničko ime, e-mail i lozinku. Kod korisničkog imena je važno da ne postoji već isto korisničko ime u bazi podataka. Kod e-maila je važno da bude pravilnog formata. Kod lozinke je važno da lozinka bude jaka (minimalno 8 znakova), te da lozinka i potvrda lozinke budu jednake. Ukoliko dođe do greške, ispisati će se na ekran zbog čega je nastala greška i zašto se registracija ne može obaviti. Nakon unosa svih ispravnih podataka, prikazuje se potvrdna obavijest za uspješnu registraciju, te se korisnik vraća na prethodni glavni izbornik. Klikom na gumb "Odustani", korisnik može odustati od registracije te se vraća na prethodni glavni izbornik. 


# Administrator
## Početni izbornik - administrator

![](https://i.imgur.com/NKTUhZt.png)

Nakon uspješne prijave s korisničkim računom koji je registriran kao administrator pojavljuje se pozdravna poruka i otvara se početni izbornik administratora. 

![](https://i.imgur.com/MozGArN.png)

Forma ima ukupno 5 gumbića od kojih se četiri odnose na izvršavanje akcija, a poslijednji gumb je za odjavu, te se prilikom na njega dešava povratak na formu za prijavu.
Pritiskom na gumb Uredi raspored otvara se forma koja omogućava unos, ažuriranje i brisanje podataka u kojima su navedene informacije o radu. 
Pritiskom na gumb filmovi otvara se forma gdje je moguće dodati, izmjeniti ili obrisati film koji će se prikazivati u kinu i pregledati statistiku filmova.
Pritiskom na gumb Ažuriraj djelatnike, otvara se forma za promoviranje odabranog registriranog korisnika u djelatnika i obrnuto.
Otvaranjem forme proizvoda moguće je dodati, ažurirati ili obrisati neki proizvod koji se prodaje na blagajni i pregledati statistiku prodanih proizvoda.

## Upravljanje filmovima

![](https://i.imgur.com/aZIybg9.png)

Na slici je prikazana forma za upravljanje filmovima. U središtu se nalazi tablica sa listom svih filmova koji se prikazuju u kinu. Filmove je moguće urediti, obrisati ili dodati u bazu podataka. Dodavanje filmova se obavlja tako da korisnik pritisne gumb "Novi film". 

![](https://i.imgur.com/dpXI2dY.png)

Tada se otvara forma za unos podataka o novom filmu kao što je prikazano na slici. Korisnik unosi naziv, trajanje, žanr i cijenu filma, te pritiskom na gumb "Spremi" aplikacija provjerava da li su podaci ispravno uneseni, te ako jesu oni se unose u bazu. Nakon toga, korisnik se vraća u formu ispisa filmova te vidi kako tablica s filmovima sada izgleda. 

![](https://i.imgur.com/3dWulNM.png)

Uređivanje filmova se obavlja tako da korisnik pritisne gumb "Uredi film". Tada se otvara forma za uređivanja podataka o filmu kao što je prikazano na slici. Korisnik može izmjeniti naziv, trajanje, žanr i cijenu filma, te pritiskom na gumb "Spremi" aplikacija provjerava da li su podaci ispravno uneseni, te ako jesu oni se unose u bazu. Nakon toga, korisnik se vraća u formu ispisa filmova te vidi kako tablica s filmovima sada izgleda. 
Brisanje proizvoda se obavlja tako da korisnik odabere željeni film u tablici, te pritisne gumb "Obriši film". Nakon potvrde brisanja, film se obriše iz baze. 

![](https://i.imgur.com/OHed6HV.png)

Pritiskom na gumb "Prikaži statistiku" prikazuje se statistika filmova kao na slici. Korisnik odabire vremenski raspon koji mora biti ispravan. Nakon odabira datuma raspona i klikom na gumb "Odaberi" prikazuje se lista filmova poredanih od najprodavanjijih do najmanje prodanih, te se prikazuje ukupan prihod po filmu. 
Korisnik pritiskom na gumb "Odustani" izlazi iz forme za upravljanje filmovima i vraća se u glavni izbornik za administratora.

## Ažuriranje djelatnika

![](https://i.imgur.com/5aMzqqK.png)

Slika prikazuje formu za ažuriranje djelatnika. Na lijevoj strani se nalazi lista svih registriranih korisnika, a na desnoj lista svih djelatnika. 

![](https://i.imgur.com/HgAeQ2v.png)

Odabirom određenog korisnika i klikom na gumb "Promoviraj u djelatnika", korisnik postaje djeatnik filma i moguće mu je dodjeliti raspored u formi "Uredi raspored" kojoj se pristupa s početne stranice administratora. U slučaju da želimo promovirati korisnika koji nije registriran, potrebno je najprije izvršiti registraciju kojoj se pristupa putem linka "Registracija". 

Ako korisnik želi maknuti djelatnika, odabire ga na desnoj listi i pritiskom na gumb "Ukloni djelatnika", djelatnik postaje registrirani korisnik, te se mu se više ne može dodijeliti raspored. 

Korisnik pritiskom na gumb "Povratak" gasi prikaz forme za ažuriranje djelatnika i vraća se u glavni izbornik za administratora.

## Uređivanje rasporeda

![](https://i.imgur.com/IPhwb1V.png)

Na slici je prikazana forma za uređivanje rasporeda djelatnika.

Za dodavanje nove instance rasporeda, potrebno je s padajućih izbornika odabrati željenog djelatnika, željeno rasno mjesto i vremenski period od-do. Kada je to učinjeno, pritiskom na gumb "Unesi", u tablici se pojavljuje novi unos.

Za brisanje rasporeda, korisnik odabire red tablice koji želi ukloniti i pritiskom na gumb "Obriši", on se briše iz baze podataka.

Za uređivanje željenog reda, potrebno ga je odabrati na tablici i željene dijelove promjeniti putem gornjih padajućih listi i unosa vremenskog perioda, te pritisnuti gumb "Uredi".

Pritiskom na gumb "Odustani", forma se zatvara i korisnik se vraća na početni izbornik administratora.

## Upravljanje proizvodima

![](https://i.imgur.com/LencAne.png)

Na slici je prikazana forma za upravljanje proizvodima. U središtu se nalazi tablica sa listom svih proizvoda koje postoje u bazi podataka. Proizvode je moguće urediti, obrisati ili dodati novi proizvod u tablicu. Dodavanje proizvoda se obavlja tako da korisnik pritisne gumb "Novi proizvod". 

![](https://i.imgur.com/UWouia2.png)

Tada se otvara forma za unos podataka o novom proizvodu kao što je prikazano na slici. Korisnik unosi naziv i cijenu proizvoda, te pritiskom na gumb "Spremi" aplikacija provjerava da li su podaci ispravno uneseni, te ako jesu oni se unose u bazu. Nakon toga, korisnik se vraća u formu ispisa proizvoda te vidi kako tablica s proizvodima sada izgleda. 

![](https://i.imgur.com/6vmz0aq.png)

Uređivanje proizvoda se obavlja tako da korisnik pritisne gumb "Uredi proizvod". Tada se otvara forma za uređivanja podataka o proizvodu kao što je prikazano na slici. Korisnik unosi novi naziv i cijenu proizvoda te pritiskom na gumb "Spremi" aplikacija provjerava da li su podaci ispravno uneseni, te ako jesu oni se unose u bazu. Nakon toga, korisnik se vraća u formu ispisa proizvoda te vidi kako tablica s proizvodima sada izgleda.
Brisanje proizvoda se obavlja tako da korisnik odabere u tablici proizvod koji želi obrisati, te pritisne gumb "Obriši proizvod". Nakon potvrde brisanja, proizvod se obriše iz baze. 

![](https://i.imgur.com/3TQn2rG.png)

Pritiskom na gumb "Prikaži statistiku" prikazuje se statistika prodanih proizvoda kao na slici. Korisnik odabire vremenski raspon koji mora biti ispravan, odnosno datum početka raspona ne smije biti poslije datum završetka raspona (inače aplikacija javlja obavijest o greški). Nakon odabira datuma raspona i klikom na gumb "Odaberi" prikazuje se lista proizvoda poredanih od najprodavanjijih do najmanje prodanih, te se prikazuje ukupan prihod po proizvodu.
Korisnik pritiskom na gumb "Odustani" gasi prikaz forme za upravljanje proizvodima i vraća se u glavni izbornik za administratora. 

# Djelatnik
## Početni izbornik - djelatnik

![](https://i.imgur.com/JtlqHoX.png)

Na slici je prikazan izgled forme nakon što se korisnik s ulogom djelatnika uspješno prijavi u sustav. Postoje tri mogućnosti: "Moj raspored" koji prikazuje popis poslova na temelju odabranog dana koje pojedini korisnik ima za napraviti, "Blagajna" koja omogućuje kreiranje novog računa i dodavanje novih stavki računa, te gumb "Odjavi se" čijim pritiskom se korisnik odjavljuje iz aplikacije te se vraća u početni prikaz aplikacije. 

## Raspored poslova

![](https://i.imgur.com/2WXWGKT.png)

Na slici je prikazan izgled forme "Moj raspored" koja prikazuje popis poslova koje djelatnik obavlja za određeni odabrani dan. Poslove za pojedinog djelatnika raspoređuje jedino administrator aplikacije. Prilikom odabira datuma, automatski se dohvaćaju podaci iz baze te se prikazuju u tablici. Pritiskom na gumb "Ispiši", ispisuju se podaci iz tablice tako da se kreira novi .pdf s podacima o radnom mjestu za odabrani dan. Pritiskom na gumb "Odustani", djelatnik se vraća u početni izbornik za djelatnika. 

## Rad s blagajnom

![](https://i.imgur.com/iaFcSoN.png)

Na slici je prikazana forma "Blagajna" koja omogućuje djelatniku da izda račun. Prilikom otvaranje forme automatski se zapiše trenutni datum, dohvati se novi broj računa i na temelju korisničkog imena djelatnika dohvati se njegovo ime i prezime. Djelatnik može unijeti broj rezervacije i tako provjeriti ispravnost broja rezervacije. Ako broj rezervacije nije pravilnog formata ili ako je broj rezervacije nepostojeći ili ako je broj rezervacije istekao javlja se poruka greške. Inače, u slučaju unosa ispravnog broja rezervacije u tablicu sa stavkama računa se unosi rezervirani film. Ukoliko korisnik nema rezervaciju, djelatnik mu može kreirati novu kartu ako postoji mjesta u dvorani. Nova stavka računa se kreira tako da djelatnik odabere koju vrstu stavke želi unijeti: novi film ili novi proizvod. Nakon odabira vrste, djelatnik može pretražiti stavku prema šifri ili prema nazivu. U slučaju neuspješne pretrage djelatniku se prikazuje poruka o neuspješnoj pretrazi. Inače, ako pretraga vrati jedan zapis, taj zapis se automatski unosi u polje za potvrdu, a ako pretraga vrati više od jednog zapisa otvara se nova forma za odabir filma ili proizvoda. 

![](https://i.imgur.com/RhtwHv6.png)

Nakon pritiska gumba "Odaberi", označeni proizvod ili film se zapiše u polje za potvrdu. Pritiskom gumba "Odustani", gasi se forma za pretragu. Pritiskom na gumb "Dodaj stavku" , unosi se nova stavka računa u račun te se izračuna cijena računa. Moguće je odabrati popust na kojeg kupac ima pravo, te nakon odabira popusta ponovno se izračuna cijena računa. Ukoliko je došlo do greške pri unosu stavki računa, svaku stavku je moguće obrisati tako da se u tablici označi stavka i pritisne gumb "Obriši stavku". Kod unosa novog filma, potrebno je odabrati termin prikazivanja filma. On se odabire nakon što djelatnik doda stavku novog filma. 

![](https://i.imgur.com/iLJwQZM.png)

Od mogućih budućih termina odabire se jedna od projekcija. Pri tome, ne može se odabrati projekcija ako nema slobodnih mjesta u dvorani za tu projekciju. Nakon što su sve željene stavke računa unesene klikom na gumb "Spremi račun", račun se sprema u bazu, te se poništava rezervacija (ukoliko je bilo rezervacije). 

![](https://i.imgur.com/KgPakpR.png)
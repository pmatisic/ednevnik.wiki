# 1. Uvod
[Petar Matišić]

## 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen evidentiranju o specijalističkom usavršavanju doktora medicine uz pomoć dnevnika rada. Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane Povjerenstva za mlade liječnike Hrvatske liječničke komore. Ciljana skupina specifikacije zahtjeva su: specijalizant, koji obavlja privatnu praksu kao doktor medicine kojem je na temelju prijedloga tijela, odnosno osoba iz članka 8. Pravilnika o spec. usavršavanju izdano rješenje ministra o odobrenju specijalizacije, zatim glavni mentor, koji je odgovoran za propisano provođenje cjelokupnog programa specijalističkog usavršavanja, te mentor, koji je odgovoran za točnost podataka u dnevniku rada doktora medicine na specijalističkom usavršavanju. Osim kao podloga za daljnji razvoj softverskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja (Ministarstvo zdravstva i Ministarstvo znanosti i obrazovanja) i izvođača (Hrvatske liječničke komore) pa ciljana skupina čitatelja uključuje i naručitelje.
Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu _IEEE 830-1998 Recommended Practice for Software Requirements Specifications_.

## 1.2. Opseg
Specijalizant ima obavezu svakodnevno voditi evidenciju rada na specijalizaciji u Knjižici o specijalističkom usavršavanju doktora medicine i u Dnevniku rada doktora medicine na specijalističkom usavršavanju. Ovo rješenje se odnosi na Dnevnik rada. Vođenje evidencija u fizičkoj knjižici je nepraktično zbog raznih redundancija. Potreba fizičkog kontakta s mentorom i glavnim mentorom kako bi odobrili i evaluirali rad specijalizanta je suvišna. e-Dnevnik za specijalističko usavršavanje dnevnika medicine (dalje e-Dnevnik) će se koristiti tijekom rada specijalizanta. Sve što se inače popunjavalo u Dnevnik rada pretvorit će se u digitalni oblik s novim sučeljem. Jednostavniji unos podataka s automatskim popunjavanjem polja poput današnjeg datuma i sl. Mentor i glavni mentor će u svakom trenu imati uvid u podatke unesene sa strane specijalizanta i moći će ga vrednovati od bilo gdje sa samo par klikova. Softversko rješenje ubrzat će proces bilježenja u dnevnik rada i osloboditi više vremena za stjecanje novih vještina.

## 1.3. Definicije, akronimi i skraćenice
_Specijalizacija_ jest oblik organiziranog stjecanja kompetencija prema propisanom programu koja se
može obavljati samo u ovlaštenim zdravstvenim ustanovama, trgovačkim društvima koja obavljaju
zdravstvenu djelatnost, odnosno kod ovlaštenih doktora medicine koji obavljaju privatnu praksu, a koji
ispunjavaju uvjete propisane člankom 4 ili 5 Pravilnika.  
_Program specijalizacije_ definira sadržaj i trajanje svih dijelova specijalističkog usavršavanja, popis
općih i posebnih kompetencija, uvjete koje moraju ispunjavati pravne i fizičke osobe za obavljanje
specijalističkog usavršavanja, obrazac praćenja napredovanja u stjecanju kompetencija, obrazac
praćenja obavljenih zahvata, a uključuje i poslijediplomski specijalistički studij za grane specijalizacije
kada je to Pravilnikom propisano.  
_Ishodi učenja_ obuhvaćaju iskaz o tome što specijalizant treba naučiti, razumjeti ili biti sposoban učiniti
nakon završenog programa specijalizacije.  
_Specijalizant_ jest doktor medicine kojem je ministar nadležan za zdravstvo (u daljnjem tekstu: ministar)
izdao rješenje o odobrenju specijalizacije i s kojim je zdravstvena ustanova čiji je osnivač Republika
Hrvatska, jedinica područne (regionalne) samouprave ili grad zasnovala radni odnos na neodređeno
vrijeme s probnim radom od šest mjeseci. Radni odnos specijalizant može zasnovati i u drugoj
zdravstvenoj ustanovi, trgovačkom društvu koje obavlja zdravstvenu djelatnost ili kod zdravstvenog
radnika privatne prakse. Specijalizant jest i doktor medicine koji obavlja privatnu praksu te doktor
medicine kojem je na temelju prijedloga tijela, odnosno osoba iz članka 8 ovog Pravilnika izdano
rješenje ministra o odobrenju specijalizacije.  
_Glavni mentor_ jest doktor medicine specijalist sa znanstveno-nastavnim ili stručnim zvanjem iste
specijalističke grane za koju se specijalizant usavršava ili doktor medicine specijalist iste specijalističke
grane za koju se specijalizant usavršava, s najmanje deset godina specijalističkog staža. Glavnog mentora imenuje ministar rješenjem o odobrenju specijalizacije. Glavni mentor može biti mentor istovremeno za najviše pet specijalizanata. Glavni mentor je odgovoran za propisano provođenje cjelokupnog programa specijalističkog usavršavanja.  
_Mentor_ jest doktor medicine specijalist iste specijalističke grane za koju se specijalizant usavršava s
najmanje pet godina specijalističkog staža. Mentora imenuje ministar rješenjem o odobrenju specijalizacije.  
**MZ** – Ministarstvo zdravstva  
**MZO** – Ministarstvo znanosti i obrazovanja  
**HLK** – Hrvatska liječnička komora

## 1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841  
2. Dokumenti opisa problemske domene 

# 2. Općeniti opis

## 2.1. Perspektiva proizvoda 
[Petar Matišić]

e-Dnevnik je zamišljen kao samostalno softversko rješenje koje je zamjena za postojeći sustav (temeljen na papirnatom dnevniku) za evidentiranja specijalističkog usavršavanja doktora medicine. Softversko rješenje bi trebalo sadržavati klijentsku aplikaciju koja će se izvoditi na računalu krajnjeg korisnika, dok bi baza podataka bila centralizirana zbog potrebe dijeljenja podataka između mentora. Izravna interakcija sa drugim sustavima koji nisu sastavni dio e-Dnevnika nije predviđena. S obzirom da je predviđen uvoz podataka o specijalizantima, postoji neizravna ovisnost prema dokumentima HLK.  
e-Dnevnik nema potrebu izravnog korištenja hardverskih ili komunikacijskih tehnologija. Predviđeno je da bilo kakva uporaba takvih resursa bude odrađena od strane operacijskog sustava ili “runtime” okruženja.

## 2.2. Funkcije proizvoda
[Mihael Kožul]

Budući korisnici softverskog rješenja e-Dnevnik očekuju od softvera sljedeće mogućnosti:
* Unos podataka o programu specijalizacije
* Ispunjavanje evidencije dnevnika aktivnosti, prikaza slučaja bolesnika te stručnih radova
* Omogućavanje odobravanja unosa u dnevnik aktivnosti i prikaza slučaja bolesnika
* Prikaz profila s potrebnim informacijama
* Predavanje zahtjeva za polaganje
* Evidentiranje i ocjenjivanje provjera znanja
* Pregled hijerarhijske strukture

## 2.3. Karakteristike korisnika 
[Petar Matišić]

Korisnici koji će koristiti softversko rješenje e-Dnevnik su specijalizanti, mentori i glavni mentori. S obzirom da će svi specijalizanti koristiti softver na isti način i imati istu razinu prava, možemo reći da postoji tri korisničke uloge – specijalizant, glavni mentor i obični mentor. Ipak, od svakog korisnika aplikacije će biti zatraženo da se prijavi u aplikaciju prije korištenja sa vlastitim korisničkim podacima, kako bismo mogli razlikovati koje bilješke je evidentirao svaki od korisnika. Svi korisnici aplikacije posjeduju naprednu razinu računalne i tehničke pismenosti.

## 2.4. Ograničenja
[Mihael Kožul]

S obzirom da softversko rješenje e-Dnevnik podrazumijeva rad sa privatnim izvještajima specijalizanata (ostvareni rezultati tokom specijalizacije) koji su podložni GDPR odredbama, potrebno je osigurati da samo ovlaštene osobe (oba tipa mentora) imaju pristup navedenim podacima. S obzirom na problemsku domenu i karakteristike rješenja, nije uočeno postojanje dodatnih ograničenja: ne radi se o sigurnosno kritičnoj domeni; interakcija s drugim sustavima nije izravna i ne utječe u značajnoj mjeri na razvoj samog softverskog rješenja; hardverske karakteristike današnjih računala su više nego dovoljne za rad sa softverom. Od izvođača se očekuje da razvoj softverskog rješenja e-Dnevnik bude u skladu sa dobrim praksama struke, međutim, naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade.

## 2.5. Pretpostavke i ovisnosti
[Petar Matišić]

Ishodi učenja usavršavanja specijalizacije doktora medicine je unaprijed definiran i nije podložan promjenama u tijeku specijalizacije, stoga se ne očekuju izvanredne izmjene zahtjeva. Također, u vremenskom periodu izrade softverskog rješenja e-Dnevnik se ne očekuju takve izmjene u odabranoj tehnologiji kakve bi izazvale promjene na razini softverskih zahtjeva.

## 2.6. Ostalo
[Petar Matišić]

Nema potrebe za elaboracijom dodatnih aspekata.

# 3. Specifični zahtjevi

## 3.1. Zahtjevi vanjskih sučelja
[Petar Matišić]

### 3.1.2. Hardversko sučelje
Kako bi se aplikacija mogla koristiti potrebno je računalo s Microsoft Windows operativnim sustavom iako ono nije specifično određeno. Pritom nam još nisu poznate informacije o općim hardverskim karakteristikama kao što je to brzina procesora i količina radne memorije.

### 3.1.3. Softversko sučelje
Aplikacija je realizirana pomoću Windows Forms App (.NET Frameworka). koristeći softver Microsoft Visual Studio 2022 i povezane biblioteke pri čemu je već spomenuto da ju je moguće izvršavati na računalima s Windows operacijskim sustavima.

### 3.1.4. Komunikacijsko sučelje
Aplikacija će komunicirati s poslužiteljem na kojem se nalazi baza podataka samo preko TCP protokola.

## 3.2. Funkcionalni zahtjevi

Tablica ispod detaljno opisuje o kojim se funkcionalnostima radi.

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | **Prijava** | Za pristupiti aplikaciji potrebno je imati autorizirane korisničke podatke koji su dani od ministarstva zdravsta | Petar Matišić
F02 | **Korisničko sučelje** | Omogućava navigaciju kroz cijelu aplikaciju uz sučelje koje je uvijek na ekranu i dodatno sučelje na početnom prikazu | Dorian Badel
F03 | **Mogućnost ispisa dnevnika** | Omogućava ispis cijelog dnevnika u formatu kako bi izgledao inače u papirnatom obliku | Mihael Kožul
F04 | **Prikaz evidencije stručnih radova iz područja specijalizacije** | Prikazuje i omogućava dodavanje novih stručnih radova | Tomislava Cafuk
F05 | **Prikaz evidencije prikaza slučaja bolesnika** | Prikazuje i omogućava dodavanje novih slučaja bolesnika. Mentor i glavni mentor također mogu odobriti slučajeve | Tomislava Cafuk
F06 | **Prikaz evidencije dnevnih aktivnosti** | Prikazuje i omogućava dodavanje novih aktivnosti. Mentor i glavni mentor također mogu odobriti aktivnosti  | Tomislava Cafuk
F07 | **Pregled profila** | Pristupanje i pregled osobnih i tuđih javnih informacija | Petar Matišić
F08 | **Pregled mentora i specijalizanata** | Glavni mentor može vidjeti sve mentore za koje je odgovoran | Dorian Badel
F09 | **Pregled događaja** | Mentori i glavni mentori mogu vidjeti i potvrditi sve aktivnosti, slučajeve bolesnika, provjera usvojenih znanja koje trebaju provjeriti ili ocijeniti za sve specijalizante | Dorian Badel
F10 | **Prikaz evidencije provjera znanja** | Glavni mentori mogu postaviti provjere znanja kao i pregledati sve obavljene provjere i ocijeniti ih | Mihael Kožul
F11 | **Podatci programa specijalizacije** | Služi za postavljanje minimalnih uvjeta i ishoda učenja za polaganje specijalizacije pojedinog programa | Petar Matišić
F12 | **Mogućnost predaje zahtjeva polaganja ispita** | Pristupnici sa ostvarenim uvjetima mogu zatražiti polaganje ispita | Mihael Kožul
F13 | **Prikaz evidencije bilješki** | Prikazuje i omogućava pregled i unos bilješki | Mihael Kožul

## 3.2.1. **Prijava** [Petar Matišić]
Svrha ove funkcionalnosti je prijava korisnika u sustav kako bi korisnik uopće mogao koristiti aplikaciju i sprječavanje neovlaštenog ulaska u aplikaciju radi zaštite korisničkih podataka.

### 3.2.1.1. **Opis**
Opcija omogućuje prijavljivanje korisnika u sustav unosom korisničkog imena i lozinke.
* **Korisnik**: Mentor/Specijalizant
* **Cilj**: Prijava korisnika u sustav kako bi mogao koristiti aplikaciju. Uz to pomoću ove funkcionalnosti prepoznaje se uloga korisnika temeljem registriranog korisničkog imena i lozinke tako da mu se prikazuje samo ono sučelje i funkcionalnosti korisne za odabranu ulogu.

### 3.2.1.2. **Osnovni scenarij**
1. Korisnik pristupa formi Prijava.  
2. Sustav prikazuje formu za unos podataka.  
3. Korisnik popunjava formu za unos podataka tako da unosi korisničko ime i lozinku pri čemu ne mijenja inicijalno neoznačeni potvrdni okvir (Checkbox) "Prikaži lozinku" tako da lozinka ostaje skrivena radi zaštite podataka.  
4. Klikom na gumb "Prijava" sustav provjerava jesu li unesena sva polja.  
5. Sustav provjerava postoji li korisnik s navedenim korisničkim imenom.  
6. Sustav provjerava je li zapisana lozinka točna.  
7. Korisnik je upisao ispravno korisničko ime i lozinku i sustav pokreće početnu stranicu koja sadrži sve funkcionalnosti uloge korisnika.  

### 3.2.1.3. **Alternativni scenarij**
3.a Korisnik je učinio lozinku vidljivom radi provjere zapisane lozinke označavanjem potvrdnog okvira (Checkbox) "Prikaži lozinku".

4.a Nisu popunjena sva polja i sustav prikazuje poruku o praznim poljima i vraća se na formu za unos podataka o prijavi s već popunjenim podacima.

5.a Korisnik je unio korisničko ime koje ne postoji i sustav prikazuje poruku o nepostojećem korisničkom imenu i vraća se na formu za unos podataka o prijavi s dotad popunjenim poljima korisnika.

6.a Korisnik je upisao točno korisničko ime, ali pogrešnu lozinku pa sustav prikazuje poruku o pogrešnoj lozinki i vraća korisnika na formu prijave za unos podataka s dotad već popunjenim poljima.

### 3.2.1.4. **Preduvjeti**
Korisnik nije prijavljen u sustav. Ovoj formi mogu pristupiti svi korisnici, ali kako bi se korisnik mogao uspješno prijaviti u aplikaciju potrebno je prethodno se registrirati i unijeti točne podatke o korisničkom imenu i prezimenu.

### 3.2.1.5. **Rezultati izvođenja**
Nakon uspješne prijave, sustav pokreće formu početne stranice i pripadajuće funkcionalnosti.

## **3.2.2. Detaljna specifikacija korisničkog sučelja** [Dorian Badel]

U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za _korisničko sučelje_.

### Opcije:

Klikom na gumb preusmjeriti korisnika na željenu lokaciju.
Prikaz svih mogućih destinacija uvijek vidljiv korisniku osim ako ih on zaželi sakriti.
U pogledu mentora i glavnog mentora prikazati popis najnovijih događaja.

### **3.2.2.1. Opis**

Uloga početnog zaslona je preusmjeriti korisnika na druge forme na jednostavan i pregledan način.

* **Korisnik**: Mentor/Specijalizant

* **Cilj** : Pregled svih mogućnosti s jednog zaslona. Preusmjeriti korisnika do njegovog cilja uz što manje klikova i što jednostavniju rutu.

### **3.2.2.2. Osnovni scenarij**

1.	Korisnik pristupa formi Početna.
2.	Sustav prikazuje potrebne gumbove i tablice podataka ovisno o ulozi korisnika.
3.	Korisnik odabire gdje želi ići
4.	Klikom na neki gumb (mentor također može kliknuti na jedan od događaja prikazan u tablici podataka) zatvara se ova forma i otvara se forma ovisno o kliknutom gumbu.

### **3.2.2.3. Alternativni scenarij**

nema ih

Unutarnja logika forme početnog zaslona bit će opisana _dijagramima aktivnosti_, _dijagramima slijeda_ i _dijagramom klase_. Napravljena su dva dijagrama aktivnosti i slijeda za lakše razumijevanje razlike između sučelja za pojedine uloge.

### **3.2.2.4. Preduvjeti**
Preduvjet je samo biti registriran korisnik. Forma sama ovisno o ulozi korisnika mijenja svoj izgled, dodaje ili uklanja gumbove.

### **3.2.2.5. Rezultati izvođenja**
Klikom na gumb otvara se nova forma i omogućava se korisniku daljnje korištenje funkcionalnosti aplikacije.


## **3.2.3. Detaljna specifikacija ispisa dnevnika** [Mihael Kožul]

U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za ispis dnevnika.
### 3.2.3.1. **Opcije**
Prikaz svih dnevnika te ispis odabranih.

### 3.2.3.2. **Opis**
Uloga ispisa dnevnika je prikazati korisniku sve vrste dnevnika na jednom mjestu na jednostavan i pregledan način te mu omogućiti ispis odabranih dnevnika u željenom fomatu.
* **Korisnik**: Specijalizant
* **Cilj**: Pregled svih dnevnika s jednog zaslona

### 3.2.3.3. **Osnovni scenarij**
1. Korisnik pristupa zaslonu za ispis dnevnika
2. Sustav prikazuje i učitava podatke za tablicu podataka
3. Korisnik pregledava podatke
4. Korisnik izabire željene tablice za ispis
5. Korisnik klikom na gumb za ispis ispisuje odabrane tablice

### 3.2.3.4. **Alternativni scenariji**
Nisu predviđeni alternativni scenariji za ovu funkcionalnost.

### 3.2.3.5. **Preduvjeti**
Korisnik mora biti verificiran, odnosno mora biti prijavljen u sustav kako bi imao mogućnost ispisa dnevnika.

### 3.2.3.6. **Rezultati izvođenja**
Nakon izvođenja cijelog scenarija korisnik je uspješno ispisao dnevnike te se vratio na zaslon gdje su prikazani svi dnevnici.

## 3.2.4.1. **Detaljna specifikacija Pregleda stručnih radova** [Tomislava Cafuk]

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Pregled stručnih radova koji je prikazan na detaljnim dijagramima slučaja korištenja sustava e-Dnevnika.

### 3.2.4.1.1. **Naziv**

FZ4. Pregledaj stručne radove

### 3.2.4.1.2. **Opis**

Slučaj korištenja Pregled stručnih radova mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Nakon što je aktiviran slučaj Pregled stručnih radova postoje dodatna proširenja koja omogućavaju brisanje, ažuriranje i dodavanje stručnih radova. 

### 3.2.4.1.3. **Korisnik** 
Specijalizant

### 3.2.4.1.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled stručnih radova
2. Sustav prikazuje tablicu s popisom stručnih radova u sustavu
3. Korisnik ima mogućnost pregledavanja, ažuriranja, brisanja i dodavanja novih stručnih radova

### 3.2.4.1.5. **Alternativni scenarij**

Nema alternativnih scenarija

Unutarnja logika Pregleda stručnih radova i njegovih proširenja brisanje, ažuriranje i dodavanje stručnih radova bit će opisani dijagramom aktivnosti te dijagramom slijeda.

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/strucni_radovi/UC.jpg)

### 3.2.4.2. **Detaljna specifikacija Ažuriranja stručnog rada**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Ažuriranje prikaza slučaja bolesnika koji je proširenje osnovnog slučaja korištenja Pregleda dnevnih aktivnosti.

### 3.2.4.2.1. **Naziv**

UC1. Ažuriraj stručni rad

### 3.2.4.2.2. **Opis**

Slučaj korištenja  Ažuriranje stručnog rada mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći ažurirati pojedini stručni rad.

### 3.2.4.2.3. **Korisnik**
Specijalizant

### 3.2.4.2.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled stručnih radova
2. Sustav prikazuje tablicu s popisom stručnih radova u sustavu 
3. Korisnik odabire stručni rad
4. Korisnik odabire ažuriranje stručnog rada
5. Sustav prikazuje formu za ažuriranje stručnog rada
6. Korisnik unosi podatke za ažuriranje stručnog rada
7. Korisnik sprema podatke za ažuriranje stručnog rada
8. Sustav prikazuje poruku o uspješno ažuriranom prikazu slučaja bolesnika

### 3.2.4.2.5. **Alternativni scenarij** 

Nema alternativnih scenarija.

### 3.2.4.3. **Detaljna specifikacija Brisanje stručnog rada**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Brisanje stručnog rada koji je proširenje osnovnog slučaja korištenja Pregleda stručnih radova.

### 3.2.4.3.1. **Naziv**

UC2.  Obriši stručni rad

### 3.2.4.3.2. **Opis**

Slučaj korištenja Brisanje stručnog rada mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno na istoj formi kao i pregled stručnih radova te će specijalizanti moći obrisati stručni rad uz pomoć gumba.

### 3.2.4.3.3. **Korisnik**
Specijalizant

### 3.2.4.3.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled stručnih radova
2. Sustav prikazuje tablicu s popisom stručnih radova u sustavu 
3. Korisnik odabire stručnog rada
4. Korisnik odabire brisanje stručnog rada
5. Sustav prikazuje poruku o uspješno obrisanom stručnom radu

### 3.2.4.3.5. **Alternativni scenarij**

Nema alternativnih scenarija.

### 3.2.4.4. **Detaljna specifikacija Dodavanje novog stručnog rada**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Dodavanje novog stručnog rada koji je proširenje osnovnog slučaja korištenja Pregleda stručnih radova.

### 3.2.4.4.1. **Naziv**

UC3. Dodaj stručni rad

### 3.2.4.4.2. **Opis**

Slučaj korištenja Dodavanje novog stručnog rada mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći dodati nove stručne radove.

### 3.2.4.4.3. **Korisnik**
Specijalizant

### 3.2.4.4.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled stručnih radova
2. Sustav prikazuje tablicu s popisom stručnih radova u sustavu 
3. Korisnik odabire dodavanje novog stručnog rada
4. Sustav prikazuje formu za dodavanje novog stručnog rada
5. Korisnik unosi podatke za dodavanje stručnog rada
6. Korisnik sprema podatke za dodavanje novog stručnog rada
7. Sustav prikazuje poruku o uspješno unesenom novom stručnom radu

### 3.2.4.4.5. **Alternativni scenarij**

Nema alternativnih scenarija.

## 3.2.5.1. **Detaljna specifikacija Pregleda prikaza slučajeva bolesnika** [Tomislava Cafuk]

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Pregled prikaza slučajeva bolesnika koji je prikazan na detaljnim dijagramima slučaja korištenja sustava e-Dnevnika.

### 3.2.5.1.1. **Naziv**

FZ5. Pregledaj prikaze slučajeva bolesnika

### 3.2.5.1.2. **Opis**

Slučaj korištenja Pregled prikaza slučajeva bolesnika mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Nakon što je aktiviran slučaj Pregled prikaza slučajeva bolesnika postoje dodatna proširenja koja omogućuju brisanje, ažuriranje i dodavanje prikaza slučajeva bolesnika.

### 3.2.5.1.3. **Korisnik**
Specijalizant

### 3.2.5.1.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled prikaza slučajeva bolesnika
2. Sustav prikazuje tablicu s popisom prikaza slučajeva bolesnika u sustavu
3. Korisnik ima mogućnost pregledavanja, ažuriranja, brisanja i dodavanja novih prikaza slučajeva bolesnika

### 3.2.5.1.5. **Alternativni scenarij**
Unutarnja logika Pregleda dnevnih aktivnosti i njegovih proširenja brisanje, ažuriranje i dodavanje dnevnih aktivnosti bit će opisani dijagramom aktivnosti te dijagramom slijeda.

Nema alternativnih scenarija

Unutarnja logika Pregleda prikaza slučajeva bolesnika i njegovih proširenja brisanje, ažuriranje i dodavanje prikaza slučajeva bolesnika bit će opisani dijagramom aktivnosti te dijagramom slijeda.

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/slucajevi_bolesnika/UC.jpg)

### 3.2.5.2. **Detaljna specifikacija Ažuriranja prikaza slučaja bolesnika**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Ažuriranje prikaza slučaja bolesnika koji je proširenje osnovnog slučaja korištenja Pregleda dnevnih aktivnosti.

### 3.2.5.2.1. **Naziv**

UC1. Ažuriraj prikaz slučaja bolesnika

### 3.2.5.2.2. **Opis**

Slučaj korištenja  Ažuriraj prikaz slučaja bolesnika mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći ažurirati prikaz slučaja bolesnika.

### 3.2.5.2.3. **Korisnik**
Specijalizant

### 3.2.5.2.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled prikaza slučajeva bolesnika
2. Sustav prikazuje tablicu s popisom prikaza slučajeva bolesnika u sustavu
3. Korisnik odabire prikaz slučaja bolesnika
4. Korisnik odabire ažuriranje prikaza slučaja bolesnika
5. Sustav prikazuje formu za ažuriranje prikaza slučaja bolesnika
6. Korisnik unosi podatke za ažuriranje prikaza slučaja bolesnika
7. Korisnik sprema podatke za ažuriranje prikaza slučaja bolesnika
8. Sustav prikazuje poruku o uspješno ažuriranom prikazu slučaja bolesnika

### 3.2.5.2.5. **Alternativni scenarij**
Ukoliko je prikaz slučaja bolesnika već odobren od strane mentora, više se ne može ažurirati. Sustav prikazuje poruku i ne dopušta ažuriranje prikaza slučaja bolesnika.

### 3.2.5.3. **Detaljna specifikacija Brisanje prikaza slučaja bolesnika**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Brisanje prikaza slučaja bolesnika koji je proširenje osnovnog slučaja korištenja Pregleda prikaza slučajeva bolesnika.

### 3.2.5.3.1. **Naziv**

UC2.  Obriši prikaz slučaja bolesnika

### 3.2.5.3.2. **Opis**

Slučaj korištenja Brisanje prikaza slučaja bolesnika mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno na istoj formi kao i pregled prikaza slučajeva bolesnika te će specijalizanti moći obrisati prikaz slučaja bolesnika uz pomoć gumba.

### 3.2.5.3.3. **Korisnik**
Specijalizant

### 3.2.5.3.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled prikaza slučajeva bolesnika
2. Sustav prikazuje tablicu s popisom prikaza slučajeva bolesnika u sustavu
3. Korisnik odabire prikaza slučaja bolesnika
4. Korisnik odabire brisanje prikaza slučaja bolesnika
5. Sustav prikazuje poruku o uspješno obrisanom prikazu slučaja bolesnika

### 3.2.5.3.5. **Alternativni scenarij**
Ukoliko je prikaz slučaja bolesnika već odobren od strane mentora, više se ne može obrisati. Sustav prikazuje poruku i ne dopušta brisanje prikaza slučaja bolesnika.

### 3.2.5.4. **Detaljna specifikacija Dodavanje novog prikaza slučaja bolesnika**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Dodavanje novog prikaza slučaja bolesnika koji je proširenje osnovnog slučaja korištenja Pregleda prikaza slučajeva bolesnika.

### 3.2.5.4.1. **Naziv**

UC3.  Dodaj prikaz slučaja bolesnika

### 3.2.5.4.2. **Opis**

Slučaj korištenja Dodavanje novog prikaza slučaja bolesnika mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći dodati nove prikaza slučaja bolesnika.

### 3.2.5.4.3. **Korisnik**
Specijalizant

### 3.2.5.4.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled prikaza slučajeva bolesnika
2. Sustav prikazuje tablicu s popisom prikaza slučajeva bolesnika u sustavu
3. Korisnik odabire dodavanje novog prikaza slučaja bolesnika
4. Sustav prikazuje formu za dodavanje novog prikaza slučaja bolesnika
5. Korisnik unosi podatke za dodavanje prikaza slučaja bolesnika
6. Korisnik sprema podatke za dodavanje novog prikaza slučaja bolesnika
7. Sustav prikazuje poruku o uspješno unesenom  novom prikazu slučaja bolesnika

### 3.2.5.4.5. **Alternativni scenarij**

Nema alternativnih scenarija.

## 3.2.6.1. **Detaljna specifikacija Pregleda dnevnih aktivnosti** [Tomislava Cafuk]

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Pregled dnevnih aktivnosti koji je prikazan na detaljnim dijagramima slučaja korištenja sustava e-Dnevnika.

### 3.2.6.1.1. **Naziv**

FZ6. Pregledaj dnevne aktivnosti

### 3.2.6.1.2. **Opis**

Slučaj korištenja Pregledaj dnevne aktivnosti mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Nakon što je aktiviran slučaj Pregled dnevnih aktivnosti postoje dodatna proširenja koja omogućuju brisanje, ažuriranje i dodavanje dnevnih aktivnosti.

### 3.2.6.1.3. **Korisnik**

Specijalizant

### 3.2.6.1.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled dnevnih aktivnosti
2. Sustav prikazuje tablicu s popisom dnevnih aktivnosti u sustavu
3. Korisnik ima mogućnost pregledavanja, ažuriranja, brisanja i dodavanja novih dnevnih aktivnosti

### 3.2.6.1.5. **Alternativni scenarij**

Unutarnja logika Pregleda dnevnih aktivnosti i njegovih proširenja brisanje, ažuriranje i dodavanje dnevnih aktivnosti bit će opisani dijagramom aktivnosti te dijagramom slijeda.

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/dnevne_aktivnosti/UC.png)

### 3.2.6.2. **Detaljna specifikacija Ažuriranja dnevne aktivnosti**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Ažuriranje dnevne aktivnosti koji je proširenje osnovnog slučaja korištenja Pregleda dnevnih aktivnosti

### 3.2.6.2.1. **Naziv**

UC1.  Ažuriraj dnevnu aktivnost

### 3.2.6.2.2. **Opis**

Slučaj korištenja Ažuriraj dnevnu aktivnost mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći ažurirati dnevne aktivnosti.

### 3.2.6.2.3. **Korisnik**

Specijalizant

### 3.2.6.2.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled dnevnih aktivnosti
2. Sustav prikazuje tablicu s popisom dnevnih aktivnosti u sustavu
3. Korisnik odabire aktivnost
4. Korisnik odabire ažuriranje dnevne aktivnosti
5. Sustav prikazuje formu za ažuriranje dnevne aktivnosti
6. Korisnik unosi podatke za ažuriranje dnevne aktivnosti
7. Korisnik sprema podatke za ažuriranje dnevne aktivnosti
8. Sustav prikazuje poruku o uspješno ažuriranoj dnevnoj aktivnosti

### 3.2.6.2.5. **Alternativni scenarij**
Ukoliko je dnevna aktivnost već odobrena od strane mentora, više se ne može ažurirati. Sustav prikazuje poruku i ne dopušta ažuriranje dnevne aktivnosti.

### 3.2.6.3. **Detaljna specifikacija Brisanje dnevne aktivnosti**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Brisanje dnevne aktivnosti koji je proširenje osnovnog slučaja korištenja Pregleda dnevnih aktivnosti.

### 3.2.6.3.1. **Naziv**

UC2.  Obriši dnevnu aktivnost

### 3.2.6.3.2. **Opis**

Slučaj korištenja Brisanje dnevne aktivnosti mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno na istoj formi kao i pregled dnevnih aktivnosti te će specijalizanti moći obrisati dnevne aktivnosti uz pomoć gumba.

### 3.2.6.3.3. **Korisnik**
Specijalizant

### 3.2.6.3.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled dnevnih aktivnosti
2. Sustav prikazuje tablicu s popisom dnevnih aktivnosti u sustavu
3. Korisnik odabire aktivnost
4. Korisnik odabire brisanje dnevne aktivnosti
5. Sustav prikazuje poruku o uspješno obrisanoj dnevnoj aktivnosti

### 3.2.6.3.5. **Alternativni scenarij**
Ukoliko je dnevna aktivnost već odobrena od strane mentora, više se ne može obrisati. Sustav prikazuje poruku i ne dopušta brisanje dnevne aktivnosti.

### 3.2.6.4. **Detaljna specifikacija Dodavanje nove dnevne aktivnosti**

U ovom dokumentu bit će detaljno razrađen slučaj korištenja Dodavanje dnevne aktivnosti koji je proširenje osnovnog slučaja korištenja Pregleda dnevnih aktivnosti.

### 3.2.6.4.1. **Naziv**

UC3.  Dodaj dnevnu aktivnost

### 3.2.6.4.2. **Opis**

Slučaj korištenja Dodavanje nove dnevne aktivnosti mogu aktivirati svi registrirani učesnici u ulozi specijalizanta. Na taj način ostvarujemo da se ponašanje osnovnog slučaja korištenja proširuje s ponašanjem proširenja. Proširenje mogu koristiti registrirani korisnici u ulozi specijalizanta. Ovo proširenje će biti ostvareno kao dodatna forma putem koje će specijalizanti moći dodati nove dnevne aktivnosti.

### 3.2.6.4.3. **Korisnik**
Specijalizant

### 3.2.6.4.4. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled dnevnih aktivnosti
2. Sustav prikazuje tablicu s popisom dnevnih aktivnosti u sustavu
3. Korisnik odabire dodavanje nove aktivnosti
4. Sustav prikazuje formu za unos nove dnevne aktivnosti
6. Korisnik unosi podatke za unos nove dnevne aktivnosti
7. Korisnik sprema podatke za unos nove dnevne aktivnosti
8. Sustav prikazuje poruku o uspješno unesenoj novoj dnevnoj aktivnosti

### 3.2.6.4.5. **Alternativni scenarij**

Nema alternativnih scenarija.

## 3.2.7. **Profil** [Petar Matišić]
Ova funkcionalnost omogućuje korisniku da kreira vlastiti profil sa dodatnom mogućnošću personalizacije vlastitog profila. Korisnici kojima je namijenjena ova opcija su uloge mentor i specijalizant pri čemu se sučelje malo razlikuje ovisno o odabranoj ulozi.

### 3.2.7.1. **Opis**
Korištenjem korisničkog računa mogu aktivirati svi korisnici trenutno prijavljeni u sustav. U ovoj formi korisnici imaju mogućnost pregleda i izmjene osobnih podataka.
* **Korisnik**: Mentor/Specijalizant
* **Cilj**: Prijava korisnika u sustav kako bi mogao koristiti aplikaciju. Uz to pomoću ove funkcionalnosti prepoznaje se uloga korisnika temeljem korisničkog imena i lozinke tako da mu se prikazuje samo ono sučelje i funkcionalnosti korisne za odabranu ulogu.

### 3.2.7.2. **Osnovni scenarij**
1. Korisnik prostupa formi korisnički račun
2. Sustav prokazuje formu popunjenu osobnim podacima koje je moguće izmjenjivati
3. Korisnik mijenja osobne podatke
4. Sustav pohranjuje promjene u bazu podataka

### 3.2.7.3. **Alternativni scenarij**
4.a Nisu uneseni svi obavezni podaci i sustav o tome obavještava korisnika i vraća ga na forumu za izmjenu podataka na kojoj se nalaze prethodni korisnikovi unosi.

5.a Korisničko ime već postoji pa sustav prikazuje poruku o postojećem korisničkom imenu i vraća korisnika na forumu za izmjenu podataka na kojoj se nalazi prethodni korisnikovi unosi.

7.a Korisnik odustaje od promjene klikom na gumb "Odustani" pri čemu sustav ne sprema promjene i vraća se na formu Profil koja sadrži neizmijenjene podatke.

### 3.2.7.4. **Preduvjeti**
Korisnik je prijavljen u sustav.

### 3.2.7.5. **Rezultati izvođenja**
Nakon promjene osobnih podataka, sustav pohranjuje promjene u klasu "Korisnik" u bazi podataka.

## **3.2.8. Detaljna specifikacija pregleda mentora i specijalizanata** [Dorian Badel]

U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za _pregled mentora i specijalizanata_.

### Opcije:

Klikom na redak u tablici podataka u kojem se nalaze podatci specijalizanta prebacujemo se na njegov profil.
Klikom na redak u tablici podataka u kojem se nalaze podatci o mentoru prebacujemo se na pogled događaja vidljiv izabranom mentoru.
Izborom filtriranja po specijalizantima prikazuje se samo specijalizanti u tablici podataka.
Izborom filtriranja po mentorima prikazuje se samo mentori u tablici podataka.

### **3.2.8.1. Opis**

Uloga pregleda mentora i specijalizanata je da mentor može provjeriti stanje specifičnog specijalizanta a da glavni mentor može provjeriti rad mentora za koje je zaslužan.

* **Korisnik**: Mentor

* **Cilj** : Olakšati pronalaženje radnji specifičnog korisnika.

### **3.2.8.2. Osnovni scenarij**

1.	Korisnik pristupa formi pregled mentora i specijalizanata.
2.	Sustav prikazuje i učitava podatke za tablicu podataka.
3.	Korisnik odabire o kojem specijalizantu želi saznati više.
4.	Dvostrukim klikom na redak s podatcima korisnika ili jednim klikom na redak pa klikom na gumb "saznaj više" sustav preusmjerava korisnika na profil odabranog specijalizanta.

### **3.2.8.3. Alternativni scenarij**

1.a Ako je riječ o glavnom mentoru u tablicu podataka se također učitavaju i mentori.
2.a Izabirom mentora korisnik se preusmjerava na pregled događaja vidljivih izabranom mentoru.

Unutarnja logika forme pregleda mentora i specijalizanata bit će opisana _dijagramima aktivnosti_, _dijagramom slijeda_ i _dijagramom klase_. Napravljena su dva dijagrama aktivnosti za lakše razumijevanje razlike između sučelja za pojedine uloge.

### **3.2.8.4. Preduvjeti**
Korisnik mora biti mentor da vidi specijalizante a da bi vidio mentore mora biti glavni mentor. Mentor i glavni mentor vide samo korisnike koje oni mentoriraju.

### **3.2.8.5. Rezultati izvođenja**
Klikom na korisnika otvara se nova forma ovisno o tipu korisnika odabranom te se zatvara ova forma.

## **3.2.9. Pregled događaja** [Dorian Badel]

U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za _pregled događaja_. Događaj je sve što mentor treba potvrditi dakle to su dnevne aktivnosti i slučajevi bolesnika.

### Opcije:

Klikom na redak u tablici podataka u kojem se nalaze podatci o događaju prebacujemo se na formu tog događaja.
Izborom filtriranja potvrđenih događaja prikazuju se samo potvrđeni događaji tablici podataka.
Izborom filtriranja ne potvrđenih događaja prikazuju se samo ne potvrđeni događaji tablici podataka.
Izborom filtriranja svih događaja prikazuju se svi događaji tablici podataka.

### **3.2.9.1. Opis**

Uloga pregleda događaja je da mentorima pruža jednostavan pregled svih događaja na jednom mjestu.

* **Korisnik**: Mentor

* **Cilj** : Spojiti sve što mentor treba odobriti na jedno mjesto i ubrzati proces odobravanja.

### **3.2.9.2. Osnovni scenarij**

1.	Korisnik pristupa formi pregleda događaja.
2.	Sustav prikazuje i učitava podatke za tablicu podataka.
3.	Korisnik odabire koji događaj želi pregledati.
4.	Dvostrukim klikom na redak s podatcima događaja ili jednim klikom na redak pa klikom na gumb "saznaj više" sustav preusmjerava korisnika na odabran događaj.
5.  Pri potvrđivanju događaja se mentor vrati na pregled događaja koji se tada ažurira.

### **3.2.9.3. Alternativni scenarij**

1.a Korisnici imaju opciju filtrirati događaje i tako si olakšati pronalaženje događaja.

Unutarnja logika forme pregleda događaja bit će opisana _dijagramima aktivnosti_, _dijagramom slijeda_ i _dijagramom klase_. Napravljena su dva dijagrama aktivnosti za lakše razumijevanje razlike između sučelja za pojedine uloge.

### **3.2.9.4. Preduvjeti**
Korisnik mora biti mentor da vidi specijalizante a da bi vidio mentore mora biti glavni mentor. Mentor i glavni mentor vide samo korisnike koje oni mentoriraju.

### **3.2.9.5. Rezultati izvođenja**
Klikom na korisnika otvara se nova forma ovisno o tipu korisnika odabranom te se zatvara ova forma.

## **3.2.10. Detaljna specifikacija evidencije provjere znanja [Mihael Kožul]**
U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za evidenciju provjera znanja.

### 3.2.10.1. **Opcije**
Korisnik ima mogućnost pregleda proteklih provjera znanja i vještina. Osim toga, ima i mogućnost unosa nove provjere.

### 3.2.10.2. **Opis**
Uloga evidencije provjere znanja je omogućiti korisniku vidljivost svih provjera znanja na jednom mjestu kako bi se olakšao njihov pronalazak i unos. Na početnom zaslonu evidencije vidljive su sve provjere znanja i vještina na jednostavan i strukturiran način, a klikom na gumb za unos nove provjere otvara se novi zaslon unutar kojega se može nova provjera i unijeti. Nakon potvrde unosa ili odustajanja novi se zaslon zatvara.
* **Korisnik**: Mentor
* **Cilj** : Pregled i unos provjera znanja i vještina na jednom mjestu radi jednostavnosti i olakšavanja svakodnevnog života mentora

### 3.2.10.3. **Osnovni scenarij**
1. Korisnik pristupa zaslonu za pregled provjera znanja
2. Sustav prikazuje i učitava podatke za tablicu podataka
3. Korisnik pregledava podatke
4. Korisnik klikom na gumb za unos otvara novi zaslon
5. U novom zaslonu korisnik unosi novu provjeru

### 3.2.10.4. **Alternativni scenariji**
Nisu predviđeni alternativni scenariji za ovu funkcionalnost.

### 3.2.10.5. **Preduvjeti**
Korisnik mora biti verificiran, odnosno mora biti prijavljen u sustav kako bi imao mogućnost unosa i pregleda unesenih provjera. Samo mentor ima ovu mogućnost.

### 3.2.10.6. **Rezultati izvođenja**
Nakon izvođenja cijelog scenarija korisnik je uspješno unio novu provjeru u sustav te se vratio na zaslon gdje su prikazane sve provjere znanja i vještina.

## 3.2.11. **Podatci programa specijalizacije** [Petar Matišić]
U ovoj sekciji bit će detaljno razrađen slučaj pregledavanja podataka programa specijalizacije koji je prikazan na detaljnom dijagramu aktivnosti i slijeda istoimene funkcionalnosti. Slučaj korištenja Pregled statistike je zapravo proširenje osnovnog slučaja korištenja Pregled podataka.

### 3.2.11.1. **Opis**
Korisnik ima mogućnost pristupa formi preko koje pregledava podatke vezane uz specijalizaciju. Osim toga, ima i mogućnost filtriranja prema nazivu programa specijalizacije.
* **Korisnik**: Glavni mentor/Mentor
* **Cilj**: Olakšavanje korisniku pregled podataka vezanih uz specijalizaciju.

### 3.2.11.2. **Osnovni scenarij**
1. Korisnik pristupa formi za pregled podataka
2. Sustav prikazuje tablice s popisom programa specijalizacije
3. Korisnik traži filtiranje podataka
4. Sustav osvježava podatke

### 3.2.11.3. **Alternativni scenarij**
4.a Ukoliko korisnik pokušava filtirati podatke s nepostojećim ps odnosno (već ranije podešen Program specijalizacije) sustav prikazuje poruku o neuspjehu.

### 3.2.11.4. **Preduvjeti**
Korisnik može dodavati nove podatke samo ako je prijavljen kao mentor.

### 3.2.11.5. **Rezultati izvođenja**
Nakon uspješnog filtriranja programa specijalizacije, sustav prikaziva podatke.

## 3.2.12. Detaljna specifikacija predaje zahtjeva za polaganje ispita [Mihael Kožul]
U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za predaju zahtjeva za polaganje ispita.

### 3.2.12.1. **Opcije**
Korisnik ima mogućnost prijave ispita. Klikom na gumb prijave nakon odabira potrebnih parametara sustav provjerava ima li specijalizant mogućnost izlaska na ispit. Ukoliko ima prijava se zapisuje te se prikazuje poruka o uspješnosti prijave. Ukoliko nema mogućnost prijave sustav ne zapisuje prijavu te prikazuje poruku o neuspješnosti prijave.

### 3.2.12.2. **Opis**
Uloga predaje zahtjeva za polaganje ispita je omogućiti korisniku brz i jednostavan način za prijavu ispita iz topline svoga doma.
* Korisnik: Specijalizant
* Cilj : Olakšati specijalizantu prijavu ispita

### 3.2.12.3. **Osnovni scenarij**
1. Korisnik pristupa zaslonu za prijavu ispita
2. Sustav prikazuje i učitava odabrane podatke
3. Korisnik pregledava podatke te odabire parametre potrebne za prijavu
4. Sustav provjerava mogućnost prijave ispita
5. Sustav javlja poruku o uspješnosti

### 3.2.12.4. **Alternativni scenariji**
Nisu predviđeni alternativni scenariji za ovu funkcionalnost.

### 3.2.12.5. **Preduvjeti**
Korisnik mora biti verificiran, odnosno mora biti prijavljen u sustav kako bi imao mogućnost prijave ispita. Samo korisnici kojima je omogućena prijava imaju pravo prijaviti ispit.

### 3.2.12.6. **Rezultati izvođenja**
Nakon izvođenja cijelog scenarija korisnik je uspješno prijavio ispit te se vratio na početni zaslon.

## 3.2.13. Detaljna specifikacija evidencije bilješki [Mihael Kožul]
U ovom dokumentu bit će detaljno razrađen dio slučaja korištenja vezan za evidenciju bilješki.

### 3.2.13.1. **Opcije**
Korisnik ima mogućnost pregleda unesenih bilješki. Osim toga, ima i mogućnost unosa nove provjere.

### 3.2.13.2. **Opis**
Uloga evidencije bilješki je omogućiti korisniku vidljivost svih bilješki na jednom mjestu kako bi se olakšao njihov pronalazak i unos. Na početnom zaslonu evidencije vidljive su sve bilješke na jednostavan i strukturiran način, a klikom na gumb za unos novih bilješki otvara se novi zaslon unutar kojega se može nova bilješka i unijeti. Nakon potvrde unosa ili odustajanja novi se zaslon zatvara.
* **Korisnik**: Specijalizant
* **Cilj** : Pregled i unos bilješki na jednom mjestu radi jednostavnosti i olakšavanja svakodnevnog života specijalizanta

### 3.2.13.3. **Osnovni scenarij**
1. Korisnik pristupa zaslonu za pregled bilješki
2. Sustav prikazuje i učitava podatke za tablicu podataka
3. Korisnik pregledava podatke
4. Korisnik klikom na gumb za unos otvara novi zaslon
5. U novom zaslonu korisnik unosi novu bilješku

### 3.2.13.4. **Alternativni scenariji**
Nisu predviđeni alternativni scenariji za ovu funkcionalnost.

### 3.2.13.5. **Preduvjeti**
Korisnik mora biti verificiran, odnosno mora biti prijavljen u sustav kako bi imao mogućnost unosa i pregleda svojih bilješki

### 3.2.13.6. **Rezultati izvođenja**
Nakon izvođenja cijelog scenarija korisnik je uspješno unio novu bilješku te se vratio na zaslon gdje su prikazane sve bilješke.


## 3.3. Nefunkcionalni zahtjevi
[Mihael Kožul]

**Izgled softvera**
* Da bi korisnici mogli što lakše koristiti i jednostavnije se snalaziti u aplikaciji, korisničko sučelje mora biti prilagođeno potrebama korisnika (_user-friendly_).
* Potrebno je implementirati mogućnost pomoći korisnicima koja bi se aktivirala pritiskom na tipku F1, a njome korisnik može dobiti dodatne informacije o radu i korištenju aplikacije.
* Također je potrebno omogućiti konzistentan način rada sa aplikacijom u svrhu olakšanja korištenja iste. Ekrani sustava bi se trebali moći upotrebljavati na sličan način kroz cijeli sustav.

**Upotrebljivost softvera**
* Sustav će ponuditi mehanizme koji će smanjiti mogućnost grešaka prilikom unosa bilo kakvih rezultata, evidencija i drugih informacija od strane definiranih korisnika.

**Performanse softvera**
* Korisničke radnje moraju biti brzo potvrđene, tj. aplikacija treba imati kratko vrijeme odziva.
* U slučaju povećanja broja korisnika aplikacija i dalje mora zadovoljavati zahtjeve za performansama.

**Izvodenje softvera i okruženje**
* Sustav će raditi na računalima s instaliranim Windows 10 ili novijim operacijskim
sustavom.

**Dostupnost**
* Aplikacija treba biti dostupna bez prekida, 0-24h, 365 dana u godini. Ukoliko nastanu pogreške u aplikaciji, isporučitelj je obvezan ispraviti nastale greške što je brže moguće.

**Sigurnost i privatnost**
* Omogućiti zaštitu podataka od mogućih napada i neovlaštenog korištenja.
* Pristup aplikaciji omogućen je samo uz ispravno korisničko ime i lozinku.

**Održivost**
* U kojoj mjeri je lako mijenjati i poboljšavati aplikaciju tijekom vremena.
* Sustav bi se u budućnosti trebao moći nadograditi eventualnim dodatnim funkcionalnostima, te bi trebao imati mehanizam za održavanje i   nadogradnju.

**Ostalo**
* Nema identificiranih dodatnih nefunkcionalnih zahtjeva.


# 4. Dizajn sustava

## 4.1. Dijagram slučajeva korištenja

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/use_case/UC_glavni_mentor.vpd.png)

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/use_case/UC_specijalizant.vpd.png)

## 4.2. Dijagrami klasa

### Dijagram klasa za F01 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Prijava/klase.vpd.png)

### Dijagram klasa za F02 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Pocetna/klasa.png)

### Dijagram klasa za F03 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Ispis%20dnevnika%20-%20popravak/F03%20-%20Dijagram%20klasa%20-%20Ispis%20dnevnika.jpg)

### Dijagram klasa za F04 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/strucni_radovi/CD.png)

### Dijagram klasa za F05 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/slucajevi_bolesnika/CD.png)

### Dijagram klasa za F06 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/dnevne_aktivnosti/CD.png)

### Dijagram klasa za F07 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Profil/klase.png)

### Dijagram klasa za F08 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazMentoraISpecijalizanata/klasa.png)

### Dijagram klasa za F09 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazDogadaja/klasa.png)

### Dijagram klasa za F10 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20provjera%20znanja%20-%20popravak/F10%20-%20Dijagram%20klasa%20-%20Evidencija%20znanja%20i%20vje%C5%A1tina.jpg)

### Dijagram klasa za F11 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Podaci%20programa%20specijalizacije/klase.png)

### Dijagram klasa za F12 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Predaja%20zahtjeva%20za%20ispit%20-%20popravak/F12%20-%20Dijagram%20klasa%20-%20Prijava%20ispita.jpg)

### Dijagram klasa za F13 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20bilje%C5%A1ki%20-%20popravak/F13%20-%20Dijagram%20klasa%20-%20Ispis%20bilje%C5%A1ki.jpg)

## 4.3. Dijagrami slijeda

### Dijagram slijeda za F01 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Prijava/slijed.png)

### Dijagram slijeda za F02 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Pocetna/slijed.png)

### Dijagram slijeda za F03 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Ispis%20dnevnika%20-%20popravak/F03%20-%20Dijagram%20slijeda%20-%20Ispis%20dnevnika.jpg)

### Dijagram slijeda za F04 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/strucni_radovi/SD.png)

### Dijagram slijeda za F05 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/slucajevi_bolesnika/SD.png)

### Dijagram slijeda za F06 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/dnevne_aktivnosti/SD.png)

### Dijagram slijeda za F07 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Profil/slijed.png)

### Dijagram slijeda za F08 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazMentoraISpecijalizanata/slijed.png)

### Dijagram slijeda za F09 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazDogadaja/sljed.png)

### Dijagram slijeda za F10 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20provjera%20znanja%20-%20popravak/F10%20-%20Dijagram%20slijeda%20-%20Evidencija%20znanja%20i%20vje%C5%A1tina.jpg)

### Dijagram slijeda za F11 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Podaci%20programa%20specijalizacije/slijed.png)

### Dijagram slijeda za F12 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Predaja%20zahtjeva%20za%20ispit%20-%20popravak/F12%20-%20Dijagram%20slijeda%20-%20Prijava%20ispita.jpg)

### Dijagram slijeda za F13 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20bilje%C5%A1ki%20-%20popravak/F13%20-%20Dijagram%20slijeda%20-%20Ispis%20bilje%C5%A1ki.jpg)

## 4.4. Dijagrami aktivnosti

### Dijagram aktivnosti za F01 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Prijava/aktivnosti.png)

### Dijagram aktivnosti za F02 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Pocetna/aktivnosti.png)

### Dijagram aktivnosti za F03 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Ispis%20dnevnika%20-%20popravak/F03%20-%20Dijagram%20aktivnosti%20-%20Ispis%20dnevnika.jpg)

### Dijagram aktivnosti za F04 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/strucni_radovi/AC.png)

### Dijagram aktivnosti za F05 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/slucajevi_bolesnika/AC.png)

### Dijagram aktivnosti za F06 [Tomislava Cafuk]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/dnevne_aktivnosti/AC.png)

### Dijagram aktivnosti za F07 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Profil/aktivnost.png)

### Dijagram aktivnosti za F08 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazMentoraISpecijalizanata/aktivnost.png)

### Dijagram aktivnosti za F09 [Dorian Badel]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/PrikazDogadaja/aktivnost.png)

### Dijagram aktivnosti za F10 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20provjera%20znanja%20-%20popravak/F10%20-%20Dijagram%20aktivnosti%20-%20Evidencija%20znanja%20i%20vje%C5%A1tina.jpg)

### Dijagram aktivnosti za F11 [Petar Matišić]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Podaci%20programa%20specijalizacije/aktivnost.png)

### Dijagram aktivnosti za F12 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Predaja%20zahtjeva%20za%20ispit%20-%20popravak/F12%20-%20Dijagram%20aktivnosti%20-%20Prijava%20ispita.jpg)

### Dijagram aktivnosti za F13 [Mihael Kožul]
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Evidencija%20bilje%C5%A1ki%20-%20popravak/F13%20-%20Dijagram%20aktivnosti%20-%20Ispis%20bilje%C5%A1ki.jpg)

## 4.5. ERA dijagram [Petar Matišić]

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/ERA/ERA_model.png)  
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/ERA/eraizmssql.png)


# 5. Testiranje

Testiranje aplikacije nije predviđeno za prvu fazu projeka.
Kroz ovu sekciju bit će dostupni podaci za testiranje aplikacije.
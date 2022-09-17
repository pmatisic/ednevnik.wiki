## Metodika razvoja [Tomislava Cafuk]
S obzirom na prirodu projektnog zadatka, ograničeno vrijeme i specifičnost našeg programskog proizvoda, odlučili smo koristiti kombinaciju vodopadnog i iterativnog modela, odnosno odlučili smo koristiti djelomično inkrementalni pristup razvoju programskog proizvoda. Faze razvoja prema djelomično inkrementalnom modelu su istovjetne modelu vodopada. Prva faza - konceptualno modeliranje podrazumijeva procjenu izvodljivosti, no budući da se ovdje radi o projektnom zadatku on predstavlja i izlaz iz ove faze i definira se opsegom i izvodljivošću s tehničkog, tehnološkog i aspekta ostalih potrebnih resursa (prijava zadatka na početnoj stranici). Analiza i specifikacija zahtjeva podrazumijeva uglađivanje modela podataka i procesa, odnosno detaljizirani pristup i analizu podatkovnih sadržaja, funkcionalnosti i tehnologija te sučelja i ostalih nefunkcionalnih zahtjeva. U fazi logičkog modeliranja slijedi izrada detaljnog logičkog modela budućeg programskog proizvoda, a to podrazumijeva i korištenje UML-a i ostalih objektno orijentiranih tehnika. U ovoj fazi nastaju specifikacije slučajeva korištenja (eng. Use Case Diagrams), dijagrama klasa koji opisuju konkretne klase s njihovim atributima i svojstvima, dijagrame slijeda, dijagrame aktivnosti i slično. Nakon definicije logičkih modela slijedi faza fizičkog modeliranja i izrade,  a to podrazumijeva izradu fizičkog modela baze podataka, definiranje programskih modula te zaduženosti za pojedini modul, razrada detalja specifičnih za pojedini modul, testiranje modula te naposljetku integracija modula i testiranje cjelovitog sustava. Faza isporuke i primjene podrazumijeva instalaciju programa (probnu ili punu verziju), osposobljavanje korisnika te testiranje prihvatljivosti implementiranog sustava. Naposljetku se donosi ocjena prihvatljivosti. Ono što je različito u djelomično inkrementalnom modelu je činjenica da se u određenim fazama možemo vratiti na prethodnu fazu (što u vodopadnom pristupu nije moguće) što nam se čini idealnim s obzirom na relativno nisko iskustvo članova tima. Na ovaj način dobivamo dodatnu fleksibilnost koja će nam omogućiti potrebnu doradu modela i njegove implementacije kako bi zadovoljili korisničke zahtjeve i isporučili potpun i funkcionalan proizvod.

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Djelomicno-iterativniModel.png)

## Terminski plan projekta [Mihael Kožul]
Terminski plan e-Dnevnika o specijalističkom usavršavanju doktora medicine izrađen je u programu Microsoft Project Professional 2019. Kao što je vidljivo i na planu projekta na slici ispod, projekt je započet 28. veljače 2022. godine, a njegovo planirano vrijeme završetka je 17. lipnja 2022. godine. U projektu sudjeluju četiri resursa rada, a oni su upravo članovi ovog tima, dakle Petar Matišić, Dorian Badel, Mihael Kožul te Tomislava Cafuk. Terminski plan prikazuje detaljan prikaz zaduženosti pojedinog člana tima i pripadna ograničenja vezana uz pojedine aktivnosti te uvjete početka izvođenja sljedeće aktivnosti. Uz to, generiran je i gantogram koji je temeljen na detaljnom prikazu zaduženosti članova tima za pojedinu aktivnost u danoj fazi projekta. Valja napomenuti kako će dodatni troškovi biti prikazani u narednim poglavljima, a troškovi resursa rada će biti, odnosno jesu dobiveni uz pomoć spomenutog alata.


![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/Faze%20projekta.jpg)
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/Gantogram.jpg)

## Proračun projekta [Mihael Kožul]
Pomoću alata MS Project Professional 2019 (koristeći studentsku licencu) generirali smo troškove izrade aplikacije te ih prikazali u nekoliko oblika kako bi bili jasno definirano i vidljivi. Konačna cijena izrade projekta napisana je u ponudi gdje su uz troškove rada zbrojeni fiksni i varijabilni troškovi, ali i marža pri čemu je primijenjena trenuta stopa oporoezivanja od 25%. Cijena rada svakog člana tima iznosi 75 kn što nakon zakonskog uvećanja od 50% iznosi 112,50 kn za prekovremeni rad. Cijena rada, stoga iznosi **84.525,00 kn**. Na slici ispod detaljno su prikazani nastali troškovi.

![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/Prora%C4%8Dun.jpg) 
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/cost-faze-dijagram.png)  
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/cost-faze.png)  
![](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20dokumentacija/cost.png)  


### Fiksni troškovi 
* Troškovi najamnine na mjesečnoj razini iznose ca 4.000,00 kn mjesečno. U trošak razvoja odlučili smo uračunati 25% mjesečne rate troškova, stoga su se za 4 mjeseca rada ti troškovi popeli na **4.000,00 kn**.
* Amortizacija za 4 računala koja su korištena u izradi projekta iznosi **667,00 kn**. Do toga smo došli tako da smo na vrijednost računala (16.000, 00 kn) uračunali godišnju stopu amortizacije ([Amortizacija](https://www.virtualni-ured.net/racunovodstvo/item/321-stope-amortizacije-otpisa-dugotrajne-imovine.html)) skaliranu na 4 mjeseca. 25% te cijene smo pribrojali u cijenu projekta.
* Knjigovodstveni troškovi iznose 600,00 kn te smo 25% (**150,00 kn**) te cijene pribrojali cijeni projekta

### Varijabilni troškovi
* U varijabilne troškovi uračunali smo samo troškoev električne energije koja iznos 410,00 kn mjesečno, odnosno 1640,00 kn za razdoblje izrade projekta. Kao i u prethodnim troškovima pribrojali smo 25% te cijene u cijenu projekta (**410,00 kn**).

### Marža
Trenutni troškovi projekta, kada se uračuanju fiksni i varijabilni troškovi, iznose **89.752,00 kn kn**. Na taj iznos odlučili smo dodati maržu od 16.000,00 kn čime je ukupna cijena prije poreza **105.752,00 kn**.

### Oporezivanje projekta
Prema važećem zakonu o PDV-u prilikom kupnje usluge obračunava se te je domaći kupac obvezan platiti PDV po stopi od 25%. ([Trenutno važeće oporezivanje](http://www.ekonos.hr/porezi/oporezivanje-softver/)) Prema tome konačna cijena proizvoda iznosi **132.190,00 kn**.
 

## Ponuda [Dorian Badel]
[Ponuda je dostupna na ovoj poveznici](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2003.06.2022%20-%2008.06.2022.docx "Ponuda")

## Izvješća o provedbi projekta [Dorian Badel]

[Izvješće o provedbi projekta za razdoblje 28.02.2022 - 09.03.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2028.02.2022%20-%2009.03.2022.docx)

[Izvješće o provedbi projekta za razdoblje 16.03.2022 - 29.03.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2016.03.2022%20-%2029.03.2022.docx)

[Izvješće o provedbi projekta za razdoblje 24.03.2022 - 06.05.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2024.03.2022%20-%2006.05.2022.docx)

[Izvješće o provedbi projekta za razdoblje 09.05.2022 - 30.05.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2009.05.2022%20-%2030.05.2022.docx)

[Izvješće o provedbi projekta za razdoblje 03.06.2022 - 08.06.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2003.06.2022%20-%2008.06.2022.docx)

[Izvješće o provedbi projekta za razdoblje 08.06.2022 - 17.06.2022](https://github.com/foivz/pi22-pmatisic-dbadel-mkozul-tcafuk/blob/master-docs/Documentation/Projektna%20Dokumentacija/Izvje%C5%A1%C4%87e%20o%20provedbi%20projekta%20za%20razdoblje%2008.06.2022%20-%2017.06.2022.docx)
# 1. Uvod
## 1.1 Svrha
Svrha ovog dokumenta je pružiti detaljan pregled funkcionalnih i nefunkcionalnih zahtjeva softverskog rješenja namijenjenog upravljanju recikliranjem i kapacitetima za grad Varaždin. Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane grada Varaždina. Dokument je namijenjen kao osnovni dokument koji će koristiti sve zainteresirane strane uključene u razvoj, testiranje, održavanje i evaluaciju softvera. To uključuje programere, dizajnere, testere, menadžere, grad Varaždin kao investitora te same korisnike. Sama struktura dokumenta temelji se na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications. 
## 1.2 Opseg
Softver će se baviti problematikom učinkovitog upravljanja recikliranjem i kapacitetima u centrima za recikliranje. Rješenje je usmjereno na grad Varaždin, s ciljem optimizacije procesa recikliranja materijala kao što su papir, plastika, staklo i metal. Aplikacija je namijenjena za korištenje radnicima u centrima za recikliranje. Softver će se upotrebljavati u operativnim aktivnostima centara za recikliranje, pružajući alate za evidenciju dostupnih reciklabilnih materijala, rezervacije, praćenje recikliranih materijala i generiranje izvještaja Softversko rješenje nosi naziv "EcoRecycle Manager", verzija 1.0. Ovaj naziv će se koristiti u ostatku dokumenta za referenciranje softvera. EcoRecycle Manager potpuno je novo softversko rješenje, razvijeno specifično za potrebe grada Varaždina i njegovih centara za recikliranje. Softver će raditi:
*  Evidencija i ažuriranje informacija o dostupnim reciklabilnim materijalima
*  Omogućavanje rezervacija za reciklabilne materijale
*  Praćenje procesa recikliranja 
*  Statističke podatke o kupljenim materijalima
*  Generiranje detaljnih izvještaja 
*  Upozoravanje kada materijal padne ispod kritičnog stanja zaliha (vidi Tablica 1)

Materijal|Kapacitet skladišta (kg)|Kritično stanje (postotak kapaciteta)
-|-|-
Papir|2000|20%
Plastika|3000|15%
Staklo|2500|10%
Metal|1500|5%

_Tablica 1. Kritična stanja zaliha u odnosu na kapacitet skladišta_ 

## 1.3.	Definicije, akronimi i skraćenice
* **„EcoRecycle Manager“** - Naziv softverskog rješenja za upravljanje recikliranjem i kapacitetima skladišta, namijenjenog centrima za recikliranje u gradu Varaždinu
* **Reciklabilni materijali** - Materijali koji se mogu ponovno obraditi i pretvoriti u nove proizvode, uključujući papir, plastiku, staklo i metal
* **Kapacitet skladišta** - Maksimalna količina materijala koju skladište može sigurno i efikasno sadržavati
* **Kritično stanje zaliha** - Predefinirani postotak kapaciteta skladišta ispod kojeg se količina dostupnog materijala smatra nedovoljnom

## 1.4.	Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2. Dokument opisa problemske domene
3. Zakon o održivom gospodarenju otpadom
4. Opća uredba o zaštiti podataka (GDPR)

## 1.5.	Struktura dokumenta
* **U poglavlju 2**  "EcoRecycle Manager" stavljamo u kontekst i opisujemo interakciju s korisnicima. Opisujemo osnovne funkcije softvera, karakteristike korisnika, ograničenja te pretpostavke i ovisnosti
* **U poglavlju 3** definiramo funkcionalne zahtjeve za "EcoRecycle Manager" na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve
* **U poglavlju 4** definiramo nefunkcionalne zahtjeve za "EcoRecycle Manager" koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa
* **U poglavlju 5** Vizualiziramo značajke interakcije između krajnjeg korisnika i softvera "EcoRecycle Manager"  kroz skice zaslona

# 2. Općeniti opis
## 2.1.	Perspektiva proizvoda
"EcoRecycle Manager" je dizajniran kao samostalno softversko rješenje namijenjeno upravljanju recikliranjem i kapacitetima skladišta u centrima za recikliranje, s posebnim naglaskom na grad Varaždin. Softversko rješenje bi trebalo sadržavati klijentsku aplikaciju koja će se izvoditi na računalnu krajnjeg korisnika. Baza podataka će biti centralizirana zbog potrebe dijeljenja informacija između centara za recikliranje."EcoRecycle Manager" mora biti usklađen s EU regulativama o upravljanju otpadom i recikliranjem. Softver će biti dizajniran za kompatibilnost s najčešće korištenim operacijskim sustavima, Windows 10 i 11.
## 2.2.	Funkcije proizvoda
"EcoRecycle Manager" treba sadržavati sljedeće glavne funkcije:
* Evidencija Reciklabilnih Materijala
* Upravljanje Rezervacijama
* Praćenje Procesa Recikliranja
* Statističke podatke o kupljenim materijalima
* Generiranje Izvještaja
* Upravljanje Kritičnim Stanjem Zaliha
## 2.3.	Karakteristike korisnika
Aplikacija "EcoRecycle Manager" namijenjena je za korištenje radnicima u centrima za recikliranje. Postoje dvije uloge radnik i menadžer. Menadžeri imaju veća prava i više funkcija od radnika. Radnik ima mogućnosti evidentiranja dostupnih materijala, rezervacije te praćenje recikliranih materijala. Uloga menadžer ima mogućnosti generiranja izvještaja te izmjeni podataka. Svaki korisnik se mora prijaviti vlastitim korisničkim imenom i lozinkom kako bi se znalo koji je korisnik unio ili ažurirao podatke.  Svi korisnici softvera imaju osnovnu razinu računalne i tehničke pismenosti. 
## 2.4.	Ograničenja
S obzirom na obradu i pohranu osobnih podataka korisnika, "EcoRecycle Manager" mora biti u potpunoj usklađenosti s Općom uredbom o zaštiti podataka (GDPR). S obzirom na potrebu za pristupom softveru računala postoji potreba za optimizacijom performansi i kompatibilnosti s ograničenim resursima, kao što su memorija i procesorska snaga. S obzirom na važnost procesa recikliranja za okoliš, "EcoRecycle Manager" mora osigurati visoku razinu pouzdanosti i dostupnosti. To može zahtijevati korištenje specifičnih programskih praksi, standarda, alata za modeliranje i testiranje kako bi se osiguralo bez prekidno funkcioniranje aplikacije.
## 2.5.	Pretpostavke i ovisnosti

U procesu razvoja softverskog rješenja "EcoRecycle Manager", nekoliko je pretpostavki i otvorenih pitanja čiji bi naknadni ishodi mogli značajno utjecati na zahtjeve specificirane u ovom dokumentu. Pretpostavka je da će trenutno korištene tehnološke platforme, operacijski sustavi i DMBS-ovi ostati stabilni i podržani tijekom razvojnog ciklusa softvera. Promjene ili zastarijevanje ovih tehnologija mogli bi zahtijevati znatne prilagodbe. Pretpostavlja se da trenutne lokalne i EU regulative koje utječu na upravljanje otpadom i zaštitu podataka (poput GDPR-a) neće doživjeti značajne promjene u bliskoj budućnosti. Također postavlja se i pitanje postoji li vjerojatnost promjene zakonskih regulativa koje bi mogle utjecati na procese upravljanja otpadom i recikliranja te kakav bi bio utjecaj na softverske zahtjeve. Tijekom izrade softverskog rješenja ne očekuju se takve izmjene koje bi izazvale promjene na razini softverskih zahtjeva. 
## 2.6.	Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

# 3. Funkcionalni zahtjevi

| Identifikator | FZ-1 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti pristup samo prijavljenim korisnicima. |
| **Obrazloženje** | EcoRecycle Manager mora ograničiti pristup važnim podatcima samo zaposlenicima firme. |
| **Način provjere** | Zaposlenici dobivaju vlastito korisničke podatke, korisničko ime i lozinku s se prijavljuju u sustav. Klikom na “prijava se” korisnik se prijavljuje u sustav sa svojom ulogom “radnik” ili “menadžer”. |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-2 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti prikaz evidencije trenutno dostupnih materijala  |
| **Obrazloženje** | Funkcija prikaza evidencije trenutno dostupnih materijala ključna je za efikasno upravljanje resursima unutar reciklažnog dvorišta. Omogućava brzu identifikaciju i pristup informacijama o dostupnim materijalima, što je temelj za optimizaciju procesa recikliranja. Pruža temelj za informirano odlučivanje, omogućavajući menadžmentu i operativnom osoblju da bolje planiraju potrebe za nabavom i upotrebu materijala. Također se poveća i transparentnost u procesu recikliranja.  |
| **Način provjere** | Popis evidencije trenutno dostupnih materijala dostupan je svakom korisniku koji se uspješno prijavi.  |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-3 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti ulozi “menadžer” definiranje informacija o kapacitetu i cijenama   |
| **Obrazloženje** | Radi moguće promjene cijena, nužno je postojanje korigiranja cijena. Također u slučaju proširenja/smanjenja kapaciteta mora postojati opciju dostupna samo ulozi “menadžer” s kojom bi to bilo moguće izmijeniti.   |
| **Način provjere** | Klikom na “ažuriraj cijene” otvara se mogućnost unosa novih cijena, isto vrijedi i za kapacitete.   |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-4 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti evidenciju primljenih materijala u skladište    |
| **Obrazloženje** | Funkcija evidencije primljenih materijala u skladište je temeljni zahtjev za reciklažna dvorišta. Omogućavanje precizne i ažurirane evidencije ulaznih materijala ključno je za učinkovito upravljanje zalihama, omogućujući organizacijama da prate količine, vrste i status svih materijala od trenutka njihovog prijema.   |
| **Način provjere** | Sučelje “Evidencija primljenih materijala u skladištu” otključano je za sve prijavljene korisnike.   |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-5 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti ispis statistike skladišta      |
| **Obrazloženje** | Funkcionalnost ispisa statistike skladišta u sustavu reciklažnih dvorišta, neophodna je za pružanje dubinskog uvida u operacije skladištenja i upravljanje zalihama. Statistika će obuhvaćati materijali koji su neobrađeni, materijali koji su u obradi, rezervirani materijali, dostupni materijali te sve to ukupno kako bi se znalo koliko točno kojeg materijala ima u skladištu.   |
| **Način provjere** | Na sučelju “Evidencija primljenih materijala u skladištu” postoji kartica “Statistika”, klikom na nju otvara se poseban prozor koji prikazuje statuse materijala i njihovu količinu.     |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-6 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti kreiranje novih transakcija  |
| **Obrazloženje** | Transakcija može biti ili kupovina materijala ili rezervacija. Neophodno je dodati ovu funkcionalnost kako bi sustav evidencije skladišta bio u potpunosti funkcionalan. |
| **Način provjere** | Na sučelju “Evidencija primljenih materijala u skladištu” postoji kartica “Nova transakcija”, klikom na nju otvara se poseban prozor koji prikazuje podatke koje zaposlenik mora unesti kako bi dodao novu transakciju.    |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-7 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti popis svih rezervacija    |
| **Obrazloženje** | Popis svih rezervacija je nužan kako bi zaposlenik znao koliko je materijala već rezervirano. S tim podatkom znao bi koliko jos materijala može biti rezervirano.  |
| **Način provjere** | Na sučelju “Evidencija primljenih materijala u skladištu” postoji kartica “Popis rezervacija”, klikom na nju otvara se poseban prozor koji prikazuje podatke o svim aktivnim rezervacijama.    |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

| Identifikator | FZ-8 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti ulozi “menadžer” kreiranje izvještaja   |
| **Obrazloženje** | Pružanje mogućnosti za kreiranje izvještaja omogućuje menadžerima pristup relevantnim podacima potrebnim za informirano donošenje odluka.  |
| **Način provjere** | Funkcionalnost je dostupna samo ulozi “menadžer”. Na sučelju “Evidencija primljenih materijala u skladištu” postoji kartica “Generiraj izvješće”, klikom na nju otvara se poseban prozor u kojem je ponuđeno generiranje izvješće prema raznim filterima kao što su vrsta materijala.  |
| **Prioritet [1-5]** | 1 |
| **Izvor/Porijeklo** | Grad Varaždin |

## 3.1.	Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:
* FZ – 1 - Sustav će omogućiti pristup samo autentificiranim korisnicima.
* FZ – 2 - Sustav će omogućiti prikaz evidencije trenutno dostupnih materijala 
* FZ – 3 - Sustav će omogućiti ulozi “menadžer” definiranje informacija o kapacitetu i cijenama 
* FZ – 4 - Sustav će omogućiti evidenciju primljenih materijala u skladište 
* FZ – 5 - Sustav će omogućiti ispis statistike skladišta  
* FZ – 6 - Sustav će omogućiti kreiranje novih transakcija  
* FZ – 7 - Sustav će omogućiti popis svih rezervacija  
* FZ – 8 - Sustav će omogućiti ulozi “menadžer” kreiranje izvještaja 

# 4. Nefunkcionalni zahtjevi
## 4.1. Izgled softvera
NFZ-1 – Sustav će pratiti formalan i korporativni stil grafičkog sučelja.
## 4.2.	Izvođenje softvera i okruženje
NFZ-2 – Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.
## 4.3.	Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.
# 5.	Skice zaslona
[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/LOG%20IN%20PAGE.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/LOG%20IN%20PAGE.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20dostupnih%20materijala%20RADNIK.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20dostupnih%20materijala%20RADNIK.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20dostupnih%20materijala%20MENAD%C5%BDER.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20dostupnih%20materijala%20MENAD%C5%BDER.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20primljenih%20materijala%20u%20skladi%C5%A1te%20RADNIK.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20primljenih%20materijala%20u%20skladi%C5%A1te%20RADNIK.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20primljenih%20materijala%20u%20skladi%C5%A1te%20MENAD%C5%BDER.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/evidencija%20primljenih%20materijala%20u%20skladi%C5%A1te%20MENAD%C5%BDER.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/STATISTIKA.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/STATISTIKA.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/POPIS%20REZERVACIJA.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/POPIS%20REZERVACIJA.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/NOVA%20TRANSAKCIJA.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/NOVA%20TRANSAKCIJA.png)

[![opis slike](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/NOVA%20REZERVACIJA.png)](https://github.com/foivz/pi2024-zadace-aadzaga22/blob/1c6331f72552c38a8c7e581885fe9c4587d6a1a1/Documentation/NOVA%20REZERVACIJA.png)
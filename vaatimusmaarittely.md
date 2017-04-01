# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Opinnäytetyön arviointi JAMK:issa vaatii tällä hetkellä paljon paperisotaa, eivätkä kaikki käytä sitä arvioitaessa JAMK:in arvostelupohjaa. JAMK on näin sähköisen opinnäytetyön arviointijärjestelmän tarpeessa.

### Palvelukuvaus

Palvelu on sähköinen opinnäytetyön arviointijärjestelmä. Järjestelmän on tarkoitus vähentää tarvittavien paperien määrää.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen, JAMK

### Vaatimusmäärittelyn toimittaja

Tuomas Luukinen, JAMK

## Asiakastarina
Oppilaan asiakastarina



## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](https://github.com/TuomasL96/ttos0100/wiki/Profiilikuvaukset)
## Sidosryhmäkuva (Stakeholder map)
![](https://github.com/TuomasL96/ttos0100/blob/master/sidosryhm%C3%A42.png?raw=true)


## Asiakaspolku (Customer Journey)
### Oppilaan asiakaspolku
![Oppilaan asiakaspolku](https://github.com/TuomasL96/ttos0100/blob/master/Oppilaan%20polku(1).png)

## Yleiset käyttötapaukset (General Use Cases)
[Opinnäytetyön arviointi](https://github.com/TuomasL96/ttos0100/wiki/Arviointi)

[Raportin päivitys](https://github.com/TuomasL96/ttos0100/wiki/Raportin-p%C3%A4ivitys)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Opiskelijan tulee antaa opinnäytetyön tilaajan tiedot | toiminnallinen |
| REQ002 | Opiskelijan tulee antaa vertaisarvioijan tiedot | toiminnallinen |
| REQ003 | Sovelluksen pitää ilmoittaa kuittauksesta | toiminnallinen|
| REQ004 | Opinnäytetyö pitää pystyä poistamaan. | toiminnallinen |
| REQ005 | Koulutusvastaavan pitää pystyä muokkaamaan arvioijien tietoja. | toiminnallinen |
| REQ006 | Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi ect ei tapahdu tietyn ajan kuluessa. | toiminnallinen |
| REQ007 | Teidostojen uploadaaminen | toiminnallinen |
| REQ008 | Arvostelu linkkien toiminta loppuu arvostelun jälkeen | toiminnallinen |
| REQ009 | Käyttäjät kirjataan ulos tietyn aikamäärän poissaolon jälkeen | toiminnallinen |
| REQ0010 | Mahdollisuus jatkaa lomakkeiden täyttöä myöhemmin | toiminnallinen |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelun pitää toimia JAMK:in verkon ulkopuolella | Käytettävyys |
| REQ002 | Pitää toimia kaikilla käytetyimmillä selaimilla | Käytettävyys |
| REQ003 | Sovelluksen pitää pystyä käyttämään JAMK:in tietokantaa | Tiedon hallinta |

### Suorituskyky? (Performance)

| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Ruuhkanhallinta | Suorituskykys |
| REQ002 | Palvelun käytön olisi hyvä olla sulavaa | Suorituskyky |


### Luotettavuus?
| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelun tulee ottaa varmuuskopioita usein | Luotettavuus |

### Tietoturva?
| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Käyttäjä tulee aina varmentaa | Tietoturva |
| REQ002 | Palvelun tulee käyttää salattua yhteyttä | Tietoturva |


### Käytettävyys
|:-:|:-:|:-:|
| REQ001 | Virheilmoitkset selkeitä | Käytettävyys |
| REQ002 | Näkörajoitteisille sopiva käyttöliittymä | Käytettävyys |
| REQ003 | Lokalisaatio| Käytettävyys |


## Palvelu MockUp-prototyyppi

## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )




# Arkkitehtuuriin/teknologiaan liityvät vaatimukset



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


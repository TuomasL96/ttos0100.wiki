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
- Ohjaaja 1 asiakastarina

Ohjaaja saa sähköpostissaan ilmoituksen, että hän tulee olemaan henkilön x ohjaaja opinnäytetyöhön aiheelta x.

Ohjaaja saa raportin uusista versioista ilmoituksen, hän voi syöttää raportin luettuaan järjestelmään korjausehdotuksia.

Tämä jatkuu, kunnes ehdotettavia korjauksia ei enää ole. Tässä kohtaa merkitsee ohjaaja raportin versioksi 0.99 ja lähettää sen ohjaaja 2:lle. 

Ohjaaja 2 on antanut viimeiset korjausehdotukset ja oppilas korjannut niiden mukaisesti. Ohjaaja saa linkin työn arviointiin ja hän arvioi raportin.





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

## Touchpoint (sequence diagram)
![Touchpoint](https://github.com/TuomasL96/ttos0100/blob/master/Touchpoint.png?raw=true)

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
| REQ003 | Virheilmoitkset selkeitä | Käytettävyys |
| REQ004 | Näkörajoitteisille sopiva käyttöliittymä | Käytettävyys |
| REQ005 | Sovelluksen pitää pystyä käyttämään JAMK:in tietokantaa | Tiedon hallinta |

### Suorituskyky? (Performance)

| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Ruuhkanhallinta | Suorituskykys |
| REQ002 | Palvelun käytön olisi hyvä olla sulavaa | Suorituskyky |


### Luotettavuus?
| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelun tulee ottaa varmuuskopioita usein | Luotettavuus |
| REQ002 | Kuormanhallinta | Luotettavuus |

### Tietoturva?
| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Käyttäjä tulee aina varmentaa | Tietoturva |
| REQ002 | Palvelun tulee käyttää salattua yhteyttä | Tietoturva |

## Palvelu MockUp-prototyyppi

## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Muistutus](https://github.com/TuomasL96/ttos0100/wiki/Muistutus-Ominaisuus) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

# Testauksen vaatimukset (Testing requirements)

### Testattavuus
| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| REQ001 | [Sisäänkirjautuminen](https://github.com/TuomasL96/ttos0100/wiki/Sis%C3%A4%C3%A4nkirjautuminen-testi)| Testattavuus | 
| REQ002 | Tiedostojen uploadaaminen | Testattavuus | 
| REQ003 | Lomakkeen täyttö | Testattavuus | 
| REQ004 | Käyttäjien täytyy uloskirjautua automaattisesti x ajan kuluttua | Testattavuus | 
| REQ005 | [Arviointilinkkien luonti](https://github.com/TuomasL96/ttos0100/wiki/Arviointilinkkien-luonti--testi) | Testattavuus | 

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


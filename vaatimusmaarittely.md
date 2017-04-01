# Vaatimusmäärittely


## Sisällysluettelo

* [Johdatus](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#johdatus)
* [Asiakastarina](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleiset käyttötapaukset](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Touchpoint](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#touchpoint-sequence-diagram)
* [Yleiset toiminnalliset vaatimukset](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#testaus-ja-laadunvarmistus)
* [Lähteet](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#l%C3%A4hteet)

## Johdatus

Opinnäytetyön arviointi JAMK:issa vaatii tällä hetkellä paljon paperisotaa, eivätkä kaikki käytä sitä arvioitaessa JAMK:in arvostelupohjaa. JAMK on näin sähköisen opinnäytetyön arviointijärjestelmän tarpeessa.

### Palvelukuvaus

Palvelu on sähköinen opinnäytetyön arviointijärjestelmä, jossa opinnäytetyön korjaaminen ja arviointi tapahtuu. Järjestelmän on tarkoitus vähentää tarvittavien paperien määrää.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen, JAMK

### Vaatimusmäärittelyn toimittaja

Tuomas Luukinen, JAMK

## Asiakastarina
- Ohjaaja 1 asiakastarina

Opettaja Olli saa sähköpostissaan ilmoituksen, että hän tulee toimimaan opiskelija olivian ohjaajana opinnäytetyöhön aiheelta juttu123ab

Olli saa opinnäytetyön uusista versioista ilmoituksen. Raportin luettuaan hän lähettää Olivialle korjausehdotuksia.

Tämä pallottelu jatkuu, kunnes ehdotettavia korjauksia ei enää ole. Tässä kohtaa merkitsee Olli raportin versioksi 0.99 ja lähettää sen ohjaaja 2:lle, eli Hennalle. 

Henna on antanut viimeiset korjausehdotukset ja oppilas korjannut työnsä niiden mukaisesti. Olli saa sähköpostiin linkin opinnäytetyön arviointiin ja hän arvioi sen.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](https://github.com/TuomasL96/ttos0100/wiki/Profiilikuvaukset)
## Sidosryhmäkuva (Stakeholder map)
![](https://github.com/TuomasL96/ttos0100/blob/master/sidosryhm%C3%A42.png?raw=true)


## Asiakaspolku (Customer Journey)
- Oppilaan asiakaspolku
![Oppilaan asiakaspolku](https://github.com/TuomasL96/ttos0100/blob/master/oppilaspolku.png?raw=true)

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
| REQ010 | Mahdollisuus jatkaa lomakkeiden täyttöä myöhemmin | toiminnallinen |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelun pitää toimia JAMK:in verkon ulkopuolella | Käytettävyys |
| REQ002 | Palvelun tulee ottaa varmuuskopioita usein | Tiedon hallinta |
| REQ003 | Pitää toimia kaikilla käytetyimmillä selaimilla | Käytettävyys |
| REQ004 | Virheilmoitkset selkeitä | Käytettävyys |
| REQ005 | Näkörajoitteisille sopiva käyttöliittymä | Käytettävyys |
| REQ006 | Sovelluksen pitää pystyä käyttämään JAMK:in tietokantaa | Tiedon hallinta |
| REQ007 | Järjestelmään voi kirjautua JAMK:in tunnuksilla | Käytettävyys |

### Suorituskyky? (Performance)

| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelua toimii vaikka käyttäjiä olisi paljon (ruuhkanhallinta) | Suorituskykys |
| REQ002 | Palvelu toimii ilman flashia tai muita laajennuksia  | Suorituskyky/tietoturva |
| REQ003 | Palvelun käyttö on "sulavaa" | Suorituskyky |

### Tietoturva?
| Id | Vaatimus | Kategoria |
|:-:|:-:|:-:|
| REQ001 | Ainakin ensimmäisellä sisäänkirjautumisella pitää käyttäjä varmentaa esim. pankkitunnuksilla | Tietoturva |
| REQ002 | Palvelun tulee käyttää salattua yhteyttä | Tietoturva |

## Palvelu MockUp-prototyyppi
![mockup ](https://github.com/TuomasL96/ttos0100/blob/master/kuva1.png)
[Mockup](https://github.com/TuomasL96/ttos0100/wiki/Mockup)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | 
| :-: | :-: | 
| [Ilmoitus](https://github.com/TuomasL96/ttos0100/wiki/Ilmoitus-Ominaisuus) |Keskitaso | 
| [Upload](https://github.com/TuomasL96/ttos0100/wiki/Upload-ominaisuus) | Korkea | 
| [Arvostelu](https://github.com/TuomasL96/ttos0100/wiki/Arvostelu-ominaisuus) | Korkea |


# Testaus ja laadunvarmistus
### Testattavuus
| Id | Vaatimuksen kuvaus | Lähde | kategoria | 
|:-:|:-:|:-:|:-:|
| TT001 | [Sisäänkirjautuminen](https://github.com/TuomasL96/ttos0100/wiki/Sis%C3%A4%C3%A4nkirjautuminen-testi)| [REQ007](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements) | Testattavuus | 
| TT002 | [Tiedostojen uploadaaminen](https://github.com/TuomasL96/ttos0100/wiki/Upload-Testi) | [REQ007](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) | Testattavuus | 
| TT003 | [Arviointilomakkeen täyttö](https://github.com/TuomasL96/ttos0100/wiki/Arviointilomakkeen-t%C3%A4ytt%C3%B6-testi) | [REQ010](https://github.com/TuomasL96/ttos0100/wiki/Upload-Testi) | [REQ007](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) | Testattavuus | 
| TT004 | [Ilmoitusten toimivuus](https://github.com/TuomasL96/ttos0100/wiki/Ilmoitus-testi) | [Tiedostojen uploadaaminen](https://github.com/TuomasL96/ttos0100/wiki/Upload-Testi) | [REQ003,REQ006,REQ009](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) | Testattavuus | 
| TT005 | [Arviointilinkkien luonti](https://github.com/TuomasL96/ttos0100/wiki/Arviointilinkkien-luonti--testi) | [Tiedostojen uploadaaminen](https://github.com/TuomasL96/ttos0100/wiki/Upload-Testi) | [REQ008](https://github.com/TuomasL96/ttos0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) | Testattavuus | 

# Lähteet

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely



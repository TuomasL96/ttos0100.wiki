## Testitapaus ID : TT002

- Testitapauksen suunnittelija: Tuomas
- Testitapauksen hyväksyjä: Tuomas
- Luontipvm : 1.4.2017

### Päivityshistoria

    versio 0.1 - 1.4.2017 - Tuomas - testitapaus luotu

### Testin kuvaus

Tarkistetaan että käyttäjä (oppilas), pystyy lataamaan(upload) tiedostoja.

### Testin tavoite

Käyttäjä pystyy lataamaan tiedostoja ja testataan tiedostojen turvallisuustarkistus/rajoitus.

### Alkutilanne (Pre-state):

Oppilas on kirjautunut palveluun ja on valmiina lataamaan tiedoston.

 ### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
|:-:|:-:|
| 1. Oppilas valitsee tiedoston | tiedoston valinta onnistuu | 
| 2. Oppilas painaa upload -painiketta | lataaminen onnistuu ja siitä tulee ilmoitus |
| 3. Toista eri nimisillä ja tyyppisillä tiedostoilla 20-50 kertaa | vääränlaisista teidostotyypeistä tulee ilmoitus |


### Huomioitavaa testin aikana
- Käytetään toimivia tunnuksia
- Pitää kokeilla mahdollisimman monia eri tiedostonimiä

### Testin lopputilanne
Käyttäjän hyväksytysti lähetetyt tiedostot löytyvät palvelimelta.

### Testin tulos (Pass/Fail Criteria)
Kaikki hyväksytyt tiedostot saapuvat perille ja vääriä tiedostomuotoja ei lähetetä palvelimelle.
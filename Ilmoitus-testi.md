## Testitapaus ID : TT004

- Testitapauksen suunnittelija: Tuomas
- Testitapauksen hyväksyjä: Tuomas
- Luontipvm : 1.4.2017

### Päivityshistoria

    versio 0.1 - 1.4.2017 - Tuomas - testitapaus luotu

### Testin kuvaus

Tässä testataan ilmoitusten (esim. autom. uloskirjautumisen ilmoitus, uusi opinnäytetyön versio -ilmoitus) toimivuutta

### Testin tavoite

Kaikkien ilmoitusten tulee toimia.

### Alkutilanne (Pre-state):
Käyttäjä on palvelun sisäänkirjautumisnäytöllä.
Ohjaaja 1 ei ole antanut korjausehdotuksia pitkään aikaan.

 ### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
|:-:|:-:|
| 1. Ohjaaja 1 kirjautuu sisään | Ohjaaja 1 saa ilmoituksen opinnäytetyön uusista versioista  |
| 2. Ohjaaja 1 painaa "OK" painiketta |  |
| 3. Ohjaaja 1 antaa korjausehdotuksia ja kirjautuu ulos|  |
| 4. Oppilas kirjautuu sisään | Häntä odottaa ilmoitus korjausehdotuksista |
| 5. Oppilas painaa "OK" | |
| 6. Oppilas odottaa koskematta mihinkään | Kun käyttäjä ollut poissa tietyn ajan kirjautuu hän automaattisesti ulos ja siitä tulee ilmoitus |

### Huomioitavaa testin aikana
- Ilmoitusten toimivuutta tulee testata useilla eri selaimilla

### Testin lopputilanne

Käyttäjä on kirjautunut ulos

### Testin tulos (Pass/Fail Criteria)
Kaikki ilmoitukset toimivat.
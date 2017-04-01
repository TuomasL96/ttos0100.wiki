## Testitapaus ID : TT005

- Testitapauksen suunnittelija: Tuomas
- Testitapauksen hyväksyjä: Tuomas
- Luontipvm : 1.4.2017

### Päivityshistoria

    versio 0.1 - 1.4.2017 - Tuomas - testitapaus luotu

### Testin kuvaus

Tässä testataan arviointilinkkien luominen ja lähetys

### Testin tavoite

Linkit ovat randomisoituja ja ne lähtevät oikeille henkilöille

### Alkutilanne (Pre-state):

Järjestelmään on kirjauduttu Ohjaaja 2 -tunnuksilla.

 ### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
|:-:|:-:|
| 1. Käyttäjä ruksaa ruudun "Opinnäytetyö on valmis arviontia varten" |   | 
| 2. Käyttäjä painaa painiketta "Tallenna muutokset" | Ilmoitetaan että muutokset ovat tallentuneet |
| 3. Järjestelmä luo arviointilinkit | Arviointilinkkien luonti onnistuu |
| 4. Järjestelmä lähettää linkit jokaisen osapuolen sähköpostiin | Kaikki saavat sähköpostissa linkin |
| 5. Käyttäjä lukee sähköpostilinkin | Linkki on toimiva ja sinulle tarkoitettu |

### Huomioitavaa testin aikana
- Tulee testata useilla eri käyttäjätunnuksilla

### Testin lopputilanne
Kaikki osapuolet ovat saaneet toimivan ja oikean sähköpostilinkin.

### Testin tulos (Pass/Fail Criteria)
Kaikki odotetut tulokset täytetään
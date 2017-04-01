## Testitapaus ID : TT001

- Testitapauksen suunnittelija: Tuomas
- Testitapauksen hyväksyjä: Tuomas
- Luontipvm : 31.03.2017

### Päivityshistoria

    versio 0.1 - 31.03.2017 - Tuomas - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että kirjautuminen toimii kunnolla kaikilla käyttäjillä ja että kirjautujasta riippuen näyttää oikeat tiedot.

### Testin tavoite

Testataan eri oppilaan ja opettajan tunnuksilla, että opettaja ei saa oppilaan ruutuja auki ja oppilas ei saa opettajan ruutuja auki. Vain ne tiedot mitää kuuluu nähdä myös näkyy.

### Alkutilanne (Pre-state):

Palvelu on päällä. Kirjautumissivu on auki.

 ### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
|:-:|:-:|
| 1. Kirjoita tunnukset kenttään |  | 
| 2. Kirjaudu sisään | Kirjautuminen onnistuu, sivut ovat käyttäjän mukaiset |
| 3. Kirjaudu Ulos | Uloskirjautuminen onnistuu |
| 4. Toista eri käyttäjätunnuksilla 10 kertaa |  |

### Huomioitavaa testin aikana
- Käytetään toimivia tunnuksia
- Mitä liikennettä tapahtuu kirjautuessa
- Oikea sivu kirjautumisen jälkeen

### Testin lopputilanne
Kirjautumiset onnistuvat ja käyttäjät saavat oikeat sivut

### Testin tulos (Pass/Fail Criteria)
Kaikki kirjautumiset menevät oikeille sivuille
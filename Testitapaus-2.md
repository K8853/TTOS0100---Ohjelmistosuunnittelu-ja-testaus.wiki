## Testitapaus ID: 2
* Testitapauksen suunnittelija: Pasi Hassani
* Testitapauksen hyväksyjä:
* Luontipvm: 29.3.2017

## Päivityshistoria
* versio 0.1 - 29.3.2017 - Pasi Hassani - Testitapaus luotu

## Testitapauksen kuvaus
* Testataan dokumentin tuomista palveluun ja lataamista palvelusta.

## Lähde testille
Testi on suunniteltu [Käyttötapaus 2: Versionhallinta](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus:-Versionhallinta) ja [Ominaisuus: Versionhallinta](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Ominaisuus:-Versionhallinta) pohjalta

## Alkutilanne
* Opiskelijan pitää olla kirjautuneena palveluun.
* Opiskelijalla pitää olla ohjaaja

## Testiaskeleet
| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Lähetetään työ palveluun | Työ menee palveluun |
|  | Ohjaaja näkee työn |
| 2. Työn katseleminen | Työ avautuu selaimessa |
| 3. Työn lataaminen | Työ latautuu tietokoneelle |


## Huomioitavaa testin aikana
* Testin aikana on oleellista seurata oppilaan, sekä ohjaajan näkökulmia, jotta voidaan varmistaa, että palvelu toimii halutulla tavalla.

## Testin lopputilanne
* Lopputilanne: Opiskelija voi tuoda tiedostoja palveluun,sekä ladata ja katsoa tiedostojaan palvelussa

## Testin tulos
* PASS: Opiskelija voi ladata tiedoston palveluun, sekä katsoa/ladata sitä. Ohjaaja voi lukea ohjattavansa tiedostoja.
* FAIL: Opiskelija ei saa ladattua tiedostoja palveluun. Ohjaajat eivät näe ohjattavansa tiedostoja.
## Testitapaus ID: 1
* Testitapauksen suunnittelija: Pasi Hassani
* Testitapauksen hyväksyjä:
* Luontipvm: 29.3.2017

## Päivityshistoria
* versio 0.1 - 29.3.2017 - Pasi Hassani - Testitapaus luotu

## Testitapauksen kuvaus
* Testataan kirjautuminen ASIO-tunnuksilla

## Lähde testille
Testi on suunniteltu [Käyttötapaus 1: Login](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus:-Login) Pohjalta

## Alkutilanne
* Opiskelijalla pitää olla ASIO-tunnukset, ja vaadittavat tiedot ASIO-tietokannassa

## Testiaskeleert
| Askel | Odotettu tulos |
|:-:|:-:|
| Syötetään login tiedot ja painetaan login nappia | Opiskelija pääsee sisään palveluun |
| Muunnetaan opiskelijan tietoja ASIO:ssa | Tiedot päivittyvät palveluun |

## Huomioitavaa testin aikana
* Ei huomioitavaa

## Testin lopputilanne
* Lopputilanne: Opiskelijan pääsy palveluun ASIO-tunnuksilla on varmistettu

## Testin tulos
* PASS: Opiskelija pääsee kirjautumaan palveluun ASIO-tunnuksilla. Palvelu myös hakee päivittyneet tiedot ASIO-tietokannasta automaattisesti.
* FAIL: Opiskelija ei pääse kirjautumaan palveluun, eikä tiedot päivity.
## Käyttötapaus: Login
Kirjautuminen tapahtuu ASIO-käyttäjätunnuksilla. Palvelu käyttää ASIO:n tietokantaa käyttäjätietojen pohjana.

## Esitiedot/ehdot
* Palvelun täytyy olla yhteydessä ASIO:n tietokantaan käyttäjätietojen varmistamiseksi kirjautumistapahtumassa. Jos yhteyttä tietokantaan ei ole, niin kirjautuminen ei ole mahdollista.
* Palvelu tunnistaa käyttäjän tunnuksen mukaan (oppilas, opettaja tms.)

## Käyttötapauksen kuvaus
* 1. Käyttäjä syöttää kirjautumistietonsa ja kirjautuu järjestelmään.
* 2. Järjestelmä tarkistaa kirjautumistietojen oikeellisuuden ASIO-tietokannasta.
* 3. Järjestelmä hakee rekisteristä käyttäjän tunnisteet ja tiedot ja ohjaa käyttäjän palvelun etusivulle.

## Poikkeukset
* 1. Väärä kirjautuminen: Käyttäjän syöttämät kirjautumistiedot eivät vastaa tietokannan hakemia tietoja, joten palvelu hylkää kirjautumisen ja pyytää kirjautumistiedot uudelleen.

## Lopputulos
Käyttäjä pääsee kirjautumaan sivulle ja suorittamaan toimenpiteitä oikeuksiensa mukaisesti.
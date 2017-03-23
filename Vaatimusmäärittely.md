# Vaatimusmäärittely

### Johdatus

Tilaaja, tässä tapauksessa Karo, on tilannut järjestelmän päättötyön arviointiprosessiin. Tilaajalla on tällä hetkellä sivu, joka ajaa osaa tästä prosessista.

### Palvelukuvaus

Asiakkaamme haluaa järjestelmän, joka on mahdollisimman paljon automatisoitu. Eli siis, käyttäjä eli oppilas syöttää järjestelmään päättötyöehdotuksen, mikä sitten automaattisesti etenee vaiheittain.
* Päättötyö menee KV-vastaavalle, joka hyväksyy päättötyöehdotuksen.
* Ohjaajat vastaanottavat päättötyöehdotuksen, pääasiallinen ohjaaja neuvoo tässä vaiheessa opiskelijaa, ennenkuin järjestelmässä edetään.
* Toinen ohjaaja lukee päättötyön läpi ja ehdottaa vielä viimeiset korjausehdotuksensa.
* Opiskelija viimeistelee päättötyön ja lähettää sen arvioitavaksi.
* Arviointikone lähettää viestin kaikille arvioijille jossa on linkki arviointilomakkeeseen. Vastaukset saatuaan kone      syöttää arvostelun eteenpäin, järjestelmän ulkopuolelle.

## Asiakastarina

Opiskelijan asiakastarina

Opiskelijalla välähtää päässä, ja keksii idean päättötyölleen. Opiskelija syöttää ehdotuksen järjestelmään, ja odottaa sen jälkeen KV-vastaavan hyväksyntää.

Kun vastaus viimein saapuu, siinä ilmotetaan onko ehdotus hyväksytty ja ketkä toimivat ohjaajina. Tämän jälkeen opiskelija rupeaa työstämän projektiaan ja välillä päivittää sitä järjestelmään että arvioija #1 voi antaa välipalautteensa projektista. 

Opiskelija työstää niin projektia pitkään, että arvioija #1 toteaa että voidaan laittaa eteenpäin arvioija #2:lle, joka sitten vielä lukaisee työn läpi, ja antaa oman palautteensa siitä opiskelijalle. 

Nyt opiskelija viimeistelee päättötyönsä ja lähettää projektin arviotavaksi. Arvioinnin jälkeen opiskelija saa arvosanan päättötyöstään.

## Asiakaspolku

![](http://i.imgur.com/o7ioH1e.jpg)

### Opiskelijan yksilöpolku
* [Opiskelija - Yksilöpolku](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Opiskelija---Yksil%C3%B6polku)

## Sidosryhmät ja profiilit

### Sidosryhmäkuva

![](http://i.imgur.com/iw2JUX0.png)

### Profiilit
* [Elias Igs - Opiskelija](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Elias-Igs-Opiskelija)
* [Olli Ohjaaja - Ohjaaja](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Olli-Ohjaaja)
* [Kirsi Harava - Ohjaaja 2](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Kirsi-Harava)
* [Harri Hakkeri - Hakkeri](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Harri-Hakkeri)
* [Verneri Vertainen - Vertaisarvioija](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Verneri-Vertainen)
* [Kari Kolee - Opetusvastaava](https://github.com/K8853/TTOS0100---Ohjelmistosuunnittelu-ja-testaus/wiki/Kari-Kolee)

## Touchpoint
![Touchpoint](http://i.imgur.com/XZ938NY.png)

## Mockup
### [Mockup - prototyyppi](https://ninjamock.com/s/S6QQJ)
![Mockup-kuva](https://camo.githubusercontent.com/5f68a55cff71a6039475719550a97a5d1cf0ff54/687474703a2f2f692e696d6775722e636f6d2f6756694a6165582e706e67)

## Palvelun yleisiä toiminnallisia vaatimuksia 

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| EB1328 | Järjestelmän pitää olla yhteydessä asio-tietokantaan | Tiedonhallinta | Pasi Hassani | 
| EB1329 | Opiskelijan pitää pystyä kirjautumaan järjestelmään | Käytettävyys | Pasi Hassani | 
| EB1330 | Opiskelijan pitää pystyä lataamaan sopimukset järjestelmään | Käytettävyys | Pasi Hassani | 
| EB1331 | Ohjaajan pitää pystyä muokkaamaan ja lukemaan raporttia lataamatta sitä | Käytettävyys | Pasi Hassani | 
| EB1332 | Opiskelijan pitää pystyä muokkaamaan vertaisarvioijan tietoja | Tiedonhallinta | Pasi Hassani | 
| EB1333 | Opinnäytetöitä pitää pystyä poistamaan järjestelmästä | Tiedonhallinta | Pasi Hassani | 
| EB1334 | Järjestelmän pitää pystyä ilmoittamaan missä vaiheessa arviointi on | Tiedonhallinta | Pasi Hassani | 
| EB1335 | Järjestelmän pitää pystyä näyttämään milloin työ on tuotu ja milloin sitä on muokattu | Käytettävyys | Pasi Hassani | 
| EB1336 | Järjestelmän pitää pystyä näyttämään ketkä ovat työtä arvioineet | Viestintä | Pasi Hassani | 
| EB1337 | Työ pitää olla myös ladattavissa omalle koneelle | Käytettävyys | Pasi Hassani | 




## Yleiset käyttötapaukset (General Use Cases)

![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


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

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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
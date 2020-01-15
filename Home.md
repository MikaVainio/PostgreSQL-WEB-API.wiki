# Web API PostgreSQL-tietokantaan
Tämän sovelluksen ja siihen liittyvien harjoitusten tarkoituksena on oppia rakentamaan sovellusrajapintoja tietokannan ja web-sovelluksen välille. Tämä on ns. backend-sovelluksen suunnittelua ja toteuttamista. Tuotettavat tiedot ovat JSON-muodossa, jolloin ihminen kykenee jo lukemaan niitä. Kun sovellukseen lisätään frontend-koodi, voidaan luoda täydellinen selaimelta käytettävä sovellus.

![Sovelluksen palvelimet](https://github.com/MikaVainio/PostgreSQL-WEB-API/blob/master/WikiSnippets/Drawings/WepAPIServers.png)

## Käsitteet ja lyhenteet
| Termi | Merkitys |
|----|----|
| API | Application Programming Interface. Sovellusrajapinta on määrittely siitä, missä muodossa sovellukset vaihtavat tietoja keskenään. |
| Arrow function | Nuolifunktio on ES6:n mukainen tapa kirjoittaa anonyymi funktio call back -funktioita käytettäessä. Parametrinä käytettävä nimetön funktio `function(param1, param2)`korvataan merkinnällä `(param1, param2) =>`. |
| Back end | Sovelluksen palvelimella suoritettava osa, jonka tehtävänä on tietovarastojen käyttäminen, käyttäjien hallinta, ym. taustalla suoritettavien tehtävien hoitaminen. |
| Blocking code | Sovellus odottaa toiminnon päättymistä, ennen kuin se jatkaa muun koodin suorittamista. -> Synkroninen toiminto |
| Call back | Funktiolle annetaan parametriksi toinen funktio. Ohjelman suoritus voi jatkua ennen kuin parametriksia annetun funktion suoritus on päättynyt. |
| CRUD | Create, Read, Update and Delete. Tietojen lisääminen, lukeminen ja poistaminen. Viittaa tietovarastojen perustoimintoihin. |
| ES6 | ECMAScript version 6 on European Computer Manufacturers Association -järjestön standardi, joka määrittelee javascript-koodin ominaisuudet ja syntaksin. Harjoituksissa on käytetty tätä syntaksia. Vanhemmissa ohjeissa saattaa olla erilainen syntaksi, mutta koodi toimii edelleen. ES6 on vuodelta 2015. http://www.ecma-international.org/ecma-262/6.0/ |
| Front end | Sovelluksen osa, joka tarjoaa käyttöliittymät ja selaimessa suoritettavat sovelluksen osat. |
| HTTP | Hyper Text Transfer Protocol määrittelee selaimen ja web-palvelimen välisen liikenteen muodon. Selain lähettää palvelimelle erilaisia pyyntöjä (request) ja saa niihin vastauksia (response) https://tools.ietf.org/html/rfc2616 |
| JSON | JavaScript Object Notation on tietojen esitystapa, jossa objektiin kuuluvat ominaisuudet esitetään avain-arvopareina. Avaimet sijoitetaan lainausmerkkien sisään. Tämä poikkeaa normaalista javascriptin objektien esitystavasta. https://www.w3schools.com/js/js_json_intro.asp |
| Middleware | Luokat tai funktiot, jotka pystyvät lukemaan ja tulkitsemaan HTTP-pyyntöjen sisältöä. |
| Node.js | Ajoympäristö ja ekosysteemi, jonka avulla voidaan luoda palvelinsovelluksia javascript-ohjelmointikielellä. Perustuu Googlen V8 javascript-moottoriin. https://nodejs.org/en/about/ |
| Nonblocking code | Sovellus ei jää odottamaan toiminnon valmistumista, vaan jatkaa koodin suorittamista -> asnynkroninen toiminto |
| REST | Representational State Transfer on arkkitehtuuri, joka määrittelee yleisellä tasolla 6 periaatetta, joiden mukaisesti web-sovellukset pitäisi rakentaa. https://en.wikipedia.org/wiki/Representational_state_transfer |
| Router | Palvelimen toiminto, joka huolehtii asiakkaan ohjaamisesta oikealle sivulle tai oikean datan lähettämisestä HTTP-pyyntöön sisältyneen URL:n perusteella. |
# Määrittely ja suunnittelu
Back end -sovelluksen tarkoituksena on siirtää tietoja PostgreSQL-tietokannan ja asiakassovelluksen välillä HTTP-protokollan avulla. Sovelluksen avulla halutaan ylläpitää asiakkaiden, työntekijöiden, ja työmaiden perustietoja. Tärkein tehtävä on tarkastuskäyntien syöttäminen. Käytössä on valmis tietokanta, joka toimii erillisessä PostgreSQL-tietokantapalvelimessa. Tietokannan rakenne on määritelty etukäteen. Rakenne on kuvattu [käsitemallissa.](https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki/2.-Tietokanta#tietokannan-rakenne)
## Tavoitteet
Tietokantaan halutaan syöttää tarkastuskäyntien tietoja. Pääasiallisena laitteena tarkastajat käyttävät älypuhelimia ja tabletteja. Front end -sovelluksia ei vielä ole suunniteltu, mutta todennäköisin vaihtoehto on HTML 5 ja CSS 3 -tekniikoihin perustuva web-sivusto. Myös erillisen asiakassovelluksen rakentaminen on mahdollista. HTTP-protokollaan perustuva REST API mahdollistaa molempien vaihtoehtojen rakentamisen sekä sovelluksen osien sijoittamisen erillisille palvelimille joko fyysisesti tai virtuaalisesti.
## Arkkitehtuuri
Palvelimet perustuvat avoimeen lähdekoodiin. Tietokantapalvelimena on PostgreSQL-palvelin, jonka tietoja käsitellään SQL-komennoilla. Palvelimen pääkäyttö ja pääosa raportoinnista hoidetaan erillisillä sovelluksilla. Pääkäyttö tapahtuu PG Admin ohjelmalla. Raportoinnissa käytetää PowerPivot for Excel -laajennusta [Npgsql](https://www.npgsql.org/)-rajapinnan kautta. Raportointi on rajattu tämän harjoituksen ulkopuolelle. Tietokantapalvelimen ja backend-palvelmimen välinen yhteys toteutetaan [Node-postgres-kirjaston](https://node-postgres.com/) avulla.

REST-API-rajapinnan palvelut tuotetaan [Node.js](https://nodejs.org/en/about/)-pohjaisella [Express-kirjastoon](https://expressjs.com/) pohjautuvan HTTP-palvelimen avulla. Tietoja HTTP-palvelimen ja -asiakkaan välillä välitetään JSON-muodossa. Palvelimen ohjelmointikielenä on Javascript (ES6) ja palvelimen asynroniset toiminnot on toteutettu callback-funtioita käyttämällä.  
### Palvelimet
### Sovelluksen modulit
Sovellus koostuu kahdesta ohjelmamodulista. `index.js` on palvelimen pääohjelma, joka huolehtii myös reititityksestä. `queries.js` on moduli, joka tarjoaa yhteyden tietokantaan.

Palvelin vastaanottaa HTTP-sanomia, joiden metodi, URL ja varsinaiseen sisältöön (body) kuuluvat avain-arvo-parit aikaansaavat tarvittavat tietokantaoperaatiot. Seuraavassa kaaviossa on kuvattu tietueen lisäys ja siihen liittyvät funktiot. `indes.js`-tiedostossa viitataan `queries.js`-tiedostoon käyttämällä oliota `db`. Se on määritelty `índex.js`-tiedostossa komennolla `db = require(./queries)`.
![](https://github.com/MikaVainio/PostgreSQL-WEB-API/blob/master/WikiSnippets/Pictures/HTTP-PDU%20(1).png)

Palvelin lähettää asiakkaalle vastauksena HTTP-statuskoodin ja tulosjoukon JSON-muodossa tai yksinkertaisen tekstimuotoisen viestin silloin, kun varsinaista tulosjoukkoa ei ole. Vastaus muodostetaan `queries.js`-tiedostossa. Seuraavassa koodikatkelmassa on tietueen lisäykseen liittyvä koodi kokonaisuudessaan.
```javascript
// Uuden työntekijän lisäys, callback-funktion parametreina HTTP-pyyntö ja siihen annettava vastaus
const createWorker = (request, response) => {
    const {givenname, surname} = request.body // HTTP-viestin body:n avain-arvo-parit 

    pool.query('INSERT INTO tyontekija (etunimi, sukunimi) VALUES ($1, $2)', [givenname, surname], (error, results) => {
        if (error) {
            throw error
        }
        response.status(201).send(`Uusi yöntekijä lisätty `) // Statuskoodi ja vastausviesti
    })
}
```
> :warning: Harjoituksen valmiissa ohjelmakoodissa ei ole kunnollista virheenkäsittelyä. Vakavat virheet pysäyttävät palvelimen. Myöhemmissä harjoituksissa sovellukseen lisätään rutiinit käyttäjästä, verkon toiminnasta ja itse datasta johtuvien virheiden hallintaan.


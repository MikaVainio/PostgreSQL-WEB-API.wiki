# Javasript koodin kirjoittaminen
Pelvelimella kirjoitettava koodi poikkeaa yleensä selainta varten kirjoitetusta koodista. Back end -ohjelmoinnissa huomiota kiinnitetään suorituskykyyn ja skaalautuvuuteen. Pyrkimyksenä on tuottaa asynkronista ohjelman suoritusta tukevaa koodia. Käytettävät valmiit kirjastot auttava tässä. Kun luo ohjelmaa noudattamalla kirjaston dokumentaation esimerkkejä, suorituskyvyn ylläpito ei yleensä muodostu ongelmaksi. Jos olet joskus kirjoittanut javascript-koodia selaimelle, pystyt myös tuottamaan palvelinkoodia. 
# Oikea kirjoitusasu
Javascript on kielenä erittäin joustava, ja sitä voi kirjoittaa lähes miten tahansa. Koodi on luettavampaa ja virheitä syntyy vähemmän, kun noudatat seuraavia sääntöjä:
* Vakiot merkitään varatulla sanalla `const`.
* Muuttujat merkitään varatulla sanalla `let`.
* Muuttujien ja vakioiden nimet kirjoitetaan pienellä alkukirjaimella ja ilman välilyöntejä tai alaviivaa, esimerkiksi  `userName` (dromedar Case).
* Luokkien nimet kirjoitetaan isolla alkukirjaimella ja merkitään varatulla sanalla `class`, esimerkiksi `class User`
* Lauseet päätetään puolipisteeseen `;`, koodilohkon loppumerkin `}` perään ei kirjoiteta puolipistettä. Puolipisteen voi myös jättää kirjoittamatta, koska tulkki tunnistaa myös rivinvaihdon lauseen loppumerkkinä. 
* Kommentit alkavat `//`-merkinnällä. Monirivinen kommentti alkaa `/*`-merkinnällä ja päättyy `*/`-merkintään.

> :bulb: Esimekkejä voi testata REPL-konsolissa. Sen saa käynnistettyä kirjoittamalla komennon `node`ja painamalla `enter`. REPL-konsoli suljetaan komennolla `CTRL` `d`.

# Javascipt tietotyypit
Javascript on heikosti tyypitetty (loosely typed) ohjelmointikieli. Muuttujien tietotyyppejä ei määritellä muuttujaa luotaessa, vaan tietotyyppi määräytyy sijoituslauseessa. Tämä on tyypillistä skriptikielille, jotka käyttävät tulkkia (interpretter). Kääntäjiä (compiler)käyttävät ohjelmointikielet sen sijaan ovat vahvasti tyypitettyjä (strictly typed) kieliä. Niissä tietotyyppi määritellään muuttujaa luotaessa, koska kääntäjän on konekielistä koodia luodessaan tiedettävä kuinka paljon muistia muuttujalle on varattava.
## Yksinkertaiset tietotyypit
Seuraavassa taulukossa on kuvattu tärkeimmät yksinkertaiset tietotyypit (simple datatypes).

| Tietotyyppi |Muuttujan määrittely ja sijoituslause |
|-------------|------------------------------------- |
| Kokonaisluku (integer) | `let kokonaisluku = 10;` |
| Liukuluku (float, decimal)| `let liukuluku = 3.1415;` |
| Totuusarvo (boolean) | epätosi: `false`, `''`, `""`, `NaN`, `0`, `undefined` tosi: kaikki muut arvot |
| Merkkijono (string) | `let merkkijono = 'hippopotamus';` |


> :warning: Heikko tyypitys voi aiheuttaa yllätyksiä. Vertailuoperaatio `5 == '5'` on tosi, vaikka tietotyypit eivät olekaan samat. Jos halutaan tarkistaa myös tietotyyppien yhtäläisyys, on käytettävä vahvaa vertailuoperaattoria `5 === '5'`.


>  :bulb: Merkkijonon ympärillä voidaan myös käyttää lainausmerkkejä `"` tai back tick -aksenttimerkkiä. 

## Rakenteelliset tietotyypit 
Javascript tarjoaa laajan joukon rakenteellisia tietotyyppejä (constructed datatypes). Tärkeimmät löytyvät seuraavasta taulukosta:

| Tietotyyppi | Esimerkki muodostamisesta |
|---|---|
| Vektori (array) | `const vektori = ['Mikko','Matti','Harttu'];` |
| Taulukko (table) | `const taulukko = [['Mikko',25,78],['Matti',31,92]];` |
| Joukko (set) | `const joukko = new Set()` arvojen lisäys `joukko.add('Mikko').add('Matti');`
| Avain-arvo-pari (map) | `const sanakirja = new Map()` parien lisäys `sanakirja.set('big','iso').set('tiny','pieni');`|
| olio (object) | `const ukk = {id: 1, givenName: 'Urho', surName: 'Kekkonen', say() {return 'te onnettomat tunarit';}}` |

>  :bulb:  Javascript-vektoreiden alkiot voiva olla eri tietotyyppiä. Vektorin alkiona voi myös olla vektori, jolloin syntyy moniulotteinen vektori (taulukko). Alkioihin voi viitata indeksillä. Niiden numerointi alkaa 0:sta. Set-tietorakenne on kätevä, kun tarvitaan ainutkertaisia arvoja. Joukkoon tallentuu siihen lisätty arvo vain kerran.

### Luokka
Toisin kuin monissa muissa oliokielissä, javascript-koodissa voidaan luoda objekteja ilman luokkia ja olionmuodostinta. ES6-spesifikaatiossa määriteltiin selkeä ja yksinkertainen tapa määritellä malline (luokka) olioiden muodostamiseen.
```javascript
class Presidentti {
// määritellään olionmuodostin
constructor(givenName, surName, phrase) { 
  this.givenName = givenName;
  this.surName = surName;
  this.phrase = phrase;
  }
// Määritellään say-metodi
say() {
  return '${this.phrase} sanoi ${this.surName}';
  }
}

// Luodaan olio (instanssi)
const manu = new Presidentti('Mauno','Koivisto','Tarttis varmaan tehrä jottaan');

// Käytetään say-metodia
manu.say();
```
Huomaa kirjoitusasu: Luokan nimi kirjoitetaan isolla alkukirjaimella. Luokan nimi on samalla olion tietotyyppi.

> :bulb: Yksinkertaisissakin tietotyypeissä on oliomaisia piirteitä: ominaisuuksia ja metodeja. Ne ovat käytettävissä ns. Wrapper Object -mekanismin avulla. Esim. merkkijonoilla on pituusominaisuus `muutujanNimi.length` ja metodi, jolla merkkijonon kirjaimet voidaan muuttaa pieniksi `muuttujanNimi.toLowerCase()`. Lisätietoja saat W3Schools [Javascript reference](https://www.w3schools.com/jsref/default.asp)-sivuilta

## Muutujien näkyvyys
Monissa ohjelmointikielissä käytetään varattuja sanoja, kuten `public` tai `private` säätelemään muuttujien käytettävyyttä ohjelman eri osissa. Javascript-ohjelmassa muuttujan sijainti ratkaisee näkyvyyden:
1. Jos muuttuja on määritelty koodilohkon sisällä, se on paikallinen ja sen arvoa voi muuttaa ainoastaa lokon sisällä.
2. Jos muuttujaa ei ole määritelty koodilohkon sisällä, se on globaali ja sen arvoa voi muuttaa koko ohjelmassa.
```javascript
// Globaali näkyvyys
const fullName = 'Jakke Jäynä';
let company = 'Raseko';
// Ohjelmalohko
{
  //Paikallisia muuttujia
  const givenName = 'Herkko';
  const surName = 'Hyväusko';
  const fullName = givenName + ' ' + surName ; // Lohkon sisällä Herkko Hyväusko, ulkopuolella Jakke Jäynä
  let division = 'ICT';
  // Globaali muuttuja määritelty lohkon sisällä
  age = 55; // Globaali, koska ei sisällä const- tai let-määrettä
}
```
> :warning: Vanha muuttujan määrittelyssä käytetty varattu sana `var` ei toimi kuten `const` ja `let`, vaan sitä käytettäessä muutuja on aina globaali. Samoin käy,  jos muuttujan nimeä ennen ei ole mitään määrettä.  

# Operaattorit
Javascript käyttää peruslaskutoimituksissa, merkkijonojen käsittelyssä ja arvojen vertailussa pääasiassa samoja operaattoreita kuin muutkin nykyaikaiset ohjelmointikielet. Sijoitusoperaattorina on aina `=`.
## Laskuoperaattorit
Tärkeimmät laskuoperaattorit ilmenevät seuraavasta taulukosta:

| Operaatio | Operaattori | Esimerkki |
|---|:---:|---|
Yhteenlasku | `+` | `let points = 3 + 5; // 8` |
Vähennyslasku | `-` | `let points = 8 - 3; // 5` |
Kertolasku | `*` | `let points = 3 * 5; // 15`
Potenssiin korotus | `**` | `let points = 10 ** 3; // 1000`
Jakolasku | `/` | `let points = 15 / 4; // 3.75`
Jakojäännös | `%` | `let reminder = 15 % 4; // 3`
Lisäys | `++` | `for (i = 0; i < 10; i++) // Laskurin kasvatus` 
Vähennys | `--` | `for (i = 10; i > 0; i--) // Laskurin vähennys` 

> :warning: Potenssiinkorotus `**` on uusi operattori, joka määriteltiin ES2017-spesifikaatiossa. Se ei toimi kaikissa ympäristöissä. Esim. W3Schoolsin testaa itse -sivuilla operaattori ei vielä toimi.

## Merkkijono-operaattorit
| Operaatio | Operaattori | Esimerkki |
|---|:---:|---|
Katenointi | `+` | `let quote = 'Hirmuista, sanoi ' + givenName; // Hirmuista, sanoi Paasikivi` |

## Vertailuoperaattorit
| Operaatio | Operaattori | Esimerkki |
|---|:---:|---|
Yhtäsuuruus (heikko) | `==` | `if (age == '50') // age on numero 50: Tosi` 
Yhtäsuuruus (vahva) | `===` | `if (age === '50') // age on numero 50: Epätosi` 
Erisuuruus (heikko) | `!=` | `if (age != '50') // age on numero 50: Epätosi` 
Erisuuruus (vahva) | `!==` | `if (age !== '50') // age on numero 50: Tosi`
Suurempi | `>` | `if (age > 10) // Yli 10`
Suurempi tai yhtäsuuri | `>=` | `if (age >= 18) // 18 tai yli 18`
Pienempi | `<` | `if (age < 3) // alle 3`
Pienempi tai yhtäsuuri | `<=` | `if (age <= 65) // 65 tai sen alle`

> :warning: Varo sekaannusta nuolifunktioon `=>`. Se ei ole vertailuoperaattori, vaan lyhennysmerkintä funktiosta. Ks. [Callback funktio ](https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki/Javascript/_edit#callback-funktiot). 

## Loogiset operaattorit
| Operaatio | Operaattori | Esimerkki |
|---|:---:|---|
Ja (And) | `&&` | `if (age >= 18 && gender === 'mies') // täysi-ikäinen mies`
Tai (Or) | `\|\|` | `if (age < 18 \|\| age > 65) // ei asevelvollisuutta`
Ei (Not) | `!` | `if (!(age < 18 \|\| age > 65)) // palvelusikäinen`

## Bittioperaattorit
Loogisia operaatioita voidaan myös tehtä biteittäin. Seuraavassa koodikatkelmassa on esimerkit bittioperaatioista:

```javascript
let andResult = 6 & 3; // 0110 AND 0011 on 0010
let orResult = 6 | 3; // 0110 OR 0011 on 0111
let xorResult = 6 ^ 3; // 0110 XOR 0011 on 0101
let notResult = ~6; // NOT 0110 on 1001
let leftShiftResult = 6 << 1; // 0110 bittejä siirretään 1 pykälä vasemmalle: 1100
let rightShiftResult = 6 >> 1; // 0110 bittejä siirretään 1 pykälä oikealle: 0011
```
> :warning: Edellisessä esimerkissä käytettiin selvyyden vuoksi vain 4:ä bittiä. Todellisuudessa javascript käyttää 32 bittisiä etumerkillisiä kokonaislukuja bittioperaatioissa. NOT-operaation vastaukseksi tulee tästä syystä negatiivinen luku: `~6` arvo on -7. Etumerkillisissä luvuissa eniten merkitsevä bitti on etumerkki. [Lisätietoja](https://en.wikipedia.org/wiki/Signed_number_representations)

## Lyhennysmerkinnät
Javascriptissä voi käyttää lyhennysmerkintöjä, jotka ovat itse asiassa operaattoreita. Tärkeimmät merkinnä löytyvät seuraavasta koodikatkelmasta:

```javascript
let sum = 0;
let value = 10;
// Arvon lisääminen muuttujaan ilman lyhennysmerkintää
sum = sum + value;
// Arvon lisääminen muuttujaan lyhennysmerkintää käytten
sum += value;
// Arvon vähentäminen lyhennysmerkinnällä
sum -= value;
// Kertolasku lyhennysmerkinnällä
sum *= value;
// Jakolasku lyhennysmerkinnällä
sum /= value;
// Jakojäännös lyhennysmerkinnällä
sum %= value;

```
> :bulb: Lyhennysmerkintää `+=` voi käyttää myös merkkijonoissa, esim. `message += errorCode`.

# Ohjelmarakenteet
Ohjelmointirakenteiden suhteen javascript ei juuri poikke muista ohjelmointikielistä. Ohjemissa tarvitaan toisto- ja valintarakenteita sovelluksen logiikan luomiseen.
## Toistorakenteet
Seuraavassa koodikatkelmassa on esitetty tärkeimmät toistorakenteet:

```javascript
// FOR-silmukka
for (i = 0; i < 10; i++) {
// Tehdään jotakin 10 kertaa
}

// Alkuehtoinen WHILE-silmukka
while (count < 10) {
/* Tehdään jotain, kunnes ehto täyttyy.
 Jos ehto on täyttynyt ennen silmukan alkua, ei tehdä mitään. */
}

// Loppuehtoinen DO-WHILE-silmukka
do {
/* Tehdään jotain, kunnes ehto täyttyy.
Jos ehto on täyttynyt ennen silmukan alkua, tehdään kerran. */
}
while (count < 10);

//FOR-IN-silmukka (ojektin ominaisuuksien tai vektorin alkioiden läpikäyntiin)
// Olion ominaisuuksien selvittäminen
let ominaisuus = '';
for (ominaisuus in objekti) {
console.log(objekti[ominaisuus]); // tulostetaan ominaisuus konsoliin
}

// Vektorin alkioiden selvittäminen
let alkio = ''
for (alkio in vektori) {
console.log(vektori[alkio]); // tulostetaan alkio konsoliin
}
```
> :bulb: Jos silmukkarakenteesta halutaan poistua jonkin toisen ehdon täyttyessä, silmukkaan voi sijoittaa `break`-komennon. Esimerkiksi `if (vektori[alkio] == 'Jakke') { break; }`

> :warning: Vektoreiden kanssa voidaan käyttää myös `.foreach()`-metodia. [Esimerkki](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) kertoo miten metodia voi hyödyntää. Sen kanssa käytetään callback-funktiota, eikä siinä ole mahdollisuutta poistua silmukasta, kuten tavallisissa toistorakenteissa. Perinteinen toistorakenne on yleensä parempi vaihtoehto.

## Valintarakenteet
Seuraavassa koodikatkelmassa on kuvattu valintarakenteet:
```javascript
// Yksinkertainen IF-rakenne, yksi vaihtoehto
if (userName == 'Jakke Jäynä') {
// Tethvät asiat, jos ehto on tosi
}

// IF-rakenne, jossa on kaksi vaihtoehtoa
if (userName == 'Jakke Jäynä') {
// Tehtävät asiat, jos ehto on tosi
} else {
// Tehtävät asiat, jos ehto on epätosi
}

// IF-rakenne, jossa on useita vaihtoehtoja
if (userName == 'Jakke Jäynä') {
// Tehtävät asiat, jos ehto on tosi
} else if (departement == 'Tietohallinto') {
// Tehtävät asiat, jos toinen ehto on tosi
} else {
// Muissa tapauksissa tehtävät asiat
}

// SELECT-rakenne useiden eri vaihtoehtojen valintaan
switch(userName) {
    case 'Jakke Jäynä':
        privileges = 'Administrator';
        break;
    case 'Herkko Hyväusko':
        privileges = 'Database creator';
        break;
    case 'Assi Kalma':
        privileges = 'Backup operator';
        break;
    default:
        privileges = 'Database user';
} 

```
# Funktiot

Javascript on ensisijaisesti funktionaalinen ohjelmointikieli, vaikka siinä onkin myös oliokielen ominaisuudet.
Funktion perusrakenne ja käyttö ilmenee seuraavasta esimerkistä:
```javascript
// Funktion määrittely perinteiseen tapaan
function bodyMassIndex(weight, height) {
    return weight / (height * height);
}

// Määrittely ES6:n tapaan
const bodyMassIndexV2 = (weight, height) => {
    return weight / (height * height);
}
// Funktion käyttäminen
let bmi = bodyMassIndex(70, 1.7);
let bmi2 = bodyMassIndexV2(77, 1.7);
console.log(`bmi on ${bmi} ja bmi2 on ${bmi2}`);
```
Edellisessä esimerkissä bobyMassIndexV2-funktiota käsiteltiin kuten muuttujaa. Javascriptin muuttujat ovat itseasiassa objekteja, jolloin niihin voi sijoittaa funktioita. Olion metodit ovat käytännössä olioon sijoitettuja funktioita.
> :bulb: Ohjelmointirakenteiden hahmottaminen helpottuu, kun käytetään sisennyksiä ja tarvittaessa tyhjiä rivejä koodilohkojen välissä. Atom- ja VisualStudio Code -editorin käyttäjät voivat hyödyntää Beautify-laajennusta. Se tekee koodista automaattisesti paremmin luettavaa. Myös Linter- ja Hinter-laajennukset ohjaavat oikeaan kirjoitustapaan.

## Callback-funktiot
Callback-funktiot ovat palvelimissa suoritettavan javascript-koodin keskeinen osa. Palvelimella on yleensä useita yhtäaikaisia käyttäjiä, jolloin palvelinsovellus ei voi jäädä odottamaan pitkäkestoisen toiminnon valmistumista, vaan ohjelman suorituksen on jatkuttava. Javascriptin tapahtumajonoa käsittelevä event loop mahdollistaa asynkronisen ohjelman suorituksen. Callback-funktiot ovat yleisin tapa hyödyntää tätä ominaisuutta.

Seuraavassa esimerkissä on funktio `app.get`, joka saa parametrikseen URL-reitin merkkijonona sekä funktion, jolla puolestaan on kaksi omaa parametria. Kun sovellukselle tulee HTTP-pyyntö URL-osoitteeseen se käynnistää tapahtuman, johon liittyvää pyyntöä voidaan käsitellä request- ja response-parametrin avulla. Ilman callback funktiota `app.get`-funktio odottaisi, kunnes HTTP-pyyntö tulisi palvelimelle ja jatkaisi vasta sitten ohjelman seuraavan rivin suoritusta. Nyt funktio tavallaan aktivoidaan ja se suoritetaan sitten, kun HTTP-pyyntö on tullut.
```javascript
// Lähetetään juuriosoitteesta teksti-ilmoitus, perinteinen tapa
app.get('/yhteystiedot', function (request, response) {
  response.send('Olet yhteytiedot-sivulla')
})
// Lähetetään ohjesivulta teksti-ilmoitus, ES6 nuolifunktio
app.get('/ohjeet', (request, response) => {
  response.send('Täältä löytyvät käyttöohjeet')
})
```
Callback-funktioita voi luoda itsekin, mutta yleensä käytetään kirjastojen valmiiksi luotuja funktioita.

```javascript
// FUNKTIOIDEN MÄÄRITTELY

// Määritellään callback-funktio, joka annetaan jonkun toisen funktion parametriksi
// Tarkoituksena suorittaa se pääfunktion sisältä
const callbackFunction = (data) => {
  // Funktion toiminnot, esim. otsikko ja tiedot konsolille
  console.log(`Huoltoilmoitus: ${data}`)
}

// Määritellään varsinainen funktio, joka saa parametrikseen callback-funktion
const mainFunction = (callback) => {
  // Funktion toiminnot, esim. tietojen määritys (on callback-funktion data-parametri)
  callback('Palovaroitin vaihdettu 12.12.2019')
}

// Taavanomaisen funktion määritys
const otherFunction = ()=> {
    console.log(`Työpäivä päättyi!`)
}

// FUNKTIODEN SUORITUS

//Annetaan varsinaisen funktion parametsiksi callback-funktio ja suoritetaan se
mainFunction(callbackFunction)

// Suoritetaan tavanomainen funktio
otherFunction()
```
## Asyncronous operations
I/O-operaatioita varten on usein käytettävissä sekä synkroninen että asynkroninen metodi. Synkronista metodia käytettäessä operaatio suoritetaan loppuun ennen kuin siirrytään seuraavaan toimintoon. Asynkronisessa toiminnossa seuraava toiminto voidaan suorittaa heti, vaikka I/O-operaatiota ei olisi vielä saatu päätökseen. Uusimmat Node.js-versiot eivät enää salli asynkronisten toimintojen käyttöä ilman callback-funktiota.
```javascript
// Otetaan tiedostonkäsittelykirjasto käyttöön
const fs = require('fs');

// Luetaan tiedosto synkronisesti muuttujaan --Blocking code
var content = fs.readFileSync(__dirname + '/README.md', 'utf-8');

//Ilmoitetaan konsolilla prosessin eteneminen
console.log(content);
console.log('seuraava tehtävä alkoi')

/* Luetaan tiedosto asynkronisesti ja palautetaan sisältö
   käyttämällä Callback-funktiota --NonBlocking code */
   fs.readFile(__dirname + '/README.md', function (err, data) {
      if (err) return console.error(err);
      console.log(data.toString());
   });

//Ilmoitetaan konsolilla prosessin eteneminen
console.log('seuraava tehtävä alkoi')
```
> :bulb: ES2017-spesifikaation mukaisessa javascript-koodissa ohjelmoija voi luoda omia asynkronisia funktioita. Yksinkertainen esimerkki löytyy [täältä](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).

## Promise
Monimutkaisessa sovelluksessa saatta olla useita kymmeniä callback-funtioita, joista osa on sisäkkäisiä. Koodista tulee vaikeasti luettavaa ja muutosten tekeminen saattaa muuttua painajaiseksi. Tällaisesta ohjelmasta käytetään yleisesti termiä callback hell. Uusimmissa javascript-ohjelmissa on käytetty promise-objektia liiallisten callback-funktioiden välttämiseksi. Seuraavassa koodikatkelmassa on esimerkki:

```javascript
// Luodaan promise-objekti
const promise = new Promise((resolve, reject) => {
// Tehdään jotain aikaavievää...
// Tutkitaan onnistuiko tehtävä
if (success) {
  resolve(value); // Palautetaan arvo
  }
else {
  reject(error); // Annetaan virheilmoitus
  }
});

// Käytetään promise-objektia
promise.then(result => console.log(`Tulokseksi saatiin ${result}`));

```

# Koodin modulointi
Jos kaikki ohjelmakoodi kirjoitetaan yhteen tiedostoon, sen hallinnasta ja lukemisesta tulee hankalaa. Suuremmat ohjelmat kannattaa jakaa moduleihin, jotka tallennetaan omina tiedostoinaan. Moduleista julkaistaan muualla käytettäväksi luokkia, objekteja ja funktioita. Eri tiedostoon tallennettu moduli otetaan käyttöön muualla joko kokonaan tai tarpeellisilta osin.
Node-ympäristössä tämä on helppoa `module.exports`toiminnon avulla:
```javascript
// Julkaistaan funktiot muualla käytettäväksi
module.exports = {
    bodyMassIndex,
    bodyMassIndexV2
}
```
Esimerkissä julkaistaan kaksi funktiota muualla sovelluksessa käytettäväksi. Käyttöönotto tapahtuu `require()`komennon avulla. Seuraavassa esimerkissä otetaan käyttöön samassa hakemistossa sijaitsevan `funces.js`-tiedoston jaetut funktiot ja objektit.
```javascript
// Otetaan käyttöön modulin funces julkaistut funktiot
const funcs = require('./funces')

// Käytetään modulin bmi-funktiota
let myBmi = funcs.bodyMassIndex(77, 1.7)
console.log(`Painoineksi on ${myBmi}`)
```
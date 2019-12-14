# Javasript koodin kirjoittaminen
puolipisteellä tai ilman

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
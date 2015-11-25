# Atleten Structuur

```
_data
├── VoornaamFamilienaam.yml
└── [Data files for every athlete]
atleet
├── VoornaamFamilienaam.html
└── [Small .html files for every athlete]
img
├── atleet
│   └── VoornaamFamilienaam.jpg
├── atleten
│   ├── VoornaamFamilienaam.jpg
│   ├── [Profile picture 300 x 300px]
.   .
```

# How to update our website?
## Profielfoto

Profielfoto's worden opgeslagen in de ```img/atleten``` map. Dit dienen ```.jpg``` bestanden te zijn met een grote van 300 x 300px. [Als je last hebt met de 300 x 300px laat je het me (Wout) maar weten!]

## Banner foto
De banners zijn opgeslagen in `img/atleet`. Ook dit zijn `.jpg`bestanden. Mogelijks moeten deze aan de bovenkant bijgesneden worden.

## Data
### Structuur .yml bestand
Het ```.yml``` bestand bevat al je informatie. Hieronder  een voorbeeld:

``` .yml
naam: Wout Vierbergen
quote: Clubrecord uurloop
strava_id: 7796980
strava_widget: cdbc8bdec76ab51161c0edd71269207b34e236fa
wedstrijden:
  - datum: 17/10/2015
    plaats: Beveren
    naam: Levensloop
    discipline: Levensloop

  - datum: 19/09/2015
    plaats: Aalst
    naam: Engelse meeting
    discipline: Olympische aflossing
    prestatie: "4:14.60"
    CR: True
```

Het bestand is opgebouwd uit verschillende variabelen die elk een waarde moeten krijgen. De variabelen in dit voorbeeld zijn ```naam```, ```quote```, ```strava_id```, ```wedstrijden```, ```datum```, ```discipline```,...
De variabelen moeten steeds exact (hoofdletter gevoelig!) dezelfde zijn.

#### Naam en quote
Bovenvermelde variabelen moeten een waarde toegekend worden. Het zijn deze waarden die op de website zullen verschijnen.
De waarden die je aan ```naam``` en ```quote``` moet geven spreken voor zich.

#### Strava
Onze website implementeert enkele Strava features. Om deze goed te laten werken is het belangrijk om je ```strava_id``` in te geven. Je ```strava_id``` kan je terugvinden in de URL naar je profiel ```www.strava.com/athletes/[strava_id]```.

Voor het Strava widget druk je op *mijn profiel* -> *rechtse kolom* -> *Share your runs*. Hiermee krijg je een venstertje met twee grijze boxen met volgende html erin:
```html
<iframe height='454' width='300' frameborder='0' allowtransparency='true' scrolling='no' src='https://www.strava.com/athletes/7796980/latest-rides/cdbc8bdec76ab51161c0edd71269207b34e236fa'></iframe>
```
Helemaal achteraan, vlak voor `'></iframe>` staat je persoonlijke ```strava_widget```.

Als je voorige stappen doorlopen hebt, moet je enkel die laatste code copy-pasten naar je ```.yml``` bestandje.

**Heb je geen Strava, negeer dit en verwijder `strava_id` en `strava_widget` uit je `.yml` bestand.**

#### Wedstrijden
Wedstrijden kan je het best in aflopende chronologische volgorde in het bestand zetten. (Laatste wedstrijden bovenaan dus!)

Na ```wedstrijden:``` dient er een opsomming te komen van al je wedstrijden (zoveel als je wilt!). Zoals in het voorbeeld hierboven **moet** elke wedstrijd beginnen met *2x spatie + '-'* . Andere variabelen die bij dezelfde wedstrijd horen dienen vooraf gegaan te worden met *4x spatie*. (Te moeilijk uitgelegd? Je kan spieken in het voorbeeld, of in ```WoutVierbergen.yml```)

Elke wedstrijd moeten minstens een ```datum```, ```plaats```, ```naam``` en ```discipline``` hebben. Andere waarden zoals ```prestatie```, ```CR```, ```totDeelnemers```,... zijn zeker aan te raden, maar niet noodzakelijk.

**Vergeet tijden niet tussen quotes `" "` te plaatsen!** Zie voorbeeld bovenaan.

Voor ```prestatie``` respecteren we de ```HH:mm:ss.hh``` notatie.

|Afkorting|tijdswaarde|
|:---|:---|
|H|uur|
|m|minuten|
|s|seconden|
|h|honderdsten|

## GraphQL

[GraphQL](https://graphql.org/) is een zoektaal die beschrijft hoe om gegevens te vragen (een syntaxis) en wordt over het algemeen gebruikt door een _client_ om gegevens van een server te laden. GraphQL werd ontwikkeld door Facebook, in 2015 stelde Facebook het als open source beschikbaar. Via een applicatie programmeer interface (API) die is gebaseerd op GraphQL heb je toegang tot complexe _objectgraphs_ - vandaar de naam Graph Query Language.


## Samenstellen GraphQL query

Om termen te matchen en de URI van de term in de eigen dataset te krijgen, dient er in OpenRefine een aanroep van de GraphQL API op het Termennetwerk samengesteld te worden. De API aanroep bevat naast het zoekwoord de te doorzoeken terminologiebron en de gewenste velden in het antwoord (uri, prefLabel, altLabel, scopeNote, definition, broader, narrower, related).

> Het is mogelijk om meerdere terminologiebronnen in één keer te bevragen via het Termennetwerk. Het verwerken van het antwoord is hierdoor wel complexer. Om deze reden wordt er in deze handleiding vanuit gegaan dat je een keuze maakt voor één terminologiebron die doorzoekt wordt.

Er is ook een [gebruikersinterface bij de GraphQL API van het Termennetwerk](http://demo.netwerkdigitaalerfgoed.nl:8080/static/graphiql/) beschikbaar. Op basis van de voorbeelden in de bijlage kun je via de gebruikersinterface een query opstellen die een zoekwoord in de door jouw gewenste terminologiebronnen zoekt en de gewenste velden retourneert. Bekijk ook zeker de [voorbeeldqueries](https://github.com/knaw-huc/nde-termennetwerk#queries) ter inspiratie.

De volgende terminologiebronnen zijn doorzoeken (uit te proberen via de [demonstrator van het Termennetwerk](http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/nl)):

*   Archeologisch Basisregister (RCE)	
*   Art & Architecture Thesaurus (Getty)	
*   Brinkman Thesaurus (KB)	
*   Cultuurhistorische Thesaurus (RCE)	
*   GTAA (B&G)	
*   GTAA Classificaties (B&G)	
*   GTAA Genres (B&G)	
*   GTAA Namen (B&G)	
*   GTAA Onderwerpen (B&G)	
*   GTAA Personen (B&G)
*   GTAA Plaatsen (B&G)
*   ISO 639-3 taalcodes (CLAVAS)
*   Nederlandse Thesaurus van Auteursnamen (KB)
*   Plaatsen in de Nederlandse topografie door de tijd (ErfGeo via proxy)
*   Referentiedata voor Amsterdamse collecties (AdamLink)
*   RKDartists (RKD)
*   Stichting Omroep Muziekbibliotheek (SOM)
*   Straten in de Nederlandse topografie door de tijd (ErfGeo via proxy)
*   Visuele Thesaurus voor Mode en Kostuums (ModeMuze)
*   Volkenkundige Thesaurus (SVCN)
*   Wikidata	
*   Wikidata/GTAA: wikidata entities that are linked to the GTAA
*   WO2 Thesaurus (NIOD)

Stel, je wilt termen zoeken in Wikidata, bijvoorbeeld “fiets”, en je wilt de URI, het voorkeurslabel en het alternatieve label als velden terug ontvangen voor de matches. Ga dan naar [http://demo.netwerkdigitaalerfgoed.nl:8080/static/graphiql/](http://demo.netwerkdigitaalerfgoed.nl:8080/static/graphiql/) en vul daar de volgende GraphQL query in:


```
query {
  terms(match:"fiets" dataset:["wikidata"]) { dataset terms {uri prefLabel altLabel} }
}
```


De volgende stap is dan om vanuit de URL in je browser het gedeelte achter query= te kopiëren:


```
query%20%7B%0A%20%20terms(match%3A"fiets"%20dataset%3A%5B"wikidata"%5D)%20%7B%20dataset%20terms%20%7Buri%20prefLabel%20altLabel%7D%20%7D%0A%7D%0A
```

In deze URL string is **fiets** het zoekwoord. Dit gedeelte gaan we straks in OpenRefine variabel maken, zodat een waarde uit de dataset wordt gebruikt.

We kunnen nu aan de slag met OpenRefine, waarbij er wordt uitgegaan van de volgende beginsituatie: 



*   er is een project geopend in OpenRefine;
*   er is bepaald welke kolom waarden bevat die gematched zullen worden met een terminologiebron (hier verder de ‘Bron-kolom’ genoemd;
*   je hebt een GraphQL query die correct is gecodeerd voor gebruik in een URL.

1. Klik op het pijltje naast de op kolomkop van de Bron-kolom en kies **Edit Column > Add column by fetching URLs...**

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/add_column_by_fetching_urls.png|alt=Edit Column > Add column by fetching URLs...]]</p>

In de volgende stap zal er een GREL expressie worden samengesteld. GREL staat voor [General Refine Expression Language](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language). Dit is een vereenvoudigde en efficiënte taal om gegevens in OpenRefine te manipuleren.

2. Voer een waarde in **New column name** (bijvoorbeeld “termennetwerk_wikidata”) en plak de onderstaande GREL expressie in het Expression vak:

```
"http://demo.netwerkdigitaalerfgoed.nl:8080/nde/graphql?query=QUERY"
```

waarbij je het `QUERY` deel vervangt door de door jou opgestelde GraphQL query (in “URL vorm”) en het **zoekwoord** vervangt door (inclusief aanhalingstekens):

```
"+escape(value,"url")+"
```


Hiermee wordt de aanroep van het Termennetwerk “variabel” gemaakt, het zoekwoord uit de door jou gekozen kolom zal worden gebruikt. Als voorbeeld de GREL expressie voor het doorzoeken van Wikidata die de uri, prefLabel en altLabel retourneert, is:


```
"http://demo.netwerkdigitaalerfgoed.nl:8080/nde/graphql?query=query%20%7B%0A%20%20terms(match%3A%22"+escape(value,"url")+"%22%20dataset%3A%5B%22wikidata%22%5D)%20%7B%20dataset%20terms%20%7Buri%20prefLabel%20altLabel%7D%20%7D%0A%7D%0A"
```


**Let op**: de aanhalingstekens maken onderdeel uit van de expressie!

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/add_column_by_fetching_urls_based_on_column.png|alt=Add column dialog]]</p>

Als je de expressie invult in het Expression veld wordt het resultaat in het Preview paneel weergegeven (links het zoekwoord en rechts de samengestelde URL die het Termennetwerk aanroept). 

> De ‘Throttle delay’ bepaald de snelheid waarmee straks het Termennetwerk zal worden bevraagd. Standaard staat deze op 5000 ms (5 seconde). De waarde kan verlaagd worden naar bijvoorbeeld 1000 ms.

3. Klik op OK. OpenRefine gaat nu al die samengestelde aanroepen ook daadwerkelijk doen en bevraagt het Termennetwerk voor alle waarden. Als dit proces klaar is (kan even duren!) dan zie je een nieuwe kolom met het resultaat van de API aanroepen: data in JSON formaat.

> JavaScript Object Notation (JSON), is een gestandaardiseerd gegevensformaat. JSON maakt gebruik van voor de mens leesbare tekst in de vorm van data-objecten die bestaan uit een of meer attributen met bijbehorende waarden. Het wordt hoofdzakelijk gebruikt voor uitwisseling van data tussen server en webapplicatie, als een alternatief voor XML.

Om je een gevoel te geven voor de JSON die de GraphQL API oplevert, hier een voorbeeld van de aanroep [http://demo.netwerkdigitaalerfgoed.nl:8080/nde/graphql?query%20%7B%0A%20%20terms(match%3A"fiets"%20dataset%3A%5B"wikidata"%5D)%20%7B%20dataset%20terms%20%7Buri%20prefLabel%20altLabel%7D%20%7D%0A%7D%0A](http://demo.netwerkdigitaalerfgoed.nl:8080/nde/graphql?query%20%7B%0A%20%20terms(match%3A"fiets"%20dataset%3A%5B"wikidata"%5D)%20%7B%20dataset%20terms%20%7Buri%20prefLabel%20altLabel%7D%20%7D%0A%7D%0A) waarmee via de GraphQL API het Termennetwerk gevraagd “fiets” op te zoeken in Wikidata en de uri, prefLabel en altLabel te retourneren. Het resultaat (in JSON) ziet er als volgt uit:


```
{
  "data": {
    "terms": [
      {
        "dataset": "wikidata",
        "terms": [
          {
            "uri": "http://www.wikidata.org/entity/Q87184725",
            "prefLabel": [
              "Fiets"
            ],
            "altLabel": [
              "Fiets"
            ]
          },
          {
            "uri": "http://www.wikidata.org/entity/Q1854934",
            "prefLabel": [
              "Fietsersbond"
            ],
            "altLabel": [
              "Fietsersbond"
            ]
          },
          {
            "uri": "http://www.wikidata.org/entity/Q2092934",
            "prefLabel": [
              "Fietsflat"
            ],
            "altLabel": [
              "Fietsflat"
            ]
          },
          {
            "uri": "http://www.wikidata.org/entity/Q24056059",
            "prefLabel": [
              "Fietsende vrouwen"
            ],
            "altLabel": [
              "Fietsende vrouwen"
            ]
          },
[...]
        ]
      }
    ]
  }
}
```



In de volgende stap gaan we specifieke waarden - de URI van de gevonden term - uit de JSON extraheren (wederom met een GREL expressie) en slaan deze in een nieuwe kolom op.

4. Klik op het pijltje bij de in stap 1 aangemaakte kolom en kies daar **Edit Column > Add column based on column**. 


<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/add_column_based_on_this_column1.png|alt=Edit Column > Add column by fetching URLs...]]</p>

5. Bij **New column name** vul je bijv. wikidata_uri in en in het Expression vak de volgende GREL code:

```
value.parseJson().data.terms[0].terms[0].DATAVELD`
```

waarbij je `DATAVELD` vervangt door één van de data velden die je had opgevraagd, bijvoorbeeld `uri`.

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/termennetwerk_wikidata.png|alt=Wikidata URI]]</p>

Als je de expressie invult in het Expression veld wordt het resultaat in het Preview paneel weergegeven (links de van het Termennetwerk ontvangen JSON en rechts de URL van de eerst gevonden match). 

6. Klik op OK en er verschijnt een nieuwe kolom met de geëxtraheerde waarde van de gevonden term. Deze en vorige stap kan herhaald worden om ook een andere data element uit de JSON te extraheren (bijv. het `prefLabel`).

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/wikidata_uri.png|alt=Wikidata URI]]</p>

Wees ervan bewust dat er in bovenstaande methode altijd de eerste match wordt gepakt, wellicht is dat niet altijd goed. Het is dan ook aan te raden om de gevonden matches te controleren: klik op de URI en je wordt naar de beschrijving van de term gebracht. In het bovenstaande voorbeeld blijken ‘sloep’ en ‘boemel’ geen goede matches. De bijhorende “wikidata_uri” waardes kun je verwijderen of handmatig aanpassen.

Wanneer alle waarden zijn gecontroleerd kun je de kolom met JSON data verwijderen. 

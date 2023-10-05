***

### Let op: deze pagina is gearchiveerd en wordt niet meer bijgewerkt (ook niet de niet meer werkende links).
### Een handleiding en alle Reconcilition API links per termenbron vind je op de up-to-date pagina https://termennetwerk.netwerkdigitaalerfgoed.nl/reconciliation

***


OpenRefine biedt een reconciliatie functie waarmee je de waardes in een kolom kan omzetten "van strings naar links". Bovenop de API van het prototype van het Termennetwerk is nu een (proof-of-concept van een) [Reconciliation Service API](https://reconciliation-api.github.io/specs/latest/) gemaakt die binnen OpenRefine gebruikt kan worden.

Het voordeel van deze werkwijze is dat er geen GraphQL query via GREL expressie samengesteld hoeft te worden en meerdere matches getoond worden. OpenRefine biedt bij Reconciliatie de mogelijkheid om de “juiste” te selecteren. Nadeel van deze werkwijze (op dit moment) is dat er maar één terminologiebron per keer doorzocht kan worden.

## Toevoegen van een Reconciliation service in OpenRefine

Eenmalig dient een Reconciliation service voor een specifieke terminologiebron in het Termennetwerk toegevoegd te worden. Hierna kan de service geselecteerd worden voor gebruik.

1. Kies in het geopende project op het pijltje naast een kolomkop en kies daar **Reconcile > Start reconciling**

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/instellen_recon_termennetwerk1.png|alt=Reconciliation1]]</p>

2. Klik op de knop **Add Standard Service...**

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/instellen_recon_termennetwerk2.png|alt=Reconciliation2]]</p>

3. Vul het adres in van de gewenste Reconciliation service die het Termennetwerk bevraagt voor de geselecteerde dataset.

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/instellen_recon_termennetwerk3.png|alt=Reconciliation3]]</p>


Gebruik een URL uit onderstaand overzicht met in het Termennetwerk beschikbare termenbronnen en klik op **Add Service**.

*   Archeologisch Basisregister (RCE)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=abr
*   Art & Architecture Thesaurus (Getty)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=aat
*   Brinkman Thesaurus (KB)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=brinkman
*   Cultuurhistorische Thesaurus (RCE)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=cht
*   GTAA (B&G)
http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaa
*   GTAA Classificaties (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaaclassificatie
*   GTAA Genres (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaagenre
*   GTAA Namen (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaanamen
*   GTAA Onderwerpen (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaaonderwerpen
*   GTAA Personen (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaapersonen
*   GTAA Plaatsen (B&G)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=gtaaplaatsen
*   ISO 639-3 taalcodes (CLAVAS)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=clavas
*   Nederlandse Thesaurus van Auteursnamen (KB)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=nta
*   Plaatsen in de Nederlandse topografie door de tijd (ErfGeo via proxy)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=erfgeo
*   Referentiedata voor Amsterdamse collecties (AdamLink)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=adamlink
*   RKDartists (RKD)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=rkdartists
*   Stichting Omroep Muziekbibliotheek (SOM)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=som
*   Straten in de Nederlandse topografie door de tijd (ErfGeo via proxy)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=erfgeo:street
*   Visuele Thesaurus voor Mode en Kostuums (ModeMuze)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=vtmk
*   Volkenkundige Thesaurus (SVCN)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=svcn
*   Wikidata	 http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=wikidata
*   Wikidata/GTAA: wikidata entities that are linked to the GTAA	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=wikidatagtaa
*   WO2 Thesaurus (NIOD)	http://demo.netwerkdigitaalerfgoed.nl/termennetwerk/reconciliation/?dataset=wo2


## Gebruikmaken een Reconciliation service in OpenRefine

1. Kies in het geopende project in OpenRefine op het pijltje naast de kolomkop van de kolom met waarden die ge-reconciled moet worden en kies daar **Reconcile > Start reconciling**
<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/instellen_recon_termennetwerk1.png|alt=Reconciliation1]]</p>

2. Selecteer de gewenste service, bijvoorbeeld de 'Wikidata - demo ‘Termennetwerk'.

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/reconciliation1.png|alt=DoRecon1]]</p>

NB: In deze proof-of-concept van Reconciliation via het Termennetwerk kan er geen informatie van andere kolommen gebruikt worden. Ook wordt er geadviseerd om het vinkje bij “Auto-match candidates with high confidence” weg te halen.
<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/reconciliation2.png|alt=DoRecon2]]</p>

3. Klik op **Start Reconciling**. Na enige tijd verschijnen de resultaten van de uitgevoerde zoekopdrachten in het Termennetwerk. Nu kun je (als materiedeskundige) de juiste keuzes kan maken. Het resultaat (in dit voorbeeld) zijn Wikidata URI's voor termen.

<p align="center">[[https://github.com/netwerk-digitaal-erfgoed/nde-termennetwerk/blob/master/wiki-images/reconciliation3.png|alt=DoRecon3]]</p>

NB: in OpenRefine worden er labels getoond, de URI wordt opgeslagen in je OpenRefine project. Als je met de muis over het label gaat zie je de URI ook en is deze klikbaar. Op deze manier kun je naar de beschrijving van de term gaan om vast te stellen of het een goede match is.
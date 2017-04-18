
# HTTPS

## Waarom (doel)
Het onbeveiligde HTTP applicatieprotocol kent verschillende kwetsbaarheden die door kwaadwillenden  kunnen worden misbruikt. HTTP in combinatie met TLS (opvolger van SSL) wordt HTTPS genoemd en verhelpt deze kwetsbaarheden. Zo zorgt HTTPS ervoor dat de identiteit van de webserver kan worden gecontroleerd, en de integriteit en vertrouwelijkheid van de verbinding tussen twee partijen wordt gegarandeerd. Het gebruik van HTTPS is doorgaans te herkennen aan het slotje in de browser.  
 
Door het controleren van de identiteit van de webserver kan diens authenticiteit worden vastgesteld, en kunnen gebruikers erop vertrouwen dat ze met de juiste (beoogde) webserver communiceren. De gegarandeerde vertrouwelijkheid borgt dat gegevens niet door onbevoegden kunnen worden ingezien, maar alleen door de verzender en de ontvanger. Tenslotte beschermt HTTPS de integriteit van een verbinding, waardoor de ontvanger zeker weet dat de ontvangen gegevens ook daadwerkelijk de gegevens zijn die door de verzender zijn verzonden. 

Als gevolg van deze eigenschappen biedt HTTPS noodzakelijke waarborgen in een omvangrijk aantal scenario’s. Op voorhand is vaak niet te voorspellen hoe informatie wordt gebruikt en welke waarde de informatie voor de afnemer heeft. Daarom is het gebruik van HTTPS in alle gevallen verstandig.  Bij inlog- en medische gegevens is dat evident, maar er zijn ook situaties waarin bijvoorbeeld openbare informatie van cruciaal belang is. Denk bijvoorbeeld aan de agrarische sector waar besluiten worden genomen op basis van weersverwachtingen, of aan transportbedrijven die afhankelijk zijn van actuele verkeersinformatie. Ook bij het gebruik van publieke (en vaak open) Wi-Fi netwerken biedt HTTPS noodzakelijke bescherming om misbruik te voorkomen.

## Wat (werking)
Een webclient (vaak een browser) en een webserver kunnen op een veilige manier met elkaar communiceren door het gebruiken van beveiligde end-to-end HTTPS verbinding. Voor het tot stand brengen van een dergelijke verbinding maakt de webclient gebruik van een certificaat dat wordt aangeboden door de webserver, en is uitgegeven door een vertrouwde certificaat instantie. Dit certificaat bevat een zogenaamde publieke sleutel en wordt samen met de bijhorende privésleutel op de webserver gebruikt voor het veilig uitwisselen van een sessiesleutel. Deze sessiesleutel wordt vervolgens gebruikt voor de daadwerkelijke versleuteling van de verbinding tussen de webclient en de webserver. 

Onder de oppervlakte kan voor het toepassen van een versleutelde HTTPS verbinding, gebruik worden gemaakt van verschillende versies van het TLS of SSL protocol en verschillende versleutelingsstandaarden. Aangezien niet alle versies en combinaties als voldoende veilig worden beschouwd, is het belangrijk om hierin de juiste keuze te maken en ook regelmatig te controleren of gebruikte standaarden inmiddels onveilig zijn geworden. Een foutieve toepassing van HTTPS kan immers net zo onveilig zijn als het gebruik van HTTP zonder TLS. 

## Hoe (aanpak)
Voor het toepassen van HTTPS in de praktijk, kunnen (afhankelijk van de context) de volgende stappen worden gezet: 
1.	Inventariseer alle domeinen en stel vast (op basis van een classificatie van de verwerkte gegevens) voor welke domeinen HTTPS strikt noodzakelijk is. Overweeg daarnaast om alle domeinen van een HTTPS verbinding te voorzien. 
2.	Schaf een certificaat aan bij een certificaat autoriteit en installeer dit certificaat op het onderliggende systeem. Houd hierbij rekening met:
a.	Het type certificaat. Extended Validation (EV) certificaten bieden de meeste zekerheid over de identiteit van de eigenaar van het domein, maar zijn wel duurder dan andere certificaten die minder zekerheid bieden: Organisation Validation (OV) en Domain Validation (DV) certificaten. 
b.	Eventueel te specificeren Subject Alternate Names.  
c.	Gebruik minimaal het SHA-256 hash algoritme voor de vingerafdruk van het certificaat. Oudere hash algoritmes (MD5 en SHA-1) bevatten kwetsbaarheden waar vingerafdrukken op basis van deze algoritmes niet betrouwbaar zijn.
d.	Veilig beheer van certificaten om kans op incidenten te verkleinen (bijvoorbeeld gestolen of vervalste certificaten), en de schade te beperken in het geval van een incident. 
3.	Gebruik een recente versie van de software die TLS implementeert, bijv. OpenSSL of LibreSSL.
4.	Configureer veilige TLS instellingen waaronder
a.	een recente versie van het TLS protocol (bijvoorbeeld TLS 1.2)
b.	betrouwbare versleutelingsalgorimen
5.	Gebruik aanvullende standaarden om op HTTPS gerichte aanvallen te kunnen weerstaan. Bijvoorbeeld HSTS, DANE en HPKP. 
6.	Testen of HTTPS conform bovenstaande eisen is geïnstalleerd (onder andere met Internet.nl)
7.	Pas, indien nodig, de inhoud van de website aan zodat er geen content van andere websites wordt geladen over een onbeveiligde HTTP verbinding. Dit voorkomt mixed content foutmeldingen. 
8.	Pas na zorgvuldige testprocedure toe in productie.
9.	Controleer regelmatig of er nog steeds gebruik wordt gemaakt van geadviseerde beveiligingsstandaarden. 

## Aandachtspunten implementatie
•	Let bij gebruik van HSTS goed op de redirect volgorde. Wanneer er gebruik wordt gemaakt van redirects om het gebruik van HTTPS te forceren én bezoekers door te verwijzen naar een ander (sub)domein, hanteer dan deze volgorde: redirect eerst naar HTTPS, en pas daarna naar een ander (sub)domein. Dus http://example.nl  https://example.nl  https://www.example.nl. 
•	Vergeet niet om de DANE TLSA records in je DNS-zone voorafgaand aan het ingebruik nemen van een nieuwe certificaat aan te passen. 
•	Wees voorzichtig met de implementatie van aanvullende standaarden die voor een goede werking afhankelijk zijn van caching aan de zijde  van de client (HSTS, HPKP). Test dit eerst zorgvuldig, want fouten zijn mogelijk niet (makkelijk) te herstellen. 
•	Aanvullende standaarden die afhankelijk zijn van caching bij de webclient (HSTS, HPKP) verliezen hun werking wanneer de webbrowser is ingesteld in de privémodus, of wanneer de browser geschiedenis wordt gewist. Dit geldt ook voor organisaties die medewerkers iedere dag van een “schone” installatie van hun werkplek voorzien.
•	Kijk uit met het gebruik van certificaten op meerdere plaatsen. Voorkom dat certificaten in meerdere type omgevingen (OTAP) worden gebruikt. Dit verkleint de impact op het vervangen van een certificaat. 

## Interessante bronnen
ICT-beveiligingsrichtlijnen voor Webapplicaties (NCSC)
ICT-beveiligingsrichtlijnen voor TLS (NCSC)
Factsheet Veilig beheer van digitale certificaten (NCSC)
Pas toe of leg uit-lijst
https://www.ibdgemeenten.nl/3619-2/ 

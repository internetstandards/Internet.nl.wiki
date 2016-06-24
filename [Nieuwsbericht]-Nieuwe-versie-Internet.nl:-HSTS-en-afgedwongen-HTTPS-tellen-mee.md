# Nieuwe versie Internet.nl: HSTS en afgedwongen HTTPS tellen mee

**Vanaf vandaag (24 juni 2016) tellen 'HSTS' en 'afgedwongen HTTPS' mee in de score van de websitetest op [Internet.nl](https://internet.nl). Dit werd al bij de vorige release aangekondigd. Naast deze wijziging bevat de nieuwe versie van Internet.nl de onderstaande verbeteringen.**

## Generiek
* De gebruiker kan nu de taal kiezen via een dropdown-menu. Bij een taalwijziging wordt overgesprongen naar de equivalente pagina in de andere taal (als die beschikbaar is) en niet langer naar de homepage.
* Vanaf nu is het voldoende als er tenminste evenveel nameservers via IPv6 als via IPv4 beschikbaar zijn, zodat IPv6 niet wordt achtergesteld bij IPv4. Voorheen werd de te strikte eis gehanteerd dat alle namservers via IPv6 beschikbaar moesten zijn. Dit komt zowel in de webitetest als in de mailtest terug.


## Verbindingtest
* De detectie van een internetprovider is nauwkeuriger en heeft minder vaak time-outs. Dit werkt nu aan de hand van het 'origin AS' en niet langer op basis van de RIPE-database.


## Websitest
* In de websitetest telt nu ook mee of er een HSTS-policy aanwezig is. Door HSTS 'weet' een webbrowser na het eerste bezoek dat een website alleen via een beveiligde verbinding (HTTPS en niet HTTP) bezocht mag worden. Zogeheten man-in-the-middle-aanvallen kunnen hierdoor worden voorkomen (bijvoorbeeld bij gebruik van publieke wifi-hotspots). Bij afwijken is de melding niet langer 'oranje' maar 'rood'.
* Voor een website telt nu ook mee in de score of deze HTTPS afdwingt door een server redirect (301 of 302) of door alleen HTTPS (en geen HTTP) te doen. Bij afwijken is de melding niet langer 'oranje' maar 'rood'.
* Bij enkele websites werd in de TLS-resultaten onterecht een melding gegeven dat 'client-initiated renegotiation' was toegestaan. Dit is nu verholpen.
* Bij websites met een redirect van IPv6/IPv4 naar IPv4-only werd de HSTS-policy over IPv6 onterecht niet gedetecteerd. Dit is opgelost.
* In de websitetest wordt nu gecontroleerd of er daadwerkelijk HTTP-verkeer over poort 443 gaat, zodat geen onterechte HTTPS-gerelateerde conclusies worden getrokken als dat niet het geval is.

## Mailtest
* Als Internet.nl (o.a. door 'rate limiting') geen verbinding kan opzetten met een mailserver, dan wordt nu een  melding gegeven met de suggestie het later nog eens te proberen.
* Voor het STARTTLS-testonderdeel is 'timeout tuning' gedaan, zodat de test minder snel faalt.
* Door het aantal connecties te minimaliseren en connecties serieel uit te voeren wordt gepoogd minder snel tegen 'rate limiting' van mailservers aan te lopen.


## Achtergrondinformatie
* [ICT-beveiligingsrichtlijnen voor webapplicaties van NCSC - Verdieping](ICT-beveiligingsrichtlijnen voor webapplicaties van NCSC) onder '05 Versleutel communicatie" op p.29;
* [ICT-beveiligingsrichtlijnen voor TLS van NCSC](https://www.ncsc.nl/actueel/whitepapers/ict-beveiligingsrichtlijnen-voor-transport-layer-security-tls.html);
* [TLS - veelgestelde vragen ](https://internet.nl/faqs/tls/) onder 'TLS-test voor mail'.







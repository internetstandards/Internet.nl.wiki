# Websitetest IPv6

## 1. Hoe werkt de test?
1. Vul een domeinnaam in op de thuispagina naast 'Test website:' en druk op enter.
2. Er worden drie testen uitgevoerd:
  * toegankelijkheid vanaf moderne internet-adressen (IPv6)
  * bescherming tegen omleiding naar valse IP-adressen (DNSSEC)
  * beveiligde verbinding (TLS)
3. Het volgende scherm toont de resultaten van de drie testen op hoofdlijnen.
4. Klik op 'Naar de gedetailleerde rapportage' voor detailresultatsen. Door op de witte balken te klikken kan je per onderdeel (IPv6, DNSSEC en TLS) op detailniveau bekijken wat er goed gaat (groen) en wat niet (rood).

## 2. Achtergrond
### Wat is IPv6?
Elk op internet aangesloten apparaat heeft een uniek IP-adres nodig. Het aantal IPv4-adressen raakt echter op. Met de langere IPv6-adressen hebben we weer een vrijwel onuitputtelijke voorraad IP-adressen tot onze beschikking. Door het gebruik van IPv6 kan internet gewoon doorgroeien. IPv6 is de opvolger van IPv4. 

### Wat is een nameserver?
Een nameserver of domeinnaamserver is een computer op internet die domeinnamen vertaalt naar nummers (IP-adressen) en omgekeerd. Typ je een domeinnaam in je browser, dan zet een nameserver deze eerst om naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres.

### Wat is een webserver?
Een webserver is een computer die permanent verbonden is met het internet. Bezoek je een website, dan raadpleeg je in feite een webserver waarop bestanden, afbeeldingen of webpagina’s staan. Als je je eigen computer als webserver inricht moet deze 24 uur per dag aanstaan zodat je website altijd bereikbaar is voor bezoekers. In de praktijk worden de meeste websites ondergebracht bij een hosting- of internetprovider, die de zorg voor de webserver op zich neemt.

## 3. Toelichting gedetailleerde resultaten
### Positieve resultaten (groen)

#### Nameservers

> alle nameservers (NS) zijn van een IPv6-adres voorzien

TBD

> alle name-servers (NS) met een IPv6-adres zijn ook via IPv6 te benaderen

TBD

#### Webserver

> de webserver (AAAA) is voorzien van een IPv6-adres

Met een AAAA-record kun je een (sub)domeinnaam laten verwijzen naar een IPv6 IP-adres. Dus als je hostingprovider naast IPv4 ook ondersteuning biedt voor IPv6, dan is hun webserver voorzien van een IPv6-adres.

> de webserver is bereikbaar via IPv6

TBD

> de websites op IPv4 en IPv6 lijken overeen te komen

TBD

***

### Negatieve resulaten (rood)

#### Nameservers

> sommige nameservers (NS) hebben geen IPv6-adres:  'ns1.example.nl.'

TBD
> geen van de nameservers (NS) heeft een IPv6-adres

TBD

> sommige name-servers (NS) met een IPv6-adres zijn niet te bereiken over IPv6: 'ns2.example.nl.'

TBD

#### Webserver

> de webserver heeft geen IPv6-adres (AAAA record)

TBD

> de web-server is niet te bereiken via IPv6

TBD

> de websites op IPv4 en IPv6 lijken te verschillen

TBD

> TLS is wel beschikbaar via IPv4 maar niet via IPv6

TBD



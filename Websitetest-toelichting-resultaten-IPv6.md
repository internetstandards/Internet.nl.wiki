# Website-test toelichting resultaten IPv6

##Achtergrond
### Wat is IPv6?

### Wat is een nameserver?

### Wat is een webserver?

##Resultaten
### Positieve resultaten (groen)

#### Nameservers

##### alle nameservers (NS) zijn van een IPv6-adres voorzien
Een nameserver of domeinnaamserver is een computer op internet die domeinnamen vertaalt naar nummers (IP-adressen) en omgekeerd. Typ je een domeinnaam in je browser, dan zet een nameserver deze eerst om naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres.
IPv6 is de opvolger van IPv4. Elk op internet aangesloten apparaat heeft een uniek IP-adres nodig. Het aantal IPv4-adressen raakt echter op. Met de langere IPv6-adressen hebben we weer een vrijwel onuitputtelijke voorraad IP-adressen tot onze beschikking. Door het gebruik van IPv6 kan internet gewoon doorgroeien.

##### alle name-servers (NS) met een IPv6-adres zijn ook via IPv6 te benaderen

#### Webserver

##### de webserver (AAAA) is voorzien van een IPv6-adres
Een webserver is een computer die permanent verbonden is met het internet. Bezoek je een website, dan raadpleeg je in feite een webserver waarop bestanden, afbeeldingen of webpagina’s staan. Als je je eigen computer als webserver inricht moet deze 24 uur per dag aanstaan zodat je website altijd bereikbaar is voor bezoekers. In de praktijk worden de meeste websites ondergebracht bij een hosting- of internetprovider, die de zorg voor de webserver op zich neemt.

Met een AAAA-record kun je een (sub)domeinnaam laten verwijzen naar een IPv6 IP-adres. Dus als je hostingprovider naast IPv4 ook ondersteuning biedt voor IPv6, dan is hun webserver voorzien van een IPv6-adres.

##### de webserver is bereikbaar via IPv6
##### de websites op IPv4 en IPv6 lijken overeen te komen

***
### Negatieve resulaten (rood)

#### Nameservers

##### sommige nameservers (NS) hebben geen IPv6-adres:  'ns1.example.nl.'
Een nameserver of domeinnaamserver is een computer op internet die domeinnamen vertaalt naar nummers (IP-adressen) en omgekeerd. Typ je een domeinnaam in je browser, dan zet een nameserver deze eerst om naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres.
IPv6 is de opvolger van IPv4. Elk op internet aangesloten apparaat heeft een uniek IP-adres nodig. Het aantal IPv4-adressen raakt echter op. Met de langere IPv6-adressen hebben we weer een vrijwel onuitputtelijke voorraad IP-adressen tot onze beschikking. Door het gebruik van IPv6 kan internet gewoon doorgroeien.

##### geen van de nameservers (NS) heeft een IPv6-adres

##### sommige name-servers (NS) met een IPv6-adres zijn niet te bereiken over IPv6: 'ns2.example.nl.'


#### Webserver

##### de webserver heeft geen IPv6-adres (AAAA record)
Een webserver is een computer die permanent verbonden is met het internet. Bezoek je een website, dan raadpleeg je in feite een webserver waarop bestanden, afbeeldingen of webpagina’s staan. Als je je eigen computer als webserver inricht moet deze 24 uur per dag aanstaan zodat je website altijd bereikbaar is voor bezoekers. In de praktijk worden de meeste websites ondergebracht bij een hosting- of internetprovider, die de zorg voor de webserver op zich neemt.

Met een AAAA-record kun je een (sub)domeinnaam laten verwijzen naar een IPv6 IP-adres. Dus als je hostingprovider geen ondersteuning biedt voor IPv6, dan is hun webserver niet voorzien van een IPv6-adres.

##### de web-server is niet te bereiken via IPv6

##### de websites op IPv4 en IPv6 lijken te verschillen

##### TLS is wel beschikbaar via IPv4 maar niet via IPv6



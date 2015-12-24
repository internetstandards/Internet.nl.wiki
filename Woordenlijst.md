# Woordenlijst

#### DKIM
DKIM betekent Domain Keys Identified Mail. Met DKIM kun je e-mailberichten waarmerken. De ontvanger kan op die manier controleren of een e-mail écht van de afzender afkomstig is en of het bericht onderweg ongewijzigd is gebleven. DKIM houdt zelf geen spam tegen, maar het markeert deze als ongeldig. Een spamfilter kan vervolgens op basis daarvan de e-mail blokkeren of als verdacht beschouwen. Het gebruik van DKIM helpt dus wel om spam te bestrijden. Het is aan te raden om DKIM te gebruiken in combinatie met DNSSEC, waarmee de betreffende domeinnaam te beveiligd wordt.

#### DMARC
DMARC staat voor Domain-based Message Authentication, Reporting and Conformance. Met deze standaard geef je bij de ontvangende mailprovider aan dat je SPF en/of DKIM gebruikt. Met DMARC kun je verder als eigenaar van een mail-domein een policy in de DNS publiceren waarin staat aangegeven wat er met berichten moet gebeuren die niet door de DKIM- en/of SPF-controle komen. Bijvoorbeeld (in versimpelde vorm): “als de DKIM-handtekening niet klopt, of als SPF faalt, stop deze mail dan in de spamfolder”.

#### DNS
DNS staat voor Domain Name System. Dit systeem vertaalt domeinnamen naar IP-adressen en omgekeerd. Achter elke domeinnaam schuilt namelijk een numeriek adres: het IP-adres. Typ je een domeinnaam in je browser, dan wordt deze door een nameserver op internet eerst omgezet naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres. 

#### DNSSEC
DNSSEC staat voor Domain Name System Security Extensions. DNSSEC is een uitbreiding op het Domain Name System (DNS), het systeem dat domeinnamen vertaalt naar IP-adressen. DNS is kwetsbaar waardoor een kwaadwillende een domeinnaam kan koppelen aan een ander IP-adres ("DNS spoofing") en zo de bezoeker naar bijvoorbeeld een frauduleuze website leidt. DNSSEC verhelpt een aantal kwetsbaarheden in DNS waardoor de 'bewegwijzering' van het internet veiliger wordt.

#### IPv6
Elk op internet aangesloten apparaat heeft een uniek IP-adres nodig. Het aantal IPv4-adressen raakt echter op. Met de langere IPv6-adressen hebben we weer een vrijwel onuitputtelijke voorraad IP-adressen tot onze beschikking. Door het gebruik van IPv6 kan internet gewoon doorgroeien. IPv6 is de opvolger van IPv4. 

#### Nameserver
Een nameserver of domeinnaamserver is een computer op internet die domeinnamen vertaalt naar nummers (IP-adressen) en omgekeerd. Typ je een domeinnaam in je browser, dan zet een nameserver deze eerst om naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres.\

#### SPF
Ook het protocol Sender Policy Framework (afgekort SPF) heeft als doel spam te verminderen. SPF controleert of de mailserver die een e-mail wil versturen namens het e-maildomein gerechtigd is om deze e-mail te verzenden. SPF voegt een extra informatieveld toe aan het DNS-record van een domein. In dit record wordt vermeld welke mailservers namens dit domein mail mogen verzenden. Staat een mailserver niet in deze opsomming en verzendt deze toch mail met het betreffende domein als afzender, dan wordt de mail als onrechtmatig beschouwd.

### TLS
TLS staat voor Transport Layer Security, een encryptieprotocol voor de authenticatie en beveiliging van gegevens die via het internet verzonden worden. TLS is de opvolger van SSL (Secure Sockets Layer). Dankzij TLS kunnen twee partijen, bijvoorbeeld een webserver en een webbrowser, via een onbetrouwbaar netwerk zoals het internet toch veilig gegevens uitwisselen. TLS wordt veelal ingezet om persoonsgegevens van websitebezoekers op een veilige manier te verwerken. 

#### Webserver
Een webserver is een computer die permanent verbonden is met het internet. Bezoek je een website, dan raadpleeg je in feite een webserver waarop bestanden, afbeeldingen of webpagina’s staan. Als je je eigen computer als webserver inricht moet deze 24 uur per dag aanstaan zodat je website altijd bereikbaar is voor bezoekers. In de praktijk worden de meeste websites ondergebracht bij een hosting- of internetprovider, die de zorg voor de webserver op zich neemt.




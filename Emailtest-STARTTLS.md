# E-mailtest STARTTLS

## 1. Achtergrond
### Wat is STARTTLS?
TLS is een beveiligingsprotocol waarmee een cryptografisch versleutelde verbinding tot stand wordt gebracht tussen computers. Ondersteuning voor TLS kan achteraf in een protocol worden ingebouwd door toevoeging van het extra commando STARTTLS. Een applicatie die hiervan gebruikmaakt, brengt in eerste instantie een onbeveiligde verbinding tot stand op de wijze die was beschreven in het oorspronkelijke protocol. Door middel van het STARTTLS-commando wordt vervolgens overgeschakeld naar een beveiligde TLS-verbinding. Gedurende de rest van de sessie wordt alleen nog de beveiligde verbinding gebruikt. Als blijkt dat één van beide partijen het STARTTLS-commando niet ondersteunt, kan de sessie eventueel onbeveiligd voortgezet worden. Hierdoor blijft het protocol terugwaarts compatibel met oudere versies van de applicatie.

## 2. Wie kan STARTTLS voor mij aanzetten?
TBD

## 3. Toelichting gedetailleerde resultaten
### 3.1 Positieve resultaten (groen)

#### STARTTLS

> mailserver biedt STARTTLS aan

TBD

> voldoende veilige TLS-versies ondersteund

TBD

> voldoende veilige cipher-methoden ondersteund

TBD

> de certificaat-keten is compleet en ondertekend door een vertrouwde root CA

TBD

> de publieke sleutels in de certificaten zijn voldoende lang

TBD

> alle certificaten zijn ondertekend met een voldoende veilige hash-methode

TBD

> hostname van mailserver komt overeen met certificaat

TBD

> er is een geldig TLSA record beschikbaar (DANE)

TBD




***

### 3.2 Negatieve resultaten (rood)

#### STARTTLS

> mailserver biedt geen STARTTLS aan 

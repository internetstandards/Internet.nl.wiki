# E-mailtest DKIM/SPF/DMARC

## 1. Achtergrond
### Wat is DKIM?
DKIM betekent Domain Keys Identified Mail. DKIM maakt het mogelijk om e-mail berichten te waarmerken. Hiermee kan de ontvanger controleren of een e-mail écht van de afzender afkomstig is en of het bericht onderweg ongewijzigd is gebleven. DKIM blokkeert een "vervalste" e-mail niet zelf. Het markeert deze enkel als ongeldig, waarna een spamfilter op basis daarvan de e-mail kan blokkeren of als verdacht kan beschouwen. Het gebruik van DKIM helpt dus om spam te bestrijden. Om te voorkomen dat de publieke sleutel (het DKIM-record) kan worden gemanipuleerd, is het aan te raden om de betreffende domeinnaam te beveiligen met DNSSEC.

### Wat is SPF?
Sender Policy Framework (afgekort SPF) is een protocol dat tot doel heeft te helpen spam te verminderen. SPF controleert of de mailserver die een e-mail wil versturen namens het e-maildomein deze e-mail mag verzenden. Binnen het SPF protocol wordt aan het DNS-record een extra informatieveld van een domein toegevoegd. In dit record wordt vermeld welke mailservers namens dit domein mail mogen verzenden. Staat een mailserver niet in deze opsomming en verzendt deze toch mail met het betreffende domein als afzender, dan wordt de mail als onrechtmatig beschouwd.

### Wat is DMARC?

## 2. Wie kan DKIM/SPF/DMARC voor mij aanzetten?
TBD

## 3. Toelichting gedetailleerde resultaten
### 3.1 Positieve resultaten (groen)

#### SPF

> Er is een SPF-policy (TXT-record) aanwezig: <...>

TBD

### 3.2 Negatieve resultaten (rood)

#### DKIM

> Er is geen DKIM record (TXT) gevonden 

TBD

#### SPF

> Er is geen SPF-policy (TXT-record) gevonden 

TBD

#### DMARC

> Er is geen DMARC-policy (TXT-record) gevonden 

TBD

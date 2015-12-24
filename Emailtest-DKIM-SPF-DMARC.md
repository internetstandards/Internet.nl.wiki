# E-mailtest DKIM/SPF/DMARC

## 1. Achtergrond
### Wat is DKIM?
DKIM betekent Domain Keys Identified Mail. Met DKIM kun je e-mailberichten waarmerken. De ontvanger kan op die manier controleren of een e-mail écht van de afzender afkomstig is en of het bericht onderweg ongewijzigd is gebleven. DKIM houdt zelf geen spam tegen, maar het markeert deze als ongeldig. Een spamfilter kan vervolgens op basis daarvan de e-mail blokkeren of als verdacht beschouwen. Het gebruik van DKIM helpt dus wel om spam te bestrijden. Het is aan te raden om DKIM te gebruiken in combinatie met DNSSEC, waarmee de betreffende domeinnaam te beveiligd wordt.

### Wat is SPF?
Ook het protocol Sender Policy Framework (afgekort SPF) heeft als doel spam te verminderen. SPF controleert of de mailserver die een e-mail wil versturen namens het e-maildomein gerechtigd is om deze e-mail te verzenden. SPF voegt een extra informatieveld toe aan het DNS-record van een domein. In dit record wordt vermeld welke mailservers namens dit domein mail mogen verzenden. Staat een mailserver niet in deze opsomming en verzendt deze toch mail met het betreffende domein als afzender, dan wordt de mail als onrechtmatig beschouwd.

### Wat is DMARC?
DMARC staat voor Domain-based Message Authentication, Reporting and Conformance. Met deze standaard geef je bij de ontvangende mailprovider aan dat je SPF en/of DKIM gebruikt. Met DMARC kun je verder als eigenaar van een mail-domein een policy in de DNS publiceren waarin staat aangegeven wat er met berichten moet gebeuren die niet door de DKIM- en/of SPF-controle komen. Bijvoorbeeld (in versimpelde vorm): “als de DKIM-handtekening niet klopt, of als SPF faalt, stop deze mail dan in de spamfolder”.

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

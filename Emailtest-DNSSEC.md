# E-mailtest DNSSEC

## 1. Achtergrond
### Wat is DNS?
DNS staat voor Domain Name System. Dit systeem vertaalt domeinnamen naar IP-adressen en omgekeerd. Achter elke domeinnaam schuilt namelijk een numeriek adres: het IP-adres. Typ je een domeinnaam in je browser, dan wordt deze door een nameserver op internet eerst omgezet naar een IP-adres. Daarna wordt je doorgestuurd naar de juiste server met dit IP-adres. 

### Wat is DNSSEC?
DNSSEC staat voor Domain Name System Security Extensions. DNSSEC is een uitbreiding op het Domain Name System (DNS), het systeem dat domeinnamen vertaalt naar IP-adressen. DNS is kwetsbaar waardoor een kwaadwillende een domeinnaam kan koppelen aan een ander IP-adres ("DNS spoofing") en zo de bezoeker naar bijvoorbeeld een frauduleuze website leidt. DNSSEC verhelpt een aantal kwetsbaarheden in DNS waardoor de 'bewegwijzering' van het internet veiliger wordt.

## 2. Wie kan DNSSEC voor mij aanzetten?
TBD

## 3. Toelichting gedetailleerde resultaten
### 3.1 Positieve resultaten (groen)

#### DNSSEC

> Beveiligd met DNSSEC. Je registrar (meestal ook je DNS-beheerder) is: [naam registrar] 

Toelichting: De domeinnaam is ondertekend met DNSSEC. Daardoor kan de gebruiker (bijv. website-bezoeker of e-mailverstuurder) de echtheid van de DNS-informatie controleren en zo misleiding naar een 'vals' internetadres (IP-adres) voorkomen.

***

### 3.2 Negatieve resultaten (rood)

#### DNSSEC

> Niet beveiligd met DNSSEC. Je registrar (meestal ook je DNS-beheerder) is: [naam registrar] 

Toelichting: De domeinnaam is NIET ondertekend met DNSSEC. Daardoor kan de gebruiker (bijv. website-bezoeker of e-mailverstuurder) de echtheid van de DNS-informatie NIET controleren. Verzenders van berichten naar dit adres zijn nu niet beschermd tegen aflevering bij een valse brievenbus. Ontvangers van berichten van dit adres weten nu niet zeker dat de echtheidskenmerken en bijbehorende aanwijzingen om te controleren of een bericht vervalst is en hoe hiermee om te gaan echt zijn.
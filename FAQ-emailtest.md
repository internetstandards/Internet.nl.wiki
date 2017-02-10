# FAQ E-mailtest
**1. Hoe kan het dat Internet.nl geen DKIM detecteert, terwijl ik wel een DKIM-record heb gepubliceerd?**

Voor het testen van het DKIM-record in de e-mailtest gebruikt Internet.nl niet de DKIM-selector, maar een zogenaamde 'empty non-terminal' DNS-bevraging. Dat de Internet.nl-test een gepubliceerde DKIM-record niet ziet, kan worden veroorzaakt doordat de DNS-servers van de geteste domeinnaam zich niet houden aan de standaard [https://datatracker.ietf.org/doc/rfc2308/](https://datatracker.ietf.org/doc/rfc2308/). De DNS-servers antwoorden waarschijnlijk abusievelijk NXDOMAIN op de 'empty-non-terminal' _domainkey.example.nl (in plaats van het correcte NOERROR). Een achterliggende oorzaak kan zijn dat de software op de DNS-server niet geheel actueel is.


17 March 2016 - As of today a new version of [Internet.nl](https://en.Internet.nl) is available. This new release contains improvements and extensions, especially for the HTTPS/TLS part of the website test.

Below we describe the major changes.

* The previus version of en.Internet.nl did test de security of the HTTPS configuration over either IPv6 or IPv4. Through manual testing we have regularly seenwebsites that have unintended different HTTPS configurations over IPv6 and IPv4. Therefore in the new release the HTTPS configuration is tested over both IPv6 and IPv4. The test results of this part do 
    De vorige versie van Internet.nl testte de veiligheid van de HTTPS-configuratie over IPv6 óf over IPv4. Omdat we via handmatig testen regelmatig websites tegen zijn gekomen die onbedoeld verschillende HTTPS-configuraties over IPv6 en IPv4 hanteren, wordt vanaf nu de HTTPS-configuratie zowel over IPV6 als over IPv4 getest. Het resultaat van dit uitgebreide testonderdeel weegt vanaf nu mee in de score van de websitetest.
    Voor websites wordt nu ook getest of er een HSTS-policy aanwezig is. HSTS zorgt ervoor dat een webbrowser na het eerste bezoek weet dat een website alleen over HTTPS bezocht mag worden. Hiermee kunnen zogeheten man-in-the-middle-aanvallen (bijvoorbeeld als gebruik wordt gemaakt van een publieke wifi-hotspot) worden voorkomen. Het resultaat van dit nieuwe testonderdeel komt nu bij afwijking terug als oranje waarschuwing en telt nog niet mee in de score van de websitetest. Vanaf juli 2016 weegt het resultaat wel mee in de score.
    De website-test controleert nu ook of door websites HTTPS afgedwongen wordt. Het afdwingen kan op de twee onderstaande manieren. Het resultaat van dit nieuwe testonderdeel komt bij afwijking terug als oranje waarschuwing en telt nog niet mee in de score van de websitetest. Vanaf juli 2016 weegt het resultaat wel mee in de score.
        Door HTTP naar HTTPS te 'redirecten'. Dat kan door http://example.nl naar https://example.nl te laten verwijzen. Het is belangrijk dat het identieke domeinen zijn omdat een webbrowser alleen een HSTS-policy voor een bepaalde domeinnaam accepteert over een HTTPS-verbinding. Als http://example.nl doorverwijst naar https://www.example.nl dan zal de HSTS-policy bij normaal gebruik niet voor example.nl in de browser worden opgeslagen, tenzij een gebruiker bewust https://www.example.nlintoetst of hierop als link klikt.
        Door alleen HTTPS en geen HTTP te ondersteunen. Doordat een browser normaal gesproken bij het intoetsen van een domeinnaam een HTTP-verbinding opzet moeten gebruikers bewust https://www.example.nl intoetsen om de website te bereiken of daarop als link klikken.
    De websitetest controleert in de nieuwe versie of er sprake is van HTTP-compressie. Het inschakelen van HTTP-compressie maakt de configuratie kwetsbaar voor de BREACH-aanvalstechniek. Het uitschakelen van HTTP-compressie kan een negatieve invloed hebben op de prestaties van het systeem. Indien HTTP-compressie wordt gedetecteerd dan wordt dat vermeld als oranje waarschuwing .
    De websitetest van de vorige versie van Internet.nl controleerde al of de content van een website gelijk is over IPv6 en IPv4. Dit testonderdeel hield ook al rekening met kleine terechte verschillen zoals bijvoorbeeld vanwege verschillende advertenties. Het resultaat van dit testonderdeel weegt vanaf nu mee in de score van de websitetest.
    Als een gebruiker een niet-bestaande domeinnaam intoetst dan wordt een foutmelding gegeven.

Happy testing!!!

Meer informatie over HTTPS/TLS:

    ICT-Beveiligingsrichtlijnen voor Webapplicaties van NCSC
    ICT-beveiligingsrichtlijnen voor Transport Layer Security (TLS)

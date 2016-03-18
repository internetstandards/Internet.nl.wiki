17 March 2016 - As of today a new version of [Internet.nl](https://en.Internet.nl) is available. This new release contains improvements and extensions, especially for the HTTPS/TLS part of the website test.

Below we describe the major changes.

* The previous version of en.Internet.nl did test de security of the HTTPS configuration over either IPv6 or IPv4. Through manual testing we have regularly seen websites that have unintended different HTTPS configurations over IPv6 and IPv4. Therefore in the new release the HTTPS configuration is tested over both IPv6 and IPv4. The result of this test item is part of the overall score in the website test.
* The website tests checks whether a HSTS policy is published. Through HSTS a web browser gets informed after the first usage that a website only may be visited over HTTPS. This can prevent so-called man-in-the-middle attacks (for example when a public Wi-Fi hotspot is used). The result of this test item is displayed as an orange warning in case the HSTS policy is absent. As of July 2016 the result will be part of the score in the website test.
* The website test does test whether a HTTPS is enforces for a website. There are two ways to enforce HTTPS that are described below.The result of this test item is displayed as an orange warning in case the HSTS policy is absent. As of July 2016 the result will be part of the score in the website test.
1. By redirecting HTTPS to HTTPS. This can be done by redirecting https://example.nl to https://example.nl.         It is important that both domain names are identical because a web browser does only accept a HSTS policy for a certain domain when a HTTPS connection is used. If http://example redirects to https://www.example.nl then a HSTS policy normally will not be used by the browser, unless a user explicitly enters https://example.nl or clicks on a  hyperlink with this URL.
* 
        Door alleen HTTPS en geen HTTP te ondersteunen. Doordat een browser normaal gesproken bij het intoetsen van een domeinnaam een HTTP-verbinding opzet moeten gebruikers bewust https://www.example.nl intoetsen om de website te bereiken of daarop als link klikken.
    De websitetest controleert in de nieuwe versie of er sprake is van HTTP-compressie. Het inschakelen van HTTP-compressie maakt de configuratie kwetsbaar voor de BREACH-aanvalstechniek. Het uitschakelen van HTTP-compressie kan een negatieve invloed hebben op de prestaties van het systeem. Indien HTTP-compressie wordt gedetecteerd dan wordt dat vermeld als oranje waarschuwing .
    De websitetest van de vorige versie van Internet.nl controleerde al of de content van een website gelijk is over IPv6 en IPv4. Dit testonderdeel hield ook al rekening met kleine terechte verschillen zoals bijvoorbeeld vanwege verschillende advertenties. Het resultaat van dit testonderdeel weegt vanaf nu mee in de score van de websitetest.
    Als een gebruiker een niet-bestaande domeinnaam intoetst dan wordt een foutmelding gegeven.

Happy testing!!!

Meer informatie over HTTPS/TLS:

    ICT-Beveiligingsrichtlijnen voor Webapplicaties van NCSC
    ICT-beveiligingsrichtlijnen voor Transport Layer Security (TLS)

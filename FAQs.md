# Verbindingtest
**1. Welke ISP's doen DNSSEC-validatie op hun resolvers?**

XS4ALL en OnsBrabantNet/Edutel

**2. Wat kan ik doen als mijn ISP geen DNSSEC-validatie doet?**

https://twitter.com/internet_nl/status/694811159342505985

**3. Lokale DNSSEC-validatie doen?**
Dit beschermt last mile. Opties:
- DNSSECtrigger
- Valibox
- Turris Omnia
- Draytek-modem: https://mobile.twitter.com/erikenl/status/789338877416837120
- Pi-hole core
- Browser plugin
- Eigen resolver
- Andere software?

# Websitetest
**1. Hoeveel nameservers moeten een werkend IPv6-adres hebben?**


**2. Mijn domein heeft een automatische doorverwijzing van HTTP naar HTTPS, maar Internet.nl herkent het niet. Hoe kan dat?**

Voor de doorverwijzing wordt dan geen 301 of 302 server redirect gebruikt. Het kan zijn dat Meta Refresh wordt gebruikt. Dat is deprecated en wordt niet door alle browser ondersteund (http://www.redirect-checker.org/can-i-use-meta-refresh.php). Internet.nl ziet dat niet als een correcte manier om van http naar https te upgraden. 

**3. Mijn domein verwijst door direct naar een ander https-domein. Waarom keurt Internet.nl dat niet goed?**

Een domein (zoals example.nl) moet eerst zichzelf upgraden naar HTTPS. Anders heeft HSTS voor dat domein geen werking en is een bezoeker (ook na eerste bezoek) nog kwetsbaar voor MiTM. Veilige doorverwijsvolgordes zijn:
> (1) http://example.nl --> (2) https://example.nl --> (3) https://www.example.nl

en

> (1) http://www.example.nl --> (2) https://www.example.nl

**3. Waarom wordt 'client-initiated renegotiation' afgekeurd in de HTTPS/TLS-testonderdeel?


# E-mailtest
**1. Hoe kan het dat Internet.nl geen DKIM detecteert, terwijl ik wel een DKIM-record heb gepubliceerd?**

Voor het testen van het DKIM-record in de e-mailtest gebruikt Internet.nl niet de DKIM-selector, maar een zogenaamde 'empty non-terminal' DNS-bevraging. Dat de Internet.nl-test een gepubliceerde DKIM-record niet ziet, kan worden veroorzaakt doordat de DNS-servers van de geteste domeinnaam zich niet houden aan de standaard [RFC2308](https://datatracker.ietf.org/doc/rfc2308/). De DNS-servers van de geteste domeinnaam antwoorden in dat geval abusievelijk NXDOMAIN op de 'empty-non-terminal' _domainkey.example.nl (dus zonder de voor ons onbekende DKIM-selectorwaarde ervoor) in plaats van het correcte NOERROR. Een achterliggende oorzaak kan zijn dat de software op de DNS-server niet geheel actueel is.

**2. Ik mail die vanaf mijn domeinnaam. Zijn DMARC+DKIM+SPF dan wel belangrijk?**

Ja, ook dan belangrijk en bovendien met de volgende DNS-record eenvoudig in te stellen.

> _dmarc.[example].nl 	IN TXT 	"v=DMARC1; p=reject;"

> [example].nl		IN TXT 	"v=spf1 –all"

> *.[example].nl 		IN TXT 	"v=spf1 –all"

> *.[example].nl 		IN TXT 	"v=DKIM1; p="

Voor meer detail zie: ["M3AAWG Protecting Parked Domains Best Common Practices (Updated December 2015)"](https://www.m3aawg.org/sites/default/files/m3aawg_parked_domains_bp-2015-12.pdf)

**3. Kan een strikte DMARC-policy e-mails via mailinglists en forwarders stuk maken?**

Ja, maar behoorlijk wat organisaties doen al p=reject of p=quarantaine zoals hostmaster.dk, google.com, microsoft.com, rabobank.nl, ing.nl etc. Zie ook: https://dmarc.org/who-is-using-dmarc/.

Voor mailinglists bestaan oplossingen: 
* https://dmarc.org/wiki/FAQ#Is_there_special_handling_required_to_receive_DMARC_email_from_mailing_lists.3F
* Zie ook nog: "I may be misremembering, but the only incident I can remember (or maybe it’s the only big incident) is a couple of mailing lists were being sent to Gmail, and they were being junked. I’m not sure if all messages were being junked, or only 1%, but it sure felt like it was all of them.
 Fortunately, Gmail’s system learns to override DMARC failures if you rescue them enough. The problem seemed to resolve itself eventually." (https://blogs.msdn.microsoft.com/tzink/2016/09/27/how-we-moved-microsoft-com-to-a-pquarantine-dmarc-record/ )

En ook mailforwarding hoeft geen issue te zijn: 
* https://dmarc.org/wiki/FAQ#My_users_often_forward_their_emails_to_another_mailbox.2C_how_do_I_keep_DMARC_valid.3F



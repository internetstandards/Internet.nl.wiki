# Email over IPv6: what should I take into account?

Sending and receiving email over IPv6 works fine. Several parties, such as Gmail, Office365, TransIP, BIT and Internet.nl themselves are already using it. Still, there are a few things to consider  in order to make sure your email is delivered without problems.

#### Additional requirements for IPv6
Compared to email being sent over IPv4, some (bigger) mail providers impose additional requirements on email they receive over IPv6. Take a look, for example, at the IPv6 policy for Google's Gmail and Microsoft's Office365. These additional requirements enable providers to filter the mail based on domain reputation instead of or in addition to IP address reputation. This helps them to reduce spam and phishing mail sent over IPv6. Gmail receives mail over IPv6 by default. At the request of customers, Microsoft can turn it on for Office365.

#### More IP addresses than ever
Thanks to IPv6, an almost inexhaustible supply of IP addresses is now avaliable. That also means that cyber criminals can use many more IP addresses  for sending spam and phishing emails. Using black lists – common practise with IPv4 – doesn’t make much sense for IPv6 addresses. Let’s give one example as an illustration:

#### Blacklisting is less effective
Suppose you are infected with a spam botnet like Cutwail and spam is sent from your home connection. An email provider can then quickly put your IPv4 address on a blacklist. If you manage to get another IPv4 address, that address will also be blacklisted. But when you are using IPv6 at home, you usually have a subnet with many IPv6 addresses at your disposal. This enables the spambot to change address almost endlessly and keep that up for years, for an IPv6 subnet of /64 includes 18.446.744.073.709.551.616 addresses. Although it is possible to blacklist an entire subnet, it is not always clear how large an individual subnet is. The unpleasant side effect of blocking a subnet is that it can hinder others unintentionally.

#### Connecting email and domain name
What is the solution? Mail providers such as Gmail and Office365, want to connect email over IPv6 to a domain name - and not only to an IPv6 address. If necessary, they can then filter emails from a particular domain name. The mail providers impose the following two requirements that are based on the best practice Policy Issues for Receiving Email in a World with IPv6 Hosts of M³AAWG (The Messaging, Malware and Mobile Anti-Abuse Working Group):

1. Email Authentication
The mail sent should successfully pass either the SPF check ("can this IP address send mail from this sender domain?") or the DKIM verification ("is this email signed with a valid digital signature of the sender's domain?").
2. Reverse DNS
The IPv6 address of the sending mail server must have a PTR record (i.e. a domain name) which is retrievable through reverse DNS. In addition, Gmail requires that this IPv6 address matches the IPv6 address that can be obtained through normal (forward) DNS resolution of the domain name in the PTR record (i.e. Forward-confirmed reverse DNS).

#### Mail through provider: what should you do?
If your email provider supports IPv6, then you may come across this ‘best practice’. When a sender using IPv6 has not set SPF, DKIM and rDNS correctly, then it’s possible that you do not receive his emails. But it’s not very likely. Senders over IPv6 are usually aware of the ‘best practice’ and apply it. Does it still go wrong with certain incoming emails over IPv6? Then point out the described ‘best practice’ to the sending party.

#### Mail through your own mail server, what should you do?
If you turn on IPv6 for mail and are running your mail servers, there is little to worry about in terms of incoming mail. It is of course wise to carry out checks on email authentication and possibly additional reverse DNS to prevent spam and phishing. Because you are sitting at the controls, you can see immediately if an email you received over IPv6 did not pass the checks. For outgoing mail, it is advisable to organize your mail servers in accordance with the above best practice.

#### Do you still use IPv4 and not yet IPv6?
Also in the case of IPv4, it is important in any case, to have email authentication (SPF, DKIM and additional DMARC) in order. These standards also help in IPv4 to prevent spam and phishing, and to increase the security of your email delivery.

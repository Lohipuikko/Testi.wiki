# Kapselointi

Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokolla pinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata sisäkkäisinä kapseleinta (encapsule).

![TCPIPpino](https://github.com/user-attachments/assets/bb2bb940-3d86-44f4-94d5-ab3c2937aafe)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuter web:n **http (Hypertext Transfer Protocol)** ja **https (Secure Hypertext Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaa muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimi kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagran Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksikköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo paketia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen.
UDP on taas suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tavittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher)** käyttää ICMP-protokollaa. **IGMP(Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon. (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![Kapselointi piirros drawio](https://github.com/user-attachments/assets/5a58e733-07b9-4c4a-b37a-b844972e4cb1)

Kuvassa näkyy kapseloinnin periaate. Ethernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä on taas sovelluksen protokolla, esim http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP porttinumeron, IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain Mac-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttunumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja Soketit

**Soketti (socket)** tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedon IP-osoitteen ja porttumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero.
Esim.
- Websovellusten porttinumero on 80.
- SQL Serverin on 1433.
Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-numeroon `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portun numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttunumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`

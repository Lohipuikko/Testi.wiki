# Kapselointi

Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokolla pinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata sisäkkäisinä kapseleinta (encapsule).

![TCPIPpino](https://github.com/user-attachments/assets/e0cbbd07-3d27-4449-8c42-ed19a4d1d6b0)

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
Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-numeroon `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttunumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`

```shell
  TCP    0.0.0.0:49665          A253-06:0              LISTENING
  TCP    0.0.0.0:49668          A253-06:0              LISTENING
  TCP    0.0.0.0:49669          A253-06:0              LISTENING
  TCP    0.0.0.0:49670          A253-06:0              LISTENING
  TCP    0.0.0.0:49684          A253-06:0              LISTENING
  TCP    0.0.0.0:49685          A253-06:0              LISTENING
  TCP    0.0.0.0:49736          A253-06:0              LISTENING
  TCP    0.0.0.0:49757          A253-06:0              LISTENING
  TCP    127.0.0.1:49732        A253-06:49733          ESTABLISHED
  TCP    127.0.0.1:49733        A253-06:49732          ESTABLISHED
  TCP    127.0.0.1:63990        A253-06:0              LISTENING
  TCP    172.27.32.1:139        A253-06:0              LISTENING
  TCP    192.168.253.106:139    A253-06:0              LISTENING
  TCP    192.168.253.106:7680   A251-00:51741          TIME_WAIT
  TCP    192.168.253.106:7680   A251-10:63835          TIME_WAIT
```

- Jos tilanne on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen koneeseen.
- Jos tilanne on `TIME_WAIT` niin se kertoo, että yhteyttä ollaan lopettamassa, mutta ootetaan vielä mahdollisia puuttuvia paketteja.
- Jos tilanne on `CLOSE_WAIT` niin yhteyden aloittaja on ilmoittanut katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta.
- Jos tilanne on `LISTENING` niin se kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.

## Esimerkki piirros soketeista

![Soketit Piirros drawio](https://github.com/user-attachments/assets/40f85dd0-5f78-465f-ad48-dfaf3dedb8b1)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10 000. Soketit esitetään usein muodossa _IP-osoite_`:`_porttinumero_.

# Osoitteenkääntöpalvelu

Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-liikettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-toteuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translation) avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100kpl julkisia IP-osoitteita, jotka annetaan koneille silloin kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), jossa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkista IP-osoitetta ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä terminä on yleensä pelkkä NAT.

![NAT Piirros-Page-2 drawio](https://github.com/user-attachments/assets/474b16fc-92fc-485f-977f-e7560ec187a2)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim. 10 000 eteenpäin. Yhteyksien ylläpitä perustuu yksinkertaiseen taulukkoon:

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä (Dynaaminen) | Muutettu Vastaanottaja |
|---|---|---|---|
| 192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447 |
| 192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447 |

Taulukossa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen; jolloin lähettäjän IP-osoite ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikaan enään käytetä. Tämä on esimerkki ns. dynaamisesta osoitteen käännöstä, jolla mahdollisestetaan asiakkaiden (työasemien) käyttäminen yksityisistä (Intranet) osoitteissa. Tarvittaessa voidaan myös tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä `port forwarding`.

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä | Muutettu Vastaanottaja (Staattinen) |
|---|---|---|---|
| 0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080 |
| 0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447 |

Edellisessä esimerkissä sisäverkon koneeseen `192.168.253.10` on asennettu web-palvelin, joka käyttää http-porttina TCP-porttia `8080` ja https-porttina vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka sitä käytetään vain **loopback**-osoitetta `127.0.0.1`.

> :warning: Sovellukset, jotka eivät käytä porttinumeroita eivät välttämättä toimi NAPT-järjestelmissä oikein. Esim. **PING** (Packet Internet Groper) käyttää ICMP-protokollaa, joissa ei ole kuljetuskerroksen protokollaa lainkaan. Ainoastaan IP-osoitetta voidaan käyttää. Jos NAPT palvelimessa on vain yksi julkinen IP-osoite, vain esimmäinen pingaaja saa vastaukset (ICMP Echo Repply).
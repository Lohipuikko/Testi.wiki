# Kapselointi

Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokolla pinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata sisäkkäisinä kapseleinta (encapsule).

![TCPIPpino](https://github.com/user-attachments/assets/bb2bb940-3d86-44f4-94d5-ab3c2937aafe)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuter web:n **http (Hypertext Transfer Protocol)** ja **https (Secure Hypertext Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaa muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimi kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagran Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksikköihin (protocol data unit) eli ns. paketteihin (packet).

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen.
UDP on taas suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tavittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher)** käyttää ICMP-protokollaa. **IGMP(Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon. (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

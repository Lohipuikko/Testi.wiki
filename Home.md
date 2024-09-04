## TCP/IP Protokoli
Nykyisin lähes kaikki tietoverkot toimivat TCP/IP-protokollan varassa.
Se on lyhenne sanoista Transmission Control Protocol / Internet Protocol.
Liikenne internetissä liikkuu IP-osoitteen perusteella.
Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä.
Yleensä nimi selviää hakukonetta, kuten Googlea tai Bingiä käyttämällä.
DNS-palvelu (Domain Name Service vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet
Nykysin käytetään rinnan kahta erilaista IP-osoitejärjestelmää **IPv6** ja **IPv4**.
IPv6 on uudempi standardi, jossa osoitteen pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta.
Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 30 bittistä IPv4 standardia.
Siinä IP-osoite on ns looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle.
Sen lisäksi määritellään ns. **verkkopeite** eli **maski**, joka kertoo mitkä bitit osoitteesta kuuluvat verkon
osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä.
Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control)

## Luokan A253 koneen A253-06 asetukset `ipconfig /all` -komennolla katsottuna koneen verkkoasetukset ovat seuraavat:

```shell

 Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 84-A9-3E-8C-21-16
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::bf8:2540:5994:2c75%18(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.106(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, 18 August 2024 23.31.32
   Lease Expires . . . . . . . . . . : Monday, 26 August 2024 23.31.31
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 411347262
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-6D-A6-84-A9-3E-8C-21-16
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled
   
```

![LuokanVerkko](https://github.com/user-attachments/assets/9d0865dc-d043-4e5a-981d-b3ed651aa013)


## IPv4-Osoitteet
IPv4 osoitteessa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriassa verkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan  **luokallisista** (Class Based) osoitteista.
Reitittimissä ja operaattoreiden asiakasverkoissa käytetään yleensä **luokattomia** (Clasless Inter Domain Routing) osoitteita, joissa maski määritellään tarpeen mukaan.

### Luokalliset IP-Osoitteet

| Luokka | Bittimaski | Desimaalimaski | Osoitealue | Osoitteita /verkko |
|---|---|---|---|---|
A | /8 | 225.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16 milj.
B | /16 | 255.255.0.0 |128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 223.255.255.255 | 256

Näiden  lisäksi on myös D- ja E-luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään.

D-Luokka on ryhmäosoitteita varten (multicast group). Osoitteen alkuosa (ensimmäinen oktetti) on väliltä 224 - 239.

E- Luokka (Experimental), johon loput osositteet kuuluvat, on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokolia.

### Luokattomat osoitteet
Luokallisia osoitteita käyttäessä konemäärät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat ( A- ja B-luokat ) voidaan jakaan pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting).

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi:

Alkuperäinen A-luokka `10.0.0.0/8` 16 miljoonaa konetta. Desimaalimaski on 255.0.0.0 (255 on binäärilukuna 11111111 eli 8 kpl 1-bittejä.)

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti `10.0.0.0./9` ja uusi desimaalimaski on `255.128.0.0`

`11111111 00000000 00000000 00000000` on 8 bitin maski ja desimaaliesityksenä `255.0.0.0`

`11111111 10000000 00000000 00000000` on 9 bitin maski ja desimaaliesityksenä `255.128.0.0`

> :bulb: oktetti tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetti, jossa kaikki bitit ovat 1-bittejä on desimaalukuna 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> |2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
Bittikuvio | 1 |0 | 0 | 1 | 0 | 0 | 0 | 1 |
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 |

Tämän jälkeen tulot lasketaan yhteen `128 + 16 + 1 = 145`

Peitteessä 1-bittien ketjun pitää olla katkeamaton. Jos siinä on 0-bittejä 1-bittien välissä, peite on virheellinen.
Viimeinen oksetti ei koskaan voi olla pariton.
Ensimmäisen 0:n jälkeen saa tulla vain 0-bittejä.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> |2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
Peitteen arvo | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
Bittimaski | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |

Sallitut oktetit ovat:
* 128
* 192
* 224
* 240
* 248
* 252

Lisäksi muissa kuin viimeisessä oktetissa voi käyttää 254 ja 255 arvoja.

![image](https://github.com/user-attachments/assets/e1124e62-14d6-4d9a-b17a-e655eb2da776)

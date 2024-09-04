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

<html>
<body>
<!--StartFragment--><span><span class="ui-provider a b c d e f g h i j k l m n o p q r s t u v w x y z ab ac ae af ag ah ai aj ak" dir="ltr"><h2 style="margin-bottom: 8px; margin-top: 0px;">Laitemäärän mitoitus</h2><p style="margin-bottom: 0px; margin-top: 0px;">Konebittien määrä ratkaisee kuinka monta laitetta verkkoon mahtuu,. Jos verkkobittejä on 8 (A-luokka) koosoiteelle jää 24 bittiä. Osoitteita on silloin 2 kpl. ässä tapauksessa n. 16 miljoonaa. KOneita verkossa kuitenkin olla vain 2 - 2 kpl, koska itse verkolle varataan osoite. oinen osoite tarvitaan, kun haluataan lähettää sama viesti verkon koneille.</p><h3 style="margin-bottom: 0px; margin-top: 0px;">Verkon osoite</h3><p style="margin-bottom: 0px; margin-top: 0px;">Verkon osoitteessa kaikki bitit ovat 0-bittejä. Esim. luokan verkon verkko-osoitte on '192.168.253.0/24' Viimeinen oktetti on bin''rilukuna '00000000' ja desimaalilukuna 0.</p><h3 style="margin-bottom: 0px; margin-top: 0px;">Levitysosoite</h3><p style="margin-bottom: 0px; margin-top: 0px;">Kaikille koneille osoitetut viestit lähetetään IP-osoitteeseen, jonka koneosan kaikki bitit ovat 1-bittejä. Luokan verkossa se on '192.168.253.255/24' ,jossa viimeinen oktetti on binäärimuodossa '11111111' ja desimaaliluvussa 255. Tästä osoitteesta käytetään yleensä nimitystä <strong>broadcast-osoite</strong>. Täsmällinen termi olisi sunnattu levitysosoite (directed broadcast). Tämän lisäksi puhutaan yleislevitysosoitteesta ( broadcast address), jonka avulla lähetetään viesti kaikkien verkkojen kaikille koneille. Osoite on silloin '255.255.255.255'. Tällä osoitteella varustettuna liikennettä ei saa päästää oman organisaation ulkopuolelle.</p><p style="margin-bottom: 0px; margin-top: 0px;">Esimerkkejä seuraavassa taulukossa:</p>

| IP-osoite | Verkon osoite | Suunnattu levitysosoite |
| --- | --- | --- |
10.66.0.62/16 | 10.66.0.0 | 10.66.255.255
172.18.64.1/16 | 172.18.0.0 | 172.18.255.255
192.168.253.100/24 | 192.168.253.0 | 192.168.253.255
83.38.132.1/30 | 83.38.132.0 | 83.38.132.3

<p style="margin-bottom: 0px; margin-top: 0px;">Taulukon kolmessa ensimmäisessä esimerkissä verkkoa - ja koneosan raja menee okteteittain. Viimeisessä on tehty maksimaalinen aloverkotus. Koneosaan jää ainoastaan 2 bittiä.</p><ul><li>'00' verkko-osoite 0 desimaalilukuna</li><li style="margin-top: 0px;">'00' koneosoite, 1 desimaalilukuna</li><li style="margin-top: 0px;">'10' koneosoite, 2 desimaalilukuna</li><li style="margin-top: 0px;">'11' suunnattu levitysosoite, 3 desimaalilukuna</li></ul></span></span><!--EndFragment-->
</body>
</html>

![image](https://github.com/user-attachments/assets/a41de6fe-ddd4-44b1-bc62-4ba9bdac75f9)

## Lähettäjä ja vastaanottaja samassa verkossa

1. Verrataan omaa IP-osoitetta 192.168.253.100 ja maskia /24 toisen koneen IP-osoitteeseen 192.168.253.110 ja omaan maskiin /24
2. Jos tuloksena on sama verkko-osa 192.168.253.0, ollaan samassa verkossa, jolloin lähettäminen onnistuu suoraan.
3. Selvitetään ARP-kyselyllä, mikä on vastaanottavan koneen fyysinen osoite.
4. Lähetetään viesti saatuun fyysiseen osoitteeseen 84-a9-3e-8c-24-70

## Lähettäjä ja vastaanottaja eri verkoissa

1. Verrataan omaa IP-osoitetta 192.168.253.100 ja maskia /24 toisen koneen IP-osoitteeseen 140.82.121.3 ja omaan maskiin /24.
2. Jos tulos ei ole sama, vastaanottaja on toisessa verkossa ja paketti pitää lähettää lähimmälle reitittimelle eli ns. oletusyhdyskäytävälle.
3. Katsotaan omista asetuksista, mikä on tämän reitittimen IP-osoite Kysytään ARP-kyselyllä reitittimen fyysinen osoite
4. Lähetetään paketti reitittimen ilmoittamaan fyysiseen osoitteeseen.

![image](https://github.com/user-attachments/assets/52220267-dde6-443e-8be5-3f40b9a33c29)

ARP-kyselyiden vastaukset tallennetaan tietokoneen ARP-välimuistiin (ARP Cache) Windows-koneissa tietoa pidetään välimuistissa 4 minuuttia. Aktiivilaitteiden ARP-välimuisteissa yleensä puoli tuntia. Arp-välimuistin sisällön saa näkyviin komennolla `arp -a`

```shell

C:\Users\mikko.halttunen>arp -a

Interface: 192.168.253.106 --- 0x12
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.100       9c-7b-ef-43-c9-13     dynamic
  192.168.253.101       84-a9-3e-8c-21-1b     dynamic
  192.168.253.102       84-a9-3e-8c-24-89     dynamic
  192.168.253.103       84-a9-3e-8c-24-c1     dynamic
  192.168.253.104       84-a9-3e-8c-24-92     dynamic
  192.168.253.105       84-a9-3e-8c-24-9b     dynamic
  192.168.253.107       84-a9-3e-8c-24-40     dynamic
  192.168.253.108       84-a9-3e-8c-24-26     dynamic
  192.168.253.109       84-a9-3e-8c-1f-61     dynamic
  192.168.253.110       84-a9-3e-8c-24-70     dynamic
  192.168.253.111       84-a9-3e-8c-24-95     dynamic
  192.168.253.113       84-a9-3e-8c-1f-9e     dynamic
  192.168.253.114       84-a9-3e-8c-24-8c     dynamic
  192.168.253.115       84-a9-3e-8c-24-94     dynamic
  192.168.253.116       84-a9-3e-8c-24-f5     dynamic
  192.168.253.117       84-a9-3e-8c-21-1a     dynamic
  192.168.253.118       84-a9-3e-8c-24-63     dynamic
  192.168.253.119       84-a9-3e-8c-24-42     dynamic
  192.168.253.120       84-a9-3e-8c-1e-2a     dynamic
  192.168.253.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

```

`ff-ff-ff-ff-ff-ff` MAC-osoitteessa kaikki 48 bittiä ovat 1-bittejä. Tämä merkintä tarkoittaa kaikkia koneita. Sitä käytetään lähettäessä levitysviestejä (broadcast). MAC-osoitteissa käytetään heksadesimaalinumeroita. 8 1-bittiä on  heksadesimaalimuoddossa `ff`.

| Binääriluku | Desimaaliluku | Heksadesimaaliluku |
|---|---|---|
| `00000000` | 0 | 0 |
| `00000001` | 1 | 1 |
| `00000010` | 2 | 2 |
| `00000011` | 3 | 3 |
| `00001010` | 10 | A |
| `00001011` | 11 | B |
| `00001100` | 12 | C |
| `00001111` | 15 | F |
| `00011111` | 31 | 1F |
| `00101111` | 47 | 2F |
| `11110000` | 240 | F0 |
| `11111111` | 255 | FF |

Lukujärjestelmät mahdollistavat bittikuvioiden esittämisen lyhyemmässä muodossa.
Binääriluvut kantaluku 2, numerot 1 ja 0.
Desimaaluvut kantaluku 10, numerot 0-9.
Heksadesimaaliluvut kantaluku 16, numerot 0 - F. `0101`<sub>b</sub> desimaalilukuna on 2<sup>0</sup> + 2<sup>2</sup> = 5
Kymmenjärjestelmässä lasketaan aivan samalla tavalla, esim: 
`123` on 3 x 10<sup>0</sup> + 2 x 10<sup>1</sup> + 1 x 10<sup>100</sup> eli 3 + 20 + 100.
`10` <sub>x</sub> on desimaalukuna 0 x 16<sup>0</sup> + 1 x 16<sup>1</sup> = 16.
`3C` <sub>x</sub> -> 12 x 16<sup>0</sup> + 3 x 16<sup>1</sup> = 12 + 48 = 60

### MAC-osoite

MAC-osoite (Media Access Control ) on Ethernet- ja langattomien verkkojen 48 bitin mittainen fyysinen osoite. 24 esimmäistä bittiä kertovat verkkokortin valmistajan ja loput ovat korttien juoksevaa sarjanumeroa. Lähiverkossa ei koskaan saa olla kahta samaa MAC-osoitetta käyttävää laitetta!

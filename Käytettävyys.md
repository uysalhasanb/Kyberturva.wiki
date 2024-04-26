# Verkkoyhteyksien testaaminen
Verkkoyhteyksien toimivuutta voidaan testa käyttöjärjestelmän peruskomentojen avulla. Suurin osa toiminnoista pittää suorittaa järjestelmänvalvojan oikeuksin.

## Verkkoasetukset
*  Käytössä olevat verkkoasetukset saadaan komennolla `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`.
* Uudet asetukset pyydetään komennolla `ipconfig /renew`

>💡 Parametri, jonka eteen tulee kauttaviiva `(/)` on nimeltään valitsin (switch). Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrien edessä. Esim. `arp -a`. Komennot voivat myös olla useammasta osasta koostuvia, esim. `route print`.

## Yhteyden muodostuminen
Yhteyden muodostuminen edellyttää nimenselvityksen ja reitityksen oikeaa toimintaa. Testaamiseen käytetään PING-komentoa (Packet Internet Gropher).

Esim. komento `ping www.raseko.fi` selvittää, vastaako Rasekon web-palvelin.

```
C:\Users\uysalhasanbasri>ping ict-opinnot.starasoft.intra

Pinging stara-sps19.starasoft.intra [10.66.0.21] with 32 bytes of data:
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127

Ping statistics for 10.66.0.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```


DNS-palvelu toimii, koska ping kertoo palvelimen IP-osoitteen 10.66.0.21 Myös yhteys on kunnossa koska kaikkiin neljä lähetettyä testipakettia tulivat takaisin lähettäjälle.

> ⚠️ PING-komento käyttää ICMP-protokollaa (Internet Control Message Protocol), jossa ei ole porttinumeroita. Tästä syystä NAT-palvelua käytettäessä vastauksia ei välttämättä saada, koska NAT-palvelin ohjaa vastaukset väärälle koneelle.

## DNS-vikojen selvittäminen
Komennolla `nslookup `saa yhteyden omissa asetuksissa määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysytään Rasekon web-palvelimen tietoja:

```
C:\Users\uysalhasanbasri>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> www.raseko.fi
Server:  DC1.starasoft.intra
Address:  10.66.0.2

Non-authoritative answer:
Name:    fi-rantala.seravo.com
Addresses:  2a01:4f9:3a:14d9::2
          2a01:4f9:4b:2349::2
          135.181.132.118
          135.181.140.230
Aliases:  www.raseko.fi
```
Vastaus saatiin oman nimipalvelimen välimuistista (non-authoritative answer). Vastauksesta selviää, että palvelimen todellinen nimi on `fi-rantala.seravo.com` ja että sillä on 2 IPv6-osoittetta ja 2 IPv4 osoitetta.

## Reititysongelmien selvittäminen
Jos nimenselvityksessä ei ole ongelmia, lähdetään selvittämään, miksi yhteyttä ei voi muodostaa. Yleensä aloitetaan selvittämällä, kuinka pitkälle reititys toimii: onko vika omassa verkossa vai operaattorin verkossa tai kenties syvemmällä internetissä. Selvitys tehdään `tracert`-komennolla:

```
C:\Users\uysalhasanbasri>tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.140.230]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.231.1
  2    <1 ms    <1 ms    <1 ms  192.168.66.1
  3     2 ms     1 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     2 ms     2 ms     1 ms  rai1-sr21.net.dnaip.fi [62.78.100.209]
  5     4 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6    10 ms     5 ms     4 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
  7     5 ms     4 ms     4 ms  core31.hel1.hetzner.com [213.239.224.38]
  8     5 ms     5 ms     5 ms  hel1-dc3-ex9k1.hetzner.com [213.239.224.126]
```
Taulukosta nähdää, että liikenne menee omalta reitittimeltä eli oltuyhdyskäytävältä (`192.168.231.1`) toiselle intranet-osoitteella varustetulle reitittimelle `192.168.66.1` ja sieltä operaattorin (DNA) reitittimelle. Reitittimet, joiden nimessä on `ficix.fi` ovat eri operaattoreiden verkkoja yhdistäviä reittimiä FICIX on lyhenne sanoista **Finish Comercial Interet eXchange**

Jos reitinselvity katkeaa heti alkuunsa, vika on lähimmässä reitittimessä tai koneen IP-asetuksissa. Omat asetukset tarkistetaan `ipconfig`-komennolla. Jos reitittimen IP-osoite (default getway) on oikein, selvitetään onko se käynnissä ja verkossa. sen voi tehdä esim. PING-komennolla. Jos kaapeli on irti tai reititin ei ole päällä sen MAC-osoitetta ei löydy silloin ARP-välimuistista. Asian voi tarkistaa `arp -a`- komennolla. Se antaa esim. seuraavan taulukon:

```
Interface: 192.168.231.108 --- 0x10
  Internet Address      Physical Address      Type
  192.168.231.1         c8-cb-b8-de-6b-00     dynamic
  192.168.231.100       9c-7b-ef-43-c9-13     dynamic
  192.168.231.102       84-a9-3e-8c-24-89     dynamic
  192.168.231.103       84-a9-3e-8c-24-c1     dynamic
  192.168.231.104       84-a9-3e-8c-24-92     dynamic
```

Taulukosta nähdään, että `192.168.231.1` on ilmoittanut MAC-osoitteekseen `c8-cb-b8-de-6b-00`, joten kaapeli on kiinni ja laitteen virrat ovat päällä.

Virhe voi olla koneen reititystaulussa. Sen sisältö selvitetään seuraavaksi `route print`-komennolla, joka antaa seuraavan vastauksen:

```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.231.1  192.168.231.108     25
```
Reititystaulun ensimmäinen rivi kertoo, että kaikkien listaamattomien verkkojen liikenne ohjataan reitittimen `192.168.231.1` kautta ja että verkkokorttilla `192.168.231.108` on siihen suhteellisen nopea yhteys (Metric 25). 

> ⚠️ Tämä ns. kustannus (Metric) vaihtelee eri käyttöjärjestelmissä. Nykyisessä Windows:n reititystaulussa suuremmat numerot tarkoittavat parempaa nopeutta. Monissa muissa järjestelmissä pieni numero merkitsee nopeampaa yhteyttä ja 255 tarkoittaa saavuttamatonta verkkoa eli katkennutta yhteyttä. Uusimmissa Windows-versioissa kustannukset kuvaavat verkon nopeutta. 

Seuraavaksi selvitetään, onko palomuurissa  virhellinen sääntö joka estää yhteyden muodostamisen.


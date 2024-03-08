# VMWare-verkko

VMWaren NAT-verkossa on valmiina TCP/IP verkon ydinpalvelut. Koulun koneissa verkko on Seuraavanlainen:
![VMWareNATVerkko drawio](https://github.com/uysalhasanb/Kyberturva/assets/122529625/0fcc2374-d9f7-4e4b-8143-d0905acc6080)


## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IQ-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **[wwww.raseko.fi](wwww.raseko.fi)**, selain ottaa yhteyden tietokoneen asetuksisa määriteltyyn DNS-palvelimeen ja kysyy siltä mikä IP osoite wwww.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelyty DNS-palvelin ei tiedä vastausta, se välittää kysymyss en eteen pain seuravalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWarenDns-palvelin. Se välittää kysymyksen edelleen luokan DNS-PALVELİMİLLE.Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operattorin DNS-palvelimelle. 

Kun rakennetaan Windows-toimialue(domain), ensin asennetaan hakemistopalvelin (Acive Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa '192.168.196.10'. jotta AD;n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **formarder**-palvelimiksi luokan DNS-palvelimet '10.66.0.2' ja '10.66.0.3'. Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen 102.68.196.2, koska siitä on forward-määritys luokan palvelimiin.
# IP-verkon ydinpalvelut

TCP/IP-verkko toimiin seuraavien ns. ydinpalveluiden varassa:

| Palvelu | Käyttötarkoitus |
|---|---|
Reititys (routing) | Mahdollistaa liikenteen verkkojen välillä -> Internet-liikenne
Domain Name Service (DNS) | Vaihtaa tietokoneen nimen sitä vastaavaan IP-osoitteeseen
Windows Internet Name Service (WINS) | Windows-verkoissa vaihtaa koneen nimen vastaavaan IP-osoitteeseen (poistumassa käytöstä)
Dynamic Host Configuration Protocol (DHCP) | Antaa koneelle automaattisesti sen tarvitsemat IP-asetukset


![TCPIP-ydinpalvelut drawio](https://github.com/TiViOpetus/TCPIP-palvelut/assets/24242044/89da6e2b-fbe6-49f9-a909-842a973cc9bc)

VMWare:n NAT-verkossa (Network Address Translation) on valmiina verkon ydinpalvelut. Koulun koneissa NAT-verkko on aina 192.168.196.0/24. Jos käytät VMWarea kotona, ohjelma arpoo verkon osoitteen. Sen voi muuttaa samaksi kuin koulussa VMWare Network Editor -ohjelman avulla.

## Nimipalvelut
Käyttäjän näkökulmasta tärkein ydinpalvelu on DNS-nimipalvelu. Käyttäjä tietää tai saa hakukoneelta haluamansa palvelimen nimen. Yhteyden aikaansaamiseksi se pitää muuttaa IP-osoitteeksi. Käyttäjän työaseman asetuksissa pitää olla ns. ensisijaisen DNS-palvelimen IP-osoite. Yritysverkossa se on AD-palvelimeen integroidun DNS-palvelimen osoite. Kotiverkossa taas käytetään operaattorin DNS-palvelimen IP-osoitetta.

DNS-on hajautettu tietokanta, joka koostuu tasoista. Host-nimi `www.raseko.fi.` kertoo, että koneen nimi on `www`, jonka omistaa organisaatio `raseko`, joka sijaitsee suomalaisessa verkossa `fi`. Lisäksi täydelliseen DNS-nimeen (Fully Qualified Domain Name, FQDN) kuuluu juuren tunniste `.`. Sitä käyetään DNS-palvelimen asetuksissa, mutta tavallisessa selainkäytössä sitä ei kirjoiteta osoitteen perään.

![DNS-hierarkia](https://github.com/TiViOpetus/TCPIP-palvelut/assets/24242044/b62575bb-82e7-446e-94b6-82c9400b9a81)

Työasema kysyy aina ensin nimeä vastaavaa IP-osoitetta omalta DNS-palvelimelta. Kuvassa Rasekon DNS. Kyselyyn voidaan vastata kolmella eri tavalla:

1. Iteratiivinen kysely: Jos kysytään organisaatioon kuulumatonta konetta, käsketään työasemaa kysymään juuritason nimipalvelimilta, joiden IP-osoitteet lähetetään kysyvälle työasemalle (ei nykyisin).

2. Rekursiivinen kysely: Oma DNS-palvelin kysyy juuresta ja jatkaa kyselyä kunnes vastaus saadaan ja kertoo sen työasemalle (ei nykyisin)

3. Forwarders-kysely: Oma DNS-palvelin kysyy tietoa hierarkissa seuraavan tason palvelimelta, joka on käytännössä oman Internet-operaattorin DNS. Kun vastaus on saatu, annetaan se työasemalle ja tallennetaan se samalla oman DNS-palvelimen välimuistiin muiden työasemien kyselyjen varalta. 

![DNSForward](https://github.com/TiViOpetus/TCPIP-palvelut/assets/24242044/49f70630-53fa-4a93-a129-7c8582b603ec)

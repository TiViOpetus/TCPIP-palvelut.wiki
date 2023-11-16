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

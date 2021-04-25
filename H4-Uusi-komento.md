Neljännen tehtävän tavoitteena on yhdistää shell script -toiminnallisuus sekä Salt-infra. Kaikki tehtävät perustuvat Tero Karvisen [Palvelinten hallinta -luentosarjaan](https://terokarvinen.com/2021/configuration-management-systems-palvelinten-hallinta-ict4tn022-spring-2021/#h4-uusi-komento).

### **a) Hei maailma!**

Tehdään ensin shell script helloworldille, tallenetaan se _/usr/local/bin_ -kansioon ja testataan se paikallisesti.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-45.png?w=887)

Tiedostolle kannattaa myös muistaa antaa suoritusoikeudet käyttäjälle, ja testata scriptin toimivuus.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-46.png?w=590)

Tehdään uusi kansio shell scriptille _greetz_ srv/salt/ -kansioon, ja siirretään alkuperäinen _greetz_-tiedosto uuteen kansioon tehtyyn bin-alikansioon.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-48.png?w=1024)

Itse init.sls -tiedosto, joka kopioi greetz shell scriptin minionin /usr/local/bin -hakemistoon näyttää tältä. SLS:ssä annetaan myös suoritusoikeuden käyttäjälle.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-49.png?w=1024)

Salt Staten ajo onnistui...

![](https://rikuhypponen.files.wordpress.com/2021/04/image-50.png?w=982)

Ja näyttäisi siltä, että tehty shell script -komento toimii minionilla.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-51.png?w=912)

### **b) Useita käskyjä sisältävä shell script**

Tedään ensin sh-tiedosto _summer_, joka kertoo ensin kuluvan päivän, kuinka monta päivää on jäljellä kesään (virallisesti 21/6) ja mikä sää Helsingissä on tällä hetkellä. Laskuriin sovelsin [tästä StackOverflown artikkelista](https://stackoverflow.com/questions/6282059/how-do-you-print-the-days-until-a-deadline-from-the-command-line) otettua komentoa sekä tämän [tämän artikkelin](https://ostechnix.com/check-weather-details-command-line-linux/) sää-komento-ohjeistusta. 

Scriptin toiminnallisuus kannattaa myös testata paikallisesti.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-52.png?w=1024)

Tehdään shell script tiedoston ajava _init.sls_ Salt-tiedosto kansioon.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-53.png?w=925)

Ajetaan `sudo salt '*' state.apply` minioneille.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-54.png?w=937)

Näyttäisi siltä, että Curlia ei ole asennettu minioneille, joten muutetaan sls-tiedostoa hieman.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-55.png?w=707)

Lisätään `pkg.installed` -tiedolla Curlin asennus minioneille.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-56.png?w=940)

Curl on nyt asennettu.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-57.png?w=937)

Shell script _summer_ näyttää toimivan oikein minioni1:llä.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-58.png?w=1024)

### **C) Python Shell Script**

Käytin tässä tehtävässä joskus aikaisemmin tekemääni Python-noppasovellusta. Kutsuttakoon tätä sovellusta tehtävää varten nimellä No Dice.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-59.png?w=987)

Sovellus toimii alla olevan mukaisesti.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-60.png?w=817)

Lisätään vielä koodiin `#!/usr/bin/python3` -tietue shell scriptin suoritusta varten.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-61.png?w=841)

Ajetaan nodice:n _init.sls_ tiedosto minioneille (näyttää samalta kuin edellisen tehtävän _init_ eri tiedostopolulla, joten en lisännyt siitä erikseen kuvaa).

![](https://rikuhypponen.files.wordpress.com/2021/04/image-62.png?w=911)

Python-sovellus No Dice toimii minionilla oikein.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-63.png?w=845)

### **d) Lazy Scripting**

Viedään ensin halutut tiedostot uuteen _bash4days_-kansion bin-kansioon. Tein kansioon myös uuden, aiemmin lisäämättömän _testibash _-shell scripti, joka tulostaa viestin _bash4days_:in toiminnalisuuden testaukseen.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-65.png?w=695)

Tämän jälkeen luodaan kokonaisen Shell Script -kansion siirtävä sls-tiedosto bash4days-kansioon.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-66.png?w=671)

Siirretään tiedostot `sudo salt '*' state.apply bash4days` -komennolla.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-67.png?w=1024)

Uusi testbash -tiedosto on lisätty, ja shell scriptit toimivat minionilla.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-70.png?w=783)

### **e) Aikaisempia projekteja**

Ensimmäisen tarkastellaan [Joni Hakalan kurssiprojektia](https://jonihakala208450670.wordpress.com/2019/04/28/kurssityo/). Projektin tarkoituksena on asentaa Salt:in kautta ohjelmia, sovelluksia ja käyttäjäasetuksia eri palvelimille ja raudoille. Kiinnostavan projektista tekee Hakalan tavoite käyttää Saltia eri käyttöjärjestelmiä käyttäville loppukäyttäjille, ja ajattelin itsekin kokeille samantyyppistä ratkaisua omassa loppuprojektissani. 

Toisena raporttina oli [Niina Villmanin Docker-konfigurointi](https://github.com/niinavi/salt/blob/master/documents/report.md). Niinan tavoitteena oli asentaa Saltin kautta minioneille Docker-konfiguraatio sekä Dockerin toiminallisuuteen kuuluvia 'kontteja' eli sovellus- tai tiedostokokonaisuuksia.

Kolmentena projektina tarkastelussa [Irene Kunnarin Salt-projekti](https://irenekunnari.wordpress.com/salt-mini-project/).
Projektin tarkoituksena oli myös testata master/minion -arkkitehtuurin asentamista eri käyttöjärjestelmille, hänellä käytössä näytti olevan eri Linuxin distroja, MacOS Mojave sekä Windowsin eri versioita.

### **f) Aikaisemman projektin testaus**

Kokeilin aikaisemmin mainittua Villmanin Docker-asennusta. Poistin kuitenkin projektista Apache2 -asennusosat, sillä en halua tässä kohtaa sekoittaa minioneilleni nyt asettamiani Apache-asetuksia.

Init-tiedosto näytti jotakuinkin tältä. Pip-asennuksen vuoksi asennan nyt tilan vain toiselle minioneistani (minioni2). Projektiin kuului myös top.sls -tiedosto, jolla koko projekti ajetaan.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-71.png?w=1024)

Näyttäisi siltä, että state.apply:n ajo onnistui. 

![](https://rikuhypponen.files.wordpress.com/2021/04/image-72.png?w=636)

Tietyt Dockerin osat näyttäväyt siltä, että ne eivät enää ole saatavilla ja/tai ne on konfiguroitu eri tavalla kuin miten ne tulisi nykyään ajaa Dockerin asennusta varten (tarkasteluni mukaan tämä _pkg-installed_ -state ei ole sidoksissa muihin projektin toiminallisuuksiin).

![](https://rikuhypponen.files.wordpress.com/2021/04/image-73.png?w=982)









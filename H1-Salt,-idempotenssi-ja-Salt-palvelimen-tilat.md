## **Saltin asentaminen**

Käytin Saltin asentamiseen virtuaalikoneelleni ohjeistuksena Tero Karvisen artikkelia _Salt Quickstart_ (2018).

Asensin Saltin `sudo apt-get -y install salt-minion` komennolla. Asennuksen jälkeen käynnistin _salt-master.service_:n sekä määritin masterin verkko-osoitteen erikseen Salt-master -dokumenttiin Karvisen ohjeen mukaisesti.

![](https://rikuhypponen.files.wordpress.com/2021/04/image.png?w=1024)


Kokeilin vielä parin toiminallisuuden alla määritellyillä toiminnoilla.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-1.png)


Avasin vielä tulimuurin portit 4505 ja 4506, vaikkakin localhostilla testattaessa näistä ei ole juurikaan masterin toiminnallisuuteen vaikutuksia.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-3.png?w=1024)


##  **Saltin idempotenssi-toiminto**

Loin ensin testiä varten tarkoitetun moikka.txt – tekstitiedoston.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-2.png?w=1024)
Moikka.txt

Tämän jälkeen loin tiedostolle sls-tiedoston polun, josta master hakee tarvittavat ohjeistukset.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-4.png?w=1024)

Itse sls-tiedosto, jolla moikka.txt -tiedosto luodaan näyttää tältä.Hello.sls alustaa mainitulle testille polun, sekä ilmoittaa mitä kohteena olevalle txt-tiedostolle tehdään Salt-käskyllä.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-5.png?w=1024)

Saltin state.apply -toiminto tarkistaa alilaitteen idempotenssin. Komennon tarkoituksena on saattaa mainittu laite käskyn ja sitä määrittelevän sls-tiedoston mukaiseen optimaalitilaan.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-6.png)

Yllä olevan mukaisesti master luo minionille uuden moikka.txt -tiedoston /tmp/ -polkuun, ja ilmoittaa idempotenssin saavutetuksi (succeeded: 1 (changed=1)). Mikäli state.apply -komento ajetaan toiseen kertaan, raportti näyttää tältä.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-7.png)

Koska tiedosto on jo tartittavassa polussa, testi on onnistunut eikä muutoksia minioniin tarvita (File /tmp/moikka.txt is in the correct state). Jos kohteena olevaa moikka.txt tiedoston sisältöä vielä muutettaisiin, ja ajettaisiin uudelleen state.apply -komento, saadaan oheinen raportti.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-8.png)

Komento muokkaa tiedostoa, ja näyttää vielä erikseen Changes-rivillä muutosten tilan. Annetusta tiedosta käy ilmi mitä on poistettu ja mitä lisätty/muutettu minioniin ja/tai kohdetiedostoon.



## **grains.items / Koneen yksityiskohtaiset tiedot Saltilla**

Alla kuvankaappaus osasta Saltin `sudo salt '*' grains.items` -komennolla kerätystä tiedosta koneestani.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-9.png?w=1024)

## **Erilaisia Salt-tiloja / salt.states user**

Käytin käyttäjätietojen muokkaamisen Saltilla Saltstackin _Salt.states.user_ -artikkelia (2021).

Luodaan ensin sls-tiedosto käyttäjälle, joka halutaan lisätä. Tiedostolla on hyvä olla myös yksinkertaisempi testuser vertailukohteeksi.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-10.png?w=1024)


Käyttäjän lisääminen sls-tiedostolla onnistui!

![](https://rikuhypponen.files.wordpress.com/2021/04/image-11.png)


Lisätyt käyttäjät _belz_ ja _testuser_ löytyvät myös home-kansiosta omina käyttäjinään, sillä sls-tiedosto luo käyttäjille myös omat käyttäjäkansiot.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-12.png)


Sls-tiedostoa muuttamalla käyttäjät voidaan myös poistaa / asettaa absent-tilaan.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-13.png?w=1024)


Tällä sls-tiedoston muutoksella ja `sudo salt '*' state.apply` [sls_tiedoston_nimi] -komennolla Salt poistaa mainitut käyttäjät järjestelmästä.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-14.png)


Näyttäisi siltä, että Salt kuitenkin jättää käyttäjille luodut kansiot paikoilleen käyttäjien poistosta huolimatta.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-15.png)


**Lähteet:**

http://terokarvinen.com/2018/salt-quickstart-salt-stack-master-and-slave-on-ubuntu-linux/index.html

https://docs.saltproject.io/en/latest/ref/states/all/salt.states.user.html
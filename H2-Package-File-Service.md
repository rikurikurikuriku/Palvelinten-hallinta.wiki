## *Apachen asentaminen kahdelle minion-palvelimelle*

Asennetaan Apache-arkkitehtuuri kahdelle Digital Oceanin Minion -palvelimelleni.
Käytän apuna Tero Karvisen artikkelia [*Apache User Homepages Automatically*](https://terokarvinen.com/2018/apache-user-homepages-automatically-salt-package-file-service-example/).

Luodaan ensin prosessin aloittava *init.sls* -tiedosto masterille.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-20.png?w=1024)

Seuraavaksi luodaan Apache:n oletussivu, johon init.sls -tiedosto tietoliikenteen konfiguroi.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-21.png?w=1024)

Tämän jälkeen ajetaan idempotentti-tilan tarkistava ja ajava SLS-tiedosto *init* `state.apply` -komennolla Saltilla (`sudo salt '*' state.apply apache`).

Näyttäisi siltä, että ainakin idempotentti-tila halutuille minioneille saavutettiin. 

![](https://rikuhypponen.files.wordpress.com/2021/04/image-22.png?w=1024)

Loin minioneille vielä testikäyttäjän 'riku' user.present -tiedostolla (kts. edellinen [H1-artikkeli](https://github.com/rikurikurikuriku/Palvelinten-hallinta/wiki/H1-Salt,-idempotenssi-ja-Salt-palvelimen-tilat)). 

![](https://rikuhypponen.files.wordpress.com/2021/04/image-23.png?w=752)

Apachen asentaminen ohjeen mukaisesti minionien IP:lle onnistui!

![](https://rikuhypponen.files.wordpress.com/2021/04/image-24.png?w=1024)

Ongelmani on vielä, että käytän tässä tehtävässä minioneita root-oikeuksilla, mutta tuleviin tehtäviin luon minioneille myös tarvittavat käyttäjäryhmät.

Myös käyttäjien kotisivut näyttävät toimivan oikein _state.apply_:n kautta.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-31.png?w=1024)

## *Uuden sovelluksen asentaminen käsin ja Saltin idempotentin kautta*

Asensin ensin terminaalista `sudo apt-get install -y blender` -komennolla Blender-ohjelman.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-25.png?w=1024)

Tämän jälkeen loin uuden SLS-tiedoston *blender.sls*, joka asentaa Blenderin myös kaikille minioneille automaattisesti. Poistan ensin testi-Blenderin masterilta `sudo apt-get purge blender` -komennolla.

Hyvin arkaainen versio blender.sls -tiedostosta näyttää tältä.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-26.png?w=1007)

Näyttäisi kuitenkin siltä, että masterilta minioneille ajetun `sudo salt '*' state.apply blender` -komennon toiminnot onnistuivat.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-27.png?w=897)

Blender asentui oikein kohde-minionin kansioon.

![](blob:https://rikuhypponen.wordpress.com/4d7ffe75-e5c9-443f-9a0d-47b30ba3a95d)

Hain `find |grep blender|less` -komennolla *minioni2*-minionilta löytyvät Blender-asennukset.

 ![](https://rikuhypponen.files.wordpress.com/2021/04/image-29.png?w=1024)

Näyttäisi siltä, että Blender on asentunut minioneille oikein. 

## *Tilan ajaminen paikallisesti*

Käytin tehtävässä tilan ajamiseen tehtävänannosta löytynyttä  `sudo salt-call --local state.apply ... -l debug` -komentoa (käsitelty kurssin toisella luennolla). Ajoin komennolla aiemmin tehdyn Blender-SLS:n. 

Paikallisesti testiympäristössä ajettu *state.apply* ja siihen lisätty debug-tuloste antaa hyödyllistä tietoa esimerkiksi juuri käsitellyn *blender.sls* -tiedoston toiminnasta ja ajosta.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-30.png?w=1024)

## **Saltin sekä uuden ohjelman asentaminen Digital Ocean -palvelimelle**

Käytin master/minion -arkkitehtuurin asentamisessa palvelimelle apuna myös [Digital Oceanin tutoriaalia](https://www.digitalocean.com/community/tutorials/saltstack-infrastructure-installing-the-salt-master), [Saltin omaa dokumentaatiota](https://www.digitalocean.com/community/tutorials/saltstack-infrastructure-installing-the-salt-master) sekä [Karvisen artikkelia](https://terokarvinen.com/2018/salt-quickstart-salt-stack-master-and-slave-on-ubuntu-linux/) aiheesta.

Otin ensin yhteyden halutulle minion palelimelle SSH-n kautta.

![Palvelimeen yhdistäminen](https://rikuhypponen.files.wordpress.com/2021/04/image-16.png?w=1024)

Saltia palvelimella `salt '*' test.version` -komennolla testatessani sain oheisen ilmoituksen, jona perusteella voisi päätellä, ettei Saltia ole konfiguroitu palvelimelle (ainakaan oikein). 

![Salt palvelimella testi](https://rikuhypponen.files.wordpress.com/2021/04/image-17.png?w=1024)

Salt Minioniin yhteydenottoa varten avasin vielä masterin portit 4505 ja 4506 (`sudo ufw allow 4505`). Tarkistin ensin porttien tilanteen `sudo iptables -L` komennolla.

![Iptables](https://rikuhypponen.files.wordpress.com/2021/04/image-18.png?w=1024)



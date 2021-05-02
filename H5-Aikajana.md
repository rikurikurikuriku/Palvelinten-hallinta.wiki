Tehtävänanto tämän viikon tehtävään oli Tero Karvisen [Configuration Management Systems -kurssin](https://terokarvinen.com/2021/configuration-management-systems-palvelinten-hallinta-ict4tn022-spring-2021/#h5-aikajana) tehtävänannosta.

### **a) Kymmenen sovellusta**

Kokeilin ensin SLS-tiedostoon siällytettävien sovellusten asentamista käsin.

![](https://rikuhypponen.files.wordpress.com/2021/05/image.png?w=1024)

Tämän jälkeen tehtiin sovellukset asentava SLS-tiedosto _pkg.installed_ -komennolla.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-3.png?w=997)

Kolme ohjelmista ei asentunut oikein, joten tarkistetaan missä virhe on (luultavasti haettuja paketteja ei tunnisteta tai niiden nimi on muuttunut).

![](https://rikuhypponen.files.wordpress.com/2021/05/image-2.png?w=627)

Ohjelmaa Atom ei löytynyt _apt-get install_ -hakemistoista, joten korvasin sen HTop-ohjelmalla.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-4.png?w=827)

Jostain syystä toiselle minioneista Flask ei asentunut oikein, kun taas toiselle se asentui täysin normaalisti.

### **b) Windows-pakettivarasto ja VS**

Käytin Windows-pakettivaraston asennukseen ohjeistuksena SaltStackin [omaa tutoriaalia WIndows Package Managementista](https://docs.saltproject.io/en/latest/topics/windows/windows-package-manager.html) sekä Karvisen [Control Windows With Salt](http://terokarvinen.com/2018/control-windows-with-salt/)-artikkelia.

Asennetaan ensin Windows-minionille ohjeen mukaisesti masterin Saltia vastaava Salt-minion.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-5.png?w=613)

Tämän jälkeen Windowsin asennussovelluksessa tulee antaa masterin ip-osoite, ja minionin nimi. Annoin Windows-minioini nimeksi luovasti _'windows'_.

Seuraavaksi masterista tehdään ja testataan yhteys uuteen minioniin alla eritellyn mukaisesti.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-6.png?w=797)

Asennettavalle Windows-Salt -repositiolle tulee luoda uusi kansio sekä antaa sille Slatin root-oikeudet ja käyttäjien kirjoitus- ja muokkausoikeudet (Tässä vaiheessa myös Gitin tulee olla asennettuna masterille).

![](https://rikuhypponen.files.wordpress.com/2021/05/image-7.png?w=867)

Seuraavana uusimmat Windows-repot tulee päivittää Gitistä masterille.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-8.png?w=953)

Kokeilin tämän jälkeen asentaa Windows-koneelleni VLC Media Playeria masterin kautta.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-9.png?w=887)

VLC asentui oikein Windows-minionilleni.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-10.png?w=1024)

Asennetaan vielä Visual Studio Code masterin kautta.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-13.png?w=1006)

Myös VSCode näyttää asentuneen Windowsille masterin kautta oikein.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-11.png?w=1024)

![](https://rikuhypponen.files.wordpress.com/2021/05/image-12.png?w=1024)

### **c) Aikajana **

Alla esimerkki aikajanasta `cd /etc/; sudo find -printf '%T+ %p\n'|sort|tail` -komennolla. Lähteenä selvitykseen toimii Debianin manuaali.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-14.png?w=1024)

Komennolle annetaan ensin hakemisto /etc/, ja _cd_ -komennolla siirrytään mainittuun hakemistoon. _Sudo_ viestii käyttäjän syöttävän seuraavan komennon käyttäen sudo-oikeuksia. _Find_-komennolla etsitään mainitusta kohdehakemistosta annettua "%T+ %p\n'" -parametriä. _-printf_ -komento tulostaa annetun parametrin omaavat tiedostoformaatit. _%T_ tulostaa tiedoston viimeisimmän muokkausajankohdan ja_ %p_ tiedoston nimen. _\n_ tekee rivinvaihdon. _|sort|_ järjestää tulosteet ajankohdan mukaisesti.

Muutin hetkellisesti palomuurin asetuksia, ja ajoin uuden aikajanan.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-15.png?w=1024)

Tehty muutos muutti kahta tiedostoa, nämä eritelty tulosteen kahtena alimpana osana.

### **d) Muutokset aikajanaan Saltilla**

Tehdään samantyyppinen portinavaus UFW:n kautta minioneille.

Luodaan ensin 5050on ja 5050off SLS-tiedostot, jotka avaavat ja sulkevat portin kaikille minioneille.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-19.png?w=1024)

Minionilla asetusten muutosten ajo näytti tältä.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-17.png?w=766)

5050on-tilan ajo onnistui, ja portti on avattu.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-20.png?w=1024)

Nyt minionilta asetukset uudestaan ajettaessa nähdään UF:n onnistunut asennus sekä portin avaus.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-21.png?w=994)



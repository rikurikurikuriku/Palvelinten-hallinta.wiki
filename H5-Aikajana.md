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








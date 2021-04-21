Tämä tehtävä tuli tehdä Markdownia käyttäen, ja Githubiin lopputulokset tallentaen, joten here goes! Päätin käyttää kurssilla myös muissa raporteissa GitHubin Markdownia ja Wikiä sen selkeyden vuoksi. 

Lähteenä artikkelissa on käytetty Tero Karvisen [Publish Your Project with GitHub](http://terokarvinen.com/2016/publish-your-project-with-github/index.html) (2016) -artikkelia.

## _Gitin tarkastelua_

![](https://rikuhypponen.files.wordpress.com/2021/04/image-33.png?w=766)

Lähteenä käytin Git:in omaa [Log ](https://git-scm.com/docs/git-log), [Diff ](https://git-scm.com/docs/git-diff) ja [Blame ](https://git-scm.com/docs/git-blame) -artikkelia.

`git log --online` -kommenolla saa tulostettua lyhennetyn, yhden rivin version viimeaikaisita commiteista. Itse `git log` -kommennolla saa tulostettua kuvassa eritellyt yksityiskohtaisemmat tiedot projektin muutoksista. 
Tiedoista käy ilmi commitin julkaisija (käyttäjätunnus ja sähköposti) sekä muutoksen ajankohta, ja näiden alla itse muutokset ja niiden erittelyt.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-34.png?w=825)

`git blame [tiedoston nimi]` -komennolla saat tiedon kaikista koodiin/tiedostoon tehdyistä `git commit`:in kautta tehdyistä muutoksista. Syötteessä eritellään tekijän käyttäjänimi, muutoksen aika sekä committiin lisätty saateteksti.

## _Gitin hard reset_

![](https://rikuhypponen.files.wordpress.com/2021/04/image-35.png?w=1024)

Yllä olevan kuvan mukaisesti oheisesta kansiosta vedettiin ensin `git pull` -komennolla Gitin repository.

Tämän jälkeen poistettiin kansioista ensin tiedosto _DayofYear.java_, ja sen jälkeen _README.md_. Kummatkin palautettiin `git reset --hard`-kommennolla, joka palauttaa Gitin edellisen _git commit_ -komennon mukaiseen tilaan. 

## _Uusi salt-moduli_

Päätin asentaa PostgreSQL:n Saltilla minioneille, ja niiden Testinen -käyttäjälle.

Ensin testasin ohjelman asennusta käsin omalle Master-serverilleni.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-37.png?w=1024)

Tämän jälkeen poistin asennuksen masterilta `sudo apt-get purge` -komennolla.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-38-edited.png)

Loin uuden _psql.sls_ -tiedoston, johon lisäsin käyttäjälle _testinen_ tehdyt käyttäjätiedot sekä tietokannan. Käytin lähteenä pientä sls-pätkää artikkelista [Setting up PostgreSQL groups and users](https://subscription.packtpub.com/book/networking_and_servers/9781784399740/7/ch07lvl1sec73/setting-up-postgresql-groups-and-users) sekä [Saltstackin Salt.states.postgres_database](https://docs.saltproject.io/en/latest/ref/states/all/salt.states.postgres_database.html) -artikkelia.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-40.png?w=1024)

Tämän jälkeen ajoin `sudo salt '*' state.apply psql` -komennon kaikille minioneille (tässä kohtaa olisi voinut myös ajaa komennon ensin paikallisesti, jonka tajusin vasta tätä kirjoittaessani). Olin myös ajanut keskeneräisen pkg.installed -sls-tiedoston aiemmin, joten siksi PostgreSQL on jo asennettu minioneille.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-41.png?w=1024)

Sen jälkeen kirjauduin minionille käyttäjänä _testinen_ ja avasin PostgreSql:n.

![](https://rikuhypponen.files.wordpress.com/2021/04/image-42.png?w=558)

**EDIT 21/04/2021:**

Tunnilla läpikäydyn sls-tiedoston radikaalisti siistitty versio näytti tältä, kiitti palautteesta Tero! 

![](https://rikuhypponen.files.wordpress.com/2021/04/image-43.png?w=977)

Testattiin vielä myös tunnilla sls:n ajoa paikallisesti `sudo salt-call --local state.apply psql -ldebug` -komennolla.

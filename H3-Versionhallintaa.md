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



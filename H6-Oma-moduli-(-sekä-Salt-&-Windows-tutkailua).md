### **Oma moduli**

Tarkoituksenani olisi (mieluiten yhdellä SLS-tiedostolla) luoda OpenVPN:ää käyttäviä uusia minionieja, konfiguroida sen suojaus, ja heittää mainitun käyttäjän kotisivulle (Apache?) vielä veikeä kotisivu-template. Tarkoituksena olisi myös konfiguroida automaattinen ajastettu Salt-tilan ajo ja sivuston päivitys.

### **Windowsin Salt-tarkastelua**

Tutkin enemmän SaltStackin [Windows Repository -dokumenttia](https://docs.saltproject.io/en/latest/topics/windows/windows-package-manager.html#list-installed-packages), ja kävi ilmi, että Saltilla saa tutkailtua esimerkiksi Windows-minionille asennettuja kaikkia paketteja. 

Sovelluspaketteja pääsee tutkimaan komennolla `salt -G 'os:windows' pkg.list_pkgs`.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-22.png?w=1024)

Näyttäisi myös siltä, että mikäli 'os:' -kohdan käyttöjärjestelmän korvaa esimerkiksi 'debian':illa, joka minioneilla on käytössä, on mahdollista Saltin kautta tarkastella myös mille tahansa minionille asennettuja paketteja kokonaisuudessaan.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-23.png?w=1024)

Myös Saltin _pkg.remove_ -komennolla on mahdollista poistaa Windows-minionilta asennettuja sovelluspaketteja.

![](https://rikuhypponen.files.wordpress.com/2021/05/image-24.png?w=1024)

![](https://rikuhypponen.files.wordpress.com/2021/05/image-25.png?w=1024)

Kiinnostava tieto oli myös, että Windowsille on mahdollista ladata nk. Saltin 'stand-alone minion', jonka kautta sovelluspaketteja on mahdollista asentaa, ilman Windowsin omaa asennuskonfigurointia.


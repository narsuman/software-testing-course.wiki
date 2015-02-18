### RTH2 - Vianhallintaprosessi ja vikatietokanta

Ryhmä asentaa Atlassian JIRA -työkalun käyttäen 1kk evaluaatiolisenssiä. 

  * https://www.atlassian.com/software/jira 



Tutustukaa seuraaviin palveluihin (tarvittaessa kokeilkaa)

  * User Voice  
  * Github Issue Mover 
  * Zapier

Tutkikaa näiden pohjalta miten Contriboard-tuotteen github issuet on hallittu.

 


Kuten ehkä huomataan github ei taivu helposti laajemman tuotteen vianhallintaan. Kun tuote koostuu useista erillisistä komponenteista ei vianhallinta prosessin pyörittäminen ole yksinkertaista.

Pyrkikää ratkaisemaan (yksinkertaistamaan) vianhallintaa käyttäen apuna JIRA:a 

Tässä arkkitehtuuri-kuvaus, josta löytyvät tärkeimmät komponentit

https://github.com/N4SJAMK/teamboard-meta/wiki/about-architecture



Vikaraporttien lähteet, jotka on otettava huomioon!

  * Mitä huomaatte ongelmia huomaatte nykyisessä mallissa?
  * Käyttäjäpalaute - User Voice
  * Yhteisön tekemät vikaraportit Github:issa 
  * Tuotekehitystiimin sisäiset vikaraportit

Miettikää ratkaisu ja käykää läpi seuraavat tilanteet:

Kuvitelkaa, että Contriboard kehityksessä on > 15 henkilöä. Eli vianhallinnalle on tarve..

  * Miten voimme yksinkertaistaa vianhallintaa käyttäen JIRA:a ?
  * Jos vikaraportti tulee käyttäjäpalauteen muodossa (User Voice), niin miten vianhallintaa voidaan ohjataan (esim. Kuka päättää mitä korjataa ja kuka korjaa?) Miten tämä tapahtuu) ?
  * Korjaus "taskin" ohjaus oikeaan komponenttiin?
  * Koko tuotteen vikatilanne, miten kasataan raportti?
  * Mikä on vikaantunein komponentti ? 


Huomioitavaa

  * Yksittäisen vikaraportin (issue) ei tarvitse linkittyä kooditasolle asti! Tavoite on siis ymmärtää miten JIRA voisi soveltaa vianhallinnassa. Voitte tietenkin simuloida commit:it linkkeinä todelliseen toteutukseen

![](https://www.lucidchart.com/publicSegments/view/547dc4f0-5f74-4d4e-add8-48dc0a00d3e1/image.png)


## Palautettava tulos:

JIRA instanssi esitellään virtuaalikoneena. JIRAan on luotu Contriboard tuotteelle vianhallinta ratkaisu, joka ottaa huomioon eri lähteet (ks. yläpuolella)
Vikakantaan on syötetty esimerkejä vikaraporteista, joita on siirretty eri komponenttien välillä. Vianhallintaprosessi on dokumentoitu kuvan muotoon!


Palautustilanne: Tarkistetaan tunnilla/ sähköposti

## Arviointi: Hyväksytty / Hylätty
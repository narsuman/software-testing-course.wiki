### RTH2 - Vianhallintaprosessi ja vikatietokanta

Ryhmä asentaa Atlassian JIRA -työkalun käyttäen 1kk evaluaatiolisenssiä. 

  * https://www.atlassian.com/software/jira 



Tutustukaa seuraaviin palveluihin (tarvittaessa kokeilkaa)

  * User Voice  
  * Github Issue Mover 
  * Zapier


![]( https://www.lucidchart.com/publicSegments/view/54e1eca2-5418-4b3e-a447-03930a009737/image.png)
Tutkikaa näiden pohjalta miten Contriboard-tuotteen github issuet on hallittu.

https://www.lucidchart.com/publicSegments/view/547dc4f0-5f74-4d4e-add8-48dc0a00d3e1/image.png


Kuten ehkä huomataan github ei taivu helposti laajemman tuotteen vianhallintaan. Kun tuote koostuu useista erillisistä komponenteista ei vianhallinta prosessin pyörittäminen ole yksinkertaista.

Pyrkikää ratkaisemaan (yksinkertaistamaan) vianhallintaa käyttäen apuna JIRA:a 

Tässä [arkkitehtuuri-kuvaus, josta löytyvät tärkeimmät Contriboard-komponentit](https://github.com/N4SJAMK/teamboard-meta/wiki/about-architecture)

![](https://www.lucidchart.com/publicSegments/view/547dc4f0-5f74-4d4e-add8-48dc0a00d3e1/image.png)




Kuvitelkaa, että Contriboard kehityksessä on > 15 henkilöä. Eli vianhallinnalle on tarve..
Määritelkää tämän seurauksena JIRAn varaan vianhallinta prosessi ottaen huomioon seuraavat asiat:

  * Käyttäjäpalaute
  * Contriboard -yhteisön tekemät vikaraportit 
  * Tuotekehitystiimin sisäiset vikaraportit

Miettikää ratkaisu ja käykää läpi seuraavat tilanteet:

  * Mitä huomaatte ongelmia huomaatte nykyisessä GitHub -mallissa?
  * Miten voimme yksinkertaistaa vianhallintaa käyttäen JIRA:a ?
  * Jos vikaraportti tulee käyttäjäpalauteen muodossa (User Voice), niin miten vianhallintaa voidaan ohjataan (esim. Kuka päättää mitä korjataa ja kuka korjaa?) Miten tämä tapahtuu) ?
  * Korjaus "taskin" ohjaus oikeaan komponenttiin?
  * Koko tuotteen vikatilanne, miten kasataan raportti?
  * Mikä on vikaantunein komponentti ? 

Huomioitavaa

  * Yksittäisen vikaraportin (issue) ei tarvitse linkittyä kooditasolle asti! Tavoite on siis ymmärtää miten JIRA voisi soveltaa vianhallinnassa.

![](https://www.lucidchart.com/publicSegments/view/547dc4f0-5f74-4d4e-add8-48dc0a00d3e1/image.png)


## Palautettava tulos:

JIRA instanssi esitellään virtuaalikoneena. JIRAan on luotu Contriboard tuotteelle vianhallinta ratkaisu, joka ottaa huomioon eri lähteet (ks. yläpuolella)
Vikakantaan on syötetty esimerkejä vikaraporteista, joita on siirretty eri komponenttien välillä. Vianhallintaprosessi on dokumentoitu kuvan muotoon!


Palautustilanne: Tarkistetaan tunnilla/ sähköposti

## Arviointi: Hyväksytty / Hylätty
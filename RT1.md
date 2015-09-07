###  Testausjärjestelmän asentaminen ja käyttöönotto

Ryhmä tutustuu Contriboard -palvelun palaute/vianhallintaprosessiin ja pyrkii kehittämään eteenpäin nykyistä ketjua soveltaen Attlassian JIRA -työkalua. Samalla pysytytetään Testlink -työkalu, joka integroidaan JIRA:an. 

Tarvittavat komponentit:

  * Testlink 1.9.x
  * JIRA 6.x 
  * Ubuntu 14.04 server

Ratkaistava ongelma:

Tutustukaa allaolevaan kuvaukseen Contriboard -palveluun liittyvästä palaute/vianhallintaketjusta (Error management Process flow). Ohjaaja antaa lisätietoja tarvittaessa. Tutustukaa JIRA -työkaluun ja miettikää miten sen avulla voisi kehittää em. prosessia.

Tarkastelukohteet:

  * Mitä palveluita voidaan poistaa ?
  * Miten voidaan hoitaa toisin asiakaspalautteen kerääminen
  * Vikaraportin kohdentaminen oikealle henkilölle
  * Contriboard -palvelun osa-komponenttien vianhallinta 
  * Testitulosten ja vikaraporttien kirjaus (integraatio)

Oletuksia:

  * Jokaisella komponentilla on oma vastuullinen kehittäjänsä. 
  * Asiakasta kiinnostaa milloin vika on korjattu.
  * Kehitysryhmä soveltaa ketterää kehitystä (Kanban) työn organisoinnissa
  * Hyväksyntätestausryhmä (Acceptance Testing) on opiskelija joukko, joita hallitaan Testlink -työvälineen avulla.  


Mitä pitää tehdä?

Ryhmä asentaa Testlink 1.9.x testaushallintatyökalun sovitulle palvelimelle (Ubuntu 14.04)
Samaan palvelimeen asennetaan JIRA. JIRA -työkalun lisenssinä käytetään 1kk evaluaatiolisenssiä. 

  *  https://www.atlassian.com/software/jira 
  * https://www.atlassian.com/pt/software/jira/download?b=j 

Testlink kantaan luodaan kokoelma pseudo-hyväksyntätestitapauksia ( ~50 kpl) käyttäen apuna export/import -toimintoja. 


![]( https://www.lucidchart.com/publicSegments/view/54e1eca2-5418-4b3e-a447-03930a009737/image.png)
Tutkikaa näiden pohjalta miten Contriboard-tuotteen github issuet on hallittu.

![](https://www.lucidchart.com/publicSegments/view/54e46062-6640-4973-a19e-350e0a00d44e/image.png)

Kuten ehkä huomataan github ei taivu helposti laajemman tuotteen vianhallintaan. Kun tuote koostuu useista erillisistä komponenteista ei vianhallinta prosessin pyörittäminen ole yksinkertaista.


Tässä [arkkitehtuuri-kuvaus, josta löytyvät tärkeimmät Contriboard-komponentit](https://github.com/N4SJAMK/teamboard-meta/wiki/about-architecture)

  * JIRA 
  * Bugzilla www.
  * Mantis
  * Trac

## Vaatimukset:

  * Testlink 1.9.x asennettuna
  * Vikakanta (Bugzilla 4.x, Trac 12.x etc Mantis 1.x) asennettuna
  * Testlink “Issue Tracker” -integraatio toiminnassa
  * Käyttäjätunnukset kaikilla ryhmän jäsenillä
  * Testplan ~50 testitapausta, josta suoritettuna 100 %
  * 10 kpl vikaraportteja, jotka näkyvät Testlink -raporteissa (

## Aikataulu:

  * Tarkastetaan Helmikuun aikana  
  * Palautettava tulos:
  * Ryhmä esittelee toimintaympäristön ja pystyy esittelemään kurssilla tehtyjä 
  * harjoituksia ympäristön avulla. Esim. testitapauksia ja suunnitelmia. Jokainen ryhmän jäsen kykenee esittelemään tuloksia.

## Palautustilanne: Tuotos tarkistetaan tunnilla

Arviointi: Hyväksytty / Hylätty




Tutustukaa seuraaviin palveluihin (tarvittaessa kokeilkaa)

  * User Voice  
  * Github Issue Mover 
  * Zapier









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


## Palautettava tulos:

JIRA instanssi esitellään virtuaalikoneena. JIRAan on luotu Contriboard tuotteelle vianhallinta ratkaisu, joka ottaa huomioon eri lähteet (ks. yläpuolella)
Vikakantaan on syötetty esimerkejä vikaraporteista, joita on siirretty eri komponenttien välillä. Vianhallintaprosessi on dokumentoitu kuvan muotoon!


Palautustilanne: Tarkistetaan tunnilla/ sähköposti

## Arviointi: Hyväksytty / Hylätty
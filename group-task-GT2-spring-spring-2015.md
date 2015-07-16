## Ryhmätyötehtävä –  RH5 Continuous Integration Ympäristö


Ryhmä asentaa CI ympäristön käyttäen oletuksena GitHub + Jenkins + JUnit + JAVA kombinaatiota.

  * http://jenkins-ci.org/
  * http://en.wikipedia.org/wiki/XUnit
  * http://junit.org/

Jenkins palvelin pystytetään JAMK:in labranet koneelle (ewok xx)
Jenkins palvelimeen luodaan "jobit" jotka osaavat noutaa koodia Github-repositoriosta aina jobia ajettaessa.

Itse testattavalla koodilla ei ole merkitystä kunhan se on testattavissa, voi olla itse tehty, voi olla jonkun muun projektista forkattu. Jokainen ryhmän jäsen forkkaa kyseisen koodin omaan repositorioonsa, jonne he rakentavat omat yksikkötestisarjansa (5kpl). Teknologia valitaan testattavan koodin mukaan. Jokaisen jäsenen testisarja pyörii omana työnä Jenkinsissä ja testit ajetaan ajastimen avulla. Testit ajetaan ja esitellään katselmoinnin yhteydessä.

## Vaatimukset:

Ryhmä esittelee asennetun ympäristön ja jokainen ryhmän jäsen on valmis esittämään omat testitapauksensa.

Arvosanat ja vaatimukset:

1. Jenkins toiminnassa, opiskelijalla on oma jobi joka lataa ajettaessa muutokset githubista
2. ajastus päälle, jobi ajetaan kerran puolessa tunnissa
3. simppeli ohjelmakikkare (luokka jolla on muutamia metodeja) jota vasten ajetaan ainakin muutama testi
4. 5 testiä joihin on käytetty kunnolla ajatusta, ei pelkästään 1+1=2 vaan jotain hieman monimutkasempaa
5. testisofta on githubista ja hyviä testejä


Palautustilanne: Tarkistetaan tunnilla/ sähköposti

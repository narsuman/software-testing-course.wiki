# Huomioita liittyen HT1 palautuksiin!


-Selkeyttäkää dokumentti!! Turhat roska otsikot pois!
-esim. Testlink-roska pois dokumentin alusta..
-Tee siisti etulehti ja johdatus asiaan 
-Testeissä kannattaa huomioida muitakin asioita, kuin pelkästään perus toiminnallisuus.
-Jos määrittelet toiminnalisen testin, niin kannattaa lisätä siihen rinnalle muutamia hyviä tarkistuskohteita. 
-Tee tarvittaessa erilliset testit, jos näet ne tarpeellisiksi!


###Esim. 

Äkkiseltään helpon kuuloinen testi: 

  * TESTI: Testaa toimiiko palvelu uloskirjatuminen, eli logout?
  * ASKELEET: Step 1 Paina logout  ->   
  * KRITEERI: PASS -> jos homma toimii, Muuten FAIL

Tähän voisi lisätä muutaman lisätarkistuksen.... 

  * Mitä jos käyttäjä on kirjatunut usealla clientillä ja painaa logout yhdessä niistä ?
  * Mitä tapahtuu, jos verkkoyhteys katkeaa (tai muodostetaan uudestaan) ennen log out tilannetta
  * Jos painaa "back" jatkuuko istunto?

Eli miettikää laajemmin mitä testataan!!! ja tehkää tarvittaessa uusia testitapauksia...

Toinen Testiesimerkki:

  * TESTI: "Tarkista löytyvätkö kaupat lähialueelta painamalla etsi lähikauppa hakua"
  * ASKELEET: Paina karttapohjalla "hae lähikauppa"-nappulaa ja katso, että kaupat löytyvät"

Voisi olla aiheellista tehdä tarkistuksia esim. seuraavista asioista?

  * Mitkä kaupat pitäisi ehkä löytää? Mikä on hyväksytty tulos ?
  * Mitä tapahtuu jos GPS / sijaintitieto ei ole käytössä?
  * Mitä tapahtuu jos GPS kytketään vahingossa pois/päälle haun aikana
  * Mitä tapahtuu jos GPS ei saa sijaintitietoa 


# MASTER TEST PLAN JA TESTISUUNNITELMA 

Tein esimerkin, jota mukaellen HT1-palautus pitäsi olla aika kuosissa.

[TÄSSÄ Contriboard-palvelun yleisuunnitelma + testit yhdessä PDF:ssä](https://drive.google.com/folderview?id=0B-hPgXTXfK9EQXNfQ1NhSTRUcTg&usp=sharing)

  * GitHub wiki-muotoinen Master Test Plan löytyy täältä:  https://github.com/N4SJAMK/teamboard-meta/wiki/master-test-plan

  * Testlinkistä voi exportoida testisuunnitelman HTML-muodossa täältä http://stc2015.n4sjamk.org/testlink/lnl.php?apikey=e60c2bff79c49f08d87f617b45708c4c54ab4988d8c32d5eaeb009694c1d86e3&tproject_id=9725&tplan_id=10363&type=test_plan

Projekti voi löytyy [testlinkistä:](http://stc2015.n4sjamk.org/testlink) nimellä "DMT:Demo MPT and Tests"




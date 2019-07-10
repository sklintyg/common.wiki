Följande applikationer testas med Restassured för backend API testning:

* Intysgadmin
* Intygsbeställning (inaktivt projekt)
* Privatläkarportal
* Webcert
* Rehabstöd
* Intygstjänst
* SRS
 
För att starta RestAssured måste en lokal instans av applikationen vara startad. Bas URL för instansen kan ställas in med Java system property `baseUrl`.

```
$ ./gradlew restAssured
```

Testrapport `~/web/build/reports/tests/restAssuredTest/index.html`


Vill man inte köra alla tester finns går det att filtrera

```
# Alla testklasser i ett paket
./gradlew restAssured --tests se.inera.intyg.webcert.web.web.controller.integrationtest.moduleapi.*

# Alla metoder i en testklass
./gradlew restAssured --tests *UtkastModuleApiControllerIT

# Enskild metod i testklass
./gradlew restAssured --tests *UtkastModuleApiControllerIT.testServerSigneraUtkastMedGrp
```
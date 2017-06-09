## Köra RestAssured

För att starta RestAssured måste en lokal instans av applikationen vara startad.

RestAssured startas via

```
# Kör alla RestAssured-tester
./gradlew restAssured
```
Vill man inte köra alla tester finns går det att filtrera

```
# Alla testklasser i ett paket
./gradlew restAssured --tests se.inera.intyg.webcert.web.web.controller.integrationtest.moduleapi.*

# Alla metoder i en testklass
./gradlew restAssured --tests *UtkastModuleApiControllerIT

# Enskild metod i testklass
./gradlew restAssured --tests *UtkastModuleApiControllerIT.testServerSigneraUtkastMedGrp
```

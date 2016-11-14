# Introduktion
För beskrivning och genomföring av acceptanstesterna används [FitNesse](www.fitnesse.org). Acceptanstester för respektive projekt finns i modulen 'specifications'.

## Edistera och köra acceptanstester i FitNesse Wiki

FitNesse Wiki-servern för acceptanstesterna startas lokalt med

```
./gradlew fitnesseWiki
```

Efter starten är wikin tillgänglig på följande URLer, beroende på projekt:

* MinaIntyg: http://localhost:9124/
* Statistik: http://localhost:9125/
* WebCert: http://localhost:9126/

I detta läge körs acceptanstesterna mot en lokalt installerad miljö, dvs de förutsätter att respektive applikation är startat lokalt och nåbar på localhost:XXXX.

## Köra tester mot annan miljö
I `specifications/build.gradle` listas ett antal properties som kan ges som parametrar till gradle för att ändra vilken miljö som testerna körs mot. Det är så Jenkins testar mot testmiljön.

**Observera:** Då vissa av dessa servrar använder https, och servrarna kräver stark autentisering, kan JCE Unlimited Strength behöva installeras för att köra testerna mot dessa servrar.
* [jce för Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) 
* [jce för Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) 

## Exekvering av acceptanstester

Wiki sajten listar alla acceptanstester. Ett test kan utföras genom att trycka på Test knappen på varje acceptanstest.

## Debugging av acceptanstester
**Observera:** Detta stycke använder Intygstjänstens gamla svit som exempel. Denna testsviten är ersatt med RestAssured.

Genom remote debugging kan man utveckla och felsöka befintliga Fitnesse fixtures:

Öppna ett test (http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg t.ex.)
Exekvera testet med remote debugger genom att lägga till **?responder=test&remote_debug=true**(http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg?responder=test&remote_debug=true t.ex.)
Öppna en ny remote debugging session i din utvecklingsmiljö mot port 8000. OBS: Fitnesse ger dig bara 5 sekunder att koppla till remote debuggern

## Kommandorads-driven exekvering
Hela test-sviten för ett projekt kan exekveras via kommando-raden, t.ex:

```
./gradlew fitnesseTest
```

Test-resultaten hamnar i katalogen specificiations/fitnesse-result.xml.

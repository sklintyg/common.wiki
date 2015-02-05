# Introduktion
För beskrivning och genomföring av acceptanstesterna används [FitNesse](www.fitnesse.org). Acceptanstester för respektive projekt finns i modulen 'specifications'.

## Edistera och köra acceptanstester i FitNesse Wiki

FitNesse Wiki-servern för acceptanstesterna startas lokalt med

    mvn verify -Pwiki

Efter starten är wikin tillgänglig på följande URLer, beroende på projekt:

* Intygstjänsten: http://localhost:9123/
* MinaIntyg: http://localhost:9124/
* Statistik: http://localhost:9125/
* WebCert: http://localhost:9126/

I detta läge körs acceptanstesterna mot en lokalt installerad miljö, dvs de förutsätter att respektive applikation är startat lokalt och nåbar på localhost:XXXX.

## Köra tester mot test-miljön

För att istället köra acceptanstester mot annan miljö, kan applikations-specifika properties definieras om, t.ex. för att ange URL till intygstjänsten:

    mvn verify -P wiki -Dcertificate.baseUrl=http://test.minaintyg.se/inera-certificate/

Maven-profiler är enklaste sättet att aktivera ofta använda alternativa konfigurationer. För att konfigurera testerna att gå mot projektets interna demo-miljö, specificera den ytterligare profilen demo vid start av FitNesse:

    mvn clean verify -P wiki,demo

Följande profiler definieras av samtliga projekt:

* **demo** projektets Demo-miljö
* **nmt** projektets testmiljö hos NMT.
* **ssh-tunnel** förutsätter att lokala SSH-port-tunnlar satts upp mot relevanta servrar (port 18080 för intygstjänsten, och port 28080 för webcert).

**Observera:** Då vissa av dessa servrar använder https, och servrarna kräver stark autentisering, kan JCE Unlimited Strength behöva installeras för att köra testerna mot dessa servrar.
* [jce för Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) 
* [jce för Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) 

## Exekvering av acceptanstester

Wiki sajten listar alla acceptanstester. Ett test kan utföras genom att trycka på Test knappen på varje acceptanstest.

## Debugging av acceptanstester
Genom remote debugging kan man utveckla och felsöka befintliga Fitnesse fixtures:

Öppna ett test (http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg t.ex.)
Exekvera testet med remote debugger genom att lägga till **?responder=test&remote_debug=true**(http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg?responder=test&remote_debug=true t.ex.)
Öppna en ny remote debugging session i din utvecklingsmiljö mot port 8000. OBS: Fitnesse ger dig bara 5 sekunder att koppla till remote debuggern

## Kommandorads-driven exekvering
Hela test-sviten för ett projekt kan exekveras via kommando-raden, t.ex:

    mvn clean verify -P auto

Vilken svit som skall exekveras anges med parametern fitnesse.suite, som är konfigurerad med ett default-värde men kan överridas via kommando-raden, t.ex:

    mvn clean verify -P auto -Dfitnesse.suite=IneraCertificate.TestFall.ForsakringsKassan

Test-resultaten hamnar i katalogen specificiations/target/fitnesse/report.
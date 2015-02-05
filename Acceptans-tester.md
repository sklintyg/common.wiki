# Introduktion
För beskrivning och genomföring av acceptanstesterna används [FitNesse](www.fitnesse.org). Acceptanstester för respektive projekt finns i modulen 'specifications'.

## Edistera och köra acceptanstester i FitNesse Wiki

FitNesse Wiki-servern för acceptanstesterna startas lokalt med

mvn clean verify -Pwiki
Efter starten är wikin tillgänglig på http://localhost:9123/IneraCertificate .

Köra tester mot test-miljön
Default-konfigurationen för acceptanstesterna förutsätter att intygs-tjänsten och intygs-appen körs lokalt. För att istället köra acceptanstester mot annan miljö, kan propertyn certificate.baseUrl definieras om:

mvn clean verify -P wiki -Dcertificate.baseUrl=http://test.minaintyg.se/inera-certificate/
Maven-profiler kan användas för definiera ofta använda alternativa konfigurationer. För att konfigurera testerna att gå mot projektets interna test-miljö, specificera test-server-profilen vid start av Wiki-servern:

mvn clean verify -P wiki,test-server
Exekvering av acceptanstester
Wiki sajten listar alla acceptanstester. Ett test kan utföras genom att trycka på Test knappen på varje acceptanstest.

Debugging av acceptanstester
Genom remote debugging kan man utveckla och felsöka befintliga Fitnesse fixtures:

Öppna ett test (http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg t.ex.)
Exekvera testet med remote debugger genom att lägga till ?responder=test&remote_debug=true (http://localhost:9123/IneraCertificate.IntegrationMedForsakringsKassan.HamtaListaAvIntyg?responder=test&remote_debug=true t.ex.)
Öppna en ny remote debugging session i din utvecklingsmiljö mot port 8000. OBS: Fitnesse ger dig bara 5 sekunder att koppla till remote debuggern
Kommandorads-driven exekvering
Hela test sviten kan exekveras via kommando-raden:

mvn clean verify -P auto
Vilken svit som skall exekveras anges med parametern fitnesse.suite, som är konfigurerad med ett default-värde men kan överridas via kommando-raden:

mvn clean verify -P auto -Dfitnesse.suite=IneraCertificate.TestFall.ForsakringsKassan
Test-resultaten hamnar i katalogen specificiations/target/fitnesse/report.
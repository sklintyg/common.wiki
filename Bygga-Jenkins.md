Projektet använder Gitflow som metodik för att bygga sina releaser. Gitflow är en metodik som tydliggör hur man jobbar med brancher på ett strukturerat sätt. Dokumentationen nedan förutsätter att du har koll på vad Git flow är så om du inte har det så läs igenom följande artikel först [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).

Gitflow kräver inte att du har några speciella verktyg installerade men för att underlätta arbetet bör du installera en git extension som heter git-flow och konfigurera den i dina repositories. Mer information om det verktyget hittar du under [Utvecklingsmiljö](Utvecklingsmiljö). Denna dokumentation förutsätter att du har git-flow installerat och konfigurerat.

## Byggkedja

Projektet använder för närvarande två Jenkins Pipelines för byggkedjan. Dels den gamla på NMT som kompilerar, kontrollerar kod och taggar för att slutligen för applikationer trigga pipelinen på OpenShift som integrationstestar, bygger och publicerar färdiga Docker images.

### Klassisk Jenkins (NMT)
Läser in Jenkinsfile från våra repositories och på så sätt har vi all konfiguration i git. Det som finns kvar som konfiguration på Jenkins är hur jobben triggas, parametrar och blockerande jobb. Alla lyckade jobb är en potentiell release så skillnaden mellan ett develop- och release-bygge är helt enkelt endast vilken branch som det byggs från.

### OpenShift Jenkins (Basefarm)
Använder gemensamma OpenShift mallar för att bygga, integrationstesta och skapa Docker images som för releasebyggen laddas upp till BF Nexus server. Se vidare i projektet [tools](https://github.com/sklintyg/tools/tree/develop/devops/openshift) 

## Byggstrategi
Byggen på Klassisk Jenkins använder Gradle-wrapper och kör med flaggan `-PcodeQuality` för att checkstyle ska köras och säkerställa att projektets code style respekteras. Det rekommenderas att utvecklarna exekverar en kompilering med denna flagga lokalt innan incheckning för att undvika kompletterande commits som rättar checkstyle-fel. Utöver checkstyle så körs även sonarqube och publicerar resultatet på byggserverns sonarqube-server.

## Resurser

1. Byggserver NMT - https://build-inera.nordicmedtest.se/jenkins
2. Nexusserver NMT - https://build-inera.nordicmedtest.se/nexus
3. Byggprojekt BF - https://portal-test1.ind-ocp.sth.basefarm.net/ (projekt dintyg)
4. Dockerserver BF - docker.drift.inera.se/intyg


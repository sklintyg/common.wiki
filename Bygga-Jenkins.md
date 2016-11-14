Projektet använder Git flow som metodik för att bygga sina releaser. Git flow är en metodik som tydliggör hur man jobbar med brancher på ett strukturerat sätt. Dokumentationen nedan förutsätter att du har koll på vad Git flow är så om du inte har det så läs igenom följande artikel först [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).

Git flow kräver inte att du har några speciella verktyg installerade men för att underlätta arbetet bör du installera en git extension som heter git-flow och konfigurera den i dina repositories. Mer information om det verktyget hittar du under [Utvecklingsmiljö](Utvecklingsmiljö). Denna dokumentation förutsätter att du har git-flow installerat och konfigurerat.

## Byggkedja

Projektet använder Jenkins Pipeline plugin för att sätta upp byggkedjan. Detta plugin läser in Jenkinsfile från våra repositories och på så sätt har vi all konfiguration i git. Det som finns kvar som konfiguration på Jenkins är hur jobben triggas, parametrar och blockerande jobb. Alla lyckade jobb är en potentiell release så skillnaden mellan ett develop- och release-bygge är helt enkelt endast vilken branch som det byggs från.

För att vara säkra på kvaliteten på våra potentiella releaser så körs alla projektets integrationstester vid varje bygge och alla integrationstester måste gå grönt för att vi ska publicera artefakten och godkänna bygget. RestAssured körs för Intygstjänsten och Webcert, FitNesse körs för Webcert och Mina intyg, och Protractor körs för Webcert och Mina intyg.

Byggkedjan ser ut som följande

```
common -> intygstyper -> Intygstjänsten --> deploy av Intygstjänsten på Mina intyg -> Mina intyg
                                        \-> deploy av Intygstjänsten på Webcert    -> Webcert
Privatläkarportalen

```

Varje bygge tar en strängparameter `GIT_BRANCH` som specificerar vilken branch som ska byggas från. `develop` är förvalt som standard och är den som anävnds när jobben startas från incheckning i Github. För att starta ett bygge från en annan branch än `develop` så krävs det att man startar det manuellt från Jenkins GUI.

## Byggstrategi

Byggen på Jenkins använder Gralde-wrappern och kör med flaggan `-PcodeQuality` för att checkstyle ska köras och säkerställa att projektets code style respekteras. Det rekommenderas att utvecklarna exekverar en kompilering med denna flagga lokalt innan incheckning för att undvika kompletterande commits som rättar checkstyle-fel. Utöver checkstyle så körs även sonarqube och publicerar resultatet på byggserverns sonarqube-server.


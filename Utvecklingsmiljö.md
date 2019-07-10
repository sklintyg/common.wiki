Denna sida innehåller grundläggande instruktioner för hur man konfigurerar sin utvecklingsmiljö för att arbeta med alla projekt. Utöver detta finns det specifika instruktioner för att konfigurera [IntelliJ IDEA](IntelliJ+IDEA).

## Verktyg
Det krävs att följande verkyg är installerade för att kunna arbeta med projekten.

* Git – <http://www.git-scm.com/downloads>
* OpenJDK 8 och 11 – <https://openjdk.java.net>

Sedan tidigare används även Oracle Java SE 8.

Den vanligast använda IDEn är IntelliJ - <https://www.jetbrains.com/idea>.

### Versionshantering
Projekten använder [Gitflow](http://nvie.com/posts/a-successful-git-branching-model) som sin versionshanteringsstrategi.

För att undvika "merge bubbles" och för att få en linjär git history används med fördel `git pull --rebase`. Detta kan självklart konfigureras så man slipper skriva `--rebase` hela tiden. Kör `git config --global branch.autosetuprebase always`. Man kan även hoppa över `--global` och lägga konfigurationen per Git repository om det passar bättre. Om du redan har ett eller flera repositories utcheckade måste alla branches (och master) i dessa manuellt sättas att använda `--rebase`. Kör `git config branch.<branch-name>.rebase true` för varje master och branch.

Se även <http://stevenharman.net/git-pull-with-automatic-rebase> för mer info.

Develop och releasebrancher kräver pull requests. Se även:

* https://inera.atlassian.net/wiki/spaces/IT/pages/9826707/Pull+Requests
* https://inera.atlassian.net/wiki/spaces/IT/pages/9826390/Uttag+av+release-brancher+steg-f+r-steg

### Commit-meddelanden

Projektet har enats om ett gemensamt mönster för att få enhetliga commit-meddelanden. Framförallt möjliggör detta en tydlig koppling melllan implementerade JIRA-ärenden och git-commiter. För att alla ska komma ihåg att skriva commit-meddelanden i enlighet med detta mönster finns en kontroll i alla develop-byggen (d.v.s. continuous integration-byggena) som fallerar bygget om commit-meddelandet inte är korrekt.

Mönstret som ska följas är `"JIRA-ÄRENDE: Vad jag gjort (och varför)"`, t.ex `"WEBCERT-123: Bättre transaktionssemantik"` eller `"INTYG-321: tagit bort oanvänd klass"`. Om commiten in berör något särskilt JIRA-ärende kan man använda något av prefixen `"DEVENV:"`, `"BUILDENV:"` eller `"TESTENV:"`.

Det finns commit-hooks som verifierar att man följer rätt mönster.

### Encoding (Java)
Alla textfiler ska sparas som UTF-8 och miljöer skall köra med UTF-8 vilket inte är Windows standard för teckenkodning. Man kan instruera Java att använda UTF-8 genom att sätta följande miljövariabel:

`JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF-8`

## Anvisningar för applikationer

Använd git clone för att hämta hem projekt och se sedan anvisningar i `README.md` respektive `~/test/README.md`.

Samtliga applikationer byggs med gradle wrapper:

`$ ./gradlew build`

## Hjälpskripts

I projektet `tools` finns en mapp `buildTools` med användbara skript. Dessa skript förutsätter att man har klonat projekten enligt ovan.

* `branchAll.sh` - Listar vilken branch som är utcheckad
* `buildAll.sh` - Bygger hela byggkedjan med `clean`.
* `buildAllSkipTestsNoClean.sh` - Bygger hela byggkedjan utan test, `clean` och checkstyle.
* `buildAllWithTestsNoClean.sh` - Bygger hela byggkedjan med test men utan `clean` och checkstyle.
* `checkStatusAll.sh` - Kör `git status` på alla projekt.
* `pullRebaseAll.sh` - Kör `pull --rebase origin` på alla projekt för att säkerställa man har det senaste.
* `switchBranchAll.sh` - Byter alla projekt till specificerad branch.

## Kvalitetsverktyg

### Checkstyle
Konfiguration för Checkstyle finns incheckad under `gradle-intyg-plugin/src/main/resources/checkstyle/checkstyle.xml`. Checkstyle körs som en del av Jenkins-byggena.

### License
Byggfilerna är uppsatta så att det alltid körs `licenseMain` och `licenseTest` som kollar att alla Java-filer har rätt licens header. Som utvecklare kan man köra `./gradlew licenseFormat` för att uppdatera och lägga till licens header. Licensfilen finns incheckad under `common/build-tools/src/main/resources/license`.


### JSHint
I de flesta av webb-projekten kan man använda JSHint för att verifera JavaScript-kod. Konfiguration för JSHint finns incheckad under `common/build-tools/src/main/resources/jshint`. JSHint körs tyvärr inte som en del av bygget eftersom vi inte har hittat något sätt att få med rapporten i Jenkins utan istället får man köra det själv i de projekt som har det konfigurerat. JSHint körs enklast genom Grunt som laddas ner när man kör Gradle bygget.

T.ex. i `webcert/web`
```
$ grunt lint
```

### Grunt reverse proxy

Mer om Grunt: http://gruntjs.com/getting-started

Kör nedanstående kommando från katalogen `~/web`   

```
$ grunt serve
````

## Kodformatering
För Java och JavaScript gäller i stora drag samma som Suns / Oracles.

* UTF-8 används i källkodsfiler
* `{` på samma rad.
* Inga `if` eller `else` utan `{ }`
* Whitespace efter `if` / `for` etc.
* Avsluta filen med en nyrad.
* Inga trailing whitespaces.
* Nyrad är LF (`\n`).
* Indentering med 4 spaces.

För HTML, JSP och XML gäller:

* Avsluta filen med en nyrad.
* Inga trailing whitespaces.
* Nyrad är LF (`\n`).
* Indentering med spaces (2 st).


## Konfiguration

Konfiguration för OpenShift pipelines och demomiljöer finns i katalogen `~/devops/openshift` med `INSTALL.md`som beskriver hur en driftsmiljö kan konfigureras.

Projektet [refdata](https://github.com/sklintyg/refdata) innehåller externaliserad konfiguration med annan livscykel än applikationens. Se även https://inera.atlassian.net/wiki/spaces/IT/pages/9075075/Hantering+av+refdata

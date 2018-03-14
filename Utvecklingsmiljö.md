Denna sida innehåller grundläggande instruktioner för hur man konfigurerar sin utvecklingsmiljö för att arbeta med alla projekt. Utöver detta finns det specifika instruktioner för att konfigurera [IntelliJ IDEA](IntelliJ+IDEA) och [Eclipse](Eclipse).

## Verktyg
Utöver lämplig IDE (utvecklarna har hittills främst valt IntelliJ IDEA eller Eclipse) krävs att följande verkyg är installerade för att kunna arbeta med projekten.

* Git – <http://www.git-scm.com/downloads>
* Java SE 8 – <http://www.oracle.com/technetwork/java/javase/downloads/index.html>

### Git
Projekten använder [Gitflow](http://nvie.com/posts/a-successful-git-branching-model) som sin versionshanteringsstrategi. Mer information om hur Gitflow används i projektet hittar du [här](Bygga-Jenkins).

För att undvika "merge bubbles" och för att få en linjär git history används med fördel `git pull --rebase`. Detta kan självklart konfigureras så man slipper skriva `--rebase` hela tiden. Kör `git config --global branch.autosetuprebase always`. Man kan även hoppa över `--global` och lägga konfigurationen per Git repository om det passar bättre. Om du redan har ett eller flera repositories utcheckade måste alla branches (och master) i dessa manuellt sättas att använda `--rebase`. Kör `git config branch.<branch-name>.rebase true` för varje master och branch.

Se även <http://stevenharman.net/git-pull-with-automatic-rebase> för mer info.

### Commit-meddelanden

Projektet har enats om ett gemensamt mönster för att få enhetliga commit-meddelanden. Framförallt möjliggör detta en tydlig koppling melllan implementerade JIRA-ärenden och git-commiter. För att alla ska komma ihåg att skriva commit-meddelanden i enlighet med detta mönster finns en kontroll i alla develop-byggen (d.v.s. continuous integration-byggena) som fallerar bygget om commit-meddelandet inte är korrekt.

Mönstret som ska följas är `"JIRA-ÄRENDE: Vad jag gjort (och varför)"`, t.ex `"WEBCERT-123: Bättre transaktionssemantik"` eller `"INTYG-321: tagit bort oanvänd klass"`. Om commiten in berör något särskilt JIRA-ärende kan man använda något av prefixen `"DEVENV:"`, `"BUILDENV:"` eller `"TESTENV:"`.

För att vara säker på att inte behöva revidera en commit efter att den pushats till byggservern, kan man lägga in en commit-hook som kontrollerar commit-meddelandet i sina egna git-repositories. Hook-scriptet ligger i underprojektet tools: `<srcdir>/tools/buildTools/git/commit-msg`. Länka detta script till `.git/hooks` i samtliga git-projekt, så kommer det inte att gå att skriva ett felaktigt commit-meddelande, och därigenom får man en tidigare varning.


### Java
Alla textfiler ska sparas som UTF-8 och miljöer skall köra med UTF-8 vilket inte är Windows standard för teckenkodning. Man kan instruera Java att använda UTF-8 genom att sätta följande miljövariabel:
```
JAVA_TOOL_OPTIONS=-Dfile.encoding="UTF-8"
```

## Hämta och bygg alla projekt
Alla projekt kan hämtas och byggas för sig själva enligt instruktionerna i respektive projekt. Om man kommer att jobba med alla projekt så kan man köra följande kommandon för att hämta hem och bygga samtliga projekt:
```
$ git clone https://github.com/sklintyg/common.git
$ git clone https://github.com/sklintyg/tools.git
$ git clone https://github.com/sklintyg/schemas.git
$ git clone https://github.com/sklintyg/infra.git
$ git clone https://github.com/sklintyg/intygstjanst.git
$ git clone https://github.com/sklintyg/minaintyg.git
$ git clone https://github.com/sklintyg/webcert.git

$ cd tools/buildTools
$ ./buildAll.sh
```

## Starta applikation lokalt

För att starta lokal instans av projektets applikationer används `./gradlew appRun`. `dev` används som standard som Spring-profil och då startas en lokal H2-databas. Notera: gäller inte Mina intyg som inte har en databas.

Vill man istället använda en lokal instans av MySQL får man korrigera konfigurationen av `-Dspring.profiles.active` i `web/build.gradle` till `local`.

## Hjälpscripts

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
$ node_modules/grunt-cli/bin/grunt jshint
```

### CSSLint
I de flesta av webb-projekten kan man använda CSSLint för att verifera CSS-kod. Konfiguration för CSSLint finns incheckad under `common/build-tools/src/main/resources/csslint`. CSSLint körs tyvärr inte som en del av bygget eftersom vi inte har hittat något sätt att få med rapporten i Jenkins utan istället får man köra det själv i de projekt som har det konfigurerat. CSSLint körs enklast genom Grunt som laddas ner när man kör Gradle bygget.

T.ex. i `common/web`
```
$ node_modules/grunt-cli/bin/grunt csslint
```


### Grunt reverse proxy
Intallera node.js om du inte har det. Behövs för npm. *https://nodejs.org/en/  
Installera grunt command line tools globalt.  
Mer om Grunt: *http://gruntjs.com/getting-started  

```
$ npm install -g grunt-cli
````

I /Webcert/web kör följande kommando:  
MAC: node/node node_modules/grunt-cli/bin/grunt server   
PC: node\node.exe node_modules\grunt-cli\bin\grunt server  

## Kodformatering
För Java och JavaScript gäller i stora drag samma som Suns.

* `{` på samma rad.
* Inga `if` eller `else` utan `{ }`
* Whitespace efter `if` / `for` etc.
* Avsluta filen med en nyrad.
* Inga trailing whitespaces.
* Nyrad är LF (`\n`).
* Indentering med spaces (4 st).

För HTML, JSP och XML gäller:

* Avsluta filen med en nyrad.
* Inga trailing whitespaces.
* Nyrad är LF (`\n`).
* Indentering med spaces (2 st).


## Hämta ut och avkryptera konfigurations-repon
Våra körbara projekt har för test- och demomiljöer git-repon med konfiguration som även kan vara användbara vid en del lokala tester. Vissa filer är krypterade med git-crypt. Kör nedanstående kommandon för att klona och avkryptera. För att det skall fungera rakt av behöver du köra OS X / Linux, ha git-crypt installerat och på PATH samt lägga erforderlig nyckel i mappen .ssh i din hemkatalog och döpa nyckeln till _gitcryptnyckel.key_

```
git clone https://github.com/sklintyg/webcert-konfiguration.git
cd webcert-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..

git clone https://github.com/sklintyg/intygstjanst-konfiguration.git
cd intygstjanst-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..

git clone https://github.com/sklintyg/minaintyg-konfiguration.git
cd minaintyg-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..

git clone https://github.com/sklintyg/rehabstod-konfiguration.git
cd rehabstod-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..

git clone https://github.com/sklintyg/statistik-konfiguration.git
cd statistik-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..

git clone https://github.com/sklintyg/privatlakarportal-konfiguration.git
cd privatlakarportal-konfiguration
git-crypt unlock ~/.ssh/gitcryptnyckel.key
cd ..
```

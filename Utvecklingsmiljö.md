Denna sida innehåller grundläggande instruktioner för hur man konfigurerar sin utvecklingsmiljö för att arbeta med alla projekt. Utöver detta finns det specifika instruktioner för att konfigurera [IntelliJ IDEA](IntelliJ+IDEA) och [Eclipse](Eclipse).

## Verktyg
Utöver lämplig IDE (utvecklarna har hittills främst valt IntelliJ IDEA eller Eclipse) krävs att följande verkyg är installerade för att kunna arbeta med projekten.

* Git – <http://www.git-scm.com/downloads>
* Java SE 8 – <http://www.oracle.com/technetwork/java/javase/downloads/index.html>
* Apache Maven 3.2.2 – <http://maven.apache.org/download.cgi>

### Git
Projekten använder [Gitflow](http://nvie.com/posts/a-successful-git-branching-model) som sin versionshanteringsstrategi. Mer information om hur Gitflow används i projektet för att skapa releaser hittar du [här](Bygga-release). För att underlätta arbetet bör man installera en extension till Git kallad [Gitflow](https://github.com/nvie/gitflow). I dokumentationen för att skapa releaser används den.

För att undvika "merge bubbles" och för att få en linjär git history används med fördel `git pull --rebase`. Detta kan självklart konfigureras så man slipper skriva `--rebase` hela tiden. Kör `git config --global branch.autosetuprebase always`. Man kan även hoppa över `--global` och lägga konfigurationen per Git repository om det passar bättre. Om du redan har ett eller flera repositories utcheckade måste alla branches (och master) i dessa manuellt sättas att använda `--rebase`. Kör `git config branch.<branch-name>.rebase true` för varje master och branch.

Se även <http://stevenharman.net/git-pull-with-automatic-rebase> för mer info.

### Commit-meddelanden

Projektet har enats om ett gemensamt mönster för att få enhetliga commit-meddelanden. Framförallt möjliggör detta en tydlig koppling melllan implementerade JIRA-ärenden och git-commiter. För att alla ska komma ihåg att skriva commit-meddelanden i enlighet med detta mönster finns en kontroll i alla develop-byggen (d.v.s. continuous integration-byggena) som fallerar bygget om commit-meddelandet inte är korrekt.

Mönstret som ska följas är "JIRA-ÄRENDE:Vad jag gjort (och varför)", t.ex "WEBCERT-123: Bättre transaktionssemantik" eller "INTYG-321: tagit bort oanvänd klass". Om commiten in berör något särskilt JIRA-ärende kan man använda något av prefixen "DEVENV:", "BUILDENV:" eller "TESTENV:".

För att vara säker på att inte behöva revidera en commit efter att den pushats till byggservern, kan man lägga in en commit-hook som kontrollerar commit-meddelandet i sina egna git-repositories. Hook-scriptet ligger i underprojektet tools: <srcdir>/tools/build/git/commit-msg. Länka detta script till .git/hooks i samtliga git-projekt, så kommer det inte att gå att skriva ett felaktigt commit-meddelande, och därigenom får man en tidigare varning.


### Java
Alla textfiler ska sparas som UTF-8 och miljöer skall köra med UTF-8 vilket inte är Windows standard för teckenkodning. Man kan instruera Java att använda UTF-8 genom att sätta följande miljövariabel:
```
JAVA_TOOL_OPTIONS=-Dfile.encoding="UTF-8"
```

### Maven
Maven behöver mer minne än vad som är konfigurerat som default. Detta gör man genom att sätta följande miljövariabel:
```
MAVEN_OPTS=-Xms256m -Xmx1024m
```
Observera att vi inte anger PermGen längre då dessa inte nyttjas i Java 8.

## Hämta och bygg alla projekt
Alla projekt kan hämtas och byggas för sig själva enligt instruktionerna i respektive projekt. Om man kommer att jobba med alla projekt så kan man köra följande kommandon för att hämta hem och bygga samtliga projekt:
```
$ git clone https://github.com/sklintyg/common-pom.git
$ git clone https://github.com/sklintyg/common.git
$ git clone https://github.com/sklintyg/tools.git
$ git clone https://github.com/sklintyg/schemas.git
$ git clone https://github.com/sklintyg/intygstyper.git
$ git clone https://github.com/sklintyg/intygstjanst.git
$ git clone https://github.com/sklintyg/minaintyg.git
$ git clone https://github.com/sklintyg/webcert.git

$ cd tools/build
$ ./buildAll.sh
```

## Kvalitetsverktyg

### Checkstyle
Konfiguration för Checkstyle finns incheckad under `common/build-tools/src/main/resources/checkstyle`. Checkstyle körs som en del av det nattliga byggena. I stora drag använder vi default-konfigurationen men vi har gjort följande ändringar:

| Regel | Åtgärd |
| :--- | :----- |
| AvoidInlineConditionals | Borttagen |
| Translation | Borttagen |
| RedundantThrows	| allowUnchecked=true |

### JSHint
I de flesta av webb-projekten kan man använda JSHint för att verifera JavaScript-kod. Konfiguration för JSHint finns incheckad under `common-pom/build-tools/src/main/resources/jshint`. JSHint körs tyvärr inte som en del av bygget eftersom vi inte har hittat något sätt att få med rapporten i Jenkins utan istället får man köra det själv i de projekt som har det konfigurerat. JSHint körs enklast genom Grunt som laddas ner när man kör Maven bygget.

T.ex. i `webcert/web`
```
$ node_modules/grunt-cli/bin/grunt jshint
```

### CSSLint
I de flesta av webb-projekten kan man använda CSSLint för att verifera CSS-kod. Konfiguration för CSSLint finns incheckad under `common-pom/build-tools/src/main/resources/csslint`. CSSLint körs tyvärr inte som en del av bygget eftersom vi inte har hittat något sätt att få med rapporten i Jenkins utan istället får man köra det själv i de projekt som har det konfigurerat. CSSLint körs enklast genom Grunt som laddas ner när man kör Maven bygget.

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
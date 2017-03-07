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

Mönstret som ska följas är "JIRA-ÄRENDE:Vad jag gjort (och varför)", t.ex "WEBCERT-123: Bättre transaktionssemantik" eller "INTYG-321: tagit bort oanvänd klass". Om commiten in berör något särskilt JIRA-ärende kan man använda något av prefixen "DEVENV:", "BUILDENV:" eller "TESTENV:".

För att vara säker på att inte behöva revidera en commit efter att den pushats till byggservern, kan man lägga in en commit-hook som kontrollerar commit-meddelandet i sina egna git-repositories. Hook-scriptet ligger i underprojektet tools: <srcdir>/tools/build/git/commit-msg. Länka detta script till .git/hooks i samtliga git-projekt, så kommer det inte att gå att skriva ett felaktigt commit-meddelande, och därigenom får man en tidigare varning.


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
Konfiguration för Checkstyle finns incheckad under `common/build-tools/src/main/resources/checkstyle`. Checkstyle körs som en del av Jenkins-byggena.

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

### Sinopia (Private NPM-registry)

Sinopia https://github.com/rlidwka/sinopia är ett en server som fungerar som ett privat NPM repo där man kan spara officiella paket från npmjs.org till en lokal cache och även publicera privata paket som man inte vill ska publiceras i det publika repot (npmjs.org).

#### Installation

Sinopia är installerad som en service på servern build-inera och är satt till att starta vid boot och är åtkomlig från följande adress: https://build-inera.nordicmedtest.se/sinopia/

För att starta om servicen:

    sudo systemctl restart sinopia.service

systemd-script för servicen ligger här: /etc/systemd/system/sinopia.service

#### Konfiguration

Sinopia har en konfigurationsfil där man kan definiera vilka paket som ska vara privata, vilka konton som ska få läsa och publicera paket etc.

    Sinopia konfigurationsfil: /home/sinopia/.config/sinopia/config.yaml

#### Loggning

Det finns också en logfil som också finns inlagd i logrotate

     sinopia logfil: /var/log/sinopia/sinopia.log
     logrotate-fil:  /etc/logrotate.d/sinopia

#### Användning

Vanligtvis ska inte den enskilde användaren behöva göra någontin för att få sin installation av NPM att gå mot Sinopia istället för officella registryy på npmjs.org. Det beror på att varje projekt innehåller en .npmrc-fil som bestämmer denna inställning. Exempel för webcert:

     fil i projekt: test/dev/.npmrc
     fil i projekt: web/.npmrc

     registry=https://build-inera.nordicmedtest.se/sinopia
     ca=null 

Den första raden i .npmrc styr om NPM till att gå mot Sinopia-servern istället för det officiella repot på npmjs.org

Den andra raden ca=null behövs för att npm ska tillåta det SSL-certifikat som presenteras när man går till build-inera. Att det står 'null' betyder inte som man kan tro att allt accepteras utan innebär att istället för att bara acceptera certifikatet som finns på det officiella repot på npmjs.org så accepteras också andra kända certifikatutgivare (Sinopia tittar i operativsystemet kollektion).

#### Konfigurera egen NPM-installation att använda Sinopia 

För att manuellt konfigurera sin NPM-installation till att använda Sinopia behöver ett par inställningar göras hos den enskilde användaren. Inställningarna görs genom NPM på command line.

     npm config set registry=https://build-inera.nordicmedtest.se/sinopia
     npm config set ca=null

Betydelsen av dessa står i kapitlet Användning före detta kapitel. När kommandona utförs så sparas informationen i en .npmrc-fil i din hemkatalog.

För att återställa dina ändringar, ge följande kommandon:

     npm set registry https://registry.npmjs.org/
     npm rm ca

För att kontrollera nuvarande konfiguration kan följande kommando användas (eller titta direkt i .npmrc-katalogen i din hemfolder).

     npm config list

#### Publicera privat modul till Sinopia

För att publicera en privat modul till Sinopia (och inte göra den offentlig till npmjs.org) gör följande.

Se till att följande rad ligger i aktuellt package.json för projektet. Det tvingar publicering till det privata repot.

    "publishConfig": {
        "registry": "https://build-inera.nordicmedtest.se/sinopia"
    }

Exempel från webcert-testtools:

	"versions": {
		"1.0.61": {
			"name": "webcert-testtools",
			"version": "1.0.61",
			"description": "",
			"main": "webcertTestTools.js",
			"publishConfig": {
				"registry": "https://build-inera.nordicmedtest.se/sinopia"
			},
			"scripts": {
				"test": "echo \"Error: no test specified\" && exit 1"
			},
			"author": "",
			"dependencies": {},
			"_id": "webcert-testtools@1.0.61",
			"_shasum": "967c3cadd5d2407685e875d2b45b510f50753eb8",
			"_from": ".",
			"_npmVersion": "2.10.1",
			"_nodeVersion": "0.12.4",
			"_npmUser": {},
			"dist": {
				"shasum": "967c3cadd5d2407685e875d2b45b510f50753eb8",
				"tarball": "http://build-inera.nordicmedtest.se/sinopia/webcert-testtools/-/webcert-testtools-1.0.61.tgz"
			}
		}
	},

Om det inte är gjort än styr om din NPM-installation att gå mot Sinopia under "Konfigurera egen NPM-installation att använda Sinopia"

För att begränsa Sinopia till att inte leta externt (npmjs.org) efter ditt paket, se till att ett "prefix " finns i Sinopias konfigurationsfil som matchar ditt specifika paket. För t.ex. paketet webcert-testtool finns redan nu ett prefix under avsnittet "packages" i konfigurationsfilen. 

    sudo cat /home/sinopia/.config/sinopia/config.yaml

    packages:

      'webcert-*':
        access: $all
        publish: admin

     '@*/*':
        # scoped packages
        access: $all
        publish: admin

     '*':
        # allow all users (including non-authenticated users) to read and
        # publish all packages
        #
        # you can specify usernames/groupnames (depending on your auth plugin)
        # and three keywords: "$all", "$anonymous", "$authenticated"
        access: $all

        # allow all known users to publish packages
        # (anyone can register by default, remember?)
        publish: admin

        # if package is not available locally, proxy requests to 'npmjs' registry
        proxy: npmjs

Orsaken till att ha ett prefix är att det för default-avsnittet '*' så går man även mot det officiella repot för att leta paket medans i t.ex. 'webcert-*' så tittar man endast lokalt i sinopia. Att default-avsnittet tittar även externt beror på raden 'proxy: npmjs' vilken alltså inte ska vara med i ditt avsnitt för att begränsa Sinopia till endast lokal sökning.
	
Om konfigurationsfilen behövde uppdateras i samband mepubliceringen, starta om Sinopia-servicen innan publiceringen:

     sudo systemctl restart sinopia.service
	
Logga in på sinopia med admin konto

Sinopia håller användarkonton som har rättigheter att göra olika saker. För närvarande finns endast ett konto inlagt och det heter 'admin'. admin har tillåtelse att publicera paket till Sinopia. För att publicera ett paket gör följande:

    npm login
    Username: admin
    Password: *********
    Email: info@inera.intyg.se

    # Ange publiceringskommandot:

    npm publish

Den privata modulen ska nu finnas publicerad i Sinopia.

#### Jenkins använder Sinopia

linux-kontot jenkins som används av Jenkins-installationen på build-inera är satt till att använda Sinopia. För närvarande ser jenkins npm-konfiguration ut så här:

     sudo -u jenkins sh -c 'cd /var/lib/jenkins; npm config list'
     ; cli configs
      registry = "https://build-inera.nordicmedtest.se/sinopia/"

     ; userconfig /var/lib/jenkins/.npmrc
     ca = null

     ; node bin location = /bin/node
     ; cwd = /var/lib/jenkins
     ; HOME = /var/lib/jenkins
     ; 'npm config ls -l' to show all defaults.

Vid problem med Sinopia går det enkelt att återställa npm-konfigurationen för jenkins-kontot till normalt (dvs med det officiella npm repot som registry) genom att ge följande kommandon på build-inera:

     sudo -u jenkins sh -c 'cd /var/lib/jenkins; npm set registry https://registry.npmjs.org/'
     sudo -u jenkins sh -c 'cd /var/lib/jenkins; npm rm ca'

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

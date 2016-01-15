# E2E-tester för utvecklare
E2E-tester via Grunt och Protractor.

# Installation
1. Installera [node och npm](https://nodejs.org/en/) om du inte har en node på commandline redan. Det går att använda projektets nodeinstallationer om man bara tänker använda commandline med protractor (debugging i IDEA kräver 4.2.1 eller senare).
2. Gå till `webcert/test` och kör `npm install` i din terminal.
3. Följ instruktionen i `webcert/test/README.md` för att länka in testverktygen. (den kommer klaga på webcert-testtools annars).

## Installation IntelliJ IDEA (valfritt)
1. Installera Nodejs 4.2.x lokalt. Maven hämtar node 0.12.x vid bygge men du behöver en nyare version att peka ut i Run Configuration senare för att kunna debugga i IDEA. Tänker du bara köra protractor i cli så räcker 0.12.x.
2. Gå till `Settings->Plugins` och installera Nodejs-pluginen (kan redan vara installerad).  

### Skapa Run Configuration för Node.js
Node interpreter: `node` (sökväg till lokal 4.2.x node(.exe)).  
Working directory: `webcert/test`.  
Javascript file: `node_modules\protractor\lib\cli.js`.  
Application parameters: `<webcert>/test/dev/protractor.conf.js`.

# Köra och debugga
Testerna körs med node/grunt. Testerna körs i firefox som default.

## Köra från commandline
1. Ställ dig i `webcert/test`.
2. Kör `grunt`

## Köra testerna i IDEA
Starta din Run Configuration i IDEA. Starta som Debug för att debugga.  

## Kör en specifik suite eller test temporärt
Fokusera: Kör testblock solo med ett 'f' före 'describe' eller 'it' block. Block benämnda 'fdescribe' och 'fit' blir de enda som körs tills namnen ändras tillbaka.  
  
Exkludera: Exkludera block med ett 'x' före 'describe' och 'it' block. Block benämnda 'xdescribe' eller 'xit' körs inte.

## Kör en specifik suite
För närvarande har vi följande suites (se även `webcert\test\dev\protractor.conf.js` 'suites'):  

**app**: kör själva e2e-testerna på webcert.  
**testdata**: pushar in ett utkast och ett intyg på tolvan i databasen via rest.  
**clean**: städar bort alla intyg och utkast via testabilityapierna.  

###Kör med grunt
`grunt --suite app`

###Kör en suite genom att köra node via protractor direkt. Tex:  
`\webcert\test\dev>node ..\node_modules\protractor\bin\protractor protractor.conf.js --suite app`

## Köra flera instanser parallellt på olika filer

Ändra i `webcert/test/dev/protractor.conf.js`:  
shardTestFiles: false, // set to true to divide tests among instances  
maxInstances: 1 // change to >1 for parallell instances  

till (tex):  
shardTestFiles: true, // set to true to divide tests among instances  
maxInstances: 2 // change to >1 for parallell instances

## Testa mot andra webbläsare än Firefox (default)
Ändra `browserName` i `webcert/test/dev/protractor.conf.js`. Relevanta värden finns utkommenterade.

För andra webbläsare än Firefox behöver du antagligen hämta respektive driver. Selenium säger till och länkar till var den laddas ner om den saknas när man startar testet. Vill man vara lite förebyggande så kan följande länkar användas:

### PhantomJS
http://phantomjs.org/  

### Chrome
https://code.google.com/p/selenium/wiki/ChromeDriver  

### IE på Windows
https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver  
(Läs främst sektionen Required config.)  
https://code.google.com/p/selenium/wiki/InternetExplorerDriver  
(**Notera** att 32bit fungerar bättre än 64bit för tillfället. Den senare är jätteseg på att fylla i text.)

### IE mot VM
http://elgalu.github.io/2014/run-protractor-against-internet-explorer-vm/

## Skapa tester
E2E-testerna ligger i `webcert/test/dev/spec`. Likt fitnesse/geb/groovy-upplägget finns här spec-filer där man skapar testspecifikationer för att beskriva testerna.

Applikationens page-representationer ligger i:
`webcert\test\intygpages`  
`webcert\web\src\main\webapp\**\*.page.js` (tillsammans med motsvarande template (html)

## Debugging cli
Använd browser.pause(), console.log etc.
https://github.com/angular/protractor/blob/master/docs/debugging.md

## Debugging IDEA
Starta din Run Configuration i Debug-läge och använd breakpoints etc som vanligt.

# Lästips Angular/Protractor-testing

Presentation protractorkodning  
http://ramonvictor.github.io/protractor/slides

Cheat sheet för att skriva tester  
http://webslainte.blogspot.se/2014/01/angular-js-protractor-e2e-cheatsheet.html

Angular protractor API Overview  
https://angular.github.io/protractor/#/api-overview  

Angular protractor API  
https://angular.github.io/protractor/#/api

Angular protractor FAQ  
https://angular.github.io/protractor/#/faq

Protractor page objects and suites and running single specs  
https://angular.github.io/protractor/#/page-objects  
http://sofd.developer-works.com/article/19402537/How+to+run+particular+protractor+test+case+from+command+prompt  

Protractor testing  
http://www.ng-newsletter.com/posts/practical-protractor.html  
(Särskilt avsnittet om Strategy en bit ner)

Angular E2E  
https://docs.angularjs.org/guide/e2e-testing
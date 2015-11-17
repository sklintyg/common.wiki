# E2E-tester
E2E-tester via Grunt och Protractor.

## Installation IntelliJ IDEA
1. Installera Nodejsplugin om den inte redan är det (Settings->Plugins).  
1.1 (Valfritt) Installera tredjeparts-pluginen "ddescriber" (Settings->Plugins->Browse repositories) för att enkelt kunna slå på och av tester man vill köra. (OBS. verkar var buggig på windows för tillfället (v3.3) hoppas på fix)
2. Installera Nodejs 4.2.x lokalt (projektet kräver 0.12.x så skapa en separat installation att använda med protractor, annars fungerar inte debugging med senaste nodejspluginen).
3. Kör `<webcert>/node_modules/protractor/bin/webdriver-manager update` för att få en kompatibel webdriver om det saknas.

### Skapa Run Configuration för Node.js
Node interpreter: `<path-to-node.exe (4.2.x, node binary OSX, linux)>`.  
Working directory: `<webcert>/web`.  
Javascript file: `node_modules\protractor\lib\cli.js`.  
Application parameters: `<webcert>/web/src/test/resources/protractor.ide.conf.js`.

## Köra testerna
1. Ställ dig i `<webcert>/web`.
2. Kör `grunt e2e` i terminal eller starta tasken **e2e** med IDEAs grunt runner.

Testerna körs i firefox. För närvarande. Enligt docs kan man köra i Chrome om man startar chromedriver med följande kommando (har ej testat detta än):

`./node_modules/protractor/bin/webdriver-manager start
If you are having trouble running your Selenium installation, try updating the ChromeDriver by downloading the latest version here.` (http://chromedriver.storage.googleapis.com/)

## Skapa tester
E2E-testerna ligger i `<webcert>/web/src/test/e2e`. Likt fitnesse/geb/groovy-upplägget finns här page-filer och spec-filer där man skapar sidrepresentationer och testspecifikationer för att beskriva testerna.

# Lästips Angular/Protractor-testing

Angular protractor API Overview  
https://angular.github.io/protractor/#/api-overview  

Angular protractor API  
https://angular.github.io/protractor/#/api

Angular protractor FAQ  
https://angular.github.io/protractor/#/faq

Protractor testing  
http://www.ng-newsletter.com/posts/practical-protractor.html  
(Särskilt avsnittet om Strategy en bit ner)

Angular E2E  
https://docs.angularjs.org/guide/e2e-testing

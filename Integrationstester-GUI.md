# E2E-tester GUI
E2E-tester via Grunt och Protractor.

## Installation IntelliJ IDEA
1. Installera Nodejsplugin om den inte redan är det (Settings->Plugins).
2. Installera Nodejs 4.2.x lokalt (projektet kräver 0.12.x så skapa en separat installation att använda med protractor, annars fungerar inte debugging med senaste nodejspluginen).

### Skapa Run Configuration för Node.js
1. Node interpreter: `<path-to-node.exe (4.2.x, node binary OSX, linux)>`.
2. Working directory: `<webcert>/web`.
3. Javascript file: `node_modules\protractor\lib\cli.js`.
4. Application parameters: `<webcert>/web/src/test/resources/protractor.ide.conf.js`.

## Köra testerna
1. Ställ dig i `<webcert>/web`.
2. Kör `grunt e2e` i terminal eller starta tasken **e2e** med IDEAs grunt runner.

## Skapa tester
E2E-testerna ligger i `<webcert>/web/src/test/e2e`. Likt fitnesse/geb/groovy-upplägget finns här page-filer och spec-filer där man skapar sidrepresentationer och testspecifikationer för att beskriva testerna.
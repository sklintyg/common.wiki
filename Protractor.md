Följande testas med protractor för end-to-end UI-testning:

* Privatläkarportal
* Webcert
* Rehabstöd
* Statistik
* Minaintyg

Protractor tester startas med gradle task `protractorTest`.

`$ ./gradlew protractorTest`

Testrapport `~/test/reports/index.html`


Rätt version av Node och Grunt installeras automatiskt vid behov. 

Det går även bra att köra testerna direkt med `grunt` från `~/test` foldern.

## Kör en specifik suite eller test temporärt
Fokusera: Kör testblock solo med ett **'f' före 'describe' eller 'it'** block. Block benämnda 'fdescribe' och 'fit' blir de enda som körs tills namnen ändras tillbaka.  
  
Exkludera: Exkludera block med ett **'x' före 'describe' eller 'it'** block. Block benämnda 'xdescribe' eller 'xit' körs inte.

## Konfiguration

Se filen protractor.conf.js för konfiguration av testerna såsom browser och testsviter etc:  

**app**: kör själva UI-testerna på webcert.  
**testdata**: pushar in ett utkast och ett intyg på tolvan i databasen via rest.  
**clean**: städar bort alla intyg och utkast via testabilityapierna.  

Chrome är vald som standardinställning, observera att testsviterna också exekveras i OpenShift pipelines och där förutsätts att chrome används. 

### Chrome
https://code.google.com/p/selenium/wiki/ChromeDriver  


## Skapa tester
Testspecifikationerna ligger under `~/test/dev/spec`. 

## Debugging CLI
https://github.com/angular/protractor/blob/master/docs/debugging.md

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
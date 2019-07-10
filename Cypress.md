Följande applikationer testas med Cypress end-to-end UI tester:

* Intysadmin
* Intygsbeställning (inaktivt projekt)
* Privatläkarportal

Testerna startas med kommandot:

`$ ./gradlew cypressTest`

Testrapport `~/test/build/test-results/mochawesome.html`


För mer informatiomn om hur cypress används för respektive applikation se `~/test/README.md`. 

* https://github.com/sklintyg/intygsadmin/tree/develop/test
* https://github.com/sklintyg/privatlakarportal/tree/develop/test


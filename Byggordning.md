Våra repon byggs i följande ordning:

common-pom (när den ändrats)  
common  
schemas (på cloudbees måste de individuella projekten nedan byggas individuelt, istället för bara schemas)
* intyg-schemas-common-test  
* intyg-schemas-clinicalprocess-test  
* intyg-schemas-ehrlogstore-test  
* intyg-schemas-insuranceprocess-test  
* intyg-schemas-itintegration-test  

tools  
intygstyper  

Sedan kan dessa byggas samtidigt när ovanstående är gjort i rätt ordning:  
intygstjänst | webcert | minaintyg
Våra repon byggs i följande ordning:

common-pom (när den ändrats)  
common  
schemas (på cloudbees byggs de individuella projekten nedan istället för bara schemas)  
* intyg-schemas-clinicalprocess-test  
* intyg-schemas-ehrlogstore-test  
* intyg-schemas-insuranceprocess-test  
* intyg-schemas-itintegration-test  

intygstyper  

Sedan kan dessa byggas samtidigt när ovanstående är gjort i rätt ordning:  
intygstjänst | webcert | minaintyg
Våra repon byggs i följande ordning:

1. common-pom (när den ändrats)  
2. schemas (på Cloudbees måste de individuella schemas projekten byggas individuelt, istället för bara schemas)  
    * intyg-schemas-common

    När schemas-common är byggt kan dessa byggas samtidigt:  
    * intyg-schemas-clinicalprocess  
    * intyg-schemas-ehrlogstore  
    * intyg-schemas-insuranceprocess 
    * intyg-schemas-itintegration  
3. common
4. tools  
5. intygstyper  

6. Sedan kan dessa byggas samtidigt när ovanstående är gjort i rätt ordning:  
    * intygstjänst
    * minaintyg
    * webcert
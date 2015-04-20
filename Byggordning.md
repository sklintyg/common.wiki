Våra repon byggs i följande ordning:

**För version IT 2.2.x, MI 2.2.x, WC 3.1.x och senare**

1. common-pom (när den ändrats)  
2. schemas (på Cloudbees måste de individuella schemas projekten byggas individuelt, istället för bara schemas)  
    * intyg-schemas-common

    När schemas-common är byggt kan dessa byggas _samtidigt_:  
    * intyg-schemas-clinicalprocess  
    * intyg-schemas-ehrlogstore  
    * intyg-schemas-insuranceprocess 
    * intyg-schemas-itintegration  

3. common
4. tools  
5. intygstyper  
6. Sedan kan dessa byggas _samtidigt_ när ovanstående är gjort i rätt ordning:  
    * intygstjänst
    * minaintyg
    * webcert

**För version IT 2.1.x, MI 2.1.x, WC 3.0.x**

1. common-pom (när den ändrats)  
2. common
3. tools  
4. schemas (på Cloudbees måste de individuella schemas projekten byggas individuelt, istället för bara schemas)  
    * intyg-schemas-common

    När schemas-common är byggt kan dessa byggas samtidigt:  
    * intyg-schemas-clinicalprocess  
    * intyg-schemas-ehrlogstore  
    * intyg-schemas-insuranceprocess 
    * intyg-schemas-itintegration  

5. intygstyper  
6. Sedan kan dessa byggas samtidigt när ovanstående är gjort i rätt ordning:  
    * intygstjänst
    * minaintyg
    * webcert (byggs med profilen v3.0)
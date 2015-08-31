Våra repon byggs i följande ordning:

**För version IT 2.2.x, MI 2.2.x, WC 3.1.x och senare**
    
1. common-pom (när den ändrats)
2. schemas (på Cloudbees måste vissa individuella schemas projekten byggas individuelt, istället för bara schemas)
    
    Följande byggen behöver inte byggas varje gång då de har fått fixa versioner. De behöver endast byggas ifall det gjorts en förändring i versioneringen. Det är av den anledningen som de är disablade i Jenkins.
    
    * intyg-schemas-support
    * rivta-schemas-clinicalprocess  
    * rivta-schemas-insuranceprocess 
    * rivta-schemas-ehrlogstore  
    * rivta-schemas-itintegration  
    * intyg-schemas-clinicalprocess  
    * intyg-schemas-insuranceprocess 
    * intyg-schemas-transportstyrelsen  
    
    Följande byggen kan köras _samtidigt_:
    
    * intyg-schemas-privatepractitioner
    * intyg-schemas-privatepractitioner-terms
    
    _NOT: När byggena intyg-schemas-* får sina fixa versioner kommer även dessa endast behöva byggas ifall det gjorts en förändring i versioneringen._
   
3. common
4. intygstyper
5. När ovanstående gjorts i rätt ordning kan sedan dessa byggas _samtidigt_ :
     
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
    
Provisionering av miljöer och driftsättning görs med OpenShift-mallar och kommandon, se installationsanvisningar i respektive applikationsrepo `~/devops/openshift/INSTALL.md` 

Respektive driftsmiljö innehåller följande stödtjänster:

* Redis
* ActiveMQ
* MySQL

## Referensdata

Ett särskilt repo med referensdata hanterar extern konfiguration med annan livscykel än applikationen. Referensdata tillhandahålls som en JAR artefakt och laddas in i applikationens klasspath under uppstart av respektive container, https://github.com/sklintyg/refdata.
   
 
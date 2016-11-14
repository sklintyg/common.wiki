Provisionering av miljöer och driftsättning görs med Ansible 
>http://www.ansible.com/home

För Windows se cygwin-installation här: 
> https://servercheck.in/blog/running-ansible-within-windows).

För Mac OS X (om du använder brew för att installera verktyg/applikationer):

    $ brew install ansible
    
Provisioneringen är uppdelad i fyra lager:
* Installation av grundläggande infrastruktur (MySQL, Java, ActiveMQ, Tomcat, Apache)
* Provisionering av applikationsresurser (resurser, köer i tomcat etc.)
* Avkryptering av konfigurations-repository
* Deployment av applikationer

## Grundläggande infrastruktur
Provisionering och installation av mjukvaror görs via Ansible-playbooken 'provision.yml' som ligger i foldern _ansible_ i tools-projektet. Provisioneringen utförs med följande kommando:

    # Provisionering av infrastruktur för demo-miljön
    tools/ansible> ansible-playbook -i hosts_demo provision.yml

## Installation av applikationer
Varje applikation har sedan en folder, _ansible_, som tillhandahåller två playbooks för provisionering och driftsättning.

Playbooken 'provision.yml' provisionerar applikationsresurser, 'unlock_config_folder.yml' avkrypterar konfigurations-repositoryt medan playbooken 'deploy.yml' installerar applikationerna.

Filerna _hosts_demo_ och _hosts_test_ definierar de noder som utgör projektets demo- respektive testmiljö. 

Foldrarna _group_vars_ och _host_vars_ definierar ytterligare egenskaper för de olika servrarna.

1. En deployment görs av en viss release. Se dokumentation för att [bygga release](Bygga-release).  
 
2. Uppdatera deploy.yml med korrekt versionsnummer och branch.  
    - intygstjanst/ansible/deploy.yml
    - minaintyg/ansible/deploy.yml
    - webcert/ansible/deploy.yml  
    &nbsp;  
    ```
    version: 2.1.0-RC1
    config_version: master
    ```

3. Pusha in förändringar av deploy.yml till respektive repo med texten

   "Bumped version to 2.1.0-RC1"

4. Kör följande kommando för provisionering och driftsättning av applikation:

    ```
    # Provisionering av resurser för webcert i demo-miljön
    webcert/ansible> ansible-playbook -i hosts_demo provision.yml

    # Avkryptering av konfigurationsfiler för webcert i demo-miljön
    # OBS! Detta steg behöver bara köras en gång så länge man inte 
    # explicit rensar /opt/inera/webcert-konfiguration på målmiljön
    webcert/ansible> ansible-playbook -i hosts_demo provision.yml

    # Driftsättning av webcert i demo-miljön
    webcert/ansible> ansible-playbook -i hosts_demo deploy.yml
    ```

5. Klar

&nbsp;

>**NOTE:**  
>Till demo-miljön _(hosts_demo)_ behövs en manuell deployment enligt ovan göras.  
>Till test-miljön _(hosts_test)_ gör Jenkins byggena automatisk deployment av det senaste som finns på `develop`-branchen för att köra sina integrationstester mot. Dessa miljöerna tas ner med jämna mellanrum.

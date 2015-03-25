Provisionering av miljöer och driftsättning görs med Ansible 
>http://www.ansible.com/home

För Windows se cygwin-installation här: 
> https://servercheck.in/blog/running-ansible-within-windows).

För Mac OS X (om du använder brew för att installera verktyg/applikationer):

    $ brew install ansible
    
Provisioneringen är uppdelad i tre lager:
* Installation av grundläggande infrastruktur (MySQL, Java, ActiveMQ, Tomcat, Apache)
* Provisionering av applikationsresurser (resurser, köer i tomcat etc.)
* Deployment av applikationer

## Grundläggande infrastruktur
Provisionering och installation av mjukvaror görs via Ansible-playbooken 'provision.yml' som ligger i foldern _ansible_ i tools-projektet. Provisioneringen utförs med följande kommando:

    # Provisionering av infrastruktur för demo-miljön
    tools/ansible> ansible-playbook -i hosts_demo provision.yml

## Installation av applikationer
Varje applikation har sedan en folder, _ansible_, som tillhandahåller två playbooks för provisionering och driftsättning.

Playbooken 'provision.yml' provisionerar applikationsresurser, medans playbooken 'deploy.yml' installerar applikationerna.

Filerna _hosts_demo_ och _hosts_test_ definierar de noder som utgör projektets demo- respektive testmiljö. 

Foldrarna _group_vars_ och _host_vars_ definierar ytterligare egenskaper för de olika servrarna.

Följande kommandon ger exempel på provisionering respektive driftsättning av en applikation:

    # Provisionering av resurser för webcert i demo-miljön
    webcert/ansible> ansible-playbook -i hosts_demo provision.yml

    # Driftsättning av webcert i demo-miljön
    webcert/ansible> ansible-playbook -i hosts_demo deploy.yml

&nbsp;

>**NOTE:**
>Provisionering och driftsättning behöver endast göras till demo-miljön _(hosts_demo)_. De nattliga byggena gör automatisk installation till testmiljön _(hosts_test)_.
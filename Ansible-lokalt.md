# Komma igång med ansible på egna virtuella maskiner

**OBSERVERA**
Det går f.n. inte att få tjänsterna att köra med ansatsen i detta dokument. Bl.a. så kräver "dev" profilen H2-databas medan vi i den här ansatsen vill köra MySQL. Se avsnitt längst ned med TODO items. 

Däremot fungerar denna ansats fint för att jobba/testa med Ansible och uppsättning av miljöer.

### Grundförutsättningar
Denna guide använder exempel med Virtualbox och Vagrant. Man kan givetvis anpassa sig och använda riktiga servrar eller annan virtualiseringsteknologi om så önskas.

_Se nedan för lite installationshjälp_

+ Virtualbox installerat
+ Vagrant installerat
+ Ansible installerat
+ Tilläggsmoduler för Ansible som behövs
    +     geerlingguy.mysql
    +     geerlingguy.apache
+ Normal utvecklingsmiljö för Intygsprojektet uppsatt, e.g
    + Kod utcheckad etc.

Installera Ansible på MacOS X (kräver homebrew)

    brew install ansible

För att installera tilläggsmodulerna ovan för Ansible, skriv följande i din kommandotolk:

    ansible-galaxy install geerlingguy.mysql
    ansible-galaxy install geerlingguy.apache

Installation av Virtualbox och Vagrant får man läsa på om någon annanstans.

## Virtuella maskiner
Installera Virtualbox och Vagrant. Jag använder sedan följande extremt enkla Vagrant-fil för att boota målmiljöerna:

    Vagrant.configure("2") do |config|
      config.vm.provision "shell", inline: "echo Ready"
      config.vm.box = "ubuntu/trusty64"  
      config.vm.network "public_network"
      config.vm.provider "virtualbox" do |v|
          v.memory = 1536
      end
     
      config.vm.define "webcert" do |webcert|
     
      end
       
      config.vm.define "intygstjanst" do |intygstjanst|
             
      end
        
      config.vm.define "minaintyg" do |minaintyg|
             
      end
     end
     
Starta alla virtuella maskiner genom att skriva

    vagrant up

i kommandoraden. Någon gång under första bootningen för respektive instans frågar den efter vilket nätverksinterface man vill binda till. Jag har valt den vanliga trådlösa nätverksadaptern, det viktiga är att de virtuella maskinerna har internetåtkomst så de kan hämta mjukvara via apt/yum etc.

Det man behöver göra innan man kan komma igång med att köra Ansible-kommandon är att lägga in sin publika ssh-nyckel i målserverns ~/.ssh/authorized_keys fil. I mitt fall kopierade jag innehållet i min lokala ~/.ssh/mykey.pub och klistrade in i ~/.ssh/authorized_keys på respektive instans. Om man vill lägga över sin .pub-nyckel på alla maskiner smidigt så lägg den i samma mapp som din Vagrantfile så dyker den automagiskt upp på alla maskiner under /vagrant i filsystemet.

För att komma in på servern så man kan editera authorized_keys, kör man enklast

    vagrant ssh [instansnamn]

vilket gör att man kommer in direkt. Annars är användarnamn och lösenord 'vagrant'.

Man behöver också ta reda på IP-adressen för respektive instans, mer specifikt dess LAN-ip så man kan ange detta senare som --extra-vars till Ansible. Enklast är att kanske att lista nätverksinterfacen och hitta den IP-adress som börjar på 192.168.

    ifconfig
    
    eth1  Link encap:Ethernet  HWaddr 02:30:57:fe:ad:ff  
          inet addr:192.168.0.136  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          .... osv ....

Nu borde vi vara redo att testa vårt första Ansible-kommando.

### Testa ansible
Innan vi kör igång med playbooks är det sunt att testa så Ansible kommer åt målmiljöerna. Ansible använder sig av s.k. "Inventory"-filer där man deklarerar grupper och enskilda målmiljöer tillhörande en grupp. I normalfallet letar Ansible efter denna s.k. "hosts"-fil i /etc/ansible eller på Mac /usr/local/etc/ansible/hosts. Vi ska dock använda oss av egna hosts-filer beroende på målmiljö.

Filen hosts_dev bör finnas incheckad under /tools/ansible

                [apache]
        intygstjanst-dev ansible_ssh_host={{intygstjanstUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        minaintyg-dev ansible_ssh_host={{minaintygUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host={{webcertUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [tomcat]
        intygstjanst-dev ansible_ssh_host={{intygstjanstUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        minaintyg-dev ansible_ssh_host={{minaintygUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host={{webcertUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [activemq]
        intygstjanst-dev ansible_ssh_host={{intygstjanstUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host={{webcertUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [mysql]
        intygstjanst-dev ansible_ssh_host={{intygstjanstUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host={{webcertUrl}} ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa



Notera att IP-adress för respektive målmiljö har parameteriserats. Sökväg till privat nyckel kan behöva justeras till vad man har i sin lokala miljö.

#### Pinga miljön
Nu är det äntligen dags att testa. Gå till katalogen %INTYG_HOME%/tools/ansible och skriv följande, med IP-nummer utbytta till dina egna:

    ansible tomcat -m ping -i hosts_dev --extra-vars "intygstjanstUrl=192.168.0.136 minaintygUrl=192.168.0.139 webcertUrl=192.168.0.137"

Ansible kommer nu försöka ansluta till alla målmiljöer tillhörande gruppen 'tomcat' och exekvera modulen (-m) 'ping' utifrån Inventory-listan i hosts-filen 'hosts_dev' med IP-adresserna dynamiskt applicerade. Om allt går bra så kommer tre svar:

    intygstjanst-dev | success >> {
        "changed": false, 
        "ping": "pong"
    }
    
    minaintyg-dev | success >> {
        "changed": false, 
        "ping": "pong"
    }

    webcert-dev | success >> {
         "changed": false, 
         "ping": "pong"
    }

Om det inte finns någon lämplig ansible-modul för det ändamål man vill uppnå kan man förstås också exekvera kommandon direkt på kommandoraden (-a "kommando") i målmiljön genom ansible. Testa att lista innehållet på filsystemet i hemkatalogen på målmiljöerna.

    ansible tomcat -a "ls -la" -i hosts_dev --extra-vars "intygstjanstUrl=192.168.0.136 minaintygUrl=192.168.0.139 webcertUrl=192.168.0.137" 
        
    webcert-dev | success | rc=0 >>
    total 40
    drwxr-xr-x 5 vagrant vagrant 4096 Apr 15 14:53 .
    drwxr-xr-x 4 root    root    4096 Apr 15 12:48 ..
    drwxrwxr-x 3 vagrant vagrant 4096 Apr 15 14:53 .ansible
    -rw------- 1 vagrant vagrant  207 Apr 16 06:58 .bash_history
    -rw-r--r-- 1 vagrant vagrant  220 Apr  9  2014 .bash_logout
    ... (osv)


## Användning av 'dev' ansible environment konfiguration
(_'dev' i denna kontext skall ej förväxlas med Spring profiles som vi exempelvis sätter mha -Dspring.profiles-active_)

### Exekvering av playbooks
Man delar upp arbetet med att skapa en målmiljö i tre logiska steg:
- 1 Installera mjukvara
- 2 Provisionering av respektive applikation
- 3 Deployment av respektive applikation

Steg 1 & 2 går bra att köra med "dev"-ansatsen medan del 3 f.n. inte fungerar fullt ut av olika anledning, se TODO längst ned på denna wikisida.

För att starta arbetet, gå till /tools/ansible och kör följande:

    ansible-playbook provision.yml -i hosts_dev --extra-vars "intygstjanstUrl=192.168.0.136 minaintygUrl=192.168.0.139 webcertUrl=192.168.0.137"

Detta tar en stund då en del mjukvara kan behöva laddas hem och installeras på respektive målmaskin.

Sedan kan vi provisionera vidare respektive delprojekt - intygstjansten, webcert och mina sidor. Observera att det är i detta steg som respektive konfigurations-repository för webcert, intygstjänst och mina sidor checkas ut från GIT. Då dessa har krypterade filer i sig behöver kryptonyckeln finnas tillgänglig på förväntad plats så git-crypt kan låsa upp respektive repo.

    ## Change directory to /intygstjanst/ansible
    ansible-playbook provision.yml -i hosts_dev --extra-vars "intygstjanstUrl=192.168.0.136"

    ## Change directory to /webcert/ansible
    ansible-playbook provision.yml -i hosts_dev --extra-vars "webcertUrl=192.168.0.137"

    ## Change directory to /minaintyg/ansible
    ansible-playbook provision.yml -i hosts_dev --extra-vars "minaintygUrl=192.168.0.139"

Slutligen kan vi (försöka) deploya respektive applikation. Detta kommer inte fungera fullständigt, se TODO längst ned i denna wikisida. Men man kan förstås köra för att testa av exekveringen av Ansible-jobben i sig etc.

    ## Change directory to /intygstjanst/ansible
    ansible-playbook deploy.yml -i hosts_dev --extra-vars "intygstjanstUrl=192.168.0.136"

    ## Change directory to /webcert/ansible
    ansible-playbook deploy.yml -i hosts_dev --extra-vars "webcertUrl=192.168.0.137"

    ## Change directory to /minaintyg/ansible
    ansible-playbook deploy.yml -i hosts_dev --extra-vars "minaintygUrl=192.168.0.139"

### TODO
Några saker återstår att ordna för att få en helt körbar och fungerande miljö med denna ansats
- Eftersom vi kör med "dev" som Spring-profil förväntar sig tjänsterna en H2-databas. Vi bör tillse att MySQL skall vara förväntad databas i den här ansatsen. Detta gäller Intygstjanst och Webcert. Hur man rent praktiskt tacklar detta får vi kika på. Önskvärt beteende bör vara som nuvarande "dev" men med MySQL istället för H2.
- Webcert har problem att starta LogSender: Configuration problem: Unable to locate Spring NamespaceHandler for XML schema namespace [http://activemq.apache.org/schema/core] Offending resource: class path resource [log-sender-activemq-config.xml]
- Kolla över nyckelhantering och avkryptering av konfigurations-repon för 'dev'
- Ovanstående är de fel som just nu loggas vid uppstart av intygstjanst, minaintyg och webcert. Ifall dessa löses är det givetvis sannolikt att nya fel upptäcks som då får hanteras.
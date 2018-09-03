Denna sida beskriver hur man konfigurerar [IntelliJ IDEA](https://www.jetbrains.com/idea) för att arbeta med alla projekt. Innan man försöker konfigurera IntelliJ bör man ha gått igenom de allmäna instruktionerna kring att sätta upp [utvecklingsmijön](Utvecklingsmiljö).

## Skapa ett projekt
För att skapa ett projekt att jobba med i IntelliJ öppnar man helt enkelt upp en av projektets gradle-filer genom att välja 

* **File -> New -> Project...**
* Välj sedan **Empty Project**. 
* Klicka på **Next**
* Fyll i projektets namn samt var projektet ska ligga. Förslagsvis lan det ligga i samma katalog dit du har mha av Git klonat alla repositories.
* Klicka på **Finish**

### Importera projekt
Lägg till övriga projekt genom att välja **File -> New -> Module from Existing Sources...** Därefter pekar man ut gradle-filen för respektive projekt, ett i taget, och trycker sig igenom guiden med standardvärden genom att trycka **Next** och **Finish**. (Eventuellt vill du välja inställningen _Use gradle 'wrapper' task configuration_)

* infra 
* common
* intygstjanst
* minaintyg
* webcert
* schemas (optional)
- - - - - -
Följande projekt är inte byggmässigt nödvändiga, däremot nödvändiga för Eclipse/IntelliJ

* gradle-intyg-plugin (innehåller konfigurationsfiler för checkstyle, jshint, findbugs och licensheader)
* tools (i projektet finns ett flertal byggkommandon samt de formaterare som används)
- - - - - - 
För att IntelliJ ska förstå beroendet mellan modulerna, och inte gå via de publicerade artefakterna, behöver gradle-tool-fönstret konfigureras inifrån IntelliJ. Kontrollera först att du har version 2016.3 eller senare av IntelliJ. Öppna sedan gradle-verktyget (**View -> Tool Window -> Gradle**). Nu har du en lista över gradle-modulerna som IntelliJ känner till. Högerklicka på dessa och välj "**Composite Build Configuration**". Bocka därefter i vilka övriga moduler som respektive modul beror på. 

'**intygstjanst**', '**minaintyg**' och '**webcert**' beror alla tre på '**infra**' och '**common**'. 

När dessa konfigurationer är ändrade kan respektive modul behöva refreshas i gradle-tool-fönstret för att förändringarna ska slå igenom (högerklicka på modulen och välj "Refresh external project").

# Auto Value
Några projekt använder sig av Googles Auto Value-verktyg, som automat-genererar java-kod vid kompilering. För att IDEA ska känna till dessa genererade klasser krävs en manuell konfiguration av varje projekt som använder sig av Auto Value:
* Gå till **Preferences > Build, Execution, Deployment > Compiler > Annotation Processors**
* Kryssa i:
    * Enable annotation processors
    * Obtain processors from project classpath
    * Store sources relative to: Module content root
* När modulen byggs nästa gång (Vilket kan triggas med "Rebuild module") kommer IDEA att skapa en katalog som heter "generated" i modulens rot. Högerklicka på denna katalog och välj "**Mark Directory As" > "Generated Sources Root**"

    + common/support/src/main/generated
    + webcert/web/src/main/generated

# Konfigurera kvalitetsverktyg
För att projektens kvalitetsverktyg ska köras kontinuerligt behöver de konfigureras i IntelliJ.

## Checkstyle

* Under **Intellij IDEA** ▸ **Preferences** ▸ **Plugins** ▸ **Browse repositories...**
	* Sök på **Checkstyle-IDEA**
	* Välj **Install plugin**
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Other Settings** ▸ **CheckStyle**
	* Lägg till en ny konfiguration och välj `gradle-intyg-plugin/src/main/resources/checkstyle/checkstyle.xml`. Du kan behöva ändra Checkstyle version till ~7 för att det ska fungera.
	* Kryss i att den ska vara **Active**
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Editor** ▸ **Inspections**
	* Välj **Checkstyle** ▸ **Real-time scan**
	* Ändra **Severity** till **Error**

## JSHint

* Under **IntelliJ IDEA** ▸ **Preferences** ▸ **Languages & Framework** ▸  **JavaScript** ▸ **Code Quality Tools** ▸ **JSHint**
* Kryssa i **Enable**
* Kryssa i **Use config files**
	* Lägg till en custom configuration file och välj `gradle-intyg-plugin/src/main/resources/jshint/jshintrc`

## Kodformatering
För att slippa hålla två separata konfigurationer för kodformatering använder vi Eclipse-format för att formattera koden och därför behöver en plug installeras i IntelliJ.

* Under **Intellij IDEA** ▸ **Preferences** ▸ **Plugins** ▸ **Browse repositories...**
	* Sök på **Eclipse Code Formatter**
	* Välj **Install plugin**
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Other Settings** ▸ **Eclipse Code Formatter**
	* Kryssa i **Use the Eclipse code formatter**
	* Kryssa i Enable `*.java`
	* Kryssa **ur** Enlable `*.js`
	* Ange `<tools-path>/buildTools/dev-environment/formatters/ineraJavaCodeStyle.xml` som sökväg till Eclipse Java Formatter config file (där `<tools-path>` är din lokala sökväg till tools-projektet).
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Editor** ▸ **Code Style**
        * Kryssa i **Enable formatter markers in comments**


För HTML, JavaScript, JSP och XML fungerar IntelliJ:s formaterare mycket bättre än Eclipse motsvarighet så därför använder vi den istället.

* Under **File** ▸ **Import settings…** välj `<tools-path>/buildTools/dev-environment/formatters/ineraIdeaFrontendCodeStyle.jar`
* Under **IntelliJ IDEA** ▸ **Prefererences** ▸  **Editor** ▸  **Code Style**
	* Välj **Inera** under **Scheme**

## Licens-header
Licens-header kommer att kontrolleras av checkstyle. För att få hjälp av IntelliJ att automatiskt lägga till rätt header kan du göra följande:

* Öppna prefernces.
* Se till att plugin “Copyright” är aktivt.
* Under “Editor > Copyright > Copyright Profiles”: Lägg till en profil med följande innehåll:
```
Copyright (C) $today.year Inera AB (http://www.inera.se)

This file is part of sklintyg (https://github.com/sklintyg).

sklintyg is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

sklintyg is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
```
* Under “Editor > Copyright > Formatting > HTML”: Välj “No copyright"
* Under “Editor > Copyright”: Välj den nya profilen som “Default project copyright”.
* Apply

## File Encodings
### Generellt
* Under **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Global Encoding**
	* Välj **UTF-8**
* Under **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Project Encoding**
	* Välj **UTF-8**

### Properties-filer
Java API deklarerar att metoden `load(InputStream)` och store(OutputStream, String) i klassen java.util.Properties ska använda ISO-8859-1 som encoding för input/output stream. 

* Under **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Default encoding for properties files**
	* Välj **ISO-8859-1**

# Run/Debug webapplikationer

## Sätt upp debugging utan att konfigurera Jetty

Ett enkelt sätt att debugga är att direkt ansluta till en körande webbapp med IntelliJ, utan att göra några Jettyspecifika inställningar, enligt [dessa](https://github.com/akhikhl/gretty/issues/36#issuecomment-49309075) instruktioner. Kort beskrivet, gör följande konfiguration första gången:

1) I IntelliJ, välj "Run"---->"Debug Configurations" 

2) Klicka "+" för att lägga till en ny debugconfig, välj "Remote" från listan som kommer upp. Kolla att porten är korrekt (5005), välj ett lämpligt namn tex "intygwebapp debug", klicka på "ok".

För att debugga en specifik webbapplikation så gör du sedan följande:

1) Starta upp den applikation (WI/MI/IT) du vill debugga från terminalen mha av kommandot
`$gradle appRunDebug`

2) I IntelliJ, välj menyn "Run"---->"Run..." och välj konfigurationen du gjort ovan (Obs, debugläge ska väljas). Breakpoints, watch/inspect mm ska nu fungera, givet att IntelliJ lyckas hitta källkoden för de saker som körs.

## Enkel Jettysetup för att debugga webbappar individuellt

Ett alternativ till tillvägagångssättet nedan där man kör applikationerna i en separat installerad jetty-distribution, är att köra och debugga direkt i IDEA via samma maven jetty-plugin som man använder för att starta upp vid prompten. För att debugga t ex webcert direkt i IDEA utan separat jetty:

- Fäll ut fliken **Maven Projects** (ligger längst till höger som standard)
- Leta upp maven modulen **Webcert (web)** --> Plugins --> jetty --> jetty:run
- Högerklicka och välj "Debug"

![debug-webcert-from-idea](images/debug-webcert-from-idea.png)

Samma princip gäller för övriga webbappar som Mina Intyg osv.

## Konfigurera Jetty för WC 4.0.0 eller tidigare

För att enkelt kunna köra, debugga och deploya om applikationerna är det bästa att starta dem direkt på Jetty-servrar direkt från IntelliJ. IntelliJ har inget bra sätt att ställa om vilken port Jetty kör på utan förlitar sig på Jettys inbyggda mekanism ("-Djetty.port=8100” verkar inte bita). Det betyder att för att kunna köra Intygstjänsten, Mina intyg och Webcert samtidigt på olika portar behöver man ladda ner Jetty 9.1.x (9.3.x kräver Java 8 och 9.2.x startar inte upp ordentligt) och packa upp den i tre olika kataloger, t.ex:

* jetty-9.1.1.v20140108-intygstjansten
* jetty-9.1.1.v20140108-minaintyg
* jetty-9.1.1.v20140108-webcert

Justera därefter portarna i `$JETTY_HOME/start.d/http.ini` enligt följande:

* Intygstjänsten: `jetty.port=8080`
* Mina intyg: `jetty.port=8088`
* Webcert: `jetty.port=9088`

Ladda ner och lägg in följande filer i `$JETTY_HOME/lib/ext` i alla tre Jetty-installationerna:

* <http://repo1.maven.org/maven2/org/apache/activemq/activemq-client/5.8.0/activemq-client-5.9.1.jar>
* <http://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.6.4/slf4j-api-1.6.4.jar>
* <http://repo1.maven.org/maven2/org/apache/geronimo/specs/geronimo-jms_1.1_spec/1.1.1/geronimo-jms_1.1_spec-1.1.1.jar>
* <http://repo1.maven.org/maven2/org/fusesource/hawtbuf/hawtbuf/1.9/hawtbuf-1.9.jar>
* <http://repo1.maven.org/maven2/org/apache/geronimo/specs/geronimo-j2ee-management_1.1_spec/1.0.1/geronimo-j2ee-management_1.1_spec-1.0.1.jar>
* <https://repo1.maven.org/maven2/mysql/mysql-connector-java/5.1.24/mysql-connector-java-5.1.24.jar>
* <https://repo1.maven.org/maven2/org/apache/activemq/activemq-broker/5.9.1/activemq-broker-5.9.1.jar>
* <https://repo1.maven.org/maven2/com/h2database/h2/1.3.174/h2-1.3.174.jar>

Lägg slutligen till alla dessa installationer till IntelliJ genom att gå till  **Intellij IDEA** ▸ **Preferences** ▸ **Build, Execution, Deployment** ▸ **Application Servers** och lägga till en ny **Jetty Server** för alla tre Jetty-installationerna. Ge dem lämpliga namn.


## Konfigurera Jetty för WC 4.1.0 eller senare
Se ovan, men Jetty 9.2 eller senare krävs då vi gått över till Java 8. Ladda ner Jetty 9.3.x och packa upp den i tre olika kataloger, t.ex:

* jetty-9.3.6.v20151106-intygstjansten
* jetty-9.3.6.v20151106-minaintyg
* jetty-9.3.6.v20151106-webcert

Justera därefter portarna i `$JETTY_HOME/start.d/http.ini` enligt följande:

* Intygstjänsten: `jetty.port=8080`
* Mina intyg: `jetty.port=8088`
* Webcert: `jetty.port=9088`

Ladda ner och lägg in följande filer i `$JETTY_HOME/lib/ext` i alla tre Jetty-installationerna:

* <http://repo1.maven.org/maven2/org/apache/activemq/activemq-client/5.9.1/activemq-client-5.9.1.jar>
* <http://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.6.4/slf4j-api-1.6.4.jar>
* <http://repo1.maven.org/maven2/org/apache/geronimo/specs/geronimo-jms_1.1_spec/1.1.1/geronimo-jms_1.1_spec-1.1.1.jar>
* <http://repo1.maven.org/maven2/org/fusesource/hawtbuf/hawtbuf/1.9/hawtbuf-1.9.jar>
* <http://repo1.maven.org/maven2/org/apache/geronimo/specs/geronimo-j2ee-management_1.1_spec/1.0.1/geronimo-j2ee-management_1.1_spec-1.0.1.jar>
* <https://repo1.maven.org/maven2/mysql/mysql-connector-java/5.1.24/mysql-connector-java-5.1.24.jar>
* <https://repo1.maven.org/maven2/org/apache/activemq/activemq-broker/5.9.1/activemq-broker-5.9.1.jar>
* <https://repo1.maven.org/maven2/com/h2database/h2/1.3.174/h2-1.3.174.jar>

Lägg slutligen till alla dessa installationer till IntelliJ genom att gå till  **Intellij IDEA** ▸ **Preferences** ▸ **Build, Execution, Deployment** ▸ **Application Servers** och lägga till en ny **Jetty Server** för alla tre Jetty-installationerna. Ge dem lämpliga namn.


### Intygstjänsten
Skapa en konfiguration enligt följande:

* Välj **Run** ▸ **Edit Configurations…**
* Klicka på **+** och välj **Jetty Server** ▸ **Local**
* Ge konfigurationen ett lämpligt namn.
* Välj den instans av Jetty som du skapade för Intygstjänsten ovan.
* Kryssa ur **Open browser after launch**
* Sätt JMX port till `1097`.
* Kryssa i att `modules/jmx.mod` ska vara aktiv.
* Lägg till följande parametrar under **VM options** (ersätt `<intygstjanst-path>` med din lokala sökväg till intygstjanst-projektet)

	```
        -Dspring.profiles.active=dev
        -Dcredentials.file=<intygstjanst-path>/web/certificate-credentials.properties
        -Dcertificate.config.file=<intygstjanst-path>/web/certificate-dev.properties
        -Dcertificate.logback.file=<intygstjanst-path>/web/certificate-logback.properties
        -Drecipient.config.file=<intygstjanst-path>/web/recipient-dev.properties
        -Xms256m
        -Xmx1024m
        -XX:PermSize=256m
        -XX:MaxPermSize=256m
	```

* Gå till **Deployment**
* Klicka på **+**, välj **Artifact…** och välj `intygstjanst-web:war exploded`
* Kryssa i **Use custom context root** och se till att den pekar på `/inera-certificate`
*  Gå till **File** ▸ **Project Structure…** ▸ **Project Settings** ▸ **Artifacts** ▸ **intygstjanst-web:war exploded**
* Kryssa i **Build on make** (det gör att när du kör **Make Project** så kommer Intygstjänsten automatiskt deployas)

### Mina intyg
Skapa en konfiguration enligt följande:

* Välj **Run** ▸ **Edit Configurations…**
* Klicka på **+** och välj **Jetty Server** ▸ **Local**
* Ge konfigurationen ett lämpligt namn.
* Välj den instans av Jetty som du skapade för Mina intyg ovan.
* Ändra url:en till `http://localhost:8088/welcome.jsp`
* Sätt JMX port till `1098`.
* Kryssa i att `modules/jmx.mod` ska vara aktiv.
* Lägg till följande parametrar under **VM options**

	```
        -Dspring.profiles.active=dev
        -Dcredentials.file=<minaintyg-path>/web/minaintyg-credentials.properties
        -Dminaintyg.config.file=<minaintyg-path>/web/minaintyg-dev.properties
        -Dminaintyg.logback.file=<minaintyg-path>/web/minaintyg-logback.xml
        -Dminaintyg.useMinifiedJavaScript=false
        -Xms256m
        -Xmx1024m
        -XX:PermSize=256m
        -XX:MaxPermSize=256m	
	```

* Gå till **Deployment**
* Klicka på **+**, välj **Artifact…** och välj `minaintyg-web:war exploded`
* Kryssa i **Use custom context root** och se till att den pekar på `/`
*  Gå till **File** ▸ **Project Structure…** ▸ **Project Settings** ▸ **Artifacts** ▸ **minaintyg-web:war exploded**
* Kryssa i **Build on make** (det gör att när du kör **Make Project** så kommer Mina intyg automatiskt deployas)

### Webcert
Skapa en konfiguration enligt följande:

* Välj **Run** ▸ **Edit Configurations…**
* Klicka på **+** och välj **Jetty Server** ▸ **Local**
* Ge konfigurationen ett lämpligt namn.
* Välj den instans av Jetty som du skapade för Webcert ovan.
* Ändra url:en till `http://localhost:9088/welcome.jsp`
* Sätt JMX port till `1099`.
* Kryssa i att `modules/jmx.mod` ska vara aktiv.
* Lägg till följande parametrar under **VM options** (ersätt `<webcert-path>` med din lokala sökväg till webcert-projektet). OBS! Notera / i början på sökvägen för webcert.resources.folder om du kör windows.

	```
        -Dspring.profiles.active=dev
        -Dcredentials.file=<webcert-path>/web/webcert-credentials.properties
        -Dwebcert.config.file=<webcert-path>/web/webcert-dev.properties
        -Dwebcert.logback.file=<webcert-path>/web/webcert-logback.xml
        -Dwebcert.resources.folder=/<webcert-path>/src/main/resources
        -Dwebcert.useMinifiedJavaScript=false
        -Xms256m 
        -Xmx1024m 
        -XX:PermSize=256m 
        -XX:MaxPermSize=256m
	```

* Gå till **Deployment**
* Klicka på **+**, välj **Artifact…** och välj `webcert-web:war exploded`
* Kryssa i **Use custom context root** och se till att den pekar på `/`
*  Gå till **File** ▸ **Project Structure…** ▸ **Project Settings** ▸ **Artifacts** ▸ **webcert-web:war exploded**
* Kryssa i **Build on make** (det gör att när du kör **Make Project** så kommer Webcert automatiskt deployas)


### Grunt reverse-proxy  
För att se html, js och css/scss ändringar live installera Grunt globalt.  
1. Följ stegen här: *https://www.jetbrains.com/idea/help/grunt-tool-window.html#d214015e127  
2. Sedan dessa steg: *https://www.jetbrains.com/idea/help/using-grunt-task-runner.html  

När du sen ser grunt verktyget i IntelliJ, välj Web/Gruntfile.js -> Server, högerklicka och välj "Edit server settings". 

Här anger du: 
Gruntfile: [din folder]/webcert/web/Gruntfile.js  
Tasks: Server  
Node Interpreter: [din folder]/sklintyg/webcert/web/node/node
Grunt CLI package: [din folder]/sklintyg/webcert/web/node_modules/grunt-cli

Optional: Checka i verbose om du vill se detaljerad output i console. Sen finns även ett debug fönster där du kan sätta breakpoints för specifika frames som är Grunt lokala state... 

### CSSLint
Tyvärr finns ingen plugin för att köra CSSLint direkt i IDE:n


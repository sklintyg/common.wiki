Denna sida beskriver hur man konfigurerar [Eclipse Luna for Java EE Developers](https://eclipse.org) för att arbeta med alla projekt. Innan man försöker konfigurera Eclipse bör man ha gått igenom de allmäna instruktionerna kring att sätta upp [utvecklingsmijön](Utvecklingsmiljö).

## Nödvändiga plugins

### CXF
För att kunna generera Java-klasser från XSD-filer mha Maven behöver en m2e connector installeras.

* Gå till **Help** ▸ **Install New Software…**
	* Klistra in `http://cxf-xjc-maven-connector.googlecode.com/svn/trunk/cxf-xjc-connector-update-site` i **Work with** fältet och tryck Enter
	* Välj **m2e connector for cxf-xjc** och klicka dig igenom installationen.

### Groovy
För att kunna jobba effektivt med Groovy-kod behöver Groovy-Eclipse pluginer installeras.

* Gå till **Help** ▸ **Install New Software…**
	* Klistra in `http://dist.springsource.org/release/GRECLIPSE/e4.4` i **Work with** fältet och tryck Enter
	* Välj **Extra Groovy Compilers** ▸  **Groovy Compiler 2.3 Feature** samt **m2e Configurator for Groovy-Eclipse** och klicka dig igenom installationen.

## Importera alla projekt
Importera alla projekt enligt följande:

* Gå till **File** ▸  **Import…**
* Välj **Maven** ▸  **Existing Maven Projects**
* Ange din lokala sökväg till projekten som **Root Directory** som Eclipse ska leta i.
* Se till att alla projekt är ikryssade och välj **Finish**.

## Auto Value
Några projekt (idag projektet sjukersattning under intygstyper) använder sig av Googles Auto Value-verktyg, som automat-genererar java-kod vid kompilering. För att Eclipse ska känna till dessa genererade klasser krävs en manuell konfiguration av varje projekt som använder sig av Auto Value:
* Högerklicka på projektet och välj "Properties"
* Välj "Java Compiler" och kryssa i "Annotation Processing"

## Konfigurera Jetty

**TODO**: Ersätt denna gamla information med en som fungerar idag.

OBS! Fr.o.m. WC 4.1.0 (develop) krävs Jetty 9.2 eller senare

> Lägg till Run Configuration(s)
> 
> 1. Under **Help** ▸ **Install new software…** klicka **Add…** och lägg till **Run Jetty Run**, `http://run-jetty-run.googlecode.com/svn/trunk/updatesite`. Installera **Run Jetty Run Feature** och **RunJettyRun Jetty8 Support**.
> 2. Under **Run** ▸ **Run configurations…** skapa en ny **RunJettyRun**-konfiguration.
>
> Mina Intyg
>
> Följande är ett exempel för hur man konfigurerar Mina Intyg:
> 
> 1. Under fliken **Jetty**
>     * **Project** = `citizen-web`
>     * **Port** = `8088`
>     * **Context** = `/`
>     * **Additional Jetty.xml** = `<your-path>/minaintyg/web/src/main/webapp/WEB-INF/jetty-context.xml`
> 2. Under fliken **Source Monitor List**, lägg till alla modulers webjars-mappar under **Custom Scan Folder and Files**
> 3. Under fliken **Environment**, lägg till en variabel `spring.profiles.active=dev`.
> 4. Under fliken **Environment**, lägg till en variabel `minaintyg.useMinifiedJavaScript=false`.

## Konfigurera kvalitetsverktyg
För att projektens kvalitetsverktyg ska köras kontinuerligt behöver de konfigureras i Eclipse.

### Checkstyle

* Gå till **Help** ▸ **Install New Software…**
	* Klistra in `http://eclipse-cs.sf.net/update` i **Work with** fältet och tryck Enter
	* Välj **Checkstyle** och klicka dig igenom installationen.
* Gå till **Eclipse** ▸ **Preferences** ▸ **Checkstyle**
	* Klicka på **New…**
	* Välj **Type** = `External Configuration`
	* Ange **Name** = `Inera`
	* Välj `common-pom/build-tools/src/main/resources/checkstyle/checkstyle.xml` som **Location**
	* Avsluta med **OK**
	* Välj den nya konfigurationen och klicka på **Set as Default**
* För alla projekt
	* Gå till **Project** ▸ **Properties**
	* Kryssa i **Checkstyle active for this project**

### Checkstyletips

* Gå till **Project** ▸ **Properties** ▸ **Java Editor** ▸ **Save Actions**
	* Kryssa i **Enable Project Specific Settings**
	* Kryssa i **Additional Actions** och klicka på dess Configure-knapp.
	* Under fliken **Code Organizing** kryssa i **Remove trailing spaces**.
	* Gå in under de andra flikarna och klicka ur sånt du inte vill ska hända automatiskt vid save.

### JSHint

* Under **Help** ▸ **Eclipse Marketplace…**
	* Sök på **JSHint**
	* Välj **Install** av **JSHint Eclipse**
* Gå till **Eclipse** ▸ **Preferences** ▸ **JSHint**
	* Klicka i **Enable JSHint errors**
* Gå till **Eclipse** ▸ **Preferences** ▸ **JSHint** ▸ **Configuration**
	* Klicka på **Import** och välj `common-pom/build-tools/src/main/resources/jshint/.jshintrc`
* För alla projekt med JavaScript
	* Gå till **Project** ▸ **Properties** ▸ **JSHint**
	* Under **Enable JSHint for these files and folders** klicka på **Add** och lägg till att matcha `*.js` i mappen `src` och alla dess undermappar.

### CSSLint
Tyvärr finns ingen plugin för att köra CSSLint direkt i IDE:n

## Kodformatering

* Under **Eclipse** ▸ **Preferences**
	* Gå in under **Java** ▸ **Code Style** ▸ **Formatter**
		* Klicka **Import....** och välj `<tools-path>/build/dev-environment/formatters/eclipseFormatterJava.xml` (där `<tools-path>` är din lokala sökväg till tools-projektet).
	* Gå in under **Java** ▸ **Code Style** ▸ **Clean Up**
		* Klicka **Import....** och välj `<tools-path>/build/dev-environment/formatters/eclipseCleanUpJava` (där `<tools-path>` är din lokala sökväg till tools-projektet).
	* Gå in under **JavaScript** ▸ **Code Style** ▸ **Formatter**
		* Klicka **Import....** och välj `<tools-path>/build/dev-environment/formatters/ineraEclipseFrontendCodeStyle.xml` (där `<tools-path>` är din lokala sökväg till tools-projektet).

		Formatteraren för JavaScript är inte så bra som man skulle kunna önska. Bland annat respekterar den inte radbrytningar på samma sätt som formatteraren för Java gör så använd den med försiktighet.
		
	* Gå in under **XML** ▸  **XML Files** ▸ **Editor**, sätt **Line witdh** till 150, klicka för **Indent using spaces** samt sätt **Indentation size** till `2`.
	*  Gå in under **Web** ▸ **HTML Files** ▸ **Editor**, sätt **Line witdh** till 150, klicka för **Indent using spaces** samt sätt **Indentation size** till `2`.
	* Gå in under **Web** ▸ **JSP Files** ▸ **Editor**, sätt **Line witdh** till 150, klicka för **Indent using spaces** samt sätt **Indentation size** till `2`.
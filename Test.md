Test-bygget körs manuellt när utvecklarna anser att de har ett stabilt läge som behöver släppas för test. Detta kan vara resultatet av en sprint, en hotfix i produktion eller annat som behöver testas. När man gör dessa byggen måste man ange från vilken branch man ska hämta koden och även vilken version bygget ska få.

Detta bygge är betydligt mycket mer komplicerat än develop-bygget eftersom man i detta läget vill sätta versionen samt låsa versionen på alla beroenden för att få en stabil release.

Bygget triggas manuellt från Jenkins och är parametriserat. Det innebär att när man startar bygget behöver man ange ett antal parametrar som används vid bygget. Dessa är normalt sett versionen som ska byggas och vilken branch koden ska hämtas från. Vissa repositoryn har artifakter med olika release-cykler och då behöver man ange versionen för alla artifakter.

För att starta ett testbygge går man till test-tabben väljer **Build with parameters** för det projekt man vill bygga.

![Build Test](images/build-test.png)

Därefter anger man de parametrar som efterfrågas och trycker på **Build**.

![Build Mina intyg Test](images/build-test-minaintyg.png)

Därefter kommer bygget att köras enligt följande:

1. **Rensa workspacet**
	
	Som en del av bygget ändrar vi i pom-filerna. När vi börjar ett nytt bygge så kan därför pom-filerna vara "smutsiga" och därför måste vi alltid börja med ett rent workspace.

2. **Hämta den senaste koden från den angivna branchen**

	Testbygget kan användas för att bygga flera olika typer av releaser och därför behöver man ange vilken branch man ska bygga från. T.ex.
	
	* `origin/develop` om man ska bygga en sprint-release
	* `origin/release/x.x.x` om man ska bygga en release från en release-branch
	* `origin/hotfix/x.x.x` om man ska bygga en release från en hotfix-branch

3. **Uppdatera pom-filerna med den angivna versionen**
	
	Alla byggen som skapas av test-bygget lägger dessutom på `-bNN` där `NN` är det aktuella byggnumret. Det gör att vi hela tiden får unika versioner. Så om man t.ex. anger 2.0.0 som version så kommer den fulla versionen t.ex. vara 2.0.0-b12. Byggnumret är ett löpnummer som **inte** nollställs per version.
	
	* Versionsnumret sätts enligt följande:
		```
		mvn versions:set -DnewVersion=$WEBCERT_VERSION-b$BUILD_NUMBER
		```
		
	* Om projektet innehåller flera artifakter med olika livscykler, t.ex. schemas, så finns det ett bygge för varje artifakt.

4. **Lås beroenden**

	När vi gör en release vill vi alltid veta exakt vilken version våra beroenden har och därför låser vi versionerna under bygget. I våra pom-filer är versionen alltid satt till 0-SNAPSHOT för att det ska vara enkelt att utveckla men dessutom finns en motsvarande range som anger vilka versioner som är ok. Så om den senaste versionen av common som är byggd exempelvis har versionen 2.1.0-b9 och man i Webcert har angivit att rangen är `(,2.1.0]` så låser man versionen till 2.1.0-b9. Om man sedan bygger 2.1.0-b10 av common och bygger om Webcert så uppdateras versionen till den versionen. I testbygget används bara -bXX versioner.
	
	* Låsningen görs enligt följande:
		```
		mvn initialize versions:update-properties -Pbeta-only
		```

		Anledningen till att vi kör initialize här är att vi packar upp konfigurationsfiler i initialize-steget som används för att begränsa versionerna till beta-versioner.
		
	* **Observera** att vi använder properties för att definiera versionerna och att de properties som vi vill uppdatera i bygget måste anges i pom-filen under build:
		``` xml
		<plugin>
		  <groupId>org.codehaus.mojo</groupId>
		  <artifactId>versions-maven-plugin</artifactId>
		  <configuration>
		    <includeProperties>
		      common.version, intygstjanst.version
		    </includeProperties>
		    <properties>
		      <property>
		        <name>common.version</name>
		        <version>${common.version.range}</version>
		      </property>
		      <property>
		        <name>intygstjanst.version</name>
		        <version>${intygstjanst.version.range}</version>
		      </property>
		      ...
		```

5. **Bygg koden och tagga den**

	För att vi alltid ska kunna gå tillbaka till exakt den källkod som skapade ett bygge så taggar vi alltid versionen. Exempelvis kan en tag i Webcert se ut så här  `webcert-3.0.0-b1`. Taggningen görs bara om bygget lyckas.
	
	* Bygget görs enligt följande:
	
		```
		mvn install scm:tag
		```

6. **Om bygget lyckades**
	* Publicera de byggda artifakterna till [RELEASE-repot](http://repository-callistasoftware.forge.cloudbees.com/release/)
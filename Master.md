Master-bygget körs manuellt för att skapa skarpa releaser. Dessa byggen körs alltid från `master`-branchen. Dessa byggen är tänkta att vara de byggen som går ut i produktion via QA. När man gör dessa byggen måste man ange vilken version bygget ska få.

Detta bygge är betydligt mycket mer komplicerat än develop-bygget eftersom man i detta läget vill sätta versionen samt låsa versionen på alla beroenden för att få en stabil release.

Bygget triggas manuellt från Jenkins och är parametriserat. Det innebär att när man startar bygget behöver man ange ett antal parametrar som används vid bygget. Dessa är normalt sett versionen som ska byggas och vilken profil som ska användas. Vissa repositoryn har artifakter med olika release-cykler och då behöver man ange versionen för alla artifakter.

För att starta ett bygge går man till master-tabben väljer **Build with parameters** för det projekt man vill bygga.

![Build Master](images/build-master.png)

Därefter anger man de parametrar som efterfrågas och trycker på **Build**.

![Build Mina intyg Master](images/build-master-minaintyg.png)

Därefter kommer bygget att köras enligt följande:

1. **Rensa workspacet**
	
	Som en del av bygget ändrar vi i pom-filerna. När vi börjar ett nytt bygge så kan därför pom-filerna vara "smutsiga" och därför måste vi alltid börja med ett rent workspace.

2. **Hämta den senaste koden från** `master`**-branchen**

	Master-bygget används för att bygga flera olika typer av releaser och därför behöver man ange vilken branch man ska bygga från. T.ex.
	
	* `origin/release/x.x.x` om man ska bygga en release från en release-branch
	* `origin/hotfix/x.x.x` om man ska bygga en release från en hotfix-branch

3. **Uppdatera pom-filerna med den angivna versionen**
	* Versionsnumret sätts enligt följande:
		```
		mvn versions:set -DnewVersion=$WEBCERT_VERSION
		```
		
	* Om projektet innehåller flera artifakter med olika livscykler, t.ex. schemas, så körs detta kommando för respektive pom-fil.

	* Versionsnumret har följande utseende:
		```
		Skarp release: 1.0.0
                Release candidate: 1.0.0-RC1
		```

4. **Lås beroenden**

	När vi gör en release vill vi alltid veta exakt vilken version våra beroenden har och därför låser vi versionerna under bygget. I våra pom-filer är versionen alltid satt till 0-SNAPSHOT för att det ska vara enkelt att utveckla men dessutom finns en motsvarande range som anger vilka versioner som är ok. Så om den senaste versionen av common som är byggd exempelvis har versionen 2.1.0 och man i Webcert har angivit att rangen är `(,2.2)` så låser man versionen till 2.1.0. Om man sedan bygger 2.1.1 av common och bygger om Webcert så uppdateras versionen till den versionen.
	
	* Låsningen görs enligt följande:
		```
		mvn versions:update-properties
		```
		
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

5. **Bygg koden**

	**Observera** att Jenkins inte taggar byggen som den gör i test-bygget. Anledningen till det är att releasen görs som en del av release-förfarandet i Git-flow (se [Bygga release](Bygga-release)) och därför behöver vi inte sätta någon tag här.	
	
	* Bygget görs enligt följande:
	
		```
		mvn install -U
		```

6. **Om bygget lyckades**
	* Publicera de byggda artifakterna till [RELEASE-repot](http://repository-callistasoftware.forge.cloudbees.com/release/)

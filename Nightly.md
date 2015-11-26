Nightly-bygget körs varje natt och syftet är att köra FitNesse-tester och analysera kodkvalitet i form av Checkstyle och Sonar. Dessutom används bygget för att verifera att riktiga byggen fungerar. Det nattliga bygget körs på samma sätt som test-bygget med den skillnaden att den publicerar byggena som alpha-releaser och publiceras till snapshot-repositoryt. Dessa releaser publiceras bara om bygget går bra och kan därför hämtas av dem som vill ha tillgång till det senaste som i någon mån kan anses vara "stabilt".

Detta bygge är betydligt mycket mer komplicerat än develop-bygget eftersom man i detta läget vill sätta versionen samt låsa versionen på alla beroenden för att få en stabil release. Bygget fungerar på samma sätt som Test-bygget men eftersom det här bygget går varje natt så anges de parametrar som behöver direkt i konfigurationen.

Bygget körs enligt följande:

1. **Rensa workspacet**
	
	Som en del av bygget ändrar vi i pom-filerna. När vi börjar ett nytt bygge så kan därför pom-filerna vara "smutsiga" och därför måste vi alltid börja med ett rent workspace.

2. **Hämta den senaste koden från** `develop`**-branchen**

3. **Uppdatera pom-filerna med den angivna versionen**
	
	Vilken version bygget får anges i konfigurationen. Till skillnad från test-bygget så anger man inte versionen som en parameter eftersom de nattliga byggena körs automatiskt. Därför måste man uppdatera versionsnumret manuellt i byggkonfigurationen när man påbörjar arbetet med en ny release. Förutom versionen man bygger så lägger vi även på `-aNN` där `NN` är det aktuella byggnumret. Det gör att vi hela tiden får unika versioner. Så om man t.ex. anger 2.0.0 som version så kommer den fulla versionen t.ex. vara 2.0.0-a12. Byggnumret är ett löpnummer som **inte** nollställs per version.
	
	* Versionsnumret sätts enligt följande:
		```
		mvn versions:set -DnewVersion=2.0.0-a$BUILD_NUMBER
		```
		
	* **Observera** att detta måste uppdateras när vi börjar jobba med nästa version.
	
	* Om projektet innehåller flera artifakter med olika livscykler, t.ex. schemas, så körs detta kommando för respektive pom-fil.

4. **Lås beroenden**

	När vi gör en release vill vi alltid veta exakt vilken version våra beroenden har och därför låser vi versionerna under bygget. I våra pom-filer är versionen alltid satt till 0-SNAPSHOT för att det ska vara enkelt att utveckla men dessutom finns en motsvarande range som anger vilka versioner som är ok. Så om den senaste versionen av common som är byggd exempelvis har versionen 2.1.0-a9 och man i Webcert har angivit att rangen är `(,2.1.0]` så låser man versionen till 2.1.0-a9. Om man sedan bygger 2.1.0-a10 av common och bygger om Webcert så uppdateras versionen till den versionen. I nightly-bygget används bara -aXX versioner.
	
	* Låsningen görs enligt följande:
		```
		mvn initialize versions:update-properties -Palpha-only
		```

		Anledningen till att vi kör initialize här är att vi packar upp konfigurationsfiler i initialize-steget som används för att begränsa versionerna till alpha-versioner.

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

5. **Bygg koden enligt följande**
	
	```
	mvn checkstyle:check install -U
	```
6. **Deploy till test**
        Om det är Intygstjänsten, Webcert, Privatläkarportalen, eller Mina intyg som byggdes så deployas den producerade war-filen till testmiljöerna hos NMT. Detta sker via
        ```
        ansible-playbook -i hosts_test deploy.yml
        ```
7. **Kör FitNesse-testerna**

	Fitnesse testas mot de nydeployade testmiljöerna hos NMT.

8. **Om bygget lyckades**
	* Publicera de byggda artifakterna till [SNAPSHOT-repot](https://build-inera.nordicmedtest.se/nexus/content/repositories/nightly/)
	* Bygg om andra projekt som är beroende av det aktuella projektet

9. **Om bygget misslyckades**
	* Skicka mail till alla utvecklarna
För att bygga alla projekt använder vi Jenkins. Genom att använda ett automatiserat bygge får utvecklarna snabb feedback och dessutom minimeras risken för fel.

* **Develop**

	Develop-bygget används för att bygga koden automatiskt direkt efter att ny kod pushats till `develop`-branchen. Syftet med detta bygge är att ge utvecklarna direkt feedback om att någonting gått fel samt att publicera snapshot-byggen av koden som gör att man som utvecklare endast behöver plocka ut just de repositoryn som man är intresserad av och låta resten hämtas från ett centralt Maven repository.
	
	[Mer detaljer…](Develop)

* **Nightly**
	
	Nightly-bygget körs varje natt och syftet är att köra FitNesse-tester och analysera kodkvalitet i form av Checkstyle, Findbugs och Sonar. Dessutom används bygget för att verifera att riktiga byggen fungerar. Det nattliga bygget körs på samma sätt som test-bygget med den skillnaden att den publicerar byggena som alpha-releaser och publiceras till snapshot-repositoryt. Dessa releaser publiceras bara om bygget går bra och kan därför hämtas av dem som vill ha tillgång till det senaste som i någon mån kan anses vara "stabilt".
	
	[Mer detaljer…](Nightly)

* **Test**

	Test-bygget körs manuellt när utvecklarna anser att de har ett stabilt läge som behöver släppas för test. Detta kan vara resultatet av en sprint, en hotfix i produktion eller annat som behöver testas. När man gör dessa byggen måste man ange från vilken branch man ska hämta koden och även vilken version bygget ska få.
	
	[Mer detaljer…](Test)

* **Master**
	
	Master-bygget körs manuellt för att skapa skarpa releaser. Dessa byggen körs alltid från `master`-branchen. Dessa byggen är tänkta att vara de byggen som går ut i produktion via QA. När man gör dessa byggen måste man ange vilken version bygget ska få.
	
	[Mer detaljer…](Master)

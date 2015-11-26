Develop-bygget används för att bygga koden automatiskt direkt efter att ny kod pushats till `develop`-branchen. Syftet med detta bygge är att ge utvecklarna direkt feedback om att någonting gått fel samt att publicera snapshot-byggen av koden som gör att man som utvecklare endast behöver plocka ut just de repositoryn som man är intresserad av och låta resten hämtas från ett centralt Maven repository.

Bygget triggas av en webhook från GitHub som säger att kod har pushats och därefter körs bygget enligt följande:

1. **Hämta den senaste koden från** `develop`**-branchen**
2. **Bygg koden enligt följande**

	```
	mvn clean install -U
	```
	
3. **Om bygget lyckades**
	* Publicera de byggda artifakterna till [SNAPSHOT-repot](https://build-inera.nordicmedtest.se/nexus/content/repositories/snapshots/)
	* Bygg om andra projekt som är beroende av det aktuella projektet

4. **Om bygget misslyckades**
	* Skicka mail till de utvecklarna som publicerat ändringar i det git repository sedan senaste lyckade körningen
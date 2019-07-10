Denna sida beskriver hur man konfigurerar [IntelliJ IDEA](https://www.jetbrains.com/idea) för att arbeta med alla projekt. Innan man försöker konfigurera IntelliJ bör man ha gått igenom de allmäna instruktionerna kring att sätta upp [utvecklingsmijön](Utvecklingsmiljö).

## Skapa ett projekt
För att skapa ett projekt att jobba med i IntelliJ öppnar man helt enkelt upp en av projektets gradle-filer genom att välja 

* **File ▸ New ▸ Project...**
* Välj sedan **Empty Project**. 
* Klicka på **Next**
* Fyll i projektets namn samt var projektet ska ligga. Förslagsvis lan det ligga i samma katalog dit du har mha av Git klonat alla repositories.
* Klicka på **Finish**
* Säkerställ rätt Java SDK **File ▸ Project structure ▸ Project settings ▸ Project SDK**




### Importera projekt
Lägg till övriga projekt genom att välja **File -> New -> Module from Existing Sources...** Därefter pekar man ut gradle-filen för respektive projekt, ett i taget, och trycker sig igenom guiden med standardvärden genom att trycka **Next** och **Finish**. (Eventuellt vill du välja inställningen _Use gradle 'wrapper' task configuration_)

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
* När modulen byggs nästa gång (Vilket kan triggas med "Rebuild module ...") kommer IDEA att skapa en klasserna, se `build/generated` katalogen.

# Konfigurera kvalitetsverktyg
För att projektens kvalitetsverktyg ska köras kontinuerligt behöver de konfigureras i IntelliJ.

## Checkstyle

* Under **Intellij IDEA** ▸ **Preferences** ▸ **Plugins**
	* Sök på **Checkstyle-IDEA**
	* Välj **Install plugin**
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Other Settings** ▸ **CheckStyle**
	* Lägg till en ny konfiguration och välj `gradle-intyg-plugin/src/main/resources/checkstyle/checkstyle.xml`. Du kan behöva ändra Checkstyle version till >=7 för att det ska fungera.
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

* Under **Intellij IDEA** ▸ **Preferences** ▸ **Editor** ▸ **Code Style**
	* Klicka på det lilla kugghjulet till höger om dropdown-fältet för Scheme.
	* Välj **Import Scheme** ▸ **IntelliJ IDEA code style XML**
	* Ange `<tools-path>/buildTools/dev-environment/settings/inera-intellij-settings.xml` som sökväg till filen som innehåller inställningarna för kodformatering (`<tools-path>` är din lokala sökväg till tools-projektet).
	* Klicka OK
	* Välj **IneraStyle** under **Scheme**
* Gå till **Intellij IDEA** ▸ **Preferences** ▸ **Editor** ▸ **Code Style**
        * Kryssa i **Enable EditorConfig support**

## Licens-header
Licens-header kommer att kontrolleras av checkstyle. För att få hjälp av IntelliJ att automatiskt lägga till rätt header kan du göra följande:

* Öppna **Intellij IDEA** ▸ **Preferences** ▸ **Plugins**
* Se till att plugin “Copyright” är installerad.
* Under “Editor ▸ Copyright ▸ Copyright Profiles”: Lägg till en profil med följande innehåll:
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
* Under “**IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **Copyright**  ▸ **Default project copyright:**”: Välj den nya profilen.
* Apply

## File Encodings
### Generellt
* Under **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Global Encoding**
	* Välj **UTF-8**
* Under **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Project Encoding**
	* Välj **UTF-8**

### Encoding för Java propertiesfiler
Java API deklarerar att metoden `load(InputStream)` och store(OutputStream, String) i klassen java.util.Properties ska använda ISO-8859-1 som encoding för input/output stream. 

* Gå till **IntelliJ IDEA** ▸ **Prefererences** ▸ **Editor** ▸ **File Encodings** ▸ **Default encoding for properties files**
* Välj **ISO-8859-1**

# Debugging

För enkelhetens skull så rekommenderas att applikationer som ska debuggas startas med gradle wrapper som i enlighet med anvisningarna för applikationen ifråga, exempelvis:

`$ ./gradlew appRunDebug`

Sedan används "**Run** ▸ **Attach to process...**" för att välja den aktuella applikationen som ska debuggas.

För spring-boot applikationer finns inbyggt stöd för att köra och debugga direkt från IntelliJ.


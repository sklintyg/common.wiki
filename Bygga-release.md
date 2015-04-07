Projektet använder Git flow som metodik för att bygga sina releaser. Git flow är en metodik som tydliggör hur man jobbar med brancher på ett strukturerat sätt. Dokumentationen nedan förutsätter att du har koll på vad Git flow är så om du inte har det så läs igenom följande artikel först [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).

Git flow kräver inte att du har några speciella verkyg installerade men för att underlätta arbetet bör du installera en git extension som heter git-flow och konfigurera den i dina repositoryn. Mer information om det verktyget hittar du under [Utvecklingsmiljö](Utvecklingsmiljö). Denna dokumentation förutsätter att du har git-flow installerat och konfigurerat.

## Releasetyper

Det finns flera olika typer av releaser som vi gör för våra projekt och de görs på lite olika sätt:

1. **Sprint-release**
	Sprint-releaser släpps varannan veckan inför en sprint-demo och är projektets leverabler från varje sprint.
	
2. **Test-release**
	När en version börjar bli funktionskomplett och allt som återstår för att skapa en release som ska släppas till produktion är test och att fixa eventuella buggar som hittas i testerna så tar man fram en test-release. 
	
3. **Riktig release**
	När alla tester är klara, alla buggar är avklarade och allt är klart för produktionssättning tar man fram en riktig release.
	
4. **Hotfix-release**
	När någonting behöver lagas i produktion och man inte kan vänta på nästa ordinarie release så gör man en hotfix-release. 
	
Alla dessa releaser görs på lite olika sätt och beskrivs nedan.

### Sprint-release

En Sprint-release byggs direkt från `develop`-branchen med Jenkins.

1. Se till att alla utvecklare har pushat all kod som ska med till `develop`-branchen och att alla tester, inklusive FitNesse, går grönt.

2. Starta ett testbygge i Jenkins och ange `origin/develop` som branch och 2.0.0 som version. Mer information om hur du startar ett testbygge i Jenkins hittar du [här](Test).

### Test-release

En Test-release gör man när man börjar göra sig redo för att släppa en version till produktion. På Git flow språk så brukar man tala om att skapa en release-branch och det är även vanligt att man pratar om "Prepare for release". En Test-release görs med hjälp av git-flow samt Jenkins.

1. Se till att alla utvecklare har pushat all kod som ska med till `develop`-branchen och att alla tester, inklusive FitNesse, går grönt.

2. Använd git-flow för att skapa en ny branch för releasen.

	```
	$ git flow release start v2.0.0
	$ git push origin release/v2.0.0
	```
	
3. Starta ett testbygge i Jenkins och ange `origin/release/v2.0.0` som branch och 2.0.0 som version. Mer information om hur du startar ett testbygge i Jenkins hittar du [här](Test).

4. När testrapporterna kommer in så fixas alla buggar direkt i release/v2.0.0 branchen och om man vill kan man upprepa steg 3 ovan för att skapa nya byggen till testarna tills koden är stabil. Dessa buggfixar kommer automatiskt att mergas tillbaka till develop-branchen när man gör ett riktigt bygge senare men om det drar ut på tiden kan man merga under tiden.

    ```
    $ git checkout develop
    $ git merge release/v2.0.0
    $ git push origin develop
    ```

5. När man tar ut en test-release görs det för att förbereda inför en stundande release och allt i *sista-stund-arbete* görs enligt punkt 4. För att `develop`-branchen ska kunna arbeta vidare med kommande versioner behöver de versionsnummer i de nattliga byggena uppdateras så att artifakter med korrekt byggnummer pushas till Jenkins snapshot repository varje natt.

     Gå till [nightly-tabben](https://callistasoftware.ci.cloudbees.com/view/Intyg%20(nightly)) och, för varje jobb, välj **Configure**. Ifall ett bygge har version 2.1.0 satt i sin konfiguration så ska det sättas till det nya versionsnumret, t.ex. 2.2.0.
     
     ![Configuration Before Release Branch](images/build-nightly-change-version-2.1.0.png)
     ![Configuration After Release Branch](images/build-nightly-change-version-2.2.0.png)
 
6. Klar


### Riktig release

Det normala flödet när man skapar en riktig release är att man först skapar en test-release enligt ovan för att genomgå en test-cykel. Om man inte har gjort det så måste man åtminstone göra steg 1 och 2 innan man kan skapa en riktig release. Därefter är det enkelt att skapa en riktig release:

1. Se till att du har skapat en Test-release enligt steg 1-2 ovan och att alla buggar är fixade och att alla tester, inklusive FitNesse, går grönt.

2. Se även till att den sista Test-releasen kan installeras och fungerar i QA.

3. Använd git-flow för att slutföra releasen.

	```
	$ git flow release finish v2.0.0
	$ git push origin master    #push current HEAD to remote master branch
	$ git push origin v2.0.0    #push tag to remote
	$ git push origin develop   #push current HEAD to remote develop branch
	```

4. Starta ett masterbygge i Jenkins och ange 2.0.0 som version. Mer information om hur du startar ett masterbygge i Jenkins hittar du [här](Master).
	
5. Installera bygget i QA och verifera att allt fungerar.

	I det här läget ska ingenting gå fel. Om man har testat väl och även provkört den sista Test-releasen så ska den här kontrollen vara en formallitet. Om något trots det går fel så är 2.0.0 förbrukad och då måste man göra en 2.0.1 och det görs då som en hotfix enligt nedan.
	
6. Planera driftsättning.

### Hotfix release

En Hotfix-release är precis som en riktig release med den skillnaden att istället för att utgår från `develop`-branchen så utgår man från `master`-branchen.

1. Använd git-flow för att skapa en ny branch för hotfixen.

	```
	$ git flow hotfix start v2.0.1
	$ git push origin hotfix/v2.0.1
	```

2. Arbeta i `hotfix/v2.0.1`-branchen och fixa de fel som behöver fixas. Se till att alla är pushat och att alla tester, inklusive FitNesse, går grönt.

3. Starta ett testbygge i Jenkins och ange `origin/hotfix/v2.0.1` som branch och 2.0.1 som version. Mer information om hur du startar ett testbygge i Jenkins hittar du [här](Test).

4. Verifiera att allt fungerar och upprepa steg 2-3 till hotfixen känns bra. Se även till att den sista Test-releasen kan installeras och fungerar i QA.

5.  Använd git-flow för att slutföra hotfix-releasen.

	```
	$ git flow hotfix finish v2.0.1
	$ git push origin master // TODO: Vad är korrekt syntax
	$ git push origin develop // TODO: Vad är korrekt syntax
	```

6. Starta ett masterbygge i Jenkins och ange 2.0.1 som version. Mer information om hur du startar ett masterbygge i Jenkins hittar du [här](Master).
	
7. Installera bygget i QA och verifera att allt fungerar.
	
8. Planera driftsättning.
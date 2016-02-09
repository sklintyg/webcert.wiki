Här hittar du en genomgång av viktiga koncept för att kunna utveckla i webcerts frontend. Du förutsätts vara utvecklare och känna till hur angularJS fungerar och är uppbyggt.  Tyngdpunkten ligger på att översiktligt beskriva de egenutvecklade koncept vi adderar ovanpå angularJS ramverk kring hantering av modeller och komponenter som används vid författande av intyg.
 
## Ramverk & Verktyg
Frontend i webcert är baserad på ramverken

* angularjs
* angular-ui-bootstrap
* angular-ui-router
* bootstrap
* jquery
* momentjs

Beroendet till dessa hanteras som övriga mavendependencies via [webjars](webjars) och deras källkod är därför inte incheckade i projekten.

I [byggprocessen](#byggprocess) används flera verktyg ur ekosystemet kring NodeJS såsom 

* Grunt
* Karma
* Jasmine
* Protractor

Dessa laddas ner och installeras av maven under bygget och behövs alltså inte installeras för att bygga och starta systemet. För att använda vissa funktioner (`grunt server`, `grunt test` etc) vid utveckling är det dock bra att installera aktuell version av NodeJS och grunt-cli lokalt på maskinen.

## Komponenter i webcert

I Webbläsaren är koden skiktad enligt bilden nedan, där varje komponenttyp har ett eget syfte och ansvarsområde. Det som skiljer applikationen från en standard angular app är framförallt tillägget av koncepten

* [Proxies](Proxies)
* [ViewStates](ViewStates)
* [Models](Modeller)
![Komponenter i webcert](images/webcert-components.gif)



## Kodstruktur
Vi arbetar för att ha klientkod grupperad per feature/funktion även om det inte är konsekvent genom hela kodbasen och för alla projekt. Detta enligt best practice i större projekt för att öka graden av separation/modularisering och göra det enklare att återanvända och navigera i koden.
Klientkoden som används i webcert ligger distribuerad i tre olika repositories:

###webcert/web

Här återfinns dels startsidor (jsp) för applikationen samt klientresurser som hanterar webcerts struktur i helhet - menysystem, navigation och funktionalitet - som inte är intygsrelaterat.

![webcert-web-codestructure](images/webcert-web-codestructure.png)

Den resulterande WAR filen för webcert innehåller förutom resurserna i src/main/resources även en genererad minifierad och sammanslagen fil **app.min.js** - innehållande alla js + templates som utgör modulen. I en produktionsmiljö är det endast denna fil samt css filen som laddas för webcerts kärnfunktioner, men i en dev miljö vill man ofta i debugsyfte ha de ominifierade och enskilda komponenterna att ladda var för sig (vilket är default).


###common
Intygsrelaterad klientkod för funktioner som är gemensam för **alla** intygstyper (signera, makulera och kopiera intyg etc) ligger under:

`/web/src/main/resources/META-INF/resources/webjars/common/webcert`

![webcert app kod](images/webcert-common-codestructure.png)

Koden är uppdelad efter feature, och i roten återfinns 

* `messages.js` Innehåller generella resourcekeys som används i hela applikationen och för alla intygstyper.
* `module.js` Definition av modulen.
* `module-deps.json` (genererad fil) Definerar all runtime dependencies som modulen har.
* `templates.js` (genererad fil) Innehåller templateCache entries för alla .html templates som finns under features ktalogerna.

De genererade filerna ligger inte under src utan genereras under target. I jar-filen som skapas av mavenbygget slås src och target mapparna samman och filstrukturen blir som ovan.

###intygsmoduler
Syftet med modulsystemet och dess intygsmoduler är att "host-applikationer" som Mina Intyg, Webcert och Intygstjänsten inte skall ha kännedom om intygsspecifik information - och all kod (både back/frontend) som hanterar ett visst intyg ligger samlat i respektive modul i intygstypsrepot. Detta för att fortlöpande kunna lägga till och förändra intygstyper utan att för den skull behöva förändra webcert. Alla intygsmoduler realiserar därför funktionaliteten som krävs för att visa, skapa och editera utkast av intygstypen. Se även under [intygstypers wiki](https://github.com/sklintyg/intygstyper/wiki/Intygstyper---modulsystem) för vidare förklaring.

Varje intygstyp är en egen maven modul i intygstyper repot. Webcert-klientdelar har där ett eget sourcetree i respektive modul, exempelvis [ts-diabetes](https://github.com/sklintyg/intygstyper/tree/develop/ts-diabetes)
 
`/ts-diabetes/src/main/resources/META-INF/resources/webjars/ts-diabetes/webcert`

![intygstyp ts-diabetes exempel](images/intygstyp-ts-diabetes-codestructure.png)


Bygget av varje intygstyp i intygstyper resulterar i en `jar` som innehåller både backend och frontenddelarna där statiska frontendresurser är strukturerade enligt [webjar](#Webjars)). Webcertdelarna för ett intyg (i exemplet ts-diabetes men samma princip för andra typer) återfinns under (jar)/META-INF/resources/webjars/ts-diabetes/**webcert**. 
Motsvarande finns en **/minaintyg** katalog enligt samma mönster som hanterar visning av ett intyg i Mina Intyg.

Fil | Innehåll
---|---------
/css/                   | innehåller en fil med modulspecifik css tillägg och overrides
module-deps.json       | (genererad fil) json som listar alla ingående dependencies (js) som modulen innehåller
module.js              | Angular module definition av intygsmodulen
template.js            | (genererad fil)  templateCache entries för alla vy-templates som finns i modulen.
views/                 |rotkatalog för alla resurser i modulen, grupperade per feature
views/intyg            |resurser som möjliggör visning av intyg
views/utkast           |resurser som möjliggör skapande och editering av utkast

Som i common skapas även här de genererade filerna under target och hamnar i jar-filen enligt filstrukturen ovan.

Vid lokal utveckling är det praktiskt att serva o-minifierade/ej sammanslagna resurser för att underlätta debugging mm. Valet av laddningstyp styrs av [feature](#Features) `jsMinified` men kan även styras av env flaggan `webcert.useMinifiedJavaScript` när man startar tex

`webcert/web> mvn jetty:run -Dwebcert.useMinifiedJavaScript=true`

## Byggprocess
Alla projekten byggs huvudsakligen av Maven men för att dra nytta av NodeJS baserade verktyg används det mer klientorienterade byggverktyget [Grunt](http://gruntjs.com) vid processandet av klientkod. Maven trigger Grunt-tasks under byggsteget _generate-resources_ via mavenpluginen [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin).

Den resulterande jar artefakten för en intygsmodul innehåller förutom resurserna i src även en genererad minifierad och sammanslagen fil **module.min.js** som innehåller _alla_ js + templates som utgör modulen. I en produktionsmiljö är det endast denna fil samt css filen som laddas för en modul men i en dev miljö vill man i debugsyfte ha de ominifierade och enskilda komponenterna att ladda var för sig. 

Turnaround tiden vid klientutveckling kan vara ganska stor vid ändringar av tex kod i intygsprojektet (Bygga intygsprojektet, bygga webcert, starta om jetty etc). För att undvika detta finns en Grunt task uppsatt (kräver att du installerar Node och grunt lokalt)  Genom att i katalogen `webcert/web` köra:

`$> grunt server`

startas en proxyserver som fångar upp, processar och servar lokala ändringar direkt. För att surfa via proxyn kör man webcert som vanligt, men med port `9089` istället för `9088` typ

`http://localhost:9089/welcome.jsp` 

### Tester
Enhetstester av klientkod körs vid bygget mha. Jasmine / Karma. Dessa körs under testfasen av maven men kan också köras enskilt med `grunt test` i lämplig katalog.
    

## Modulsystem - Bootstrapping av appen
Funktionalitet som är intygsspecifik finns under respektive intygs modulprojekt. Detta återspeglas även i hur applikationen laddar resurser i runtime.

![resursladdning i webcert](images/resourceloading-webcert.png)

Intygsmodulsystemet påverkar även hur appen initialiseras i runtime, eftersom det inte är hårdkodat vilka [intygsmoduler](#intygsmoduler) som finns tillgängliga i runtime så laddas dessa dynamiskt till skillnad från att statiskt importera `<script src=...` i sidan. Initialiseringen av webcert appen och modulladdningen hanteras av `/webcert/web/src/main/webapp/app/app.js` enligt följande:

![bootstrapping](images/bootstrapping-webcert.png)
 
Som man kan se av ovanstående är det en ganska komplex process för en icke-minifierad konfiguration jämfört med en "prod" lik miljö. I stort sett görs samma process av grunt-tasks under bygget för att skapa **.min.js** filerna, 

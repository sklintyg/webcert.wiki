## Ramverk & Verktyg
Frontend i webcert är baserad på ramverken

* angularjs (1.2.27)
* angular-ui-bootstrap (0.11.2)
* angular-ui-router (0.2.13)
* bootstrap (3.1.1)
* jquery (1.9.0)
* momentjs (2.7.0)

Beroendet till dessa hanteras som övriga mavendependencies via [webjars](webjars) och deras källkod är därför inte incheckade i projekten.

I [byggprocessen](Byggprocess) används flera verktyg ur ekosystemet kring NodeJS såsom 

* Grunt
* Karma
* Jasmine
* Protractor

Dessa laddas ner och installeras av maven under bygget och behövs alltså inte installeras för att bygga och starta systemet.

## Komponenter i webcert
![Komponenter i webcert](images/webcert-components.gif)
Det som skiljer applikationen från en standard angular app är tillägget av proxies, ViewStates samt Models som förklaras senare.

## Kodstruktur
Generellt sett är koden grupperad per feature/funktion. Detta enligt best practice i lite större projekt för att öka graden av separation/modularisering och göra det enklare att återanvända och navigera koden.
Klientkoden som används i webcert ligger distribuerad i tre olika repositories:

###webcert/web


Appens huvudsakliga kod ligger under `/webcert/web/src/main/webapp/app`

###common
(OBS: WEBCERT-2124 kommer flytta all klientkod från common till resp applikations repo, så detta är under förändring)

Webcert klientkod som är gemensam för *alla* intygstyper ligger under

`/web/src/main/resources/META-INF/resources/webjars/common/webcert`

![webcert app kod](images/webcert-common-codestructure.png)

Koden är uppdelad efter feature, och i roten återfinns 

* `messages.js` Innehåller generella resourcekeys som används i hela applikationen och för alla intygstyper.
* `module.js` Definition av modulen.
* `module-deps.json` Definerar all runtime dependencies som modulen har.
* `templates.js` (genererad fil) Innehåller templateCache entries för alla .html templates som finns under features ktalogerna.

###intygstyper
Syftet med uppdelningen webcert/intygstyper är att webcert inte skall behöva ha kännedom om intygsspecifik information och all kod (både back/frontend) som hanterar ett visst intyg ligger samlat i respektive modul i intygstypsrepot. Alla intygsmoduler realiserar funktionaliteten som krävs för att visa intyg samt skapa/editera utkast av intygstypen.

Varje intygstyp är en egen maven modul in intygsrepositoriet. Webcert-klienddelar har där ett eget sourcetree i respektive modul exempelvis [ts-diabetes](https://github.com/sklintyg/intygstyper/tree/develop/ts-diabetes)
 
`/ts-diabetes/src/main/resources/META-INF/resources/webjars/ts-diabetes/webcert`

![intygstyp ts-diabetes exempel](images/intygstyp-ts-diabetes-codestructure.png)



Bygget av varje intygstyp i intygstypsrepot resulterar i en jar som innehåller både backend och frontenddelarna där statiska frontendresurser är strukturerade enligt [webjar](#Webjars)). Webcertdelarna för ett intyg (i exemplet ts-diabetes men samma princip för andra typer) återfinns under (jar)/META-INF/resources/webjars/ts-diabetes/**webcert**. 
Motsvarande finns en **/minaintyg** katalog enligt samma mönster som hanterar visning av ett intyg i Mina Intyg.

Fil | Innehåll
---|---------
/css/                   | innehåller en fil med modulspecifik css tillägg och overrides
module-deps.json       | json som listar alla ingående dependencies (js) som modulen innehåller
module.js              | Angular module definition av intygsmodulen
template.js            | (genererad fil)  templateCache entries för alla vy-templates som finns i modulen.
views/                 |rotkatalog för alla resurser i modulen, grupperade per feature
views/intyg            |resurser som möjliggör visning av intyg
views/utkast           |resurser som möjliggör skapande och editering av utkast
 
Vid lokal utveckling är det praktiskt att serva o-minifierade/ej sammanslagna resurser för att underlätta debugging mm. Valet av laddningstyp styrs av [feature](#Features) `jsMinified` men kan även styras av env flaggan `webcert.useMinifiedJavaScript` när man startar tex

`webcert/web> mvn jetty:run -Dwebcert.useMinifiedJavaScript=true`

## Byggprocess
Alla projekten byggs huvudsakligen av Maven, men för att dra nytta av NodeJS baserade verktyg används det mer klientorienterade byggverktyget [Grunt](http://gruntjs.com). Maven trigger Grunt-tasks under byggsteget _generate-resources_ via mavenpluginen [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin).

### Webjars
Istället för att ha källkod för klientkod (angular/bootstrap/intygstyper etc) incheckade använder vi oss av [webjars](http://www.webjars.org/) för kunna att hanterade klientresurs beroenden med hjälp av maven ex.

```xml
<dependency>
  <groupId>org.webjars</groupId>
  <artifactId>angular-ui-bootstrap</artifactId>
</dependency>
```
Via Spring MVC's Resourceservlet servas resurser direkt från webjarfilerna till klienten. Under Mavenbygget packas de också upp till _webjardependencies_ för att köra js tester.

### Intygstyper
Den resulterande jar artefakten för en intygstyp innehåller förutom resurserna i src även en genererad minifierad och sammanslagen fil **module.min.js** som innehåller _alla_ js + templates som utgör modulen. I en produktionsmiljö är det endast denna fil samt css filen som laddas för en modul men i en dev miljö vill man i debugsyfte ha de ominifierade och enskilda komponenterna att ladda var för sig. 



    
## Egenutvecklade koncept
### Modulsystem
moduleentrypoints, laddningen av clientsideresurser baserat på det.
### Modeller
(ha med stephens skisser från presenation)
### ViewState
Gå igenom syftet och hierarki
### Proxies
kort om varför/hur
### Features
Varför/hur och var det används (referera till conflucene dok)
## Authentication & Authorization
-olika sätt att logga in (att det ligger utanför)
Roller-Previlegier (referera till confluence)


## Bootstrapping
getUser().laddamodulcontribs.bootstrap angular init beskrivning

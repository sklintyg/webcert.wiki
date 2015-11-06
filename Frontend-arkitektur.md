## Ramverk & Verktyg
Frontend i webcert är baserad på ramverken

* angularjs (1.2.27)
* angular-ui-bootstrap (0.11.2)
* angular-ui-router (0.2.13)
* bootstrap (3.1.1)
* jquery (1.9.0)
* momentjs (2.7.0)

Beroendet till dessa hanteras som övriga mavendependencies via [webjars](webjars) och deras källkod är därför inte incheckade i projekten.

I [byggprocessen](Byggprocess) används flera verktyg ur NodeJS ekosystemet såsom Grunt, Karma, Protractor mm. Dessa laddas ner och installeras av maven under bygget och behövs alltså inte installeras för att bygga och starta systemet.

## Komponenter i webcert
![Komponenter i webcert](images/webcert-components.gif)
Det som skiljer applikationen från en standard angular app är tillägget av proxies, ViewStates samt Models som förklaras senare.

## Kodstruktur
Generellt sett är koden grupperad per feature/funktion. Detta enligt best practice i lite större projekt för att öka graden av separation/modularisering och göra det enklare att återanvända och navigera koden.
Klientkoden som används i webcert ligger distribuerad i tre olika repositories:

###webcert
Appens huvudsakliga kod ligger under `/webcert/web/src/main/webapp/app`

###common
(OBS: WEBCERT-2124 kommer flytta all klientkod från common till resp applikations repo, så detta är under förändring)

Klientkod som är gemensam för *alla* intygstyper ligger under
`/web/src/main/resources/META-INF/resources/webjars/common/webcert`

###intygstyper
Varje intygstyp har ett eget sourcetree under `<intygstyp>/src/main/resources/META-INF/resources/webjars/` exempelvis 
`/fk7263/src/main/resources/META-INF/resources/webjars/fk7263/webcert`

Syftet med uppdelningen webcert/intygstyper är att webcert inte skall behöva ha kännedom om intygsspecifik information och all kod som hanterar ett visst intyg ligger samlat i respektive modul i intygstypsrepot. Alla intygsmoduler realiserar funktionaliteten som krävs för att visa intyg samt skapa/editera utkast av intygstypen.

## Byggprocess
Alla projekten byggs huvudsakligen av Maven, men för klientspecifika byggsteg används det mer klientorienterade byggverktyget [Grunt](http://gruntjs.com). Maven trigger Grunt under byggsteget _generate-resources_ via mavenpluginen [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin).

### Intygstyper
Bygget av varje intygstyp i intygstypsrepot resulterar i en jar som innehåller både backend och frontenddelarna (strukturerade enligt [webjar](#Webjars)). Webcertdelarna för ett intyg (i exemplet ts-diabetes men samma princip för andra typer) återfinns under (jar)/META-INF/resources/webjars/ts-diabetes/**webcert**. Motsvarande finns en **/minaintyg** katalog enligt samma mönster som hanterar visning av ett intyg i Mina Intyg.

Fil | Innehåll
---|---------
/css/                   | innehåller en fil med modulspecifik css tillägg och overrides &lt;intygstyp&gt;.css
module-deps.json       | json som listar alla ingående dependencies (js) som modulen innehåller
module.js              | Angular module definition av intygsmodulen
**module.min.js**      | (genererad fil) Sammanslagen och minifierad version av module.js + alla filer uppräknade module-deps.json. I en prod miljö är det endast denna + css filen ovan som behövs laddas för modulen. Vid utveckling sker en mer finkorning laddning av alla resurser (beskrivs under modulsystem nedan)
template.js            | (genererad fil)  templateCache entries för alla vy-templates som finns i modulen.
views/                 |rotkatalog för alla resurser i modulen, grupperade per feature
views/intyg            |resurser som möjliggör visning av intyg
views/utkast           |resurser som möjliggör skapande och editering av utkast
 
Vid lokal utveckling är det praktiskt att serva o-minifierade/ej sammanslagna resurser för att underlätta debugging mm. Valet av laddningstyp styrs av [feature](#Features) `jsMinified` men kan även styras av env flaggan `webcert.useMinifiedJavaScript` när man startar tex

`webcert/web> mvn jetty:run -Dwebcert.useMinifiedJavaScript=true`

### Webjars
Istället för att ha källkod för klientkod (angular/bootstrap/intygstyper etc) incheckade använder vi oss av [webjars](http://www.webjars.org/) för kunna att hanterade klientresurs beroenden med hjälp av maven ex.

```xml
<dependency>
  <groupId>org.webjars</groupId>
  <artifactId>angular-ui-bootstrap</artifactId>
</dependency>
```
Via Spring MVC's Resourceservlet servas resurser direkt från webjarfilerna till klienten. Under Mavenbygget packas de också upp till _webjardependencies_ för att köra js tester.
    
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

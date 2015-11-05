Webcert och intygsmodulerna byggs med Maven, men för klientspecifika byggsteg används det mer klientorienterade byggverktyget [Grunt](http://gruntjs.com). Maven trigger Grunt under byggsteget _generate-resources_ via mavenpluginen [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin).

Varje intygstyp har ett eget sourcetree under `<intygstyp>/src/main/resources/META-INF/resources/webjars/` exempelvis 
`/fk7263/src/main/resources/META-INF/resources/webjars/fk7263/webcert`

Syftet med uppdelningen webcert/intygstyper är att webcert inte skall behöva ha kännedom om intygsspecifik information och all kod som hanterar ett visst intyg ligger samlat i respektive modul i intygstypsrepot. Alla intygsmoduler realiserar funktionaliteten som krävs för att visa intyg samt skapa/editera utkast av intygstypen.

Bygget av varje intygstyp i intygstypsrepot resulterar i en jar som innehåller både backend och frontenddelarna (strukturerade enligt [webjar](#webjars)). Webcertdelarna för ett intyg (i exemplet ts-diabetes men samma princip för andra typer) återfinns under (jar)/META-INF/resources/webjars/ts-diabetes/**webcert**. Motsvarande finns en **/minaintyg** katalog enligt samma mönster som hanterar visning av ett intyg i Mina Intyg.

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
Observera att vi här pratar om två olika typer av profiler:
- **Mavenprofiler** som styr aktivering av olika byggsteg och maven-pluginers beteende och aktiveras vid mavenkörning med Pprofile1,profile2
- **Springprofiler** som används för att aktivera olika springkomponenter i runtime och aktiveras vid körning med -Dspring.profiles.active=xxx,yyy
 
#Mavenprofiler
Integrationstester för webcert REST endpoints kan aktiveras genom att aktivera profilen integration-test

    /web> mvn verify -Pintegration-test

Om man sitter och utvecklar just ett integrationstest och kör dom ofta, kan man skippa just enhetstesterna med:

    /web> mvn verify -Pintegration-test -DskipTests=true

För att ytterliggare snabba ut kan man även instruera failsafe att endast köra enstaka test ex:
    
    /web> mvn verify -Pintegration-test -Dit.test=FmbAPIControllerIT
 
#Springprofiler
Webcert kan köras från Maven i en Jetty-container genom att gå till mappen _/web_ och köra:

    mvn jetty:run

Om inget annat anges så körs Webcert med profilen `dev`. För att köra Webcert med någon annan profil än dev så måste en override göras för spring.profiles.active på följande sätt:

    mvn jetty:run -Dspring.profiles.active=wc-all-stubs,wc-security-test

##Profilen dev
Profilen `dev` innebär följande:
* Webcert skapar upp en datakälla i form av en minnesbaserad H2 databas
* Datakällan populeras med testdata
* En webbkonsol som ger åtkomst till H2 databasen är aktiv
* Alla tjänstestubbar är aktiva
* SSL-konfiguration är inaktiv
* Inloggning i Webcert kan bara göras via simulerad inloggning

##Andra profiler
Om Webcert körs via Maven med någon annan profil än `dev` sker följande:
* Webcert förväntar sig att det finns en datakälla tillgänglig via JNDI i containern
* Datakällans innehåll (tabeller etc.) verifieras mot Liquibase changelog
* Alla stubbar är inaktiva (om de inte aktiverats explicit, se [stubbar](Stubbar))
* SSL-konfiguration är aktiv
* Simulerad inloggning är inaktiverad

##Databasrelaterade profiler
Webcert innehåller två databasrelaterade profiler; `wc-init-db` och `wc-init-data`.

Om Webcert körs via Maven med profilen `wc-init-db` så kommer Liquibase att aktiveras och köras mot Webcerts datakälla och skapa eller uppdatera tabeller i denna.

Profilen `wc-init-data` laddar Webcerts datakälla med en uppsättning testdata.

T.ex för att initalisera en ren databas med tabeller och testdata kan Webcert köras på följande sätt:

     mvn jetty:run -Dspring.profiles.active=wc-init-db,wc-init-data

##Säkerhetsrelaterade profiler
Webcert har tre profiler relaterade till säkerhet som beskrivs i följande matris:

|Profil|wc-security-dev|wc-security-test|wc-security-prod|
|---|---|---|---|
|Inloggning via SAML|Nej|Ja|Ja|
|Simulerad inloggning|Ja|Ja|Nej|
|SSL/TLS aktiv|Nej|Ja|Ja|
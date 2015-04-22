Webcert kan köras från Maven i en Jetty-container genom att gå till mappen _webcert/web_ och köra:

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
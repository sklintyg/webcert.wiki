Webcert innehåller en rad stubbar som simulerar externa tjänster som Webcert nyttjar. Följande stubbar finns:

|Stubbe|Aktiveras med|Applikation|
|---|---|---|
|HSA|wc-hsa-stub|Webcert|
|Personuppgiftstjänsten|wc-pu-stub|Webcert|
|EID/Signaturtjänsten|wc-eid-stub|Webcert|
|Intygstjänsten|wc-it-stub|Webcert|
|Försäkringskassan|wc-fk-stub|Webcert|
|Mail|wc-mail-stub|Webcert|
|FMB|wc-fmb-stub|Webcert|
|Loggtjänsten (PDL-loggning)|wc-loggtjanst-stub|Log-sender|
|Status update (VAS)|wc-notificationsender-stub|Notification-sender|
|Simulera mottagning av FK| it-fk-stub| Intygstjänsten/Webcert|
|Simulera mottagning av TS| it-ts-stub| Intygstjänsten/Webcert|
Samtliga stubbar är aktiva när Webcert körs i Maven Jetty med profilerna `dev` eller `wc-all-stubs`. Alla stubbar kan också aktiveras individuellt genom att ange deras profilnamn som argument.

För att aktivera alla stubbar:

`mvn jetty:run -Dspring.profiles.active=wc-all-stubs`

För att aktivera enbart HSA- och Personuppgiftstjänststubbarna i Webcert:

`mvn jetty:run -Dspring.profiles.active=wc-hsa-stub,wc-pu-stub`

Stubbarna exponerar sina tjänster på URLen [http://localhost:9088/services](http://localhost:9088/services).


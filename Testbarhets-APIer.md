Webcert innehåller flera REST-tjänster för att möjliggöra/underlätta automatiserad testning. Följande stubbar finns:

|API|Applikation|URL|
|---|---|---|
|IntygResource|Webcert|/intyg|
|QuestionResource|Webcert|/questions|
|LogResource|Log-Sender|/logMessages|
|Set user role|Webcert|/api/testability/userrole/{UserRole}|
|Get user role|Webcert|/api/testability/userrole|

Samtliga REST-tjänster är aktiva när Webcert körs i Maven Jetty med profilerna `dev`, och kan aktiveras explicit med profilen `testability-api`.

För att aktivera REST-tjänsterna i t.ex. qa-miljön:

`-Dspring.profiles.active=qa,testability-api`

REST-tjänsterna exponeras under URLen [<hostname>/services] (t.ex http://localhost:9088/services i dev-läge).

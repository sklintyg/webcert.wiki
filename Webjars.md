Istället för att ha källkod för klientkod (angular/bootstrap/intygstyper etc) incheckade använder vi oss av [webjars](http://www.webjars.org/) för kunna att hanterade klientresurs beroenden med hjälp av maven ex.

```xml
<dependency>
  <groupId>org.webjars</groupId>
  <artifactId>angular-ui-bootstrap</artifactId>
</dependency>
```
Via Spring MVC's Resourceservlet servas resurser direkt från webjarfilerna till klienten. Under Mavenbygget packas de dock upp för att köra js tester.

Jar-artefakterna från projektet [Intygstyper](https://github.com/sklintyg/intygstyper) har samma struktur som övriga webjars och deras statiska klientresurser servas på samma sätt från webcert.

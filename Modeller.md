##Modell
Ofta används den JSON som returnerar ett "objekt" från ett REST api även direkt som modell i angular appen. För att separera mellan vad ett transportformat har för utseende och vilken modell som klienten vill arbeta med finns i webcert en tydlig skillnad mellan dessa. Ett utkast som hämtas från backend har en struktur och internt i klienten har det ett annat när det editeras. Detta ger en större frihet att anpassa klientmodellen för sitt syfte och bättre möjligheter att tex skriva tester. Att ärva från en basmodell ger också återanvändning av kod tex när det gäller att serialisera/deserialisera modellen i kommunikationen med backend.

Modeller används även för andra delar som `common.UserModel` och `common.AvtalModel` men i ett betydligt enklare scenario.

##Objektmodell för ett utkast
Som framgår av bilden nedan är många delar av ett utkasts modell gemensamma mellan intyg och ligger därför i **common**. Den intygsspecifika modellen utökar och definerar den precisa modellen som respektive intyg hanterar. Grovt sett kan man säga att komponenterna i webcert common har generisk funktionalitet som opererar på alla intygsmodeller (from/to transportformat etc) medan varje intygs utkastmodell definerar vilka properties som finns i modellen och ev transformationsfunktioner för resp. property.


![js-classes](images/intyg-js-classes.png)

##Hur modellen samverkar med andra komponenter
###Flöde från server till klient (editera ett utkast)
När ett nytt intygsutkast skapas alt. ett existerande utkast laddas för editering (under ytan samma sak) omvandlar modell-ramverket transportformatet av ett utkast till en intern klientmodell. Detta sker enligt följande skiss.

![model-in](images/model-flow-in.png)

1. Controllern begär en ny modell och anropar model service.
2. Servicen delegerar till proxy som gör själva backendanropet
3. Servicens callback får resultatet. 
4. Model.update blir anropad med utkastet i transportformat.
5. Modellen mappar och populerar sina definerade properties med informationen. 
6. Om propertyn är av typen ModelAttr blir följande metoder i ModelAttr objektet :
  1. defaultValue : Om inkommande värde på propertyn är null/undefined får den defaultValue som aktuellt värde.
 2. fromTransform : Om modelAttr har en fromTransform funktion blir den anropad och propertyn får det resulterande värdet.
 3. linkedProperty : Om en linkedProperty är definerad blir dess update funktion anropad.  Returnvärdet av denna update funktion blir nuvarande värde.

### Uppdatering på klienten


### Från klient till server (spara utkast)
Utkast autosparas vid varje ändring i formuläret. Modellramverkets uppgift nu är att omvandla den klientspecifika modellen till transportformatet som backend förväntar sig.

![model-in](images/model-flow-out.png)

1. Controller begär save på model service (och skickar med sin interna modell).
2. Servicen anropar toSendModel för att få transportmodellen tillbaka.
3. Modellen går rekursivt igenom sina properties och anropar toTransform på varje property (om en sådan finns) annars tas nuvarande värde "as-is".
4. toSendModel returnerar en json av utkastet i transportformat.


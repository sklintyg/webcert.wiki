I webcert finns koncepten [roller och previlegier](Roller-och-previlegier) för att styra om en viss användare har tillgång till viss funktionalitet. 

För att på motsvarande sätt - men på systemnivå - kunna styra aktivering av funktionalitet finns begreppet *feature*. Ett exempel på en feature är `KOPIERA_INTYG` som alltså definerar om den funktionaliteten skall vara tillgänglig för _någon_ användare över huvud taget - oavsett om användaren uppfyller roll och previligiekrav. Ett användningfall för feature-featuren är att tex tillfälligt kunna aktivera/stänga av redan utvecklad funktionalitet i en viss release.

Featurekonfigurationen är en del av den UserModel som laddas vid uppstart av applikationen och kan tex se ut enligt följande:
```JSON
["arbetsgivarUtskrift",
"arbetsgivarUtskrift.fk7263",
"hanteraFragor",
"hanteraFragor.fk7263",
"hanteraIntygsutkast",
"hanteraIntygsutkast.fk7263",
"hanteraIntygsutkast.ts-bas",
"hanteraIntygsutkast.ts-diabetes",
"jsLoggning",
"kopieraIntyg",
"kopieraIntyg.fk7263",
"kopieraIntyg.ts-bas",
"kopieraIntyg.ts-diabetes",
"makuleraIntyg",
"makuleraIntyg.fk7263",
"makuleraIntyg.ts-bas",
"makuleraIntyg.ts-diabetes",
"skickaIntyg",
"skickaIntyg.fk7263",
"skickaIntyg.ts-bas",
"skickaIntyg.ts-diabetes"]
```
Som man kan utläsa av exemplet ovan kan en feature även vara definerad på intygsnivå (makulera fk7263 är aktiv, men inte makulera ts-bas tex). 

För att en viss feature skall vara aktiv måste featuren vara aktiv på webcertnivå **och** på intygsnivå (om intygstyp an angiven i kontexten)

Precis som för roller och previligiekontrollerna använder man `wc-authority` direktivet för att matcha på feature:

```html
          <div id="downloadprintemployer"
               style="display:inline;"
               wc-authority
               feature="arbetsgivarUtskrift"
               intygstyp="{{intygstyp}}">
```

Exemplet ovan säger att div elementet bara skall synas om featuren "arbetsgivarUtskrift" är aktiv för den aktuella intygstypen.  
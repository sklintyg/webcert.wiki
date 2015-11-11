I webcert finns många krav kring vad en viss användare har rätt att se och göra baserat på vad personen har för roll i vården. En användare får vid inloggning-processen en roll, exempelvis `"Läkare"`. Varje roll har sedan i sin tur ett antal tillhörande previlegier, till exempel `"Skriva intyg", "Signera intyg"`. Rollen och dess previlegier återfinns i instans av `common.UserModel` som applikationen laddar vid uppstart.

_Syftet med roll/previlegiesystemet är att finkornigt kunna styra vilka funktioner och menyval som skall vara tillgängliga för användaren._

Via direktivet `wcAuthority` kan visning av ett element/direktiv villkoras på om den aktuella användaren har viss:

* Prevlilege
* Roll
* Intygstyp
* [Feature](Features)

Exempel:

```js
<button wc-authority="PRIVILEGE_MAKULERA_INTYG"
                  role="!ROLE_LAKARE_UTHOPP,!ROLE_VARDADMINSTRATOR_UTHOPP"
                  id="makuleraBtn"
                  class="btn btn-inverse"
                  ng-if="!viewState.common.intyg.isRevoked && !viewState.common.isIntygOnRevokeQueue"
                  ng-click="makulera(viewState.intygModel)"
                  intygstyp="{{intygstyp}}"
                  wc-check-vardenhet
                  vardenhet="{{viewState.enhetsId}}"
                  title="Makulera intyg innebär att intyget återtas. Vid behov kan intyget ersättas med ett nytt.">
            Makulera
          </button>
```
 `wcAuthority` delegerar själva kontrollen till `common.authorityService` och `UserModel` som gör matchningen.

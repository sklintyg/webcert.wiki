## ViewStates

Konceptet viewStates återfinns i flera ställen både i webcert och intygstyper. Syftet med dom är precis som namnet antyder att hålla information som behövs för en viss vy. Detta för att renolda controllerns uppgifter och samla det state som annars hade behövs hållas i en controller. ViewStates har även i vissa fall även funktioner som operar på sitt state och exponerar härledda/beräkande begrepp till $scopet (och därmed direktiv).
 
![js-classes](images/webcert-intygstyper-component-relations.png)
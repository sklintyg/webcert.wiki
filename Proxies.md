För att separera ansvarsområden i koden har vi infört mönstret att hantera REST anrop i en egen komponent (proxy) som controllers och services kan anropa utan ha behöva ha kännedom om http mm. 


Är ännu inte helt konsekvent - det finns även services som använder angulars `$http`service direkt.





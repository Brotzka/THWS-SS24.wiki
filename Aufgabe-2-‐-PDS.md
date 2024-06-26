Ergänzend zum Katalog soll eine Produkt Detail Seite (PDS) erstellt werden um mehr Informationen zu den Produkten liefern zu können.

### Produkt Detail Seite

Wir brauchen eine Produkt Detail Seite (PDS), um mehr Informationen zu unseren Produkten platzieren zu können. Orientiere dich dabei an diesem Guide: https://www.w3work.de/blog/aufbau-produktdetailseite/. Bei der Gestaltung kannst du dich an den Bootstrap-Komponenten bedienen: https://getbootstrap.com/

In diesem Schritt geht es erstmal nur um eine reine Boilerplate, also die Komponente mit Dummy-Texten und -Bildern zu befüllen. Im nächsten Schritt wird dann das Navigationsverhalten eingebaut.

Platzhalterbilder bekommst du von https://picsum.photos/. Alternativ google nach "Placeholder images". Es gibt viele verschiedene Websites für Platzhalterbilder.

Für Platzhaltertexte gibt es ebenfalls verschiedene Websites: https://www.justinmind.com/blog/awesome-lorem-ipsum-alternatives/

### Navigationsverhalten

Sobald das Template für die PDS steht, muss die Produkt-Kachel im Katalog so angepasst werden, dass die Komponente für die PDS geladen wird

### Optional: Routing mit Vue-Router einbauen

Mit dem Vue-Router können wir unsere Webanwendung dahingehend erweitern, dass sie mehrere Seiten abbilden kann (bspw. `/katalog` und `/product/123`). Dadurch können bspw. Links zu einzelnen Projekten erstellt werden. 

Es soll nun also der Vue-Router eingebaut werden und dann Routes für Katalog und PDS konfiguriert werden. Mehr dazu in den Docs: https://router.vuejs.org/
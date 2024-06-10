In diesem Schritt werden wir Schritt für schritt die Katalog-Ansicht ausbauen.

## Search-Bar einbauen

- Wir wollen über unseren Suchergebnissen eine Search-bar (Freitextsuche einbauen) um dem User den Einstieg in Anwendung zu erleichtern
- neben `categories` soll nun auch nach `name` und `type` gesucht werden, wenn ein User etwas in die Searchbar eintippt

## Filter erweitern

Aktuell haben wir nur einen Filter nach `categories`. Wir wollen aber auch nach filtern nach folgenden Attributen:
- Typ
- Preis
- Hersteller
- Versand
- Anzahl der Bewertungen

## Sortiermöglichkeiten einbauen
Was wäre ein Katalog ohne die Möglichkeit, nach Preis auf- und absteigend zu sortieren? Daneben sollen noch folgende Sortierungen ermöglicht werden:
- Preis
- Name
- Top-Seller

## Produkt-Kachel erweitern
Nur den Titel auf der Produktkachel anzuzeigen ist wenig informativ. Daher wollen wir zusaätzlich
- den Preis anzeigen
- einen kurzen Beschreibungstext darstellen
- Das Titelbild zeigen
- Anzahl der Bewertungen
- Eine Info, wenn das Produkt über kostenlose Lieferung verfügt
- Ordentliche Anordnung der Kacheln

## Aktuelle Filter 

Der Nutzer sollte sehen, welche Filter er aktuell gesetzt hat. Zudem soll er die Möglichkeit haben, diese einfach zurückzusetzen.

## Paginierung
Als User möchte ich die Möglichkeit haben, durch die Ergebnisse zu blättern. Zudem möchte ich die Anzahl der Einträge pro Seite konfigurieren können.

## Links

- Doku zu Vue mit Algolia [vue-instantsearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/vue/).
- Widget Showcase: https://www.algolia.com/doc/guides/building-search-ui/widgets/showcase/vue/
- Durchsuchbare Attribute konfigurieren: https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/how-to/setting-searchable-attributes/
- Sortierung
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/in-depth/exhaustive-sort/
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/how-to/sort-by-attribute/
- Vue3
  - Conditional Rendering: https://vuejs.org/guide/essentials/conditional.html
  - Komponenten-Basics: https://vuejs.org/guide/essentials/component-basics.html
- Bootstrap: https://getbootstrap.com/docs/5.2/getting-started/introduction/
- Icons via Fontawesome: https://fontawesome.com/search (nutze HTML-Einbettung)
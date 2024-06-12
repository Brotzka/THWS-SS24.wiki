In diesem Schritt werden wir Schritt für schritt die Katalog-Ansicht ausbauen.

## Search-Bar einbauen

- Wir wollen über unseren Suchergebnissen eine Search-bar (Freitextsuche einbauen) um dem User den Einstieg in Anwendung zu erleichtern
- neben `categories` soll nun auch nach `name` und `type` gesucht werden, wenn ein User etwas in die Searchbar eintippt

https://www.algolia.com/doc/api-reference/widgets/search-box/vue/

## Filter erweitern

Aktuell haben wir nur einen Filter nach `categories`. Wir wollen aber auch nach filtern nach folgenden Attributen:
- Typ
- Preis
- Hersteller
- Versand
- Anzahl der Bewertungen

https://www.algolia.com/doc/guides/building-search-ui/widgets/showcase/vue/
https://www.algolia.com/doc/api-reference/widgets/dynamic-facets/vue/
https://www.algolia.com/doc/api-reference/widgets/refinement-list/vue/
https://www.algolia.com/doc/api-reference/widgets/numeric-menu/vue/
https://www.algolia.com/doc/api-reference/widgets/rating-menu/vue/
https://www.algolia.com/doc/api-reference/widgets/toggle-refinement/vue/


## Sortiermöglichkeiten einbauen
Was wäre ein Katalog ohne die Möglichkeit, nach Preis auf- und absteigend zu sortieren? Daneben sollen noch folgende Sortierungen ermöglicht werden:
- Preis
- Name
- Top-Seller

https://www.algolia.com/doc/api-reference/widgets/sort-by/vue/
https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/
https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/how-to/sort-by-attribute/

## Produkt-Kachel erweitern
Nur den Titel auf der Produktkachel anzuzeigen ist wenig informativ. Daher wollen wir zusaätzlich
- den Preis anzeigen
- einen kurzen Beschreibungstext darstellen
- Das Titelbild zeigen
- Anzahl der Bewertungen
- Eine Info, wenn das Produkt über kostenlose Lieferung verfügt
- Ordentliche Anordnung der Kacheln

https://getbootstrap.com/docs/5.2/getting-started/introduction/
https://www.algolia.com/doc/api-reference/widgets/hits/vue/

## Aktuelle Filter 

Der Nutzer sollte sehen, welche Filter er aktuell gesetzt hat. Zudem soll er die Möglichkeit haben, diese einfach zurückzusetzen.

https://www.algolia.com/doc/api-reference/widgets/clear-refinements/vue/
https://www.algolia.com/doc/api-reference/widgets/current-refinements/vue/

## Paginierung
Als User möchte ich die Möglichkeit haben, durch die Ergebnisse zu blättern. Zudem möchte ich die Anzahl der Einträge pro Seite konfigurieren können.

https://www.algolia.com/doc/api-reference/widgets/pagination/vue/
https://www.algolia.com/doc/api-reference/widgets/hits-per-page/vue/

## Links

- Doku zu Vue mit Algolia [vue-instantsearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/vue/).
- Widget Showcase: https://www.algolia.com/doc/guides/building-search-ui/widgets/showcase/vue/
- Durchsuchbare Attribute konfigurieren: https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/how-to/setting-searchable-attributes/
- Sortierung
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/in-depth/exhaustive-sort/
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/how-to/sort-by-attribute/
- Vue3
  - Doku allgemein: https://vuejs.org/guide/introduction.html
  - Conditional Rendering: https://vuejs.org/guide/essentials/conditional.html
  - Komponenten-Basics: https://vuejs.org/guide/essentials/component-basics.html
- Bootstrap: https://getbootstrap.com/docs/5.2/getting-started/introduction/
- Icons via Fontawesome: https://fontawesome.com/search (nutze HTML-Einbettung)
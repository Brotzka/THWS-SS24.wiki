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

## Sortiermöglichkeiten einbauen
Was wäre ein Katalog ohne die Möglichkeit, nach Preis auf- und absteigend zu sortieren? Daneben sollen noch folgende Sortierungen ermöglicht werden:
- Preis
- Name
- Top-Seller

Nützliche Links:

- Doku zu Vue mit Algolia [vue-instantsearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/vue/).
- Widget Showcase: https://www.algolia.com/doc/guides/building-search-ui/widgets/showcase/vue/
- Durchsuchbare Attribute konfigurieren: https://www.algolia.com/doc/guides/sending-and-managing-data/prepare-your-data/how-to/setting-searchable-attributes/
- Sortierung
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/in-depth/exhaustive-sort/
  - https://www.algolia.com/doc/guides/managing-results/refine-results/sorting/how-to/sort-by-attribute/
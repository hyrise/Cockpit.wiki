# Metriken in Relation zu fortschreitender Zeit

* Auf Workload Basis
  * Durchsatz
  * Latenz
* Dimensionen (Filter/Gruppierung)
  * pro Tabelle
  * pro Query
  * pro Query Klasse
  * pro Statement/Query Type (OLAP, OLTP)
* Auf Systembasis
  * CPU
  * RAM Auslastung
* Events im Graphen markieren Systemänderung (Automatisches Tuning)


# Views

### Zeitlich fortlaufende Metriken (siehe oben)

* **Zwei Darstellungsformen**:
    * _Instanzansicht_: Pro Instanz ein Ansicht der wichtigsten Metriken und eine Übersicht der verfügbaren Plugins inkl. Schaltern
    * _Vergleichsansicht_: Metriken mehrerer Instanzen werden in einen Graph geplottet

### Statische System Views (aktualisiert in gröberen Intervallen) pro Instanz:

* Treemap
    * Größe der Tabellen/Spalten
    * Hover zeigt zusätliche Informationen
* Segmentübersicht
    * Heatmap zeigt Zugriffsstatistiken
* “Krügergraph”
    * Workload Klassifizierung
        * Anteil SELECT, UPDATE, DELETE, INSERT Anfragen
* Plugin Decision Log
    * Welches Plugin hat welche Entscheidung getroffen?
        * Inkl. Begründung
* Alert Log
* Query Log
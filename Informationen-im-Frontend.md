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
* **Zeitlich fortlaufende Metriken** (siehe oben). Zwei Darstellungsformen:
    * _Instanzansicht_: Pro Instanz ein Ansicht der wichtigsten Metriken und eine Übersicht der verfügbaren Plugins inkl. Schaltern
    * _Vergleichsansicht_: Metriken mehrerer Instanzen werden in einen Graph geplottet
* **Eher statische “System Views”** (aktualisiert in gröberen Intervallen) pro Instanz:
    * _Treemap_
        * Größe der Tabellen/Spalten
        * Hover zeigt zusätliche Informationen
    * _Segmentübersicht_
        * Heatmap zeigt Zugriffsstatistiken
    * _“Krügergraph”_
        * Workload Klassifizierung
            * Anteil SELECT, UPDATE, DELETE, INSERT Anfragen
    * _Plugin Decision Log_
        * Welches Plugin hat welche Entscheidung getroffen?
            * Inkl. Begründung
    * _Alert Log_
    * _Query Log_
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
# Statische System Graphen (aktualisiert in gröberen Intervallen)
* Treemap
    * Größe der Tabellen/Spalten
    * Hover zeigt zusätliche Informationen
* Segmentübersicht
    * Heatmap zeigt Zugriffsstatistiken
* "Krügergraph"
    * Workload Klassifizierung
        * Anteil SELECT, UPDATE, DELETE, INSERT Anfragen
* Plugin Decision Log
    * Welches Plugin hat welche Entscheidung getroffen?
        * Inkl. Begründung
* Alert Log
* Query Log

# Views (am besten links direkt anklickbar)

    * _Multi-Instanz-Ansicht_: Pro Instanz eine Spalte, dort sind als Standard zwei Graphen angezeigt (z.B. Latenz und CPU). Graphen werden über alle angezeigten Instanzen synchronisiert (d.h. gleiche Y-Achse). Unter en zeitlich fortlaufden Graphen gibt es System Views wie z.B. eine TreeMap zum Speicherverbrauch. Evtl. ist eine direkte Einstellung der Plugins am Ende einer jeden Instanzspalte möglich.
    * _Vergleichsansicht_: Mehrerer Instanzen werden in einen Graph zusammen angezeigt. Angezeigte Graphen umfassen z.B. CPU, RAM-Auslastung, Latenz, etc. Es wird zu einem späteren Zeitpunkt möglich sein, die angezeigten Werte zu filtern.
    * _Workloadansicht_: Übersicht relevanter Sichten auf den aktuell anliegenden Workload. Z.B. Krüger-Graph, Liste teurer Queries (kann gefiltert werden, z.B. nach Instanz), etc.
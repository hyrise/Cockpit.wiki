### Won't fixes im Frontend
* Veränderung der Datenbanken
  * Ändern der Database ID
  * Ändern der Anzahl der Worker nach Hinzufügen der Datenbank (erwartet in den Workload Settings)
* Einzelne Seiten für Datenbanken mit zusätzlichen Informationen
* Export von gemessenen Daten für Throughput, Latency, …
* Rechtsklickmenü in den Analysis Views (Overview, Comparison, Workload Analysis)
* Verbesserung der Response bei der Sortierung der Anfragen in der "Workload Analysis"
* Unterschiede bei den Settings-Dialogen (Databases, Plugins, Workload)

### Won't fixes im Backend
* Zurücksetzen des Cursors, wenn eine Transaktion abgebrochen wird (#738)
* Automatisches Leeren der Queue, wenn Workload-Konfiguration sich ändert (#669)
* Bereitstellung der historischen Daten für den `detailed query information` Endpunkt (#665)
* Testen des `negative throughput` Endpunktes (#742)
* Die Anleitung, wie man ein Driver selbst definiert (#739)
* Fix des `storage` Endpunktes (#743)



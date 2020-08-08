### Won't fixes im Frontend
* Veränderung der Datenbanken
  * Ändern der Database ID
  * Ändern der Anzahl der Worker nach Hinzufügen der Datenbank (erwartet in den Workload Settings)
* Einzelne Seiten für Datenbanken mit zusätzlichen Informationen
* Export von gemessenen Daten für Throughput, Latency, …
* Rechtsklickmenü in den Analysis Views (Overview, Comparison, Workload Analysis)
* Verbesserung der Response bei der Sortierung der Anfragen in der "Workload Analysis"
* Unterschiede bei den Settings-Dialogen (Databases, Plugins, Workload)

### Won't fixes in the Backend
* Resetting of the cursor when the transaction is aborted (#738)
* Automatically empty queue when changing the workload weights (#669)
* Provide historical data for detailed query information endpoint (#665)
* Testing of the negative throughput endpoint (#742)
* Provide a guide for defining custom drivers (#739)
* Fix of the storage data (#743)



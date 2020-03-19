**Das wird sich garantiert noch einmal ändern, aber ungefähr so wird die Story aussehen**

0. Das System enthält von Beginn an zwei Hyrise-Instanzen
1. Startseite betreten
1. Workload-Steuerung öffnen
    1. TPC-H Benchmark starten
1. Vergleichsansicht (heißt das jetzt noch so? Die Ansicht, wo zwei Systeme nebeneinander sind) öffnen 
    1. Über die verschiedenen Metriken scrollen, Performance sollte gleich sein
    1. Treemap kommentieren, alle Spalten sind komplett dictionary-encoded
    1. Access-Map kommentieren, Hinweis, dass einige Spalten gar nicht angefasst werden
1. Workload-Ansicht öffnen
    1. Tabelle der teuersten Queries kurz kommentieren
    1. Krügergraph kommentieren: wird interessanter bei mixed wokrloads
1. Workload-Steuerung öffnen
    1. Queries per Second hochdrehen
1. Vergleichsansicht öffnen
    1. Veränderung (mind. Durchsatz) sollte sichtbar werden
1. Compression Plugin anschalten
    1. Nicht passiert
1. Compression Plugin Setting verändern -> Memory Budget senken
    1. Nur ungenutzte Daten werden stark (LZ4) komprimiert
    1. Treemap ändert sich
    1. Performance identisch
1. Compression Plugin Setting verändern -> Memory Budget weiter senken
    1. Bestimmte Daten werden ein bisschen stärker komprimiert
    1. Treemap verändert sich
    1. Performance bricht leicht ein
1. Plugin Log öffnen
    1. Nachrichten kommentieren
1. **Alles Folgende lassen wir vermutlich weg**
1. Workload-Steuerung öffnen
    1. TPC-H stoppen
    1. TPC-DS starten
1. Vergleichsansicht öffnen
    1. keine Überraschungen
1. Cluster Plugin anschalten
    1. Performance wird besser
1. Plugin Log öffnen
    1. Nachrichten kommentieren

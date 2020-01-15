# Highlevel Komponenten Architektur

![Architektur](images/Architektur_v2.png)

Die Architektur wird iterativ erweitert.

# Highlevel Overview Backend

![Component Diagram](images/Architecture_Overview.png)

# Componenten Diagramm 

![Component Diagram](images/Component_Diagram.png)

# Class Diagram

![Component Diagram](images/Class_Diagram_Hyrisecockpit.png)

# Sequence Diagram database manager

![Component Diagram](images/Sequence_Diagram.png)


# Sequence Diagram workload generator

![Component Diagram](images/Sequence_Diagram_workload_generator.png)

# Vokabular

### Workload
Eine Multimenge von Queries (inkl. Reihenfolge und Duplikaten), optional auch mit Zeitstempeln

### Workers
Process listening for jobs in a given queue.

### Task
A [picklable](https://docs.python.org/3.6/library/pickle.html) function executed by a worker.

### Job
A container holding data relevant to a task (such as timestamps when it was created, started being executed, finished, whether it was successful or not).
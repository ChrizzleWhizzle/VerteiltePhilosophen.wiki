# Architektur
![Architektur](https://cloud.githubusercontent.com/assets/15035163/11401781/7d0da85e-9394-11e5-945e-41766a9cfd5c.jpg)

# Aufbau
- Philosoph stellt Anfragen an Tablemaster
- Tablemaster verwaltet Tische und "Essen-Differenz"
- Wenn ein Phil wiederbelebt wird, mit deutlich geringerer Anzahl an Essen -> müssen alle anderen erst einmal warten
- Wenn erst im Nachhinein Philosophen hinzugefügt werden, müssen alle anderen warten
- neue Philosophen mit Offset hinzufügen
- Ein Tisch muss mit mind. 2 Sitzen erstellt werden
  - aber es kann auch ein einzelner Sitz hinzugefügt werden
  - es müssen mind. 2 Sitze bestehen bleiben
    - Wenn mehr Sitze als möglich gelöscht werden sollen, wird die maximale mögliche Anzahl gelöscht


# Fragen
- Bei einem Tisch mit einem Sitz -> wer hält Gabeln? (benachbarte Tische oder Tisch mit einz. Sitz)
  - Wenn ein Tisch mit einem Sitz besteht und ein weiterer wieder mit nur einem Sitz hinzugefügt wird
    - Der Tisch welcher zuerst erzeugt wurde hält die Gabeln
- wie speichern wir die Anzahl der Essen eines Phil ab, für den Fall eines Absturzes
  - Phil fällt kurz vor ende aus -> alle anderen müssen warten -> P1: 2k Rest: 15k -> Wie viel hat P1 vorher gegessen??
- Sitz/Gabel wieder freigeben wenn Phil ausfällt
- Pro Tisch ein Tablemaster oder ein zentraler Tablemaster?
- Was ist wenn der Tablemaster ausfällt
  - Pro Tisch einen Tablemaster?
- Wie kann ein Thread gestoppt werden?
  - Interrupt, Maschine ausmachen ("Strom ziehen")
- Sitze an einen bestehenden Tisch hinzufügen?
  - intern nur nur einen großen Tisch verwalten?

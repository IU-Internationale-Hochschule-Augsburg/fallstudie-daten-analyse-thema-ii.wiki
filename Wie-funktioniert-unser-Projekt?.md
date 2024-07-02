

Mit dem Öffnen des Analysebereichs wird die zu analysierende Umfrage im Code mit übergeben.
Anschließend werden mithilfe der RPostSQL Datenbank alle zur Umfrage gehörenden Fragen aus der Questiont-Tabelle exportiert und auf der Website angezeigt.
Mithilfe der Question_ID werden alle zu einer Frage gehörigen Antworten exportiert und einmal als Tabelle und als Diagramm auf der >>Website angezeigt. Die Tabelle wird direkt auf der Wedbsite generiert und für die Diagramme werden in R die Antworten ausgewertet und ein passendes Diagramm erstellt.


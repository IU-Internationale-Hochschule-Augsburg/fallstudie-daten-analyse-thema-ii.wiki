Unit-Testing:
Testfall | Beschreibung | Eingabe | Erwartetes Ergebnis | Tatsächliches Ergebnis | Status
--       | --           | --      | --                  | --                     | --
UT-001| Diagrammauswahl speichern | Diagrammtyp "Balkendiagramm" | Speichert "Balkendiagramm" in der Session | "Balkendiagramm" wurde gespeichert | ✅ Erfolgreich
UT-002 | Fehlerhafte Eingabe | Ungültige Diagrammauswahl | Fehler wird ausgegeben | Keine Reaktion | ❌ Fehler


Integrationstest
Testfall | Testumgebung | Beschreibung | Eingabe | Erwartetes Ergebnis | Tatsächliches Ergebnis | Status
--       | --           | --           | --      | --                  | --                     | --
IT-001 | Speichern und Laden von Diagrammen | Backend  | Diagrammtyp "Kreisdiagramm" | Speichert und lädt "Kreisdiagramm" korrekt | "Kreisdiagramm" wurde korrekt geladen | ✅ Erfolgreich
IT-002 | Generierung von Reports | Backend  | Umfrage mit 7 Antworten | Report zeigt 7 Einträge | Report zeigt 7 Einträge | ✅ Erfolgreich






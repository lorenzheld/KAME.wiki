## **1. Trainingseinheiten erfassen & speichern (Tracking)**

1. **Als Nutzer** möchte ich bei jeder Übung das verwendete **Gewicht und die Anzahl Wiederholungen** eintragen können,
damit ich meine Leistung dokumentieren kann. *(Implementiert im ActiveWorkoutScreen)*
2. **Als Nutzer** möchte ich zu jeder Übung das **Datum** automatisch erfassen können,
damit ich weiss, wann ich diese Übung zuletzt gemacht habe. *(Implementiert: Automatischer Zeitstempel beim Speichern)*
3. **Als Nutzer** möchte ich meine Eingaben **dauerhaft speichern** (lokal in einer Datenbank),
damit meine Trainingsdaten nach App-Neustart erhalten bleiben. *(Implementiert: Room Database)*

---

## **2. Fortschritt visuell darstellen (Diagramme & Auswertung)**

6. **Als Nutzer** möchte ich meinen Trainingsfortschritt **in einem Liniendiagramm** sehen,
damit ich die Entwicklung meines Gewichts über die Zeit erkenne. *(Implementiert: DiagrammeScreen)*
7. **Als Nutzer** möchte ich **durch Filter (Übung)** auswählen können, welche Daten im Diagramm angezeigt werden,
damit ich gezielt Fortschritte analysieren kann. *(Implementiert: Dropdown-Auswahl im DiagrammeScreen)*

---

## **3. Workout-Pläne erstellen & verwalten**

10. **Als Nutzer** möchte ich **eigene Workout-Pläne** erstellen können,
damit ich meine Trainingsstruktur individuell festlegen kann. *(Implementiert: CreateWorkoutScreen)*
11. **Als Nutzer** möchte ich in einem Plan **mehrere Übungen hinzufügen** können,
damit ich komplette Workouts zusammenstellen kann. *(Implementiert)*
12. **Als Nutzer** möchte ich **Workouts speichern und benennen**,
damit ich sie später wieder abrufen und verwenden kann. *(Implementiert)*
13. **Als Nutzer** möchte ich bestehende Workout-Pläne **bearbeiten (Übungen ändern, hinzufügen, löschen)**,
damit ich sie flexibel anpassen kann. *(Implementiert)*
14. **Als Nutzer** möchte ich **einen gespeicherten Plan starten** können,
damit ich mein Training direkt aus einem Plan heraus beginnen kann. *(Implementiert)*

---

## **4. Workout-Pläne teilen**

15. **Als Nutzer** möchte ich meine erstellten Workout-Pläne **mit anderen Personen teilen** können (Export),
damit ich Freunden oder Trainingspartnern meinen Plan zur Verfügung stellen kann. *(Implementiert: JSON Export/Share Sheet)*
16. **Als Empfänger** möchte ich einen geteilten Workout-Plan **einfach importieren** können,
damit ich ihn ohne manuelle Eingabe nutzen kann. *(Implementiert: JSON Import)*

---

## **5. Benutzeroberfläche (UI / UX)**

17. **Als Nutzer** möchte ich eine **übersichtliche Startseite** haben,
damit ich sofort sehe, welche Funktionen verfügbar sind. *(Implementiert)*
18. **Als Nutzer** möchte ich über eine **einfache Navigation** zwischen den Bereichen (Workouts, Diagramme, etc.) wechseln,
damit ich mich schnell zurechtfinde. *(Implementiert: Bottom Navigation)*
19. **Als Nutzer** möchte ich eine **optisch ansprechende, moderne Oberfläche**,
damit die App motivierend wirkt und angenehm zu bedienen ist. *(Implementiert: Material3 Design)*
20. **Als Nutzer** möchte ich, dass **die wichtigsten Aktionen (Training starten, speichern)** leicht erreichbar sind,
damit ich beim Training keine Zeit verliere. *(Implementiert)*
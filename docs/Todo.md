TODO – Technische Umsetzung in ClickUp (in 08_clickup_struktur.md ausarbeiten)

Folgende Punkte sind technische Umsetzungsfragen und gehören nicht zur fachlichen Prozessdefinition:

1. Konkrete Spalten / Custom Fields

Exakte Feldnamen (z. B. "Gesamtmenge", "Lieferdatum", "Herkunft")

Feldtypen (Datum, Dropdown, Zahl, Benutzerfeld etc.)

Pflicht- oder optionale Felder

Berechnungslogik (z. B. Offen = Gesamtmenge – Geliefert)

2. Rollen- und Zuweisungslogik

Wird "Verantwortlicher" als Benutzerfeld geführt?

Erfolgt automatische Zuweisung anhand des Status?

Wie wird zwischen festen Rollen (Dispo, Lager, Einkauf) und baustellenspezifischen Rollen (Polier, Bauleiter) unterschieden?

Wer darf welchen Status technisch setzen (Rechte-Matrix)?

3. Status-Übergänge

Darf ein Status übersprungen werden?

Wie wird „Klärung offen“ technisch behandelt?

Müssen bestimmte Statusbedingungen erfüllt sein?

4. Subtask-Logik

Werden Subtasks vollständig unabhängig geführt?

Gibt es optionale Status-Synchronisation?

Haben Subtasks eigene Mengenfelder?

5. Views und Auswertungen

Bauleiter-Cockpit (offene Aufgaben nach Termin und Priorität)

Offene Aufgaben je Baustelle

Filter für Terminüberschreitungen

Übersicht nach Herkunft (Extern / Lager / andere Baustelle)

6. Automationen

Erinnerung bei Terminüberschreitung

Optionale Statusanpassung bei Abschluss

Automatische Zuweisung je Status (falls gewünscht)

7. Vorbereitung Backend / Lieferschein-App (Zukunft)

Umgang mit Positionen (Struktur vs. Subtasks)

Speicherung von Lieferdatum und Beleg

Perspektivische QR-Code-Verknüpfung

Ziel:
Technische Klarheit ohne Überladung des Systems.

Hinweis:
Dieses System priorisiert Übersicht und Nachvollziehbarkeit.
Technische Eleganz ist nachrangig gegenüber praktischer Anwendbarkeit.


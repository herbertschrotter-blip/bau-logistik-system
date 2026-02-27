# Prozessdefinition (Phase 1 – ClickUp)

Dieses Dokument beschreibt, wie Bedarfe auf der Baustelle künftig als Aufgaben in ClickUp erfasst und abgewickelt werden.

**Ziel:** Jeder weiß jederzeit:

* Was wird gebraucht?
* Wer kümmert sich darum?
* Welchen Status hat es?
* Wie viel ist noch offen?
* Ist die Aufgabe erledigt oder hinfällig?

---

## 1. Grundbegriffe

### Aufgabe

Eine Aufgabe ist eine konkrete Anforderung nach Material oder Leistung für eine Baustelle.

**Grundregel:**

> Eine Aufgabe = ein ClickUp-Task

* Kein eigener Task für Lager oder externe Bestellung

---

### Mehrere Positionen innerhalb einer Aufgabe

Eine Aufgabe kann mehrere Materialpositionen enthalten.

**Beispiel:**

* 30 Stk AQ60
* 20 Stk AQ82
* 5 t Bewehrung

Diese Positionen gehören fachlich zu einer Aufgabe (z. B. „Bewehrung EG H60“).

**Wichtig:**

* Positionen sind Teil der Aufgabe
* Die Gesamtsteuerung (Status, Geliefert, Offen) erfolgt immer auf Ebene der Hauptaufgabe

---

### Umgang mit Subtasks

Subtasks dürfen in Phase 1 frei verwendet werden, wenn dies der Übersicht dient oder einzelne Materialpositionen separat nachverfolgt werden sollen.

**Typische Anwendungsfälle:**

* Schalung mit mehreren Elementtypen
* Bewehrung mit unterschiedlichen Positionen
* Teillieferungen einzelner Komponenten

**Dabei gilt:**

* Subtasks können eigene Status haben
* Subtasks können eigene Mengen enthalten
* Die Hauptaufgabe dient als übergeordnete Klammer und Übersicht

Die Hauptaufgabe muss nicht zwingend jede Detailbewegung logisch widerspiegeln.
Sie dient der Gesamttransparenz und Koordination.

---

## 2. Start einer Aufgabe

### Auslöser

Eine Aufgabe entsteht, wenn der Polier feststellt:

* Material wird benötigt
* Der aktuelle Bestand reicht nicht
* Ohne Nachschub droht Verzögerung oder Stillstand

---

### Erstellung

Der Polier erstellt in der passenden Baustellen-Liste eine Aufgabe mit:

* Klarem Titel (Material + Menge)
* Gesamtmenge + Einheit
* Gewünschtem Liefertermin
* Dringlichkeit (Normal / Dringend / Sehr dringend)

Die Baustelle ist bereits durch die Liste definiert.

**Status beim Anlegen:** Angefordert

---

## 3. Fachlich erforderliche Informationsfelder

Für jede Aufgabe sind fachlich folgende Informationen relevant:

### Pflichtinformationen

* Materialbezeichnung (Titel der Aufgabe)
* Gesamtmenge + Einheit
* Gewünschter Liefertermin
* Dringlichkeit / Priorität
* Status (Verantwortungsphase)
* Verantwortliche Rolle (wird automatisch aus dem Status abgeleitet)

**Grundsatz zur Verantwortlichkeit:**
Die verantwortliche Rolle ergibt sich fachlich aus dem aktuellen Status.

**Beispiele:**

* Status „Bauleiter prüfen" → Verantwortlich: Bauleiter
* Status „Dispo organisieren" → Verantwortlich: Dispo
* Status „Lager prüfen" → Verantwortlich: Lager

Die konkrete technische Automatisierung dieser Zuordnung ist Teil der ClickUp-Umsetzung und wird separat definiert.

---

### Ergänzende Informationen

* Tatsächliches Lieferdatum (bei Lieferung)
* Herkunft der Lieferung (Extern / Lager / andere Baustelle)

---

### Systemseitig automatisch vorhanden

* Ersteller
* Erstellungsdatum
* Kommentare

Die konkrete technische Umsetzung dieser Informationen als Spalten / Custom Fields in ClickUp ist **nicht Teil der Prozessdefinition** und wird im Dokument `08_clickup_struktur.md` beschrieben.

---

## 4. Änderung einer bestehenden Aufgabe

Eine bestehende Aufgabe darf angepasst werden, wenn sich der Bedarf ändert.

### Typische Fälle

* Menge erhöht oder reduziert sich
* Positionen werden ergänzt oder gestrichen
* Liefertermin ändert sich

### Regeln

* Änderungen erfolgen innerhalb derselben Aufgabe (kein neuer Task)
* Folgende Felder werden bei Bedarf angepasst:

  * Gesamtmenge (bei Mengenänderung)
  * Positionen in der Beschreibung
  * Gewünschter Liefertermin
  * Dringlichkeit
* Die aktualisierten Werte ersetzen die bisherige Planung
* Bei externer Bestellung informiert die Dispo bzw. der Einkauf aktiv über die Änderung
* Wesentliche Änderungen werden im Kommentar kurz dokumentiert

**Ziel:** Vermeidung von Doppelaufgaben und klare Nachvollziehbarkeit von Anpassungen.

---

## 5. Ablauf / Lebenszyklus

Die Status bilden in Phase 1 die jeweils verantwortliche Rolle ab.
Ein Status bedeutet: Diese Stelle ist aktuell am Zug.

Der Status wird grundsätzlich von der Rolle gesetzt, die mit ihrer Bearbeitung beginnt oder sie abschließt.

---

### Angefordert (Polier)

Polier legt Aufgabe an.
Status bleibt auf „Angefordert“, bis der Bauleiter die Aufgabe aktiv übernimmt und den Status auf „Bauleiter prüfen“ setzt. Eine direkte Übernahme durch Dispo ist nur zulässig, wenn keine Bauleiter-Prüfung erforderlich ist.

---

### Klärung offen / Rückfrage

Es besteht eine offene Frage (z. B. Menge unklar, Planung fehlt, Budget ungeklärt).
Berechtigt zum Setzen dieses Status sind: Bauleiter, Dispo oder Einkauf.

Nach Klärung wird der vorherige Bearbeitungsstatus wieder aufgenommen.

---

### Bauleiter prüfen

Bauleiter setzt den Status auf „Bauleiter prüfen“, sobald er die Aufgabe bearbeitet.
Nach Freigabe setzt er den Status auf „Dispo organisieren“.

---

### Dispo organisieren

Dispo entscheidet über den weiteren Weg:

* Prüfung durch Lager notwendig → Status „Lager prüfen"
* Direkt externe Bestellung → Status „Einkauf bestellen"

---

### Lager prüfen

Lager prüft interne Verfügbarkeit oder Umlagerung.
Rückmeldung erfolgt an Dispo.

Dispo setzt anschließend den nächsten Status (z. B. „Unterwegs“ oder „Einkauf bestellen“).

---

### Einkauf bestellen (falls nötig)

Einkauf löst externe Bestellung aus.
Nach Bestellbestätigung wird der Status auf „Unterwegs“ gesetzt.

---

### Unterwegs

Lieferung ist terminiert oder auf dem Weg zur Baustelle.

---

### Geliefert (Baustelle prüfen)

Ware ist angekommen.
Der Polier setzt den Status auf „Geliefert“ nach Prüfung der Lieferung.

---

### Abgeschlossen

Kein weiterer Handlungsbedarf besteht.

---

### Hinfällig

Aufgabe wird nicht mehr benötigt.

---

## 6. Definition des Status „Unterwegs“

Der Status „Unterwegs“ wird gesetzt, wenn eine Lieferung verbindlich angekündigt oder bereits auf dem Weg zur Baustelle ist.

Er darf gesetzt werden, wenn:

* Eine externe Bestellung bestätigt wurde und ein Liefertermin vorliegt
* Ein interner Transport organisiert und terminiert ist

**„Unterwegs“ bedeutet:**

* Die Organisation ist abgeschlossen
* Die Verantwortung liegt bis zur Ankunft beim Transport bzw. Lieferanten

Der Status wird in der Regel von Dispo oder Einkauf gesetzt.

---

## 7. Umgang mit Teillieferungen

### Felder in ClickUp

* Gesamtmenge
* Geliefert
* Offen (Gesamtmenge – Geliefert)

**Regel:**
Teillieferung = Feld „Geliefert“ erhöhen.

Solange „Offen“ größer als 0 ist, bleibt die Aufgabe aktiv.

Hinweis:
Die Mengen dienen in Phase 1 ausschließlich der Übersicht und Orientierung – nicht einer buchhalterisch exakten Bestandsführung.

---

## 8. Wann ist eine Aufgabe abgeschlossen?

Eine Aufgabe gilt als abgeschlossen, wenn:

* Die Lieferung erfolgt ist
* Oder keine weitere Aktivität notwendig ist

Eine vollständige rechnerische Übereinstimmung zwischen „Gesamtmenge“ und „Geliefert“ ist in Phase 1 nicht zwingend Voraussetzung.

**Entscheidend ist:** Es besteht kein offener Handlungsbedarf mehr.

---

## 9. Wann ist eine Aufgabe hinfällig?

Eine Aufgabe ist hinfällig, wenn:

* Material nicht mehr benötigt wird
* Sie doppelt angelegt wurde

**Berechtigt:**

* Polier
* Bauleiter

Kommentar optional.

---

## 10. Umgang mit Terminüberschreitung

Wenn der gewünschte Liefertermin überschritten wird und die Aufgabe nicht auf „Geliefert“ oder „Abgeschlossen“ steht, besteht Prüfbedarf.

**Regel:**

* Die aktuell verantwortliche Rolle prüft den Status der Aufgabe
* Ursache der Verzögerung wird geklärt (z. B. Lieferant, interne Organisation, fehlende Freigabe)
* Der Liefertermin wird bei Bedarf angepasst
* Bei wesentlichen Verzögerungen erfolgt kurze Information an Bauleiter

**Ziel:** Vermeidung von „hängenden“ Aufgaben und transparente Terminsteuerung ohne formale Eskalationskette.

---

## 11. Umgang mit Umlaufmaterial (z. B. Schalung)

Umlaufmaterial wird in Phase 1 bewusst grob geführt.

* Umlagerungen werden als normale Aufgabe erfasst
* Keine exakte Bestandsbuchhaltung
* Mengen dienen der Orientierung

**Ziel:** Transparenz statt Perfektion.

---

## 12. Prinzip

In Phase 1 bleibt das System bewusst einfach:

* Klare Status
* Klare Mengenfelder
* Keine unnötige Bürokratie

> Transparenz- und Koordinationssystem für die Baustelle.

Es dient der Übersicht und Abstimmung – nicht als Lager- oder Buchhaltungssystem.

---

## TODO – Technische Umsetzung in ClickUp (in `08_clickup_struktur.md` ausarbeiten)

Folgende Punkte sind technische Umsetzungsfragen und gehören **nicht** zur fachlichen Prozessdefinition:

### 1. Konkrete Spalten / Custom Fields

* Exakte Feldnamen (z. B. `Gesamtmenge`, `Lieferdatum`, `Herkunft`)
* Feldtypen (Datum, Dropdown, Zahl, Benutzerfeld etc.)
* Pflicht- oder optionale Felder
* Berechnungslogik (z. B. `Offen = Gesamtmenge – Geliefert`)

---

### 2. Rollen- und Zuweisungslogik

* Wird `Verantwortlicher` als Benutzerfeld geführt?
* Erfolgt automatische Zuweisung anhand des Status?
* Wie wird zwischen festen Rollen (Dispo, Lager, Einkauf) und baustellenspezifischen Rollen (Polier, Bauleiter) unterschieden?
* Wer darf welchen Status technisch setzen (Rechte-Matrix)?

---

### 3. Status-Übergänge

* Darf ein Status übersprungen werden?
* Wie wird „Klärung offen“ technisch behandelt?
* Müssen bestimmte Statusbedingungen erfüllt sein?

---

### 4. Subtask-Logik

* Werden Subtasks vollständig unabhängig geführt?
* Gibt es optionale Status-Synchronisation?
* Haben Subtasks eigene Mengenfelder?

---

### 5. Views und Auswertungen

* Bauleiter-Cockpit (offene Aufgaben nach Termin und Priorität)
* Offene Aufgaben je Baustelle
* Filter für Terminüberschreitungen
* Übersicht nach Herkunft (Extern / Lager / andere Baustelle)

---

### 6. Automationen

* Erinnerung bei Terminüberschreitung
* Optionale Statusanpassung bei Abschluss
* Automatische Zuweisung je Status (falls gewünscht)

---

### 7. Vorbereitung Backend / Lieferschein-App (Zukunft)

* Umgang mit Positionen (Struktur vs. Subtasks)
* Speicherung von Lieferdatum und Beleg
* Perspektivische QR-Code-Verknüpfung

---

### Ziel

Technische Klarheit ohne Überladung des Systems.

### Hinweis

Dieses System priorisiert Übersicht und Nachvollziehbarkeit.
Technische Eleganz ist nachrangig gegenüber praktischer Anwendbarkeit.

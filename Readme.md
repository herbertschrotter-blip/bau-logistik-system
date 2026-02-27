# BauLogistik-System – Einfache Erklärung

## Wozu das Ganze?

Dieses System soll die Materialorganisation auf der Baustelle einfacher und transparenter machen.

Es ist **kein Lagerprogramm**, kein ERP-System und keine Buchhaltung.

Es ist ein **Organisationswerkzeug**.

---

## Was soll es lösen?

Typische Probleme auf Baustellen:

* Material wird mündlich bestellt
* Niemand weiß genau, wer gerade dran ist
* Liefertermine gehen unter
* Aufgaben „hängen irgendwo"
* Keine Übersicht über offene Bedarfe

Das System sorgt dafür, dass:

* jeder Bedarf als Aufgabe sichtbar ist
* klar ist, wer gerade verantwortlich ist
* Termine und Prioritäten erkennbar sind
* Blockaden sichtbar werden
* erledigte Themen sauber abgeschlossen werden

---

## Wie funktioniert es – einfach erklärt?

1. Der Polier erstellt eine Aufgabe (Bedarf).
2. Der Status zeigt, wer jetzt verantwortlich ist.
3. Jede Rolle setzt den Status weiter, wenn sie fertig ist.
4. Wenn etwas blockiert ist, wird **„Klärung offen“** gesetzt.
5. Wenn geliefert wurde, wird auf **„Geliefert“** gesetzt.
6. Wenn kein Handlungsbedarf mehr besteht, wird abgeschlossen.

Der Status ist also kein Deko-Element, sondern zeigt immer:

> **Wer ist aktuell verantwortlich?**

---

## Was ist bewusst NICHT Ziel?

* Keine exakte Lagerbuchhaltung
* Keine perfekte Bestandsführung
* Keine komplizierte Automationslogik
* Kein Controlling-System

Mengen dienen der Orientierung.
Das System soll helfen – nicht zusätzliche Arbeit erzeugen.

---

## Was bringt es konkret?

* Bauleiter sehen alle offenen Themen
* Dispo weiß, was organisiert werden muss
* Lager weiß, wann geprüft werden muss
* Einkauf sieht, was bestellt werden muss
* Baustelle sieht, was unterwegs ist

Du bekommst eine klare, nachvollziehbare Struktur statt Zuruf-System.

---

## Kurz gesagt

Das BauLogistik-System ist ein

> **Transparenz- und Koordinationswerkzeug**

für die Baustelle.

Mehr nicht – aber genau das ist der Mehrwert.

---

## Was ist künftig geplant? (Perspektive)

Auch wenn Phase 1 bewusst einfach gehalten ist, gibt es eine klare Weiterentwicklungs-Vision.

### 1. Digitale Lieferscheine

* Zu jeder Aufgabe kann künftig ein digitaler Lieferschein erstellt oder hochgeladen werden.
* Lieferscheine werden direkt der Aufgabe zugeordnet.
* Lieferdatum und Beleg sind dokumentiert.

**Ziel:** Nachvollziehbarkeit ohne Papierchaos.

---

### 2. QR-Code pro Lieferschein (nur Navigation)

Der QR-Code dient ausschließlich der Navigation.

* Jeder Lieferschein erhält einen eigenen QR-Code.
* Der QR-Code enthält nur Navigationsinformationen.
* Beim Scannen öffnet sich direkt die Route im Navigationsdienst (z. B. Google Maps).

Hinterlegt werden:

* Zieladresse der Lieferung
* Optional mehrere Stationen bei Umlagerung
* Reihenfolge der Anfahrpunkte

Der Startpunkt ist immer der aktuelle Standort des Fahrers.

Der QR-Code dient **nicht** zur Dokumentenanzeige, Statusänderung oder Datenbearbeitung.

**Ziel:** Einfache, klare Routenführung ohne zusätzliche Systemfunktionen.

---

### 3. Lieferschein mit Sprachunterstützung

Ein großes Problem ist die Sprachbarriere zwischen Dispo und LKW-Fahrern.

Geplant ist:

* Hinterlegung des Fahrers im System
* Angabe der gesprochenen Sprache
* Möglichkeit, Anweisungen beim Erstellen des Lieferscheins einzutragen

Beispiel:

Die Dispo schreibt eine Anweisung auf Deutsch.
Das System erzeugt automatisch:

* eine Version auf Deutsch (Original)
* eine Version in der Sprache des Fahrers

Optional:

* Ausdruck als Beilagezettel

**Ziel:** Weniger Missverständnisse bei Anlieferung und Baustellenzufahrt.

---

### 4. Schrittweise Erweiterung – kein Big Bang

Diese Erweiterungen kommen erst, wenn der einfache Organisationsprozess stabil funktioniert.

* **Phase 1:** Transparenz und Struktur
* **Phase 2:** Digitale Belege
* **Phase 3:** Erweiterte Navigation / App-Anbindung

Die Grundlage bleibt immer:

> Ein einfaches, funktionierendes Organisationssystem.

---

## Zukunftsmusik: Mini-„Fahrer-App“ (optional)

Aktuell ist **keine Fahrer-App geplant**.

Falls später sinnvoll, wäre eine sehr schlanke Lösung möglich – ohne Store-App und ohne Login (online-only):

* Fahrer scannt einen QR-Code oder öffnet einen Link
* Es öffnet sich eine einfache Web-Seite
* Buttons setzen Zeitstempel wie **Abfahrt**, **Ankunft**, **Entladen fertig**
* Optional: Foto oder Lieferschein hochladen

### Technisches Prinzip (minimal)

* QR/Link enthält einen sicheren Token (keine ClickUp-Accounts für Fahrer notwendig)
* Ein kleines Backend schreibt die Zeitstempel als Felder oder Kommentare in ClickUp

**Wichtig:**

Dies ist ausdrücklich **kein Phase-1-Thema**, sondern nur eine mögliche spätere Erweiterung, wenn der Basisprozess stabil läuft.

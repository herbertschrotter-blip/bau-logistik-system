# ClickUp Baulogistik – Prozessdefinition Phase 1

---

# 1. SYSTEMLOGIK – WIE FUNKTIONIERT DAS SYSTEM?

## 1.1 Grundprinzip

**Eine Aufgabe = ein ClickUp-Task**
Eine Aufgabe beschreibt einen konkreten Material- oder Leistungsbedarf für eine Baustelle.

Es werden keine separaten Tasks erstellt für:

* Lager
* Einkauf
* Umlagerungen

Alles läuft in einem Task.

---

## 1.2 Pflichtinformationen je Aufgabe

Jede Aufgabe enthält folgende Kerninformationen:

**Vom Polier beim Anlegen festgelegt:**

* Materialbezeichnung (Titel)
* Gesamtmenge + Einheit
* Gewünschter Liefertermin
* Dringlichkeit (Standard: „Normal“, bei Bedarf „Dringend“ oder „Sehr dringend“)

Diese vier Angaben werden ausschließlich vom Polier definiert und bilden die fachliche Grundlage der Aufgabe.

**Systemseitig automatisch gesetzt beim Anlegen:**

* Status = 🔷 **ANGEFORDERT**
* Ersteller
* Erstellungsdatum
* Kommentare

Der Status startet immer auf 🔷 **ANGEFORDERT** und wird im weiteren Verlauf nacheinander von folgenden Rollen bearbeitet und weitergesetzt:

Bauleiter → Dispo → Lager / Einkauf → am Ende wieder Polier.

Die verantwortliche Rolle ergibt sich immer aus dem aktuellen Status.

Ergänzend möglich:

* Geliefert
* Offen
* Herkunft (Extern / Lager / andere Baustelle)
* Tatsächliches Lieferdatum
* Custom Field: **Lagerstatus** (wird im Status 🔷 **LAGER PRÜFEN** vom Lager gepflegt)

Definition Custom Field „Lagerstatus“:

* Verfügbar
* Teilverfügbar
* Nicht verfügbar
* Umlagern

Bei Auswahl „Umlagern“ dokumentiert das Lager im Kommentar verbindlich:

* Von welchem Lagerplatz / welcher Baustelle
* Geplantes Transportdatum

---

## 1.3 Subtasks (optional)

Subtasks dürfen verwendet werden, wenn:

* mehrere Positionen separat nachverfolgt werden sollen
* Teillieferungen getrennt dokumentiert werden sollen
* komplexe Anforderungen (z. B. Schalung / Bewehrung) bestehen

Die Hauptaufgabe bleibt die Steuerungsebene.

---

# 2. WORKFLOW – WER MACHT WAS?

Der Status zeigt immer an, welche Rolle aktuell verantwortlich ist.

Ein Statuswechsel bedeutet: Verantwortung wechselt.

---

# 👷 POLIER – Startpunkt

## Wann wird eine Aufgabe erstellt?

Wenn:

* Material fehlt
* Bestand nicht ausreicht
* Ohne Nachschub Verzögerung droht

## Was trägt der Polier ein?

* Klarer Titel (Material + Menge)
* Gesamtmenge + Einheit
* Liefertermin
* Dringlichkeit

## Status beim Anlegen

Wird automatisch auf 🔷 **ANGEFORDERT** gesetzt.

Danach wartet der Polier.

---

# 🏗 BAULEITER – Prüfung & Freigabe

## Status: 🔷 **BAULEITER PRÜFEN**

Bauleiter prüft:

* fachliche Notwendigkeit
* Mengenplausibilität
* Termin
* Budget (falls relevant)

Der Bauleiter trägt die vollständige Entscheidungsverantwortung für den weiteren Beschaffungsweg.

Er entscheidet verbindlich:

* Interne Lösung über Lager
* Externe Bestellung über Einkauf

Nach seiner fachlichen Prüfung legt der Bauleiter den weiteren Ablauf fest und setzt – je nach Entscheidung – den Status auf 🔷 **DISPO ORGANISIEREN** oder direkt auf 🔷 **EINKAUF BESTELLEN**.

Setzt der Bauleiter direkt auf 🔷 **EINKAUF BESTELLEN**, erfolgt die Bestellung durch den Einkauf.
Der Einkauf stimmt sich anschließend mit der Dispo ab, wann die Ware auf die Baustelle geliefert bzw. disponiert wird.

Mögliche alternative Entscheidung:

* Rückfrage → Status 🔷 **KLÄRUNG OFFEN**

---

# 🚛 DISPO – Organisationsverantwortung

## Status: 🔷 **DISPO ORGANISIEREN**

Die Entscheidung über den Beschaffungsweg trifft der Bauleiter.

Nach Freigabe durch den Bauleiter organisiert die Dispo ausschließlich die operative Umsetzung.

Die Dispo setzt entsprechend der Bauleiter-Entscheidung:

* Bei interner Lösung → Status 🔷 **LAGER PRÜFEN**

---

# 🏬 LAGER – Interne Verfügbarkeit

## Status: 🔷 **LAGER PRÜFEN**

Lager:

* prüft Bestand
* setzt das Custom Field **Lagerstatus**
* organisiert bei Bedarf Umlagerung
* dokumentiert Details zur Umlagerung im Kommentar (Herkunft + Termin)

Das Custom Field „Lagerstatus“ ist verpflichtend zu pflegen, solange der Status 🔷 **LAGER PRÜFEN** aktiv ist.

Rückmeldung an Dispo:

Das Lager meldet im Task (Kommentar) zurück:

* ob **wir intern liefern** (eigener Transport)
* oder ob **extern geliefert wird** (Lieferant/Frächter)
* welchen Termin es dazu gibt bzw. wann er realistisch ist

Danach setzt Dispo – **wenn wir intern liefern und der Termin fix ist** – den Status auf **🔷 **UNTERWEGS****.

Wenn extern geliefert wird und eine Bestellung nötig ist, setzt Dispo (in Abstimmung mit Bauleiter) den Status auf **🔷 **EINKAUF BESTELLEN****.

---

# 🛒 EINKAUF – Externe Bestellung

## Status: 🔷 **EINKAUF BESTELLEN**

Einkauf:

* löst Bestellung aus
* erhält Bestätigung
* stimmt sich mit Dispo ab, wann die Ware disponiert bzw. ausgeliefert wird

Liefertermin-Logik:

* Wenn **wir intern liefern**, setzt die Dispo den Liefertermin und später den Status **🔷 **UNTERWEGS****.
* Wenn **der Händler direkt auf die Baustelle liefert**, setzt der Einkauf – in Abstimmung mit dem Polier – den Liefertermin und anschließend den Status **🔷 **UNTERWEGS****.

---

# 🚚 🔷 **UNTERWEGS**

Bedeutung:

* Lieferung ist terminiert oder auf dem Weg
* Organisation abgeschlossen
* Verantwortung liegt bis zur Ankunft beim Transport / Lieferanten

Gesetzt durch:

* **Dispo**, wenn wir intern liefern und der Termin fix ist
* **Einkauf**, wenn extern bestellt wurde und die Bestätigung inkl. Liefertermin vorliegt

---

# 📦 🔷 **GELIEFERT**

Polier prüft:

* Menge
* Qualität
* Vollständigkeit

Danach:

→ Status 🔷 **GELIEFERT**

Wenn kein weiterer Handlungsbedarf besteht:

→ 🔷 **ABGESCHLOSSEN**

---

# ❌ 🔷 **HINFÄLLIG**

Eine Aufgabe wird auf 🔷 **HINFÄLLIG** gesetzt, wenn:

* Material nicht mehr benötigt wird
* Aufgabe doppelt angelegt wurde

Berechtigt:

* Polier
* Bauleiter

---

# 3. SONDERREGELN

## 3.1 Teillieferungen

Felder:

* Gesamtmenge
* Geliefert
* Offen (Gesamtmenge – Geliefert)

Regel:

Teillieferung = Feld „Geliefert“ erhöhen.

Solange „Offen“ > 0 ist, bleibt die Aufgabe aktiv.

Die Mengen dienen der Übersicht – nicht der buchhalterischen Bestandsführung.

---

## 3.2 Terminüberschreitung

Wenn der gewünschte Liefertermin überschritten wird und die Aufgabe nicht auf 🔷 **GELIEFERT** oder 🔷 **ABGESCHLOSSEN** steht:

Die aktuell verantwortliche Rolle prüft:

* Ursache der Verzögerung
* neuen Liefertermin
* Informationsbedarf an Bauleiter

Ziel: Keine hängenden Aufgaben.

---

## 3.3 Umlaufmaterial

* Wird als normale Aufgabe erfasst
* Keine exakte Bestandsbuchhaltung
* Fokus auf Transparenz

---

# 4. KOMPAKTÜBERSICHT JE ROLLE

## 👷 Polier

* Bedarf erkennen
* Task anlegen
* Lieferung prüfen
* 🔷 **GELIEFERT** setzen

## 🏗 Bauleiter

* Bedarf prüfen
* Beschaffungsweg festlegen (intern oder extern)
* Status 🔷 **DISPO ORGANISIEREN** setzen
* Bei Unklarheiten → 🔷 **KLÄRUNG OFFEN**

## 🚛 Dispo

* Umsetzung der Bauleiter-Entscheidung organisieren
* Bei interner Lieferung: Transporttermin festlegen
* Bei externer Bestellung: Termin mit Einkauf abstimmen
* **🔷 **UNTERWEGS**** setzen (nur bei interner Lieferung mit fixem Termin)

## 🏬 Lager

* Bestand prüfen
* Umlagerung organisieren
* Rückmeldung geben

## 🛒 Einkauf

* Extern bestellen
* Liefertermin sichern
* 🔷 **UNTERWEGS** setzen

---

# 5. PRINZIP PHASE 1

* Klare Status
* Klare Verantwortlichkeit
* Klare Mengenfelder
* Keine unnötige Bürokratie

Ziel: Transparenz- und Koordinationssystem für die Baustelle – kein Lager- oder Buchhaltungssystem.

---

# 6. MINI-FLUSSDIAGRAMM – PROZESSÜBERSICHT

```
[POLIER]
    ↓
🔷 **ANGEFORDERT**
    ↓
🔷 **BAULEITER PRÜFEN**
    ↓
┌───────────────────────────────────┐
│ ENTSCHEIDUNG BAULEITER           │
└───────────────────────────────────┘
        ↓                    ↓
   INTERN                EXTERN
        ↓                    ↓
🔷 **DISPO ORGANISIEREN**     🔷 **EINKAUF BESTELLEN**
        ↓                    ↓
🔷 **LAGER PRÜFEN**           Bestellung durch Einkauf
        ↓                    ↓
Lagerstatus setzen      ┌────────────────────────────┐
Rückmeldung an Dispo    │ Direktlieferung Händler?  │
        ↓               └────────────────────────────┘
        ↓                    ↓                ↓
   INTERNER                JA               NEIN
   TRANSPORT               ↓                 ↓
        ↓           Einkauf setzt       Abstimmung
Dispo setzt Termin    Liefertermin       mit Dispo
        ↓           (mit Polier)            ↓
        └──────────────┬────────────────────┘
                       ↓
                 🔷 **UNTERWEGS**
                       ↓
                 🔷 **GELIEFERT**
                       ↓
                 🔷 **ABGESCHLOSSEN**
```

Legende:

* INTERN = Lieferung durch eigenen Transport
* EXTERN = Bestellung beim Lieferanten
* 🔷 **UNTERWEGS** wird gesetzt von:

  * Dispo bei interner Lieferung
  * Einkauf bei Direktlieferung durch Händler

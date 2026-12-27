# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – Intelligente Workflow-Automatisierung für den Mittelstand

---

## Teil 1: One-Pager „Jarvis Agenten-Netzwerk für Ihr Unternehmen“

### Mehr Produktivität ohne zusätzliche Personalkosten
Täglich binden manuelle Dateneingaben, E-Mail-Sortierung und wiederkehrende Routineaufgaben wertvolle Fachkräfte. Das **Jarvis Agenten-Netzwerk** verbindet Ihre bestehende Softwarelandschaft (CRM, ERP, E-Mail, DMS) über sichere Schnittstellen und KI-gestützte Logiken zu einem reibungslosen, autonomen Workflow. 

Ihre Mitarbeiter werden von zeitraubender Datenjonglage befreit und gewinnen Fokus für das Wesentliche: Kunden, Strategie und Wertschöpfung.

---

### Ihr messbarer Nutzen
* **Bis zu 70 % schnellere Durchlaufzeiten:** Reaktionszeiten bei Anfragen und Freigaben sinken von Tagen auf Minuten.
* **Fehlerreduktion gegen Null:** Übertragungsfehler und Informationsverluste gehören der Vergangenheit an.
* **24/7 Einsatzbereitschaft:** Digitale Assistenten arbeiten rund um die Uhr – auch am Wochenende und bei Auftragsspitzen.
* **Human-in-the-Loop-Prinzip:** Kritische Entscheidungen verbleiben immer bei Ihren Fachkräften; der Agent bereitet alles entscheidungsreif vor.

---

### Der strukturierte Rollout in 4 Schritten

```
[1. Quick-Check & Scope] ➔ [2. Prototyp (14 Tage)] ➔ [3. Integration & Test] ➔ [4. Livegang & Betreuung]
```

1. **Quick-Check & Scope (Tag 1–5):** Identifikation des Workflows mit dem höchsten ROI. Festlegung klarer KPIs.
2. **Prototyping & Validierung (Tag 6–15):** Erstellung eines funktionsfähigen Prototyps in einer gesicherten Testumgebung.
3. **Integration & Schulung (Tag 16–25):** Anbindung an Ihre Produktivsysteme, Einrichtung von Ausfallsicherungen und Teamschulung.
4. **Go-Live & Betreuung (Ab Tag 26):** Kontinuierliches Monitoring, Wartung bei API-Änderungen und laufende Optimierung.

---

### Transparente Investitionsmodelle

| Paket | Setup (einmalig) | Laufende Betreuung / Monat | Enthaltene Leistung |
| :--- | :--- | :--- | :--- |
| **Starter** *(1 Kern-Prozess)* | **2.490 €** | **350 €** | 1 End-to-End-Workflow (z. B. Rechnungs-Vorprüfung), API-Monitoring, 4h Support/Monat |
| **Advanced** *(2–3 Prozesse)* | **5.900 €** | **650 €** | Bis zu 3 vernetzte Prozesse, Pufferung bei Lastspitzen, monatlicher Optimierungsbericht |
| **Enterprise** *(Multi-Agenten)* | **9.800 €** | **950 €** | Komplexe Architektur mit LLM-Orchestrierung, Notfall-SLA (unter 4h), monatliche Strategie-Session |

*Alle Preise zzgl. gesetzl. MwSt. und allfälliger Drittanbieter-Gebühren (z. B. Modell-API-Kosten nach Verbrauch).*

---

## Teil 2: Drei bewährte Automatisierungs-Bausteine

### Baustein A: Smart Inbound & Angebotseingang
* **Ausgangslage:** Ausschreibungen, Angebotsanfragen oder Lieferantenangebote treffen formlos per E-Mail, Webformular oder PDF ein. Mitarbeiter müssen PDFs öffnen, Daten manuell ins CRM abtippen und Kollegen zuweisen.
* **Die Jarvis-Lösung:**
  1. E-Mail-Überwachung einer zentralen Inbox (z. B. `angebote@unternehmen.de`).
  2. Intelligente Extraktion relevanter Datenpunkte (Kunde, Leistungsdaten, Fristen, Budget, Positionen) mittels moderner Parser und LLMs.
  3. Automatische Dublettenprüfung im CRM/ERP.
  4. Anlage eines strukturierten Deals/Tickets inklusive vorbereitetem Antwort-Entwurf oder Aufgabenzuweisung an den zuständigen Vertriebler via Teams/Slack.
* **Ergebnis:** Reaktionszeit von durchschnittlich 18 Stunden auf unter 5 Minuten gesenkt. Kein Lead geht verloren.

---

### Baustein B: Intelligente Eingangsrechnungs-Vorprüfung
* **Ausgangslage:** Eingangsrechnungen landen unsortiert im Mailpostfach, werden ausgedruckt oder manuell in Ordnern abgelegt. Die buchhalterische Prüfung nach § 14 UStG sowie der Abgleich mit Bestellscheinen frisst Stunden.
* **Die Jarvis-Lösung:**
  1. Automatischer PDF-Abruf aus Postfächern oder Scan-Ordnern.
  2. Metadaten-Extraktion: IBAN, Steuernummer, Rechnungsnummer, Brutto/Netto, Einzelposten.
  3. Vollautomatischer Abgleich gegen offene Bestellungen / PO-Nummern im ERP-System.
  4. Validierung auf Pflichtangaben gem. § 14 UStG; Abgleich von IBAN mit Stammdaten zur Betrugsprävention (Payment Fraud).
  5. Bei 100 % Deckung: Vorkontierung und Übergabe an DATEV / Buchhaltungssoftware. Bei Unstimmigkeiten: Eskalation mit Markierung der Abweichung an den Einkauf.
* **Ergebnis:** Bis zu 80 % der Standardrechnungen laufen berührungslos durch („Dunkelverarbeitung“).

---

### Baustein C: Support-Triage & Vorqualifizierung
* **Ausgangslage:** Kundenanfragen kommen mit unterschiedlicher Dringlichkeit herein. Wichtige Reklamationen von A-Kunden stehen hinter simplen Standardfragen (z. B. „Wo bleibt mein Paket?“) in der Warteschlange.
* **Die Jarvis-Lösung:**
  1. Ingestion über Zendesk, Freshdesk, Jira Service Management oder E-Mail.
  2. Sentiment-Analyse und Klassifizierung: Dringlichkeit, Thema, Sprache und Kundensegmentierung (A/B/C-Kunde aus dem CRM).
  3. Automatisches Tagging, Priorisierung und Zuweisung an den spezialisierten Mitarbeiter.
  4. Generierung eines fundierten Antwortentwurfs für Standardfragen auf Basis einer internen Wissensdatenbank (RAG-Architektur), der vom Agenten nur noch mit einem Klick freigegeben werden muss.
* **Ergebnis:** First-Response-Time sinkt drastisch; Support-Teams sparen bis zu 40 % der Tipparbeit.

---

## Teil 3: Häufige Einwände und wie wir ihnen begegnen

#### Einwand 1: „Wie sieht es mit Datenschutz und DSGVO aus? Wir dürfen keine Daten in fremde Clouds senden.“
> **Jarvis-Antwort:** Datenschutz ist die Basis unseres Architekturentwurfs. Wir arbeiten primär über zertifizierte Schnittstellen in der EU (z. B. deutsche Azure-Rechenzentren oder Hetzner-Server) und schließen mit Ihnen lückenlose Auftragsverarbeitungsverträge (AVV) ab. Es findet **kein Training** von öffentlichen KI-Modellen mit Ihren Unternehmensdaten statt. Auf Wunsch setzen wir für sensible Prozesse vollständig lokal gehostete Open-Source-Modelle ein, bei denen kein einziges Datenpaket Ihr internes Netzwerk verlässt.

#### Einwand 2: „Unsere Prozesse sind viel zu chaotisch und individuell für eine Standard-Automatisierung.“
> **Jarvis-Antwort:** Wir versuchen nicht, Ihre gewachsenen Prozesse in eine starre Standardsoftware zu zwängen. Unsere Agenten werden maßgeschneidert auf Ihre Schnittstellen aufgesetzt. Zudem automatisieren wir nicht das Chaos, sondern isolieren im Vorfeld die 20 % der Prozessschritte, die für 80 % der repetitiven Last verantwortlich sind. Durch das „Human-in-the-Loop“-Design muss der Prozess nicht 100 % standardisiert sein: Ausnahmen leitet das System automatisch an Ihr Team weiter.

#### Einwand 3: „KI halluziniert und macht Fehler. Das Risiko für unser Geschäft ist zu hoch.“
> **Jarvis-Antwort:** Reine generative KI ohne Leitplanken ist für den Geschäftsbetrieb ungeeignet. Daher nutzen wir hybride Systeme: Deterministische Validierungen (Regelwerke, Regex, Schema-Validierungen) prüfen jede Ausgabe der KI. Stimmen Summen, IBANs oder Pflichtfelder nicht exakt mit mathematischen oder logischen Vorgaben überein, schlägt das System Alarm, statt zu raten. Die KI dient als intelligenter Übersetzer und Assistent – die finale Kontrolle behalten definierte Regeln und Ihre Mitarbeiter.

#### Einwand 4: „Lohnt sich das für unser kleines Team überhaupt finanziell?“
> **Jarvis-Antwort:** Betrachten wir eine Beispielrechnung: Wenn eine Fachkraft (Stundensatz vollumfänglich ca. 45 €) pro Tag nur 1,5 Stunden mit Abtippen, Rechnungsprüfung oder Support-Sortierung verbringt, kostet das rund 1.350 € pro Monat. Unser Einstiegspaket amortisiert sich meist bereits im **dritten bis vierten Monat**. Ab diesem Zeitpunkt arbeiten Sie dauerhaft mit einem Skalierungsvorsprung – mehr Umsatz ohne zusätzlichen Einstellungsdruck.

---

## Teil 4: Kickoff-Checkliste für Kunden

Um ein Automatisierungsprojekt innerhalb von 14 bis 21 Tagen live zu schalten, nutzen wir folgende Checkliste für den Auftakt:

### 1. Organisatorisches & Rollen
- [ ] **Fachlicher Prozessverantwortlicher (Process Owner):** Wer kennt den Workflow im Detail und kann fachliche Entscheidungen treffen?
- [ ] **Technischer Ansprechpartner (IT-Admin):** Wer hat Rechte, API-Keys zu erstellen oder Freigaben im IdP (z. B. Microsoft 365, Google Workspace) zu erteilen?

### 2. Daten & Prozess-Scope
- [ ] **Prozessdokumentation / Scribble:** Liegt eine Beschreibung des Ist-Zustands vor (auch als kurzes Screencast-Video oder Notizen ausreichend)?
- [ ] **Musterdaten:** Bereitstellung von 10–20 realen, anonymisierten Beispieldaten (z. B. typische Rechnungs-PDFs, Support-Mails, Auftragszettel) inklusive Beispielen für Sonderfälle („Edge Cases“).
- [ ] **Definition der Fehler-Toleranz:** Welche Unschärfen sind tolerierbar, ab welchem Schwellenwert muss immer ein Mensch freigeben?

### 3. Technische Zugänge & Sicherheitsanforderungen
- [ ] **API-Zugänge / Service-Accounts:**
  - [ ] E-Mail-Postfach (IMAP/Graph API)
  - [ ] ERP- / CRM-Testumgebung oder Sandbox-Keys
  - [ ] Zielsysteme (z. B. DATEV Unternehmen online, Zendesk, Slack/Teams)
- [ ] **IT-Security / Compliance:**
  - [ ] Vorlage interner AVV-Richtlinien (falls spezifisch vorhanden)
  - [ ] IP-Whitelisting für unsere Entwicklungsserver freigeben

# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – Angebots- & Implementierungspaket: Workflow-Automatisierung für KMU

---

## 1. One-Pager: „Jarvis Agenten-Netzwerk für Ihr Unternehmen“

### Schluss mit manueller Routine – Skalieren ohne Personalengpässe

Kleine und mittelständische Unternehmen verlieren täglich hunderte Arbeitsstunden an wiederkehrende Administrationsaufgaben: E-Mails abtippen, PDFs manuell prüfen, Daten zwischen Systemen hin- und herschieben. 

Das **Jarvis Agenten-Netzwerk** verbindet Ihre bestehende Softwarelandschaft (ERP, CRM, Mail, DMS) über intelligente, KI-gestützte Workflow-Agenten. Ihre Mitarbeiter gewinnen Zeit für wertschöpfende Aufgaben, während fehleranfällige Standardprozesse im Hintergrund rund um die Uhr fehlerfrei laufen.

---

### Ihr konkreter Nutzen

* **Bis zu 80 % Zeitersparnis** bei wiederkehrenden administrativen Standardaufgaben.
* **Fehlerquote gegen Null:** Kein manuelles Copy-Paste, keine Tippfehler, konsistente Datenhaltung.
* **Schnellere Reaktionszeiten:** Kunden- und Lieferantenanfragen werden in Minuten statt Tagen bearbeitet.
* **Kein Systemwechsel nötig:** Wir bauen Brücken zwischen Ihrer vorhandenen Software (z. B. Lexoffice, Datev, HubSpot, MS365, sevDesk, ERP-Systeme).
* **DSGVO-konform:** Hosting und Datenverarbeitung standardmäßig in der EU / Deutschland.

---

### Der 4-Schritte-Ablauf zur Automatisierung

```
[ 1. Workflow-Audit ] ➔ [ 2. Prototyping ] ➔ [ 3. Go-Live & Test ] ➔ [ 4. Managed Care ]
    (Tag 1–5)               (Woche 2–3)            (Woche 4)             (Laufend)
```

1. **Workflow-Audit & Schnittstellenprüfung:** Wir identifizieren den Prozess mit dem schnellsten ROI und definieren die Schnittstellen (APIs/Webhooks).
2. **Entwicklung & Prototyping:** Aufbau der Agenten-Logik in einer gesicherten Testumgebung inkl. Einbindung von KI-Modellen für unstrukturierte Daten.
3. **Integration & Mitarbeiter-Einweisung:** Produktivschaltung mit Fallback-Routinen ("Human-in-the-Loop") und Schulung Ihres Teams.
4. **Laufender Betrieb & Monitoring:** Wir überwachen API-Änderungen, Performance und Datenqualität proaktiv.

---

### Transparente Preisstruktur

| Paket | Einmaliges Setup | Laufende Wartung & Betrieb | Geeignet für |
| :--- | :--- | :--- | :--- |
| **Starter** | **2.000 – 3.500 €** | **300 € / Monat** | 1 Kernprozess (z. B. Lead-Routing oder Rechnungsablage), Standard-APIs. |
| **Advanced** | **4.000 – 7.500 €** | **500 – 700 € / Monat** | 2–3 verknüpfte Workflows, Einbindung von KI-Parsing, Fallback-Systeme. |
| **Enterprise KMU** | **8.000 – 10.000 €** | **800 – 1.000 € / Monat** | Komplexe Prozessketten, Legacy-Systeme, individuelle LLM-Prompts & SLA. |

*Alle Preise zzgl. gesetzlicher USt. Notwendige Drittanbieter-Lizenzen (z. B. Make, n8n Cloud, OpenAI API) werden transparent nach Verbrauch abgerechnet oder direkt über Sie lizenziert.*

---

## 2. Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Qualifizierung

* **Ausgangslage:** Projektanfragen treffen per E-Mail, Kontaktformular oder Ausschreibungsportal ein. Der Vertrieb muss unstrukturierte Texte manuell lesen, ins CRM übertragen und priorisieren. Wertvolle Stunden verstreichen, bis der Kunde eine Rückmeldung erhält.
* **Lösung durch Jarvis:** 
  1. E-Mail-/Formular-Eingang triggert den Workflow.
  2. Ein KI-Agent extrahiert Eckdaten (Branche, Budgetrahmen, Dringlichkeit, Kontaktdaten) aus Freitexten oder Anhängen.
  3. Der Lead wird im CRM (z. B. HubSpot, Pipedrive) automatisch angelegt und anhand von vordefinierten Kriterien gescort.
  4. Ein maßgeschneiderter Antwortentwurf wird für den Vertrieb vorbereitet; bei A-Leads erhält der zuständige Account Manager sofort eine Slack-/Teams-Benachrichtigung.
* **Messbarer Mehrwert:** Reaktionszeit sinkt von 24–48 Stunden auf unter 10 Minuten; Lead-Conversion steigt nachweislich durch First-Mover-Vorteil.

---

### Baustein B: Automatisierte Rechnungs-Vorprüfung & ERP-Transfer

* **Ausgangslage:** Eingangsrechnungen kommen als PDF per E-Mail. Die Buchhaltung prüft manuell: Stimmen Rechnungssteller, IBAN, Betrag, USt-ID und Bestellnummer? Häufige Tippfehler und Verzögerungen bei Skontofristen sind die Folge.
* **Lösung durch Jarvis:**
  1. Rechnungen aus dem Postfach `rechnung@...` werden automatisch erfasst.
  2. OCR- und LLM-gestützte Datenextraktion (Kreditor, Rechnungsnummer, Netto-/Steuer-/Bruttobeträge, Zahlungsziel).
  3. Automatischer Abgleich gegen das ERP/WWS (z. B. Liegt eine offene Bestellung vor? Stimmen die Summen überein?).
  4. **Ampelsystem:** Bei voller Übereinstimmung direkte Vorkontierung und Übergabe an Datev/Lexoffice. Bei Unstimmigkeiten Eskalation an den Sachbearbeiter mit markierten Differenzen.
* **Messbarer Mehrwert:** Bearbeitungszeit pro Rechnung sinkt um ca. 75 %; volle Ausnutzung von Skontoerträgen; fehlerfreie Übergabe an den Steuerberater.

---

### Baustein C: 24/7 Support-Triage & intelligentes Ticketing

* **Ausgangslage:** Service-Anfragen landen unsortiert in einer zentralen Inbox. Dringende Notfälle liegen neben allgemeinen Preisanfragen oder Spam. Die manuelle Zuweisung bindet qualifiziertes Supportpersonal.
* **Lösung durch Jarvis:**
  1. Eingang von Kundenanfragen via Mail, Web-Chat oder Ticketportal.
  2. Der Triage-Agent analysiert Sentiment (Kundenstimmung), Dringlichkeit, Sprache und Thema.
  3. Spam wird gefiltert; Standardfragen (z. B. Lieferstatus) rufen Daten aus dem WWS ab und beantworten die Anfrage vollautomatisch.
  4. Komplexe Fälle werden priorisiert, mit Lösungsvorschlägen aus der internen Wissensdatenbank angereichert und dem passenden Fachexperten zugewiesen.
* **Messbarer Mehrwert:** Entlastung des 1st-Level-Supports um 40–60 %; verkürzte First-Response-Time für kritische A-Kunden auf unter 5 Minuten.

---

## 3. Häufige Einwände & schlagkräftige Antworten

#### Einwand 1: „Wie steht es um Datenschutz und DSGVO bei KI- und Cloud-Lösungen?“
> **Antwort:**  
> „Datenschutz steht bei uns an erster Stelle. Wir nutzen bevorzugt europäische Cloud-Infrastrukturen oder dedizierte EU-Endpoints großer Anbieter mit Auftragsverarbeitungsverträgen (AVV) nach Art. 28 DSGVO. Es findet **kein Training** öffentlicher KI-Modelle mit Ihren Daten statt. Sensible Daten können vor der Verarbeitung automatisiert pseudonymisiert werden.“

#### Einwand 2: „Unsere Prozesse sind viel zu individuell und gewachsen – das lässt sich nicht automatisieren.“
> **Antwort:**  
> „Genau hier liegt die Stärke moderner Agenten-Workflows gegenüber alter starrer Software: Durch KI-Logik können wir auch mit unstrukturierten Daten (z. B. Freitext-Mails, unsaubere PDFs) und Ausnahmen umgehen. Zudem automatisieren wir nicht Ihr gesamtes Unternehmen auf einmal, sondern starten modular mit einem Prozess, der 80 % Standardfälle abdeckt. Für die restlichen 20 % bleibt der Mensch über 'Human-in-the-Loop' immer am Drücker.“

#### Einwand 3: „Unser Team hat aktuell keine Zeit, ein großes IT-Projekt zu begleiten.“
> **Antwort:**  
> „Unser Ansatz ist 'Done-for-You'. Wir benötigen von Ihrem Team lediglich ein 60-minütiges Prozess-Interview und Testdaten. Die technische Umsetzung, API-Konfiguration und Testläufe übernimmt die Jarvis GmbH vollständig. Der Zeitaufwand für Ihre Mitarbeiter liegt im gesamten Projektverlauf in der Regel bei unter 4 Stunden.“

#### Einwand 4: „Lohnt sich die Investition für uns überhaupt?“
> **Antwort:**  
> „Rechnen wir konservativ: Spart ein Workflow täglich nur 1,5 Stunden Arbeitszeit einer Fachkraft ein (bei z. B. 45 € Gesamtkostensatz/Stunde), sparen Sie rund 1.400 € jeden Monat. Bei einem Setup von ca. 3.500 € und 300 € Wartung amortisiert sich das System bereits nach weniger als 4 Monaten. Danach erwirtschaftet der Workflow Monat für Monat einen klaren Netto-Gewinn.“

---

## 4. Kickoff-Checkliste: Workflow-Automatisierung

Damit wir Ihr Automatisierungsprojekt in Rekordzeit live bringen, nutzen wir folgende Vorbereitung:

### Phase A: Vorbereitung & Stakeholder (vor Tag 1)
- [ ] **Projektverantwortlicher benannt:** Ein zentraler interner Ansprechpartner mit Entscheidungsbefugnis.
- [ ] **Fachexperte verfügbar:** Ein operativer Mitarbeiter für Rückfragen zu Sonderfällen (ca. 2x 30 Min.).
- [ ] **Ziel-Metrik definiert:** Welches konkrete Ziel hat Priorität? (z. B. Bearbeitungszeit unter 1h, Einsparung von 10 Std./Woche, 0 Fehler).

### Phase B: Prozessdokumentation & Daten
- [ ] **Prozess-Skizze / Kurzbeschreibung:** 3–5 Stichpunkte zum Ablauf: „Wenn X passiert, soll Y in System Z eingetragen werden.“
- [ ] **Reale Beispieldaten bereitgestellt:**
  - 5–10 anonymisierte Echt-Fälle (z. B. typische Kundenanfragen, Test-PDFs von Rechnungen).
  - Mindestens 2 Sonder- bzw. Problemfälle (z. B. fehlende Angaben, falsche Beträge).
- [ ] **Ausnahmelogik geklärt:** An wen geht die Nachricht, wenn ein Datensatz unvollständig ist?

### Phase C: Technische Zugänge & Systemlandschaft
- [ ] **Systemliste erstellt:** Alle beteiligten Tools notiert (z. B. Microsoft 365, HubSpot, Datev, eigenes ERP).
- [ ] **API-Verfügbarkeit geprüft:** Verfügen die Systeme über REST-APIs oder Webhooks?
- [ ] **Zugangsrechte organisiert:**
  - Entweder API-Schlüssel/Admin-Zugang für die Jarvis GmbH 
  - *oder* Bereitstellung eines dedizierten Service-Accounts (z. B. `jarvis-integration@ihrefirma.de`).
- [ ] **Datenschutz:** AVV (Auftragsverarbeitungsvertrag) zwischen Kunde und Jarvis GmbH unterzeichnet.

---

**Jarvis GmbH** | *Intelligente Automatisierung. Mehr Zeit fürs Wesentliche.*  
Kontakt: automation@jarvis-gmbh.de | Web: www.jarvis-gmbh.de *(Musterangaben)*

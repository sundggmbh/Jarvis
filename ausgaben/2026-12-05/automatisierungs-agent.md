# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – Angebots- & Implementierungspaket
**Produkt:** Jarvis Agenten-Netzwerk für KMU  
**Zielgruppe:** Geschäftsführer, COOs und Bereichsleiter im Mittelstand  
**Fokus:** B2B-Workflow-Automatisierung via KI-Agenten

---

## 1. One-Pager: Jarvis Agenten-Netzwerk für Ihr Unternehmen

### Mehr Kapazität im Kerngeschäft – ohne neues Personal
Mittelständische Unternehmen verlieren täglich wertvolle Arbeitszeit durch repetitive Datenübertragungen, Medienbrüche und manuelle Vorprüfungen. Das **Jarvis Agenten-Netzwerk** schließt diese Lücken: Autonome, KI-gestützte Software-Agenten übernehmen Routineaufgaben, kommunizieren mit Ihren bestehenden Tools (ERP, CRM, Mail) und binden Mitarbeiter nur noch für finale Freigaben ein (*Human-in-the-Loop*).

---

### Der messbare Nutzen
* **70–85 % Zeitersparnis** bei standardisierten Prozessen (z. B. Posteingang, Datenabgleich).
* **Reaktionszeit unter 5 Minuten** für Kundenanfragen und Angebotserstellungen – rund um die Uhr.
* **Fehlerquote gegen Null** bei der Datenübertragung zwischen Systemen.
* **Keine Systemwechsel nötig:** Jarvis arbeitet mit Ihrer vorhandenen Software (DATEV, Salesforce, HubSpot, SAP, Lexoffice, MS 365 etc.).

---

### In 4 Wochen live: Unser Vorgehen

```
[Woche 1: Prozess-Audit] ──> [Woche 2-3: Bau & Integration] ──> [Woche 4: Test & Go-Live]
```

1. **Prozess-Audit (Tag 1–5):** Identifikation der 1–3 Prozesse mit dem höchsten ROI. Definition von Input, Logik und Zielsystemen.
2. **Build & Integration (Woche 2–3):** Konfiguration der Jarvis-Agenten, API-Anbindungen und Prompt-Ketten im geschützten Testbereich.
3. **Pilotphase & Feinschliff (Woche 4):** Parallelbetrieb mit Ihrem Team, Qualitätskontrolle, finale Freigabe.
4. **Laufender Betrieb:** Kontinuierliche Überwachung, Performance-Tuning und Modell-Updates.

---

### Transparente Preisstruktur

| Paket | Einmaliges Setup | Laufende Wartung & Betrieb | Zielgruppe / Umfang |
| :--- | :--- | :--- | :--- |
| **Starter Agent** | **2.000 – 3.500 €** | **300 € / Monat** | 1 dedizierter Workflow (z. B. Posteingangs-Triage), 1–2 Systemanbindungen. |
| **Business Flow** | **4.000 – 7.000 €** | **500 – 700 € / Monat** | 2–3 vernetzte Workflows, komplexere Logik, OCR + CRM/ERP-Abgleich. |
| **Enterprise Network** | **7.500 – 10.000 €** | **800 – 1.000 € / Monat** | Ganzheitliche Prozesskette, Multi-Agenten-System, Monitoring & SLA. |

*Laufende Wartung umfasst: API-Monitoring, Modell-Updates bei Schnittstellenänderungen, Prompt-Optimierung, Hosting der Orchestrierung und monatliche Performance-Reports.*

---

## 2. Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & RFQ-Scoring
* **Problem:** Ausschreibungen und Angebotsanfragen (RFQs) treffen per E-Mail oder PDF ein. Mitarbeiter müssen Spezifikationen manuell lesen, prüfen, ob Kapazitäten vorliegen, und Daten ins CRM tippen.
* **Funktionsweise des Agenten:**
  1. Überwacht die zentrale Mailbox (`anfragen@firma.de`).
  2. Extrahiert strukturierte Daten (Stückzahlen, Liefertermine, Spezifikationen) auch aus unstrukturierten Freitexten und PDF-Anhängen.
  3. Gleicht die Anfrage mit hinterlegten Ausschlusskriterien und Mindestvolumina ab.
  4. Legt den Lead im CRM an, berechnet einen Machbarkeits-/Margen-Score und erstellt einen passenden Antwortentwurf im Postfach des Vertriebs.
* **Ergebnis:** Vertriebsmitarbeiter sparen ca. 20 Minuten pro Anfrage; qualifizierte Anfragen werden am selben Tag bedient.

---

### Baustein B: Autonome Rechnungs-Vorprüfung & Freigabe-Routing
* **Problem:** Eingangsrechnungen landen unsortiert in der Buchhaltung. Rechnungsnummern, USt-IDs und Bestellnummern müssen manuell mit Bestellungen (PO) verglichen werden.
* **Funktionsweise des Agenten:**
  1. Rechnungs-Eingang via PDF/E-Mail oder Scan-Ordner.
  2. OCR- und LLM-basierte Extraktion: Kreditor, IBAN, Rechnungsbetrag, Positionen, Steuersätze.
  3. Abgleich gegen das ERP/Bestellwesen: Stimmen Beträge und Bestellnummer überein?
  4. **Wenn 100 % Match:** Automatische Kontierung und Weiterleitung an DATEV/Buchhaltungssoftware.
  5. **Bei Abweichung:** Gezielte Eskalation an den zuständigen Einkäufer mit Markierung der Unstimmigkeit via Slack, Teams oder E-Mail.
* **Ergebnis:** 80 % der Standardrechnungen laufen dunkel durch. Skonto-Fristen werden immer gehalten.

---

### Baustein C: Support-Triage & First-Level-Lösung
* **Problem:** Kunden-Support-Kanäle verstopfen durch wiederkehrende Statusfragen („Wo ist meine Sendung?“, „Wie setze ich mein Passwort zurück?“), während komplexe Anliegen liegenbleiben.
* **Funktionsweise des Agenten:**
  1. Eingang des Tickets/der E-Mail analysieren (Dringlichkeit, Tonalität, Absender-Historie).
  2. Klassifizierung in Kategorien (Reklamation, technischer Fehler, Standardfrage).
  3. Bei Standardfragen: Agent greift auf interne Wissensdatenbanken (Notion, Confluence, PDFs) zu und formuliert eine präzise, markenkonforme Antwort.
  4. Bei komplexen Reklamationen: Priorisierte Zuweisung an den richtigen Fachexperten inklusive kurzer Zusammenfassung der Kernproblematik.
* **Ergebnis:** Erstkontaktzeit sinkt auf unter 2 Minuten. 40–50 % der Standardfragen werden ohne menschlichen Eingriff abschließend gelöst.

---

## 3. Einwände & Antworten (Sales Battlecard)

### Einwand 1: „Wir haben keine Zeit für ein großes IT-Projekt.“
> **Antwort:**  
> „Genau deshalb bauen wir kein neues ERP oder Core-System ein. Unsere Agenten setzen **auf Ihren bestehenden Systemen** auf. Für Sie bedeutet das: Wir benötigen maximal 2 bis 3 Stunden Zeit Ihres Teams für das initiale Briefing und den Freigabe-Test. Den Rest – Integration, Tests, Prompting – übernehmen wir schlüsselfertig.“

---

### Einwand 2: „Wie steht es um Datenschutz und DSGVO?“
> **Antwort:**  
> „Das hat oberste Priorität. Wir setzen auf DSGVO-konforme Infrastrukturen. Das bedeutet:
> * Datenverarbeitung standardmäßig in Rechenzentren innerhalb der EU.
> * Enterprise-Schnittstellen (Zero-Data-Retention): Ihre Geschäftsdaten werden **niemals** zum Trainieren öffentlicher KI-Modelle verwendet.
> * Rollen- und Rechtekonzepte stellen sicher, dass der Agent nur sieht, was er für den jeweiligen Prozessschritt benötigt.  
> *(Hinweis: Spezifische AVV-Verträge und regionale Serverstandorte werden vor Projektstart verbindlich im Vertrag fixiert).*“

---

### Einwand 3: „Unsere Prozesse sind viel zu individuell für KI-Standards.“
> **Antwort:**  
> „Klassische Automatisierungstools (wie starre Makros) scheitern genau daran. Unsere LLM-Agenten verstehen jedoch **unstrukturierte Daten** und Kontext. Sie können E-Mail-Freitexte interpretieren, Ausnahmen erkennen und unvollständige Daten bewerten. Sollte ein Fall tatsächlich nicht eindeutig sein, leitet der Agent den Fall automatisch an Ihr Team weiter (*Human-in-the-Loop*). Die KI lernt aus Ihren Richtlinien, nicht umgekehrt.“

---

### Einwand 4: „Was passiert, wenn die KI halluziniert oder Fehler macht?“
> **Antwort:**  
> „Wir setzen Agenten mit deterministischen Kontrollschranken ein. Für geschäftskritische Schritte (z. B. Überweisungen oder finale Vertragsabschlüsse) agiert der Agent ausschließlich als **Vorbereiter**: Er fasst zusammen, prüft die Fakten und legt Ihrem Mitarbeiter den fertigen Fall per Klick zur Freigabe vor. Erst nach statistisch nachgewiesener Zuverlässigkeit in der Testphase werden unkritische Pfade vollautomatisiert.“

---

## 4. Kickoff-Checkliste (Phase 0 bis Go-Live)

Nutzen Sie diese Checkliste zur Vorbereitung des ersten Termins nach Vertragsunterzeichnung.

### A. Technische Zugänge & Rechte (Vor Tag 1 bereitstellen)
- [ ] **Systemzugänge (API-Keys oder Dienstkonten):**
  - E-Mail-Postfach / Exchange / Google Workspace
  - CRM-System (z. B. HubSpot, Salesforce, Pipedrive)
  - ERP- / Buchhaltungssystem (z. B. DATEV-Schnittstelle, Lexoffice, SAP)
- [ ] **Kommunikationskanal:** Einrichten eines gemeinsamen Slack- oder MS-Teams-Kanals für kurze Abstimmungswege.
- [ ] **Testdaten:** Bereitstellung von 10–20 anonymisierten Beispieldokumenten (typische E-Mails, Rechnungen, RFQs inkl. 2–3 „komplizierten Problemfällen“).

### B. Prozess-Definition (Im Kickoff-Workshop, ca. 90 Min.)
- [ ] **Verantwortlicher Prozess-Pate benannt:** Ein operativer Ansprechpartner aus dem Fachbereich für Rückfragen.
- [ ] **Input-Kriterien:** Woher genau kommen die Rohdaten? (Dateiformate, Absenderadressen).
- [ ] **Regelwerk & Business Logic:**
  - Welche Bedingungen müssen erfüllt sein? (z. B. Rechnungsbetrag < 1.000 €).
  - Welche Ausnahmen erfordern zwingend menschliche Prüfung?
- [ ] **Erfolgsmetrik (KPI) festgelegt:**
  - *Beispiel:* Reduktion der Durchlaufzeit von 48h auf 1h ODER Ersparnis von 15 Mannstunden/Woche.

### C. Abnahme & Go-Live (Woche 4)
- [ ] Durchführung von 50 Testläufen im Staging-System.
- [ ] Abgleich der Agenten-Outputs durch den Fachbereich (Erfolgsquote > 98 %).
- [ ] Einweisung des Kernteams in das Freigabe-Interface (Human-in-the-Loop).
- [ ] Aktivierung des Monitoring-Dashboards und offizielle Übergabe in den monatlichen Wartungsbetrieb.

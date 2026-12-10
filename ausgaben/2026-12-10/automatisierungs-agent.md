# Arbeitsprobe: automatisierungs-agent

# Angebots-Paket: KMU-Workflow-Automatisierung
**Herausgeber:** Jarvis GmbH – Agentische Automatisierungslösungen  
**Zielgruppe:** Kleine und mittelständische Unternehmen (KMU, 10–250 Mitarbeiter)

---

# Teil 1: One-Pager
## »Jarvis Agenten-Netzwerk für Ihr Unternehmen«

### Schluss mit manueller Fleißarbeit. Zeit für Wertschöpfung.
Fachkräftemangel, steigender Kostendruck und repetitive Routineaufgaben belasten mittelständische Teams täglich: Daten aus E-Mails abtippen, Rechnungen vergleichen, Standardanfragen beantworten. 

Das **Jarvis Agenten-Netzwerk** verbindet Ihre bestehenden Systeme (CRM, ERP, E-Mail, Buchhaltung) mit spezialisierten KI- und Automatisierungs-Agenten. Diese arbeiten 24/7 im Hintergrund – fehlerfrei, DSGVO-konform und nahtlos integriert.

---

### Ihr messbarer Nutzen
* **Bis zu 70 % Zeitersparnis** bei wiederkehrenden Backoffice- und Verwaltungsprozessen.
* **Reaktionszeit unter 2 Minuten** bei Kunden- und Interessentenanfragen.
* **Null Übertragungsfehler** durch automatisierte Validierung und Systemabgleiche.
* **Keine Systemwechsel nötig:** Wir arbeiten mit Ihren bestehenden Tools (DATEV, Lexoffice, HubSpot, Salesforce, Microsoft 365, Google Workspace u. a.).

---

### Unser 4-Stufen-Einführungsmodell

```
[1. Prozess-Audit] ──> [2. Prototyp / Sprint] ──> [3. Go-Live & Schulung] ──> [4. Retainer & Scale]
  Dauer: 1-2 Tage         Dauer: 1-3 Wochen            Dauer: 3-5 Tage            Laufend (Monatlich)
```

1. **Quick-Check & Prozess-Audit:** Identifikation der 2–3 Prozesse mit dem höchsten ROI. Definition klarer KPIs.
2. **Setup & Implementierung:** Aufbau der Agenten-Logik (z. B. via n8n / Make / Custom API / LLM-Pipelines), Integration in Testumgebung.
3. **Go-Live mit Human-in-the-Loop:** Scharfschaltung der Workflows mit kontrollierten Freigabestufen für Ihr Team inklusive Hands-on-Schulung.
4. **Monitoring & Weiterentwicklung:** Laufende Überwachung der Schnittstellen, Prompt-Optimierung und Anpassung bei Tool-Updates.

---

### Transparente Investitionsübersicht

| Paket | Einmaliges Setup | Laufende Wartung & Betrieb | Geeignet für |
| :--- | :--- | :--- | :--- |
| **Starter Agent** | **2.000 € – 3.500 €** | **300 € / Monat** | 1 klar abgegrenzter Kernprozess (z. B. Support-Triage oder Lead-Intake) |
| **Multi-Agent Flow** | **4.000 € – 7.500 €** | **550 € – 750 € / Monat** | 2–3 vernetzte Workflows (z. B. Angebotseingang + CRM-Sync + Slack/Teams-Alert) |
| **Full Operations Suite** | **8.000 € – 10.000 €** | **850 € – 1.000 € / Monat** | End-to-End-Automatisierung inkl. ERP/DATEV-Anbindung, Freigabe-Dashboards & individuellen KI-Logiken |

*Hinweis zu Betriebskosten:* Die monatliche Betreuung deckt Schnittstellen-Wartung, Bugfixing, API-Änderungen der Drittanbieter und monatliche KPI-Reviews ab. Externe API-Kosten Dritter (z. B. OpenAI/Anthropic Token-Kosten im Regelfall unter 20–80 €/Monat) werden direkt transparent über den Kunden abgerechnet.

---

# Teil 2: Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Lead- & Angebotseingang
* **Ausgangslage:** Projektanfragen treffen unstrukturiert per Kontaktformular, PDF-Anhang oder E-Mail ein. Vertriebsmitarbeiter müssen Daten manuell ins CRM tippen und erste Machbarkeitsprüfungen durchführen.
* **Funktionsweise des Agenten:**
  1. Eingehende E-Mails/Web-Leads werden automatisch geparst.
  2. Ein KI-Agent extrahiert Eckdaten: Ansprechpartner, Budgetrahmen, Branche, konkrete Leistungsanforderung.
  3. Abgleich mit bestehenden CRM-Einträgen (HubSpot, Pipedrive etc.): Neukunde oder Bestandskunde?
  4. Anlage des Deals, Zuweisung an den passenden Account Executive basierend auf Branchenfokus.
  5. Entwurf einer personalisierten Erst-Antwort direkt im Postfach des Mitarbeiters zur Freigabe („Human-in-the-Loop“).
* **Technologie-Stack:** Webhook / IMAP $\rightarrow$ Make oder n8n $\rightarrow$ LLM-Extraktor (OpenAI/Anthropic via EU-Endpunkt) $\rightarrow$ CRM-API.
* **Ergebnis:** Lead-Bearbeitungszeit sinkt von durchschnittlich 4 Stunden auf 3 Minuten.

---

### Baustein B: Rechnungs-Vorprüfung & Buchhaltungs-Vorbereitung
* **Ausgangslage:** Eingangsrechnungen stapeln sich im Postfach `rechnung@...`. Rechnungsnummern, USt-IDs und Positionen müssen mühsam abgetippt und mit Angeboten/Bestellungen abgeglichen werden.
* **Funktionsweise des Agenten:**
  1. Rechnungs-PDFs werden sofort nach Eintreffen via OCR und multimodaler KI semantisch analysiert.
  2. Prüfung formaler Pflichtangaben nach § 14 UStG (USt-ID, Rechnungsdatum, IBAN).
  3. Dubletten-Check und Abgleich mit vorhandenen Auftrags- oder Bestellnummern im internen ERP/Sheets.
  4. Automatisches Hochladen und Verschlagworten im Buchhaltungssystem (z. B. DATEV Unternehmen online, Lexoffice, sevDesk).
  5. Bei Unstimmigkeiten: Automatische Nachricht im Team-Kanal (Microsoft Teams/Slack) mit Direkt-Link zur manuellen Klärung.
* **Technologie-Stack:** PDF-Parser / OCR $\rightarrow$ Validierungs-Agent $\rightarrow$ DATEV/Lexoffice API $\rightarrow$ Slack/Teams Webhook.
* **Ergebnis:** Reduziert die vorbereitende Buchhaltung um ca. 80 %; Skontofristen werden nie wieder verpasst.

---

### Baustein C: Support-Ticket-Triage & Auto-Responder
* **Ausgangslage:** Der Kundensupport ertrinkt montags in Standardanfragen (Lieferstatus, FAQs, Retouren), wodurch dringende B2B-Kundenprobleme übersehen werden.
* **Funktionsweise des Agenten:**
  1. Analysiert eingehende Support-Tickets (Zendesk, Freshdesk, Help Scout oder E-Mail).
  2. Klassifiziert Dringlichkeit (SLA-Stufe) und Sentiment (kritisch, neutral, positiv).
  3. Erkennt Standardthemen und sucht in der hinterlegten internen Wissensdatenbank / Notion / Confluence nach der validierten Antwort.
  4. Lösbare Standardanfragen werden sofort präzise beantwortet; komplexe oder eskalierte Fälle werden priorisiert an Fachexperten geroutet.
* **Technologie-Stack:** Ticket-API $\rightarrow$ RAG-System (Retrieval-Augmented Generation auf internen PDFs/Notion) $\rightarrow$ Output-Filter.
* **Ergebnis:** Mindestens 40 % der Standard-Tickets werden vollautomatisch im First-Contact gelöst; die restlichen Tickets liegen vorsortiert beim richtigen Bearbeiter.

---

# Teil 3: Häufige Einwände & Einwandbehandlung

#### 1. Einwand: „Wie steht es um Datenschutz und DSGVO? Landen unsere Firmendaten bei OpenAI in den USA?“
> **Antwort:**  
> Datenschutz hat bei uns oberste Priorität. Wir setzen auf EU-Datengrenzen: Durch den Einsatz von europäischen API-Endpunkten (z. B. Microsoft Azure OpenAI in Frankfurt/Irland oder europäische Hosting-Dienstleister für Open-Source-Modelle) ist vertraglich garantiert, dass Ihre Daten **nicht** für das Training von Modellen verwendet werden. Sämtliche Workflows werden DSGVO-konform mit Auftragsverarbeitungsverträgen (AVV) aufgesetzt. Personenbezogene Daten können zudem vor der KI-Verarbeitung automatisiert anonymisiert werden.

#### 2. Einwand: „KIs halluzinieren doch und machen Fehler. Was passiert, wenn eine falsche E-Mail an unsere Kunden rausgeht?“
> **Antwort:**  
> Genau dafür implementieren wir standardmäßig das **Human-in-the-Loop-Prinzip**: In kritischen Phasen (z. B. Kundenkommunikation, Zahlungsfreigabe) agiert der Agent nur als Assistent. Er erstellt einen fertigen Entwurf im System, den Ihr Mitarbeiter mit einem Klick prüft und freigibt. Erst wenn das System über hunderte Fälle hinweg eine definierte Trefferquote von 99+ % erreicht, schalten wir auf Wunsch schrittweise auf Vollautomation um.

#### 3. Einwand: „Wir nutzen veraltete Branchensoftware ohne offene API. Kann man das überhaupt anbinden?“
> **Antwort:**  
> In 90 % der Fälle ja. Wenn keine moderne REST-API vorhanden ist, nutzen wir bewährte Middleware-Konzepte: Automatisierte SFTP-Exporte/Importe, Datenbank-Konnektoren (z. B. SQL/ODBC), Webhooks oder – falls nötig – zuverlässiges Robotic Process Automation (RPA) auf UI-Ebene. Vor Vertragsunterschrift führen wir im Quick-Check eine technische Machbarkeitsprüfung durch.

#### 4. Einwand: „Lohnt sich das für unser kleines Team überhaupt?“
> **Antwort:**  
> Gerade für Teams zwischen 10 und 50 Mitarbeitern ist der Hebel am größten. Sie müssen für zusätzliches Wachstum nicht sofort 2–3 neue Vollzeitkräfte im Verwaltungsbereich einstellen. Ein Starter-Paket für 2.500 € amortisiert sich erfahrungsgemäß bereits ab einer Zeitersparnis von ca. 8–10 Arbeitsstunden pro Monat innerhalb weniger Quartale.

---

# Teil 4: Kickoff-Checkliste für Kunden

Um den Implementierungs-Sprint innerhalb von 10–14 Tagen abzuschließen, benötigen wir zum Projektstart folgende Unterlagen und Zugänge:

### A. Organisatorisch & Prozessual
- [ ] **Single Point of Contact (SPOC):** Benennung eines internen Prozessverantwortlichen mit Entscheidungsbefugnis.
- [ ] **Prozessdokumentation / IST-Stand:** Bestehende SOPs, Arbeitsanweisungen oder kurze Bildschirmaufnahmen (z. B. 5-Minuten-Loom-Video) des heutigen manuellen Ablaufs.
- [ ] **Randfälle (Edge Cases):** Liste von 3–5 typischen Fehlern oder Sonderfällen, die in der Vergangenheit aufgetreten sind.
- [ ] **Testdatensatz:** Mindestens 10–20 realistische, anonymisierte Beispieldatensätze (z. B. alte Rechnungs-PDFs, Support-E-Mails, Anfragen).

### B. Technische Zugänge & Berechtigungen
- [ ] **Sandbox- / Test-Accounts:** Zugänge zu den beteiligten Systemen (z. B. CRM-Staging, Test-Postfach, Notion, Buchhaltungssoftware).
- [ ] **API-Keys & Admin-Rechte:** Berechtigung zur Generierung von API-Keys in den jeweiligen Tools oder Freischaltung unserer Integrations-Accounts.
- [ ] **Kommunikationskanal:** Einrichtung eines geteilten Slack- oder Teams-Kanals für kurze Abstimmungswege während des Sprints.

### C. Compliance & Rechtliches
- [ ] **AVV (Auftragsverarbeitungsvertrag):** Unterzeichnung der vorbereiteten DSGVO-Vereinbarung der Jarvis GmbH.
- [ ] **Datenschutzbeauftragter:** Kontaktdaten des internen/externen DSB zur Freigabe des Sicherheitskonzepts (falls im Unternehmen bestellt).

---
**Bereit für den nächsten Schritt?**  
*Kontaktieren Sie das Team der Jarvis GmbH für Ihr unverbindliches 30-minütiges Prozess-Audit.*

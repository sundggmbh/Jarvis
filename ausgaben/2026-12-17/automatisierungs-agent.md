# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH | Workflow-Automatisierung für den Mittelstand
**Verkaufs- und Leistungsübersicht: KI-gestützte Prozessautomatisierung**

---

## 1. One-Pager: „Jarvis Agenten-Netzwerk für Ihr Unternehmen“

### Vom manuellen Engpass zum selbststeuernden Betrieb
Mittelständische Unternehmen verlieren täglich wertvolle Fachkraftstunden an repetitive Datenerfassung, E-Mail-Sortierung und Systemübertragungen. Das **Jarvis Agenten-Netzwerk** schließt die Lücke zwischen isolierten Insellösungen (ERP, CRM, Mail, DMS) und agiert wie ein digitaler Sachbearbeiter: präzise, rund um die Uhr und nahtlos in Ihre bestehende IT integriert.

---

### Ihr konkreter Nutzen

| Mehrwert | Vorher (Manuell) | Nachher (Mit Jarvis) |
| :--- | :--- | :--- |
| **Reaktionszeit** | 24–48 Stunden auf Kundenanfragen | Unter 3 Minuten (Erstprüfung & Erfassung) |
| **Fehlerquote** | 3–7 % Tipp- und Übertragungsfehler | Nahezu 0 % durch schema-basierte Validierung |
| **Mitarbeiterfokus** | 40 % der Arbeitszeit für administrative Routine | Voller Fokus auf Wertschöpfung und Beratung |
| **Skalierbarkeit** | Mehr Umsatz erfordert sofort neues Personal | Auftragsvolumen wächst ohne lineare Fixkosten |

---

### Unser 4-Stufen-Einführungsprozess

```
[Woche 1]           [Woche 2-3]          [Woche 4]           [Fortlaufend]
Process Audit   ->  Entwicklung &    ->  Go-Live &       ->  Monitoring &
& Schnittstellen    Pilotbetrieb         Mitarbeiter-Enable  Wartung (SLA)
```

1. **Process Audit & Scoping (Tag 1–5):** Identifikation des Prozesses mit dem schnellsten Return on Investment (ROI). Festlegung von Übergabepunkten und Sicherheitsrichtlinien.
2. **Entwicklung & Sandbox-Test (Tag 6–20):** Konfiguration der Agenten (API-Anbindung, Prompt-Chains, Validierungsregeln). Probelauf anhand historischer Echtdaten.
3. **Go-Live mit Human-in-the-Loop (Tag 21–28):** Produktivschaltung. In den ersten 14 Tagen prüfen Mitarbeiter Grenzfalle („Human-in-the-Loop“), bis der Schwellenwert für autonome Ausführung erreicht ist.
4. **Betrieb & Optimierung:** Fortlaufende Anpassung an API-Änderungen, Fehler-Monitoring und Nachschärfung der Modelle.

---

### Preispakete & Konditionen

Alle Pakete basieren auf Festpreisen für das Setup und transparenten monatlichen Wartungspauschalen.

| Paket | Setup (einmalig) | Wartung & Betrieb (mtl.) | Zielgruppe & Umfang |
| :--- | :--- | :--- | :--- |
| **Starter** | **2.900 EUR** | **350 EUR** | 1 Standard-Workflow (z. B. Belegvorprüfung oder Lead-Triage), Standard-Konnektoren (Webhook/REST), E-Mail-Support. |
| **Professional** | **5.900 EUR** | **650 EUR** | Bis zu 3 vernetzte Workflows, Einbindung komplexer Datenformate (PDF/Scan/ERP), Human-in-the-Loop-Dashboard, SLA Reaktionszeit < 8 Std. |
| **Enterprise / Custom** | **9.500 EUR** | **950 EUR** | Bis zu 6 Workflows oder Tiefe Integration (On-Premise-Schnittstellen, Legacy-Software), dediziertes Prompt-Tuning, vierteljährlicher Audit-Workshop. |

*Preise zzgl. gesetzl. MwSt. Variable Drittkosten für Modell-Tokens (z. B. OpenAI/Anthropic APIs) werden direkt über Ihr Unternehmenskonto abgerechnet (typischerweise 20–80 EUR/Monat).*

---

## 2. Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Qualifizierung

* **Ausgangslage:** Anfragen treffen unstrukturiert über Kontaktformulare, Info-Mailboxen und PDF-Ausschreibungen ein. Der Vertrieb verliert 1–2 Tage, bis Angebote gesichtet und ins CRM übertragen sind.
* **Funktionsweise:**
  1. Eingehende E-Mails und Anhänge (z. B. Leistungsverzeichnisse als PDF/Excel) werden überwacht.
  2. Der Jarvis-Agent extrahiert Eckdaten: Kontaktdaten, Projektumfang, geforderte Gewerke/Produkte und Fristen.
  3. Vollständigkeitsprüfung: Fehlen essenzielle Angaben, erstellt der Agent einen personalisierten Rückfrage-Entwurf zur Freigabe.
  4. Sind alle Daten vorhanden, legt der Agent den Lead im CRM (z. B. HubSpot, Pipedrive, Salesforce) an und benachrichtigt den zuständigen Vertriebsmitarbeiter via Slack/Teams samt strukturierter Zusammenfassung.
* **Messbarer ROI:** Reduktion der Erfassungszeit um 85 %, Anstieg der Quote für gewonnene Angebote durch Antwortzeiten unter 15 Minuten.

---

### Baustein B: Rechnungs-Vorprüfung & ERP-Transfer

* **Ausgangslage:** Eingehende Eingangsrechnungen müssen manuell geöffnet, gegen Bestellungen abgeglichen, vorkontiert und ins Buchhaltungssystem übertragen werden.
* **Funktionsweise:**
  1. Abruf der Dokumente aus E-Mail-Postfächern oder Scan-Ordnern.
  2. Datenextraktion via multimodaler Vision-Modelle: Kreditor, IBAN, Rechnungsnummer, Einzelpositionen, MwSt.-Sätze.
  3. Plausibilitäts-Check: Mathematische Richtigkeit, Abgleich gegen bestehende Bestellscheine (PO) und UID-Validierung.
  4. Übergabe: Bereitstellung des standardisierten Buchungssatzes inkl. PDF an DATEV, Lexware, sevDesk oder SAP. Bei Unstimmigkeiten (> 2 % Abweichung) wird die Rechnung zur manuellen Prüfung markiert.
* **Messbarer ROI:** Bearbeitungszeit pro Rechnung sinkt von durchschnittlich 8 Minuten auf 45 Sekunden; Skonti werden zu 100 % ausgenutzt.

---

### Baustein C: Support-Triage & Intent-Routing

* **Ausgangslage:** Das Support-Postfach läuft voll. Standardfragen („Wo ist meine Lieferung?“) blockieren First-Level-Agents, während dringende Eskalationen im Rückstau untergehen.
* **Funktionsweise:**
  1. Sentiment- und Intent-Analyse jeder eingehenden Nachricht in Echtzeit.
  2. **Kategorie A (Standardabfrage):** Automatisierte Beantwortung via Schnittstelle zum ERP/Tracking-System (z. B. Sendungsstatus, Öffnungszeiten, Rechnungszweitschrift).
  3. **Kategorie B (Fachfragen):** Vorselektion und Zuweisung an die zuständige Fachabteilung mit Prioritäts-Tagging („Hohe Dringlichkeit / Kündigungsrisiko“).
  4. Automatische Entwurfserstellung (Draft Reply) im Helpdesk-System (z. B. Zendesk, Freshdesk), sodass der Sachbearbeiter die Antwort nur noch per Mausklick bestätigen muss.
* **Messbarer ROI:** 30–45 % der Anfragen werden ohne menschlichen Eingriff fallabschließend gelöst; Reaktionszeit bei kritischen Tickets sinkt um bis zu 70 %.

---

## 3. Häufige Einwände und praxiserprobte Antworten

### Einwand 1: „Wie sieht es mit Datenschutz und DSGVO aus? Wir können keine sensiblen Kundendaten zu OpenAI schicken.“
> **Antwort:**  
> „Ein essenzieller Punkt, den wir strikt trennen: Wir nutzen für geschäftskritische Workflows ausschließlich europäische Cloud-Endpunkte oder DSGVO-konforme Enterprise-APIs (z. B. Azure OpenAI Frankfurt), bei denen vertraglich garantiert ist, dass Ihre Daten **nicht** für das Modelltraining verwendet und nach der Verarbeitung verworfen werden. Zudem schalten wir vor jeden LLM-Call eine automatisierte PII-Maskierung (Personally Identifiable Information), die Namen, Telefonnummern oder Kontodaten anonymisiert, bevor eine externe API angesprochen wird.“

### Einwand 2: „Unsere Prozesse sind nicht standardisiert genug; bei uns ist fast jeder Fall ein Sonderfall.“
> **Antwort:**  
> „Genau hier liegt der Vorteil von LLM-Agenten gegenüber starren RPA-Skripten vergangener Tage. Ältere Software bricht ab, wenn ein Feld an der falschen Stelle steht; moderne Agenten verstehen den semantischen Kontext. Wir beginnen zudem nicht mit dem Ausnahmefall, sondern mit der 80/20-Regel: Wir automatisieren die 80 % Standardlast. Bei den verbleibenden 20 % Sonderfällen leitet das System den Vorgang mit allen bereits aufbereiteten Daten direkt an den zuständigen Mitarbeiter weiter.“

### Einwand 3: „Was passiert, wenn der Agent halluziniert und teure Fehler verursacht?“
> **Antwort:**  
> „Wir etablieren ein **Human-in-the-Loop-Prinzip**: Der Agent führt insbesondere in den ersten Wochen keine irreversiblen Aktionen (z. B. Zahlungsausführung oder Absenden verbindlicher Angebote) autonom durch. Stattdessen bereitet er den Vorgang bis zum letzten Klick vor. Erst wenn eine Genauigkeitsquote von über 98 % im Dashboard dokumentiert ist, schalten wir schrittweise auf automatische Durchführung um – und das stets mit harten Schwellenwerten (z. B. automatische Rechnungsfreigabe nur bis maximal 500 EUR).“

### Einwand 4: „Verlieren wir den Anschluss, wenn sich Schnittstellen oder Systeme ändern?“
> **Antwort:**  
> „Aus diesem Grund bieten wir keine Einmalprojekte ohne Folgebetreuung an. Unsere monatliche Servicepauschale deckt das permanente Health-Monitoring ab: Ändert ein Drittanbieter (z. B. DATEV oder Ihr CRM) eine API oder ein Mail-Format, greift unser Incident-Management ein und passt die Agenten-Logik proaktiv an, bevor es zu Ausfällen im Tagesgeschäft kommt.“

---

## 4. Kickoff-Checkliste: Voraussetzungen für den Projektstart

Damit das Setup innerhalb von 2 bis 4 Wochen abgeschlossen werden kann, benötigt das Jarvis-Projektteam zum Kickoff-Termin folgende Bereitstellungen:

### 1. Technische Zugänge & Systemumgebung
- [ ] **Systeminventar:** Liste der beteiligten Systeme (z. B. Microsoft 365 / Google Workspace, CRM, ERP, Ticketsystem).
- [ ] **API-Zugriffsrechte:** Bereitstellung von Sandbox-/Test-Zugängen oder Anlage von Service-Accounts mit Lese- und Schreibrechten für die Zielsysteme.
- [ ] **Webhook-/Schnittstellen-Dokumentation:** Falls Eigenbau- oder Nischensoftware im Einsatz ist, Benennung von Schnittstellen-Endpunkten (REST/SOAP/FTP).

### 2. Daten & Prozess-Materialien
- [ ] **Echte Beispieldaten:** 15–30 historische Beispieldokumente (z. B. anonymisierte Rechnungen, E-Mails, Ausschreibungen), inklusive Beispielen für „schwierige“ Grenzfälle.
- [ ] **Soll-Regelwerk:** Kurzbeschreibung der internen Geschäftslogik (z. B. „Wer gibt Rechnungen über 1.000 € frei?“, „Nach welchen Kriterien wird ein Lead als 'warm' eingestuft?“).

### 3. Organisatorische Rahmenbedingungen
- [ ] **Process Owner (Fachansprechpartner):** Eine designierte Person aus dem Fachbereich für Rückfragen zu Sonderfällen (Verfügbarkeit: ca. 2 Std./Woche während der Entwicklungsphase).
- [ ] **IT-Security / Datenschutz-Freigabe:** Benennung des Datenschutzbeauftragten (DSB) zur Zeichnung des AVV (Auftragsverarbeitungsvertrags) in Woche 1.
- [ ] **Definition der Abnahmekriterien:** Festlegung, ab welcher Genauigkeitsrate (z. B. 95 % korrekte Klassifizierung) der Pilotbetrieb in den Produktivbetrieb übergeht.

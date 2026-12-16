# Arbeitsprobe: automatisierungs-agent

# Angebots- und Leistungspaket: Workflow-Automatisierung für KMU
**Jarvis GmbH – Ihr Partner für autonome Unternehmensprozesse**

---

## 1. One-Pager: Jarvis Agenten-Netzwerk für Ihr Unternehmen

### Mehr Output. Weniger Routine. Skalieren ohne linearen Personalaufbau.

Kleine und mittelständische Unternehmen verlieren täglich wertvolle Fachkraft-Stunden an repetitive Schnittstellen-Aufgaben: E-Mails abtippen, Belege manuell prüfen, Daten zwischen CRM und ERP synchronisieren. 

Das **Jarvis Agenten-Netzwerk** schließt diese Lücken. Wir entwickeln maßgeschneiderte, KI-gestützte Software-Agenten, die sich nahtlos in Ihre bestehende Systemlandschaft (z. B. Datev, HubSpot, Salesforce, Microsoft 365, Lexware) einfügen. Das Ergebnis: Ihre Mitarbeiter konzentrieren sich auf Wertschöpfung und Kundenkontakt – Jarvis übernimmt die Routine.

---

### Der 4-Schritte-Ablauf zur Live-Automatisierung

```
[1. Prozess-Audit] ──> [2. Prototyping] ──> [3. Integration] ──> [4. Managed Run]
  (Tag 1 bis 5)          (Woche 2)            (Woche 3-4)          (Fortlaufend)
```

1. **Prozess- & Potenzial-Audit (Tag 1–5):** Identifikation der Prozesse mit dem höchsten ROI. Definition von Triggern, Schnittstellen und Sicherheitsrichtlinien.
2. **Prototyping & Validierung (Woche 2):** Erstellung eines MVP-Agenten im Testsystem. Feinschliff von Prompting, Logik und Datenextraktion mit Ihren Echtdaten.
3. **Integration & Human-in-the-Loop (Woche 3–4):** Vollständige Anbindung an Produktivsysteme inklusive definierter Freigabeschritte (*Human-in-the-Loop* für volle Kontrolle).
4. **Go-Live & Managed Operations:** Übergabe in den Live-Betrieb mit kontinuierlichem Monitoring, Fehler-Abfangroutinen und Performance-Tracking.

---

### Transparentes Preismodell

| Leistungsphase | Investition | Umfang & Leistungen |
| :--- | :--- | :--- |
| **Setup & Implementierung** | **2.000 – 10.000 €** *(einmalig)* | • Prozess-Design & Architektur<br>• API-Anbindungen & Middleware-Setup<br>• KI-Prompt-Engineering & Testläufe<br>• Mitarbeiter-Einweisung & Dokumentation<br>*(Staffelung nach Komplexität & Schnittstellenanzahl)* |
| **Managed Operations & Wartung** | **300 – 1.000 €** *(monatlich)* | • 24/7 API- & Workflow-Monitoring<br>• Laufende Prompt-Optimierung & Modell-Updates<br>• Fehler-Behebung bei Drittanbieter-API-Änderungen<br>• Monatlicher ROI- & Durchsatz-Report<br>• Vorrangiger Support-SLA |

*Hinweis: Verbrauchsbasierte Drittanbieterkosten (z. B. LLM-Token bei OpenAI/Anthropic oder Plattformen wie Make/n8n) werden transparent und ohne Aufschlag direkt über Ihre Accounts abgerechnet (i. d. R. < 50 €/Monat für typische KMU-Volumina).*

---

## 2. Drei standardisierte Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Qualifizierung
* **Problem:** Eingehende Anfragen über Kontaktformulare oder E-Mail enthalten unvollständige Daten; Vertriebsmitarbeiter verbringen bis zu 30 Minuten pro Lead mit Recherche und ERP-Erfassung.
* **Ablauf & Logik:**
  1. **Trigger:** Neue Anfrage via Webhook (E-Mail, Webformular, WhatsApp Business).
  2. **KI-Analyse:** Ein Agent prüft Vollständigkeit, klassifiziert das Auftragspotenzial und extrahiert Entitäten (Name, Budget, Zeitrahmen, Spezifikationen).
  3. **Anreicherung:** Automatischer Abgleich mit internen Daten (z. B. CRM-Historie) und Web-Recherche (z. B. Impressum/Unternehmensgröße).
  4. **Aktion:** Erstellung des Leads im CRM, Vorbereitung eines maßgeschneiderten Angebotsentwurfs als E-Mail-Draft.
  5. **Menschliche Freigabe:** Vertriebler prüft den Entwurf mit einem Klick und versendet.
* **Messbarer Nutzen:** Reaktionszeit sinkt von 24 Stunden auf unter 3 Minuten; bis zu 80 % Zeiteinsparung im Vertriebs-Innendienst.

---

### Baustein B: KI-gestützte Eingangsrechnungs-Vorprüfung & ERP-Matching
* **Problem:** Lieferantenrechnungen treffen unstrukturiert als PDF ein, müssen manuell abgetippt, rechnerisch geprüft und Bestellungen zugeordnet werden.
* **Ablauf & Logik:**
  1. **Trigger:** E-Mail-Eingang unter `rechnung@unternehmen.de`.
  2. **Vision- & LLM-Extraktion:** Auslesen aller Pflichtangaben nach § 14 UStG (USt-ID, Rechnungsnummer, IBAN, Einzelposten, Steuersätze).
  3. **3-Wege-Abgleich (3-Way-Matching):** Automatischer Vergleich der Positionen mit hinterlegten Bestellscheinen und Lieferscheinen im ERP/Warenwirtschaftssystem.
  4. **Plausibilitätsprüfung:** Prüfung auf Duplikate, Rechenfehler und geänderte Bankverbindungen (Betrugsschutz).
  5. **Aktion:** Vorkontierung und Übergabe des Datensatzes samt PDF an Buchhaltungssysteme (z. B. DATEV Unternehmen online). Bei Unstimmigkeiten: Ping im Team-Chat (Slack/Teams).
* **Messbarer Nutzen:** Buchhaltungsaufwand pro Beleg sinkt von ~8 Minuten auf < 45 Sekunden; Vermeidung von Skonto-Verlusten durch Liegezeiten.

---

### Baustein C: Support-Triage & Ticket-Autopilot
* **Problem:** Support-Postfächer sind unübersichtlich; Standardanfragen („Wo bleibt meine Sendung?“) blockieren Kapazitäten für kritische Eskalationen.
* **Ablauf & Logik:**
  1. **Trigger:** Neues Support-Ticket oder E-Mail an den Kundendienst.
  2. **Intent- & Sentiment-Erkennung:** Klassifizierung nach Dringlichkeit (z. B. verärgerter A-Kunde vs. allgemeine Preisanfrage) und Kategorie (Technik, Billing, Logistik).
  3. **Wissensabfrage (RAG):** Der Agent durchsucht Unternehmens-FAQs, Handbücher und ERP-Statusdaten in Echtzeit.
  4. **Aktion:** 
     * *Standardfälle:* Direkte, personalisierte Beantwortung und Schließen des Tickets (z. B. Sendungsstatus, FAQ-Auskünfte).
     * *Komplexe Fälle:* Automatisches Zuweisen an den zuständigen Spezialisten inklusive vorbereiteter Lösungsvorschläge und Zusammenfassung im internen Kommentarfeld.
* **Messbarer Nutzen:** Sofortige Bearbeitung von bis zu 45 % des First-Level-Volumens ohne Personalaufwand; drastisch sinkende First-Response-Time.

---

## 3. Häufige Einwände und wie wir ihnen begegnen

### Einwand 1: „Wie sieht es mit Datenschutz und der DSGVO aus?“
> **Antwort:**  
> Datenschutz hat bei uns oberste Priorität. Wir setzen auf DSGVO-konforme Infrastrukturen mit Serverstandorten in der EU (z. B. Microsoft Azure Frankfurt oder dedizierte Hosting-Partner). Personenbezogene Daten werden entweder lokal anonymisiert/pseudonymisiert, bevor sie verarbeitet werden, oder es kommen ausschließlich Anbieter mit striktem Zero-Data-Retention-Abkommen zum Einsatz (Daten werden **nicht** zum Trainieren öffentlicher KI-Modelle genutzt). Auf Wunsch implementieren wir On-Premise-Lösungen mit Open-Source-Modellen auf Ihrer eigenen Hardware.

---

### Einwand 2: „Was passiert, wenn eine Schnittstelle geändert wird oder die KI ausfällt?“
> **Antwort:**  
> Genau dafür gibt es unser monatliches Managed-Operations-Paket (300–1.000 €/Monat). Workflows werden proaktiv überwacht. Ändert ein Dienstleister seine API oder tritt ein unerwarteter Fehler auf, greift sofort ein *Fallback-Mechanismus*: Der Workflow stoppt isoliert, leitet den Fall zur manuellen Bearbeitung weiter und alarmiert unsere Techniker. Ihr Betrieb läuft unterbrechungsfrei weiter, während wir den Konnektor anpassen.

---

### Einwand 3: „Unsere Prozesse sind viel zu individuell und nirgends sauber dokumentiert.“
> **Antwort:**  
> Das ist der Normalzustand im Mittelstand und kein Hindernis. Unsere Einstiegsphase beginnt genau dort: Wir verlangen keine 100-seitigen Handbücher. In einem strukturierten 90-Minuten-Interview mit Ihren Mitarbeitern erfassen wir den tatsächlichen „Happy Path“ und typische Ausnahmen. Die KI ist im Gegensatz zu starren Legacy-Skripten flexibel genug, mit unvollständigen oder leicht variierenden Datenformaten souverän umzugehen.

---

### Einwand 4: „Können wir der KI vertrauen, oder 'halluziniert' sie falsche Daten an Kunden?“
> **Antwort:**  
> Wir implementieren das Prinzip **Human-in-the-Loop** und strikt deterministische Validierungsstufen. Bei kritischen Vorgängen (z. B. Geldtransfers, finale Angebotsfreigaben) trifft die KI keine autonomen Letztentscheidungen, sondern bereitet diese nur vor. Zudem binden wir LLMs über RAG (*Retrieval Augmented Generation*) an Ihre verifizierten Datenbanken an: Die KI darf ausschließlich auf Basis hinterlegter Dokumente antworten; fehlt die Information, verweist sie verlässlich auf einen menschlichen Mitarbeiter.

---

## 4. Kickoff-Checkliste für Neukunden

Bereiten Sie diese Punkte bis zum initialen Kickoff-Workshop vor, um eine Umsetzung innerhalb von 14 Tagen zu garantieren:

### 1. Organisatorisches & Stakeholder
- [ ] **Single Point of Contact (SPOC):** Benennung eines internen Projektverantwortlichen mit Entscheidungsbefugnis.
- [ ] **Prozess-Experte:** Bereitstellung eines Mitarbeiters für ein 60-minütiges Detail-Interview, der den Prozess operativ tagtäglich ausführt.

### 2. Systemzugänge & Schnittstellen
- [ ] **System-Inventar:** Auflistung der betroffenen Tools (z. B. Microsoft 365, HubSpot, DATEV, ERP-System).
- [ ] **Admin-Kontakte:** Klärung, wer im Haus oder extern (IT-Dienstleister) API-Schlüssel oder Service-Accounts anlegen kann.
- [ ] **Test-Accounts / Sandbox:** Falls vorhanden: Zugang zu einer Staging- oder Testumgebung (ansonsten definieren wir Testdatensätze im Produktivsystem).

### 3. Echtdaten & Dokumentation
- [ ] **Historische Beispieldaten:** Bereitstellung von 10–20 realen Beispielfällen aus der Praxis (z. B. anonymisierte Rechnungen, E-Mail-Anfragen, Ticketverläufe).
- [ ] **Extrembeispiele (Edge Cases):** 3–5 Beispiele für fehlerhafte, unvollständige oder besonders schwierige Fälle.
- [ ] **Vorhandene Leitfäden:** Relevante FAQs, Textbausteine oder Arbeitsanweisungen als PDF/Textdatei.

### 4. Definition der Sicherheitsgrenzen
- [ ] **Schwellenwerte für Autonomie:** Ab welchem Betrag (z. B. Rechnungen > 500 €) ist immer eine manuelle Freigabe erforderlich?
- [ ] **Compliance-Ansprechpartner:** Klärung eventueller Betriebsvereinbarungen oder Freigabeprozesse durch Ihren Datenschutzbeauftragten (DSB).

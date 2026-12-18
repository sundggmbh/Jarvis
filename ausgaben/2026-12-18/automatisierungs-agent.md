# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – B2B-Automatisierungslösungen
**Ihr Partner für maßgeschneiderte KI- & Workflow-Automatisierung im Mittelstand**

---

## 1. One-Pager: „Jarvis Agenten-Netzwerk für Ihr Unternehmen“

### Die Herausforderung im Mittelstand
Täglich versinken Fachkräfte in Routineaufgaben: Daten aus E-Mails abtippen, Eingangsrechnungen manuell abgleichen, Standardanfragen beantworten. Dies bindet bis zu 30 % der wertvollen Arbeitszeit, führt zu Übertragungsfehlern und verlangsamt Ihre Reaktionszeit gegenüber Kunden.

### Die Lösung: Ihr digitales Jarvis Agenten-Netzwerk
Wir bauen kein theoretisches IT-Großprojekt, sondern schalten spezialisierte, digitale Agenten in Ihre bestehende Systemlandschaft (ERP, CRM, E-Mail, DMS). Die Agenten arbeiten 24/7, fehlerfrei und übergeben nur Ausnahmefälle („Human-in-the-Loop“) an Ihr Team.

### Konkreter Nutzen
* **Bis zu 70 % Zeitersparnis** bei administrativen Routineprozessen.
* **Reaktionszeiten unter 3 Minuten** für Kunden- und Lieferantenanfragen.
* **100 % Skalierbarkeit:** Höheres Auftragsvolumen ohne sofortigen Personalengpass bewältigen.
* **Nahtlose Integration:** Keine neue Software nötig – wir docken an Ihre bestehenden Tools an.

### Der 4-Schritte-Einführungsprozess
```
[1. Prozess-Audit] ➔ [2. Prototyp (Tag 7)] ➔ [3. Integration & Test] ➔ [4. Go-Live & Betrieb]
  (Aufwand: 2 Std.)      (Erste Demo)            (Qualitätssicherung)       (Laufende Optimierung)
```

### Transparente Investitionsübersicht

| Leistungsstufe | Setup (einmalig) | Laufende Betreuung (mtl.) | Enthaltene Leistungen |
| :--- | :--- | :--- | :--- |
| **Starter** | **2.000 – 4.000 €** | **300 – 450 €** | 1 zentraler Kern-Workflow, Standard-Schnittstellen, Basis-Monitoring, E-Mail-Support |
| **Business** | **4.500 – 7.500 €** | **500 – 750 €** | 2–3 vernetzte Workflows, ERP/CRM-Tiefenintegration, Error-Handling, monatliche Prompt-Optimierung |
| **Enterprise / Multi-Agent** | **8.000 – 10.000 €** | **800 – 1.000 €** | Bis zu 5 Workflows, komplexe Fallback-Logik, SLA-Reaktionszeit (< 4 Std.), dedizierter Slack/Teams-Kanal |

*Hinweis zu Betriebskosten:* Die monatliche Wartung deckt Monitoring, Schnittstellenpflege bei API-Updates, Prompt-Engineering und Systemgarantie ab. API-Token-Kosten (z. B. OpenAI/Anthropic/DeepL) werden transparent nach Verbrauch abgerechnet (i. d. R. 20–80 €/Monat für KMU).

---

## 2. Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Qualifizierung
* **Problem:** Anfragen treffen unstrukturiert per E-Mail, Kontaktformular oder PDF ein. Vertriebsmitarbeiter brauchen Stunden, um Vollständigkeit zu prüfen und Leads im CRM anzulegen.
* **Funktionsweise:** 
  1. Agent scannt den Posteingang auf neue Anfragen.
  2. Ein KI-Modell extrahiert Anforderungen, Budgetrahmen, Kontaktdaten und Dringlichkeit.
  3. Vollständige Anfragen werden automatisch im CRM (z. B. HubSpot, Pipedrive, Salesforce) als Deal angelegt.
  4. Fehlen essenzielle Angaben, generiert der Agent einen freundlichen Rückfrage-Entwurf zur Freigabe durch den Vertrieb.
* **Ergebnis:** Lead-Bearbeitungszeit sinkt von 24 Stunden auf unter 5 Minuten; keine Anfrage geht verloren.

### Baustein B: Rechnungs-Vorprüfung & ERP-Übergabe
* **Problem:** Eingangsrechnungen müssen manuell geöffnet, IBAN/Beträge verglichen und mit Bestellungen im Warenwirtschafts- oder Buchhaltungssystem abgeglichen werden.
* **Funktionsweise:**
  1. E-Mail-Anhänge (PDFs) werden erfasst und mittels Document-AI ausgelesen (Kreditor, Rechnungsnummer, Positionen, Steuersätze).
  2. Automatischer 3-Wege-Abgleich: Stimmen Bestelldaten, Lieferschein und Rechnung überein? Stimmt die hinterlegte IBAN?
  3. Bei 100 % Match: Vorkontierung und Weiterleitung an das ERP/DMS (z. B. DATEV, Lexware, SAP Business One).
  4. Bei Diskrepanzen: Automatische Markierung und Eskalation an die Buchhaltung mit exakter Fehlermarkierung.
* **Ergebnis:** 80 % der Routine-Rechnungen laufen dunkel durch. Reduktion von Skontoverlusten auf 0.

### Baustein C: 24/7 Support-Triage & Intent-Routing
* **Problem:** Der Support-Posteingang ist ein unübersichtlicher Sammeltopf. Dringende Reklamationen liegen neben simplen FAQ-Fragen.
* **Funktionsweise:**
  1. Der Triage-Agent analysiert eingehende Tickets nach Sprache, Stimmung (Sentiment) und Absicht (Intent).
  2. Standardthemen (z. B. „Wo bleibt meine Sendung?“, Öffnungszeiten, Datenblätter) beantwortet der Agent sofort autonom auf Basis Ihrer internen Wissensdatenbank.
  3. Komplexe Fälle oder verärgerte Kunden werden priorisiert und mit einer zusammenfassenden Kurzanalyse direkt dem zuständigen Fachexperten zugewiesen.
* **Ergebnis:** Entlastung des Support-Teams um bis zu 50 % des Erstkontakt-Volumens; sofortige Lösung für Standard-Anliegen rund um die Uhr.

---

## 3. Häufige Einwände und praxiserprobte Antworten

### Einwand 1: „Wie steht es um den Datenschutz (DSGVO)? Wir dürfen keine Kundendaten an US-Dienste senden.“
> **Antwort:**  
> „Ein zentraler Punkt, den wir von Tag eins an berücksichtigen. Wir setzen auf DSGVO-konforme Architekturen: standardmäßig über EU-Rechenzentren (z. B. Azure OpenAI in Frankfurt/Irland oder europäische Hostings wie Hetzner/OVH). Es findet **kein Training** der KI-Modelle mit Ihren Daten statt. Zudem schalten wir bei Bedarf lokale Anonymisierungs-Filter vor, die personenbezogene Daten (wie Namen oder IBANs) maskieren, bevor ein Sprachmodell sie analysiert.“

### Einwand 2: „Wir haben veraltete Systeme / Branchensoftware ohne moderne APIs. Das geht bei uns nicht.“
> **Antwort:**  
> „Genau darauf sind wir spezialisiert. Moderne Automatisierung erfordert nicht zwingend REST-APIs neuester Generation. Wir arbeiten modular: Gibt es keine Direktschnittstelle, nutzen wir standardisierte Zwischenformate (automatische SFTP/CSV-Exporte, Webhooks, E-Mail-Trigger) oder leichtgewichtige RPA-Konnektoren (Robotic Process Automation). Wir passen uns Ihren Systemen an – nicht umgekehrt.“

### Einwand 3: „Was passiert, wenn die KI halluziniert oder Fehler macht?“
> **Antwort:**  
> „Wir lassen generative KI dort arbeiten, wo sie stark ist (Textverständnis, Extraktion), koppeln sie aber immer an deterministische, feste Regeln. Zudem etablieren wir für kritische Aktionen das **‚Human-in-the-Loop‘-Prinzip**: Der Agent bereitet die Arbeit zu 95 % vor, die finale Freigabe (z. B. Zahlungsanweisung oder Angebotsversand) erteilt Ihr Mitarbeiter per Klick. Erst wenn ein Prozess über Wochen fehlerfrei läuft, schalten wir schrittweise auf Dunkelverarbeitung um.“

### Einwand 4: „Haben unsere Mitarbeiter dann Angst, wegrationalisiert zu werden?“
> **Antwort:**  
> „Wir automatisieren *Aufgaben*, keine *Stellen*. Ziel ist es, Ihre Mitarbeiter von monotoner ‚Copy-Paste‘-Kärrnerarbeit zu befreien, damit sie sich auf Beratung, Kundenbeziehungen und Problemlösung konzentrieren können. Wir binden das Team von Beginn an ein: Die Mitarbeiter definieren selbst, welche nervigen Aufgaben sie am liebsten an den Agenten abtreten wollen.“

---

## 4. Kickoff-Checkliste: In 14 Tagen zum ersten Live-Workflow

Um den Setup-Aufwand für Ihr Team minimal zu halten, arbeiten wir mit einer fokussierten Checkliste:

### Phase 1: Vorbereitung & Bereitstellung (Tag 1–3)
- [ ] **Prozess-Pate benennen:** 1 Ansprechpartner aus der Fachabteilung für fachliche Rückfragen (Zeitbedarf: ca. 3–4 Std. über 2 Wochen verteilt).
- [ ] **Prozess-Auswahl:** Finaler Entscheid für den ersten Pilot-Workflow (z. B. Baustein A, B oder C).
- [ ] **Systemzugänge:** 
  - [ ] E-Mail-Postfach / Shared Mailbox (oder Weiterleitungsregel).
  - [ ] Sandbox- oder API-Zugang zum Zielsystem (CRM / ERP / Ticketsystem).
  - [ ] Ggf. Zugriffsrechte für Integrationsplattform (z. B. Make, n8n oder Cloud-Umgebung).

### Phase 2: Beispieldaten & Wissensbasis (Tag 4–6)
- [ ] **Testdaten-Paket:** 10–20 reale (ggf. anonymisierte) Praxisfälle der letzten Monate:
  - [ ] 10 Standardfälle (Best Practice).
  - [ ] 5 komplexe Grenzfälle („Edge Cases“).
- [ ] **Regelwerk:** Kurze Definition von Schwellenwerten (z. B. *„Rechnungen über 2.500 € immer zur manuellen Freigabe vorlegen“*).

### Phase 3: Prototyping & Feinabstimmung (Tag 7–10)
- [ ] **Jarvis-Build:** Aufbau der Agenten-Logik, Prompt-Templates und Schnittstellen-Pipelines.
- [ ] **Review-Session (45 Min.):** Gemeinsame Demonstration des Prototyps an den Beispieldaten.
- [ ] **Feedback-Schleife:** Einarbeitung von Sonderregeln und Prompt-Korrekturen.

### Phase 4: Pilot-Betrieb & Go-Live (Tag 11–14)
- [ ] **Shadow-Run:** Der Agent läuft 2 Tage parallel im Hintergrund mit; Ergebnisse werden gegen die manuelle Arbeit der Mitarbeiter geprüft.
- [ ] **Freigabe & Go-Live:** Aktivierung des Workflows im Produktivbetrieb.
- [ ] **Übergabe & Kurzschulung (30 Min.):** Einweisung des Teams in die Benutzeroberfläche / Freigabeprozesse.
- [ ] **Aktivierung Jarvis-Monitoring:** Kontinuierliche Überwachung von API-Verfügbarkeit, Fehlerraten und Antwortzeiten durch die Jarvis GmbH.

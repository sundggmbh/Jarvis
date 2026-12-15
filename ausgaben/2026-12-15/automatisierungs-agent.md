# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – Angebots- & Implementierungs-Paket
**Modulare Workflow-Automatisierung für den Mittelstand (KMU)**

---

## 1. One-Pager: „Jarvis Agenten-Netzwerk für Ihr Unternehmen“

### Schluss mit Copy-Paste: Skalieren ohne zusätzliches Personal
Kleine und mittelständische Unternehmen verlieren täglich wertvolle Fachkraft-Stunden durch repetitive Datenübertragung, E-Mail-Sortierung und Medienbrüche. Das **Jarvis Agenten-Netzwerk** schließt diese Lücken: Wir implementieren maßgeschneiderte, KI-gestützte Software-Agenten, die wie digitale Assistenten im Hintergrund arbeiten – nahtlos integriert in Ihre bestehende Softwarelandschaft.

---

### Ihr konkreter Mehrwert
* **Bis zu 70 % Zeitersparnis** bei wiederkehrenden Routineaufgaben.
* **Reaktionszeiten unter 3 Minuten** für Kundenanfragen und Angebotsprozesse (24/7 einsatzbereit).
* **Fehlerquote gegen Null:** Vollautomatisierter Datenabgleich eliminiert Tipp- und Übertragungsfehler.
* **Fokus aufs Kerngeschäft:** Ihre Mitarbeiter gewinnen Zeit für Beratung, Strategie und Wertschöpfung.

---

### Unser bewährter 4-Stufen-Ablauf

```
[Woche 1: Workflow-Audit] ➔ [Woche 2-3: MVP & Integration] ➔ [Woche 4: Testing & Feinschliff] ➔ [Go-Live & Support]
```

1. **Workflow-Audit & Blueprint (Woche 1):** Wir analysieren Ihren Ist-Prozess, definieren Übergabepunkte und Schnittstellen.
2. **Entwicklung & Integration (Woche 2–3):** Konfiguration der Agenten, API-Anbindung (CRM, ERP, Mail) und Erstellung von Fallback-Routinen.
3. **Pilotphase & Human-in-the-Loop-Testing (Woche 4):** Testläufe mit Echtdaten unter Aufsicht Ihrer Mitarbeiter.
4. **Rollout & Managed Service:** Freigabe des autonomen Betriebs inklusive kontinuierlichem Monitoring.

---

### Transparente Preisstruktur

| Leistungsbereich | Investition | Enthaltene Leistungen |
| :--- | :--- | :--- |
| **Setup & Integration (einmalig)** | **2.000 € – 10.000 €** *(nach Umfang)* | Prozessanalyse, Systemarchitektur, API-Integrationen, Prompt-Engineering, Testphase, Mitarbeiterschulung. |
| **Jarvis Managed Service (monatlich)** | **300 € – 1.000 € / Monat** | 24/7 Monitoring, API-Wartung bei Schnittstellenänderungen, Optimierung der LLM-Prompts, Fehlerbehebung & SLA. |

*Hinweis zu Betriebskosten:* Reine Modell-Tokenkosten (z. B. via OpenAI/Anthropic/Azure) werden transparent nach Verbrauch abgerechnet (in der Regel ca. 20–80 €/Monat für typische KMU-Volumina).

---

## 2. Drei typische Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Qualifizierung
* **Problem:** Anfragen treffen unstrukturiert per Mail oder Kontaktformular ein. Vertriebsmitarbeiter brauchen oft 24–48 Stunden, um Daten zu erfassen, Vollständigkeit zu prüfen und Rückfragen zu stellen.
* **Funktionsweise des Agenten:**
  1. Eingehende E-Mails/Anhänge (PDFs, Leistungsverzeichnisse) werden per Webhook erfasst.
  2. Ein LLM-Parser extrahiert Projektdaten, Budgetrahmen, Ansprechpartner und Termine.
  3. Vollständigkeits-Check: Fehlen kritische Angaben, formuliert der Agent automatisch eine freundliche Rückfrage als E-Mail-Entwurf.
  4. Sind die Daten vollständig, legt der Agent den Lead im CRM (z. B. HubSpot, Pipedrive, Salesforce) an und priorisiert ihn für den Vertrieb.
* **Ergebnis:** Lead-Qualifizierung in unter 2 Minuten; Vertriebler erhält servierfertige Datensätze.

---

### Baustein B: Rechnungs-Vorprüfung & ERP-Abgleich
* **Problem:** Eingangsrechnungen per PDF müssen manuell mit Bestellscheinen und Lieferscheinen abgeglichen, kontiert und ins Buchhaltungssystem übertragen werden.
* **Funktionsweise des Agenten:**
  1. PDF-Rechnungen aus dem Postfach `rechnung@...` werden eingelesen.
  2. OCR- und KI-Extraktion von Rechnungsnummer, IBAN, USt-IdNr., Einzelpositionen und Beträgen.
  3. Automatischer Abgleich gegen offene Bestellungen oder Verträge in Ihrer Software (z. B. Datev, Sevdesk, Lexoffice).
  4. Plausibilitätsprüfung (Rechnerische Richtigkeit, USt-Konformität gem. § 14 UStG).
  5. *Ampelsystem:* Grüne Rechnungen gehen direkt in die Buchungsfreigabe; gelbe/rote Abweichungen werden dem Buchhalter via Slack/Teams mit konkreter Fehlermarkierung vorgelegt.
* **Ergebnis:** 80 % der Standardrechnungen werden dunkel verarbeitet (Dunkelbuchungsvorbereitung); Skontofristen werden sicher eingehalten.

---

### Baustein C: Support-Triage & Ticket-Autopilot
* **Problem:** Das Support-Team verbringt ein Drittel des Tages mit dem Sortieren von E-Mails, dem Zuweisen an die richtige Abteilung und dem Beantworten identischer Standardfragen.
* **Funktionsweise des Agenten:**
  1. Eingehende Support-Tickets werden semantisch analysiert (Dringlichkeit, Tonalität/Sentiment, Problemkategorie).
  2. Notfall-Meldungen (z. B. Systemausfall) lösen sofortige Push-Benachrichtigungen an den Bereitschaftsdienst aus.
  3. Für FAQ-Themen greift der Agent auf Ihre interne Wissensdatenbank (z. B. Notion, Confluence, Handbücher) zu und generiert eine personalisierte Antwort als Entwurf.
  4. Einordnung und Zuweisung im Ticket-System (Zendesk, Freshdesk oder Jira) mit automatischem Tagging.
* **Ergebnis:** Entlastung des 1st-Level-Supports um ca. 50 %; Erstlösungsrate (First Contact Resolution) steigt signifikant.

---

## 3. Einwände & Antworten (Objection Handling)

### Einwand 1: „Wie steht es um den Datenschutz und die DSGVO?“
> **Antwort:**  
> Datenschutz hat bei uns oberste Priorität. Wir setzen auf **DSGVO-konforme Enterprise-Infrastrukturen** mit Serverstandorten innerhalb der Europäischen Union (z. B. Microsoft Azure Frankfurt oder dedizierte deutsche Rechenzentren).  
> Wichtig: Wir nutzen ausschließlich APIs, bei denen die Anbieter vertraglich garantieren, dass Kundendaten **nicht** zum Trainieren öffentlicher KI-Modelle verwendet werden. Auf Wunsch binden wir für besonders sensible Daten vollständig lokal gehostete Open-Source-Modelle ein.

### Einwand 2: „Verlieren wir die Kontrolle, wenn die KI eigenständig handelt?“
> **Antwort:**  
> Nein, denn wir implementieren das **„Human-in-the-Loop“-Prinzip**. In der ersten Phase trifft der Agent keine autonomen Entscheidungen nach außen: Er bereitet z. B. E-Mails vor, füllt CRM-Felder aus und legt Ihnen den Entwurf zur Freigabe vor.  
> Erst wenn eine Fehlerquote von unter 1 % nachgewiesen ist und Sie die Freigabe erteilen, schalten wir schrittweise auf automatischen Versand um – und selbst dann greifen definierte Schwellenwerte (z. B. Rechnungen über 5.000 € bedürfen immer menschlicher Freigabe).

### Einwand 3: „Unsere IT-Systeme sind veraltet / haben keine modernen Schnittstellen.“
> **Antwort:**  
> Viele KMU arbeiten mit historisch gewachsenen Systemen. Unsere Agenten setzen genau hier an: Wenn keine modernen REST-APIs vorhanden sind, nutzen wir Webhooks, E-Mail-Parser, SFTP-Exporte, Datenbankzugriffe oder im Einzelfall Robotic Process Automation (RPA), um Oberflächen direkt anzusteuern. Ein Systemwechsel ist für unsere Projekte **keine** Voraussetzung.

### Einwand 4: „Lohnt sich das überhaupt für ein Unternehmen unserer Größe?“
> **Antwort:**  
> Rechnen wir konservativ: Wenn ein einziger Mitarbeiter durch den Agenten 1,5 Stunden manuelle Fleißarbeit pro Arbeitstag einspart, sind das ca. 30 Stunden im Monat. Bei internen Gesamtkosten von 45 €/Stunde entspricht dies einer monatlichen Ersparnis von **1.350 €**.  
> Abzüglich unserer Wartungspauschale (z. B. 400 €) amortisiert sich das Setup im Durchschnitt bereits innerhalb von **3 bis 6 Monaten**.

---

## 4. Kickoff-Checkliste für den Kunden

Bitte halten Sie zum Kickoff-Termin folgende Informationen und Zugänge bereit, um eine Umsetzungszeit von unter 4 Wochen zu gewährleisten:

### Phase 1: Prozessdefinition & Daten
- [ ] **Ist-Prozess-Dokumentation:** Kurze Skizze oder Notiz: Wo beginnt der Prozess (z. B. Eingang E-Mail)? Wo endet er (z. B. Eintrag im ERP)?
- [ ] **Beispieldaten:** 10–20 reale, anonymisierte Beispielfälle (z. B. PDF-Rechnungen, typische Support-Mails oder Kundenanfragen inkl. der gewünschten Zielausgabe).
- [ ] **Edge Cases / Ausnahmen:** Liste der häufigsten bekannten Sonderfälle (z. B. „Kunden aus der Schweiz benötigen gesonderten Steuersatz“).

### Phase 2: Technischer Zugriff & Tools
- [ ] **Tool-Liste:** Übersicht aller beteiligten Anwendungen (z. B. Lexoffice, HubSpot, Zendesk, Microsoft 365 / Google Workspace).
- [ ] **API-Keys / Sandbox-Zugänge:** Bereitstellung von Test- bzw. Entwickler-Accounts für die entsprechenden Systeme (keine Produktiv-Admin-Passwörter im Vorfeld nötig).
- [ ] **IT-Freigabe:** Vorab-Prüfung, ob Drittanbieter-Tools (z. B. Make.com, n8n, Azure OpenAI) im Firmennetzwerk freigeschaltet werden dürfen.

### Phase 3: Rollen & Ressourcen
- [ ] **Fachlicher Ansprechpartner (Process Owner):** 1 Person aus der Fachabteilung für Rückfragen zu Prozessdetails (ca. 2 Stunden Aufwand pro Woche während des Setups).
- [ ] **Technischer Ansprechpartner:** Kontaktperson für IT/Netzwerkfreigaben.
- [ ] **Erfolgs-KPIs definiert:** Festlegung der Zielmetriken (z. B. „Durchlaufzeit unter 10 Minuten“, „Fehlerquote < 2 %“).

---
*Jarvis GmbH – Intelligente Automation. Maßgeschneidert für Ihren Erfolg.*

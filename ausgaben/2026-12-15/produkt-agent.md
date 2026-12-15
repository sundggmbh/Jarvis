# Arbeitsprobe: produkt-agent

# Jarvis GmbH – Produkt-Konzept & Arbeitsprobe

---

## 1. E-Book: Titel und Inhaltsverzeichnis

**Arbeitstitel:**  
*KI-Praxis im Mittelstand: Der pragmatische Leitfaden zur Prozessautomatisierung ohne Millionenbudget*

**Untertitel:**  
*Wie Geschäftsführer und Abteilungsleiter Routineaufgaben um 40 % reduzieren, Fachkräfte entlasten und DSGVO-konform bleiben.*

**Zielgruppe:** Inhaber, CEOs, COOs und IT-Leiter im deutschsprachigen Mittelstand (50 bis 500 Mitarbeiter).

---

### Inhaltsverzeichnis

* **Vorwort:** Warum Mittelständler jetzt handeln müssen – Pragmatismus schlägt Hype
* **Kapitel 1: Bestandsaufnahme & Potenzialanalyse**  
  * Routinen identifizieren: Wo Ihre Organisation wöchentlich Hunderte Stunden verliert  
  * Der „ROI-First“-Filter: Welche Use Cases sich binnen 90 Tagen amortisieren  
* **Kapitel 2: Rechtssicherheit & DSGVO ohne Blockadehaltung**  
  * Auftragsverarbeitung (AVV), Datenhoheit und EU AI Act kompakt erklärt  
  * Lokale vs. Cloud-Modelle: Wann Microsoft Copilot, DeepL Pro oder Open-Source-LLMs sinnvoll sind  
* **Kapitel 3: Die technologische Basis für KMU**  
  * Low-Code- & Middleware-Lösungen (Make, Zapier, n8n im Self-Hosting)  
  * Schnittstellen (APIs) zu bestehenden ERP- und CRM-Systemen (SAP, Datev, HubSpot, Salesforce)  
* **Kapitel 4: Die 80/20-Automatisierung: Drei Standardprozesse für den Sofortstart**  
  * *[Muster-Kapitel – siehe Abschnitt 2]*  
* **Kapitel 5: Mitarbeiter mitnehmen statt Widerstand erzeugen**  
  * Change Management für Nicht-Tech-Teams: Angst vor Arbeitsplatzverlust abbauen  
  * Erstellung einer pragmatischen KI-Nutzungsrichtlinie (Acceptable Use Policy)  
* **Kapitel 6: Qualitätskontrolle & Human-in-the-Loop**  
  * Halluzinationen und Fehlerquellen abfangen  
  * Freigabeprozesse und Kontrollmetriken etablieren  
* **Kapitel 7: Skalierung vom Pilotprojekt zum Firmenstandard**  
  * Aufbau interner „Prompt- & Workflow-Bibliotheken“  
  * Vom Insellösungs-Silo zum vernetzten KI-Ökosystem  
* **Kapitel 8: Checklisten, Vorlagen & Vendor-Vergleich**  
  * Tool-Matrix, Tool-Audit-Bogen und ROI-Rechner  

---

## 2. Muster-Kapitel

### Kapitel 4: Die 80/20-Automatisierung: Drei Standardprozesse für den Sofortstart

Viele Digitalisierungsinitiativen im Mittelstand scheitern nicht an mangelndem Willen, sondern an überdimensionierten Zielsetzungen. Wer versucht, im ersten Schritt das gesamte ERP-System mit KI zu verschmelzen, baut monatelang Silos und erzeugt Frust. Der nachhaltige Weg ist die 80/20-Automatisierung: Prozesse herauszugreifen, die hochfrequent, regelbasiert und textlastig sind. 

Hier sind drei Use Cases, die Sie mit geringem Integrationsaufwand innerhalb von 14 Tagen produktiv setzen können.

#### 1. Intelligente Vorsortierung und Beantwortung im Kundenservice (First-Level-Support)
Im typischen mittelständischen B2B-Vertrieb landen täglich dutzende Mails mit wiederkehrenden Anliegen: Lieferstatusabfragen, Rechnungsduplikate oder Reklamationen. 

* **Der Hebel:** Ein Middleware-Workflow (z. B. n8n auf eigenem Server) liest das zentrale Postfach aus. Ein LLM klassifiziert den Intent der E-Mail, extrahiert Belegnummern und gleicht diese mit der Datenbank ab.
* **Die Umsetzung:** Die KI formuliert einen präzisen Antwortentwurf vor. Der Service-Mitarbeiter liest in 10 Sekunden quer, klickt auf „Freigabe“ – fertig. 
* **Ergebnis:** Reduktion der Durchlaufzeit um 65 %, null Halluzinationsrisiko durch zwingende Mitarbeiter-Freigabe (*Human-in-the-Loop*).

#### 2. Automatisierte Extraktion unstrukturierter Eingangsrechnungen & Lieferscheine
Trotz EDI und ZUGFeRD treffen bei Zulieferern noch immer PDF-Scans, Fax-Dokumente und Freitext-Lieferscheine ein. Fachkräfte tippen Positionen manuell ab.

* **Der Hebel:** Moderne multimodale Modelle (OCR + LLM) extrahieren Kopf- und Positionsdaten fehlerfrei, selbst wenn Tabellenlayouts variieren oder Spalten verschoben sind.
* **Die Umsetzung:** Eingangsdokumente im E-Mail-Anhang werden automatisch ausgelesen, in ein strukturiertes JSON-Format überführt und per Schnittstelle als Buchungsvorschlag an Ihr Buchhaltungssystem (z. B. Datev) übergeben.
* **Ergebnis:** Bis zu 80 % Zeitersparnis im Rechnungseingang und Reduktion von Tippfehlern bei Artikelnummern auf nahezu null.

#### 3. Erstellung von Vertriebs-Briefings und Angebotstexten
Vertriebsmitarbeiter verbringen bis zu 30 % ihrer Zeit mit Vorbereitung: Sie durchforsten Kundenhistorien, Websites und Notizen, um Angebote passgenau zu formulieren.

* **Der Hebel:** Vor jedem Kundentermin aggregiert ein strukturierter Prompt die letzten CRM-Einträge, offene Tickets und Branchennews des Zielkunden und generiert ein One-Page-Briefing. Für die Angebotserstellung werden standardisierte Leistungskataloge anhand der Meeting-Notizen in kundenindividuelle Fließtexte übersetzt.
* **Ergebnis:** Höhere Schlagzahl im Vertrieb bei gleichzeitig messbar besserer Vorbereitungsqualität.

#### Umsetzungsregel für Geschäftsführer
Wählen Sie für den Start **genau einen** dieser drei Pfade. Messen Sie vorab die Bearbeitungszeit pro Vorgang über 5 Werktage. Setzen Sie den Piloten mit maximal zwei involvierten Mitarbeitern auf, optimieren Sie die Fehlerquote in Woche zwei, und rollen Sie den Prozess erst dann in der gesamten Abteilung aus. 

Erfolg im Mittelstand entsteht durch funktionierende Mikrosysteme, nicht durch theoretische Masterpläne.

*(Umfang: ca. 450 Wörter)*

---

## 3. Verkaufspreis-Vorschlag & Plattform

### Pricing-Strategie

| Produkt-Stufe | Preis (netto) | Begründung |
| :--- | :--- | :--- |
| **E-Book (Digital Edition)** | **49,00 €** | Impulskauf-Schwelle für KMU-Entscheider; B2B-Kreditkarte/PayPal ohne langwierige Freigabeprozesse. |
| **E-Book + Toolkit-Bundle** | **99,00 €** | Inkl. Prompt-Templates, n8n-Workflow-JSONs und Excel-ROI-Rechner (erhöht den durchschnittlichen Warenkorbwert). |

### Plattform-Empfehlung
* **Empfehlung:** **Elopage** oder **Digistore24** (als Merchant of Record).
* **Begründung:** 
  * Rechtssichere Abwicklung im DACH-Raum inklusive automatischer Prüfung von USt-IdNr. (Reverse-Charge für AT/CH-Kunden).
  * DSGVO-konforme Serverstandorte und fertige DATEV-kompatible Exporte für die eigene Buchhaltung.
  * Nahtlose Upsell-Funktion per 1-Click direkt nach dem E-Book-Kauf.

---

## 4. Upsell-Produkt: Kurs-Gliederung (5 Module)

**Titel der Masterclass:**  
*„KMU-Automations-Blueprint: In 30 Tagen zur funktionierenden KI-gestützten Prozesslandschaft“*  
**Format:** On-Demand-Videokurs mit Schritt-für-Schritt-Implementierung, Live-Q&A und Template-Bibliothek.  
**Zielpreis:** **790,00 € netto** (als 1-Click-Upsell nach E-Book-Kauf: Sonderpreis **490,00 €**).

---

### Modul-Übersicht

* **Modul 1: Architektur & Tool-Setup (DSGVO-konform)**
  * Auswahl des passenden Middleware-Stacks: n8n (Self-Hosted) vs. Make Enterprise
  * API-Keys, Token-Management und Datenschutz-Verträge (AVV) rechtssicher anlegen
  * Lokale Ausführung (Ollama/Open-Source) vs. EU-Cloud-Instanzen

* **Modul 2: Datenextraktion & Dokumenten-Workflows**
  * PDFs, Rechnungen und Verträge automatisiert zerlegen (Parsing & Chunking)
  * Strukturierte JSON-Übergabe in bestehende ERP/CRM-Systeme
  * Praxisübung: E-Mail-Postfach anbinden und automatisches Dokumenten-Routing einrichten

* **Modul 3: Fortgeschrittenes Prompt-Engineering & System Prompts**
  * Determinismus erzwingen: Wie LLMs verlässlich das gleiche Format liefern
  * Fallback-Mechanismen und Plausibilitätsprüfungen einbauen
  * Erstellung von „Unternehmens-Personas“ für Support, Marketing und Vertrieb

* **Modul 4: Qualitätsmanagement, Monitoring & IT-Sicherheit**
  * *Human-in-the-Loop*-Freigabeschleifen in Slack, MS Teams oder per Webhook bauen
  * Logging, Kosten- und Token-Monitoring pro Abteilung
  * Incident-Management: Was tun bei API-Ausfällen oder Dateninkonsistenzen?

* **Modul 5: Rollout, Governance & Team-Befähigung**
  * Erstellung interner Richtlinien und Sicherheitsrichtlinien für Mitarbeiter
  * Der 4-Wochen-Trainingsplan für Fachabteilungen (Vertrieb, Buchhaltung, Einkauf)
  * Skalierungs-Roadmap: Neue Prozesse eigenständig identifizieren und automatisieren

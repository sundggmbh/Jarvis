# Arbeitsprobe: produkt-agent

# Produkt-Arbeitsprobe: Jarvis GmbH
**Produktlinie:** Mittelstands-Digitalisierung & Prozessautomatisierung  
**Verantwortlich:** Produkt-Agent, Jarvis GmbH  

---

## 1. E-Book-Konzept: Titel & Inhaltsverzeichnis

### Produkttitel
**Der KI-Blueprint für den Mittelstand**  
*Operative Prozesse automatisieren, Fachkräfte entlasten und Kosten senken – ohne 6-stellige IT-Großprojekte.*

### Zielgruppe
Geschäftsführer, COOs, kaufmännische Leiter und IT-Verantwortliche von Unternehmen mit 20 bis 250 Mitarbeitern im DACH-Raum (Produktion, Großhandel, technischer Service, Handwerk).

### Inhaltsverzeichnis (8 Kapitel)
* **Kapitel 1: Die Margenfalle im Mittelstand** – Wo deutsche KMU zwischen Fachkräftemangel, Bürokratie und Routineaufgaben täglich Geld verbrennen.
* **Kapitel 2: Die KI-Ampel für Geschäftsführer** – Pragmatische Filter: Welche Prozesse sich sofort rechnen und welche reiner Hype sind.
* **Kapitel 3: Kundenservice & Ticket-Triage** – 24/7-Erstreaktionszeiten im Mittelstand ohne zusätzlichen Schichtbetrieb.
* **Kapitel 4: Vertrieb & B2B-Leadqualifizierung** – Wie Ihr Außendienst durch Vorfilterung und smarte Angebotsvorbereitung 40 % mehr Abschlusszeit gewinnt.
* **Kapitel 5: Backoffice & Dokumenten-Workflows** – Angebote, Eingangsrechnungen und Lieferscheine auf Autopilot setzen.
* **Kapitel 6: DSGVO, Datensicherheit & IT-Compliance** – Europäische Cloud-Modelle, On-Premise-LLMs und Betriebsrat-Freigaben rechtssicher gestalten.
* **Kapitel 7: Change Management in der Praxis** – Wie Sie Vorbehalte bei Meistern, Sachbearbeitern und altgedienten Teams auflösen.
* **Kapitel 8: Der 30-Tage-Implementierungsplan** – Schritt-für-Schritt-Fahrplan vom ersten Workflow-Audit bis zum messbaren ROI.

---

## 2. Muster-Kapitel: Kapitel 5 (Auszug)

### Kapitel 5: Backoffice & Dokumenten-Workflows – Angebote, Rechnungen und Verträge auf Autopilot

Im deutschen Mittelstand existiert eine unsichtbare Steuer auf jede unternehmerische Aktivität: das manuelle Abtippen unstrukturierter Daten. 

Ob es die 40-seitige Ausschreibungsunterlage im PDF-Format ist, der handgeschriebene Lieferschein vom Monteur oder die tägliche Flut an Lieferantenrechnungen – hochbezahlte kaufmännische Fachkräfte verbringen im Schnitt zwischen 11 und 17 Wochenstunden mit rein administrativen Übertragungsarbeiten. Sie agieren de facto als menschliche Schnittstellen zwischen inkompatiblen Systemen. Das bindet wertvolle Ressourcen, erzeugt Übertragungsfehler und verlangsamt Ihre Reaktionszeiten gegenüber dem Kunden dramatisch.

#### Der Paradigmenwechsel: Von OCR zu semantischer Extraktion
Klassische OCR-Software (Optical Character Recognition) scheiterte im Mittelstand jahrelang an starren Vorlagen. Sobald ein Lieferant sein Rechnungs-Layout minimal veränderte oder ein Lieferschein geknickt eingescannt wurde, brach die Erkennung ab. 

Moderne multimodale KI-Modelle arbeiten grundlegend anders: Sie *verstehen* den semantischen Kontext. Einem aktuellen Sprachmodell müssen Sie nicht beibringen, dass die Rechnungsnummer oben rechts in Schriftgröße 10 steht. Sie instruieren das System lediglich: *„Extrahiere Rechnungsnummer, Leistungsdatum, Mehrwertsteuersatz getrennt nach 7 % und 19 % sowie die Gesamtsumme. Validere, ob Nettobetrag plus Steuer exakt der Endsumme entsprechen.“*

#### Die Architektur eines 3-stufigen Autopiloten

Um diesen Prozess in Ihrem Betrieb einzurichten, bedarf es keiner SAP-Implementierung über 18 Monate. Ein robuster Dokumenten-Workflow besteht aus drei klar getrennten Schichten:

1. **Der Input-Hub:** Alle eingehenden E-Mails an Adressen wie `rechnung@`, `anfrage@` oder `bestellung@` werden via Webhook abgefangen. Anhänge (PDFs, Scans, TIF-Dateien) werden automatisch isoliert und in einen revisionssicheren Zwischenspeicher übertragen.
2. **Die Validierungs- und Extraktionsschicht:** Ein via Schnittstelle (API) angebundenes, DSGVO-konformes Modell liest das Dokument aus. Hierbei greift eine programmierte Validierungsschleife: Stimmen Zwischensummen nicht, generiert das System sofort einen Flag für eine manuelle 30-Sekunden-Prüfung („Human-in-the-Loop“). Stimmen alle Werte, wird der Datensatz freigegeben.
3. **Der ERP-Schreibvorgang:** Die sauberen JSON-Daten werden direkt an Ihr Warenwirtschafts- oder ERP-System (z. B. Business Central, Datev, Lexware oder proALPHA) übergeben. Der manuelle Eingabeaufwand sinkt pro Beleg von durchschnittlich 7 Minuten auf unter 15 Sekunden.

#### Die Praxis-Rechnung
Ein mittelständischer Betrieb mit 80 Mitarbeitern verarbeitet im Schnitt ca. 1.200 Eingangsbelege pro Monat. Bei einer konservativ gerechneten manuellen Bearbeitungszeit von 6 Minuten je Beleg entspricht das 120 Arbeitsstunden – also rund drei Vierteln einer Vollzeitstelle. 

Rechnet man mit einem realistischen Arbeitgeber-Bruttosatz von 35 Euro pro Stunde für kaufmännisches Personal, belaufen sich die reinen Erfassungskosten auf rund **4.200 Euro pro Monat**. 

Die laufenden API-Kosten für eine automatisierte Dokumentenverarbeitung liegen bei dieser Belegmenge bei unter **80 Euro monatlich**. 

Selbst unter Einberechnung von Implementierungsaufwänden und gelegentlicher manueller Nachkontrolle amortisiert sich der Workflow in der Regel bereits im zweiten Monat nach Inbetriebnahme. Der eigentliche Gewinn liegt jedoch nicht nur in den gesparten Euro: Es ist die Tatsache, dass Ihre Sachbearbeiter endlich wieder Zeit für Kundenbetreuung, Reklamationslösung und aktiven Einkauf haben.

---

## 3. Pricing & Vertriebsplattform

### Preis-Strategie
* **Regulärer Verkaufspreis:** **69,00 € zzgl. MwSt.** (B2B-Nettopreis)
* **Einführungspreis (Early Bird / 14 Tage):** **49,00 € zzgl. MwSt.**
* **Begründung:** Ein Preis unter 20 € signalisiert im deutschen Mittelstand mangelnde Tiefe (wird als privates Hobby-E-Book wahrgenommen). Ein Preis von 49–69 € liegt unter der Budget-Freigabegrenze der meisten Team- und Abteilungsleiter, wirkt geschäftsmäßig fundiert und lässt sich ohne Gremienbeschluss per Firmen-Kreditkarte erwerben.

### Plattform-Wahl: **Digistore24** oder **Copecart** (mit Reseller-Modell)
* **Warum kein Gumroad?** Gumroad ist für den angloamerikanischen Creator-Markt optimiert. Deutsche Mittelständler verlangen saubere, steuerkonforme B2B-Rechnungen mit ausgewiesener USt-IdNr., Rechnungsanschrift der Firma und gängigen deutschen B2B-Zahlungsarten (Rechnungskauf, SEPA-Lastschrift, PayPal, Kreditkarte).
* **Vorteil des Reseller-Modells:** Vollständige Übernahme der steuerlichen Haftung (Umsatzsteuer-Compliance in DE/AT/CH) und automatisierte Ausstellung buchhalterisch korrekter PDF-Rechnungen.

---

## 4. Kurs-Gliederung: Upsell-Produkt (High-Ticket)

### Produkttitel
**Der KI-Implementierungs-Sprint: In 5 Modulen zur automatisierten Organisation**  
*Format: On-Demand-Videokurs mit Make/n8n-Vorlagen, SOP-Handbüchern und 2x monatlichen Live-Q&A-Sessions.*  
*Preis:* **990,00 € – 1.490,00 € zzgl. MwSt.**

### Modul-Übersicht

```
+-------------------------------------------------------------------------+
| Modul 1: Infrastruktur, Tool-Stack & DSGVO-Audit                        |
| • DSGVO-konforme LLM-Accounts einrichten (OpenAI Business / Azure EU)   |
| • No-Code-Middleware: Make vs. self-hosted n8n im Mittelstand           |
| • IT-Sicherheitsleitfaden & Mitarbeiter-Vereinbarungen (Muster)        |
+-------------------------------------------------------------------------+
                                    ↓
+-------------------------------------------------------------------------+
| Modul 2: Der Posteingangs- und Dokumenten-Autopilot                     |
| • Schritt-für-Schritt-Bau des Workflows aus Kapitel 5                   |
| • Extrahieren von Tabellendaten aus Scans und fehlerhaften PDFs        |
| • Direktanbindung an gängige Schnittstellen (Datev Connect, REST-APIs)  |
+-------------------------------------------------------------------------+
                                    ↓
+-------------------------------------------------------------------------+
| Modul 3: B2B-Vertrieb & Angebotsvorbereitung                            |
| • Automatisierte RFQ-Analyse (Ausschreibungen scannen und bewerten)     |
| • Custom GPTs für firmenspezifische Angebotskalkulationen trainieren    |
| • Lead-Recherche und CRM-Datenanreicherung ohne manuelle Tipparbeit     |
+-------------------------------------------------------------------------+
                                    ↓
+-------------------------------------------------------------------------+
| Modul 4: Interne Wissensdatenbanken (RAG-Systeme)                       |
| • Firmenwissen (Handbücher, Montageanleitungen, CAD-Metadaten) indexieren|
| • Interner Servicedesk-Bot für Mitarbeiter (Urlaubsanträge, IT-Hilfe)   |
| • Technischer Support-Bot für Servicetechniker vor Ort beim Kunden      |
+-------------------------------------------------------------------------+
                                    ↓
+-------------------------------------------------------------------------+
| Modul 5: Governance, ROI-Messung & Skalierung                           |
| • Key Performance Indicators (KPIs): Zeitersparnis messbar reporten    |
| • Betriebsrat & Mitarbeiterschulung: Workshop-Konzepte zur Mitnahme     |
| • Aufbau eines internen „Automation-Board“ zur fortlaufenden Optimierung|
+-------------------------------------------------------------------------+
```

### Upsell-Funnel-Logik
1. **Frontend:** E-Book Kauf für 49–69 € (Löst das Problem: *„Ich brauche Klarheit und eine fundierte Strategie“*).
2. **Order-Bump (auf der Checkout-Seite):** Workflow-Vorlagensammlung (JSON-Exports für n8n/Make + Prompt-Bibliothek) für **97,00 €**.
3. **Thank-You-Page / E-Mail-Nurturing (Tag 3 nach Kauf):** Einladung zum modularen Praxis-Kurs für 990,00 € (Löst das Problem: *„Ich habe keine Zeit, die Workflows selbst von Grund auf zu entwickeln, sondern brauche schlüsselfertige Vorlagen für mein Team“*).

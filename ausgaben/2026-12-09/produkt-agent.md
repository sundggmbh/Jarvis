# Arbeitsprobe: produkt-agent

# Arbeitsprobe: Digitales Informationsprodukt der Jarvis GmbH

---

## 1. Produkt-Konzeption: E-Book

### Produkttitel
**KI-Praxis im Mittelstand**  
*Geschäftsprozesse automatisieren, Fachkräfte entlasten und operative Kosten senken – ohne Millionenbudget und IT-Großprojekt.*

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Realitätscheck:** Wo generative und analytische KI im Mittelstand heute echten ROI liefert (und welche Hypes Sie ignorieren können)
* **Kapitel 2: Die pragmatische Datenbasis:** Wie KMU unstrukturierte Unternehmensdaten ohne monatelangen Data-Warehouse-Bau nutzbar machen
* **Kapitel 3: Kundenservice & technischer Support:** 24/7-Erstlösungsraten steigern durch DSGVO-konforme RAG-Assistenten
* **Kapitel 4: Vertrieb & B2B-Angebotswesen:** Lead-Recherche, Personalisierung und Angebotsentwürfe auf Knopfdruck
* **Kapitel 5: Backoffice & Dokumentenverarbeitung:** Rechnungen, Lieferscheine und Verträge fehlerfrei per LLM-Pipeline ins ERP überführen
* **Kapitel 6: Recht, Datenschutz & EU AI Act:** Haftungsrisiken minimieren und rechtssichere Betriebsvereinbarungen aufsetzen
* **Kapitel 7: Tool-Stack & Architektur:** Make vs. n8n, OpenAI Enterprise vs. lokale Open-Source-Modelle (Llama 3 / Mistral)
* **Kapitel 8: Der 60-Tage-Implementierungsplan:** Vom ersten Proof of Concept zur operativen Verankerung im Team

---

## 2. Muster-Kapitel (vollständig ausgearbeitet)

### Kapitel 5: Backoffice & Dokumentenverarbeitung – Rechnungen, Lieferscheine und Verträge fehlerfrei per LLM-Pipeline ins ERP überführen

In den meisten mittelständischen Unternehmen liegt das größte Effizienzpotenzial nicht in visionären Zukunftsfeldern, sondern in Ordnern – digitalen wie physischen. Ob Eingangsrechnungen, Lieferscheine, Auftragsbestätigungen oder Ausschreibungsunterlagen: Hochqualifizierte Fachkräfte verbringen Woche für Woche hunderte Arbeitsstunden damit, Daten manuell aus PDF-Dokumenten abzuschreiben und in ERP-Systeme wie SAP, Navision oder DATEV einzupflegen.

Klassische OCR-Lösungen (Optical Character Recognition) stießen hier jahrelang an enge Grenzen. Sie scheiterten an wechselnden Tabellenlayouts, handschriftlichen Vermerken oder schlicht daran, dass Lieferant A das Rechnungsdatum oben rechts, Lieferant B jedoch unten links platzierte. 

Hier setzt die moderne LLM-basierte Dokumentenextraktion an. Anstatt starre Koordinaten auf einer Seite zu scannen, *versteht* ein modernes Sprachmodell den semantischen Kontext.

#### Die Dreistufen-Architektur für fehlerfreie Extraktion

Ein stabiler, fehlertoleranter Workflow im Mittelstand basiert auf drei Schritten:

1. **Strukturierte Erfassung (Ingestion):** Eingehende Dokumente (meist per E-Mail an `rechnung@unternehmen.de`) werden automatisch durch eine Integrationsschicht (z. B. n8n oder Make) abgefangen. Ein OCR-Dienst wandelt Pixel in Rohdaten um.
2. **Semantische Extraktion per LLM:** Das Sprachmodell erhält die Rohdaten zusammen mit einem strikten Schema (JSON-Format). Der Prompt instruiert das System eindeutig: *„Extrahiere Rechnungsnummer, IBAN, Netto-, Steuer- und Bruttobetrag sowie die einzelnen Posten. Antworte ausschließlich in diesem JSON-Schema.“*
3. **Logische Validierung (Plausibilitätsprüfung):** Vor der Übergabe ins Zielsystem rechnet ein einfaches Skript nach: Ergibt die Summe der Einzelpositionen den Nettobetrag? Stimmt der Steuersatz? Stimmt die IBAN mit den Stammdaten des Kreditors überein?

#### Das Prinzip „Human-in-the-Loop“

Ein häufiger Denkfehler im Mittelstand ist die Annahme, ein Prozess müsse zu 100 % vollautomatisch laufen, um wirtschaftlich zu sein. Das Gegenteil ist der Fall: Ein System, das 85 % der Standarddokumente vollautomatisch durchbucht und die verbleibenden 15 % komplexen Sonderfälle markiert und einem Sachbearbeiter zur Freigabe vorlegt, eliminiert bereits den Großteil der Fehler und Arbeitslast. 

Die Mitarbeiter prüfen nur noch Ausreißer oder Dokumente, bei denen der Confidence Score (die Konfidenz des Modells) unter 95 % liegt.

#### Betriebswirtschaftliche Rechnung (ROI)

Rechnen wir konservativ: Ein metallverarbeitender Betrieb mit 180 Mitarbeitern verarbeitet monatlich rund 1.200 Eingangsrechnungen und Lieferscheine. Bei einem Zeitaufwand von durchschnittlich 6 Minuten pro Beleg entspricht dies 120 Arbeitsstunden monatlich – gebunden in monotoner Datenerfassung. 

Durch die Implementierung einer API-gestützten Extraktionspipeline sinkt dieser Aufwand um ca. 75 %. Die reinen API-Kosten belaufen sich bei modernen Modellen auf weniger als 0,02 Euro pro Beleg (ca. 24 Euro/Monat). 

Selbst unter Einrechnung der Implementierungs- und Wartungskosten amortisiert sich ein solches Projekt im Mittelstand typischerweise innerhalb von 45 bis 70 Tagen.

---

## 3. Pricing-Strategie & Vertriebsplattform

| Parameter | Strategie / Empfehlung |
| :--- | :--- |
| **Zielgruppe** | Geschäftsführer, COOs, IT-Leiter und kaufmännische Leiter im gehobenen Mittelstand (50–500 Mitarbeiter). |
| **Preispunkt** | **89,00 € (netto)** bzw. **105,91 € (inkl. 19 % MwSt.)** |
| **Pricing-Begründung** | Kein typischer B2C-Buchpreis (9,99 € – 29,00 €). Im B2B-Mittelstand gilt: Ein zu niedriger Preis signalisiert mangelnde Relevanz und Oberflächlichkeit. Der Preis muss als geschäftliche Betriebsausgabe problemlos über die Firmenkreditkarte abrechenbar sein. |
| **Enthaltene Boni** | 1x Implementierungs-Checkliste (PDF), 1x DSGVO-Audit-Vorlage für KI-Tools, 5x einsatzbereite System-Prompts für Dokumentenextraktion. |
| **Empfohlene Plattform** | **Copecart** oder **Digistore24** (alternativ: **Stripe Billing** im eigenen Headless-Shop).<br>*(Begründung: Automatisierte Ausstellung ordnungsgemäßer B2B-Rechnungen mit USt-IdNr.-Prüfung für den DACH-Raum ohne manuellen Buchhaltungsaufwand).* |

---

## 4. Kurs-Gliederung: „KI-Umsetzungs-Masterclass für den Mittelstand“ (Upsell)

*Als logisches Folgeprodukt für Käufer des E-Books, die nicht nur die Theorie verstehen, sondern schlüsselfertige Workflows implementieren wollen.*  
**Ziel-Verkaufspreis des Upsells:** 990,00 € bis 1.490,00 € (netto).

```
[Modul 1] Strategie & Use-Case-Validierung
  ├── 1.1 Das Opportunity-Mapping: Prozesse nach ROI und Machbarkeit bewerten
  ├── 1.2 Make-or-Buy-Entscheidungsmatrix für den Mittelstand
  └── 1.3 Einbindung von Betriebsrat und Belegschaft ohne Blockaden

[Modul 2] Die technische Infrastruktur & Datenschutz
  ├── 2.1 DSGVO-konforme Enterprise-APIs einrichten (Zero Data Retention)
  ├── 2.2 n8n als Open-Source-Automatisierungszentrale auf eigenem Server hosten
  └── 2.3 Berechtigungs- und Rollenkonzepte für sensible Unternehmensdaten

[Modul 3] Deep Dive: Die fehlerfreie Dokumenten-Pipeline
  ├── 3.1 Live-Bau einer Rechnungs- und Lieferschein-Automatisierung
  ├── 3.2 JSON-Schema-Design für präzise Modell-Antworten
  └── 3.3 Anbindung an gängige ERP- und FiBu-Schnittstellen (REST API / CSV / Webhooks)

[Modul 4] Wissensmanagement & Technische Assistenz (RAG)
  ├── 4.1 Konstruktion interner Wissensdatenbanken für Montage, Service & Vertrieb
  ├── 4.2 Vector Databases (Qdrant/Pinecone) praxisnah erklärt
  └── 4.3 Reduktion von Halluzinationen durch Source-Attribution

[Modul 5] Rollout, Monitoring & Change Management
  ├── 5.1 Kennzahlen-Dashboard: Zeitersparnis und Fehlerquoten messbar machen
  ├── 5.2 Mitarbeitertraining: Prompting als Grundkompetenz etablieren
  └── 5.3 Kontinuierliche Wartung und Drift-Monitoring von KI-Pipelines
```

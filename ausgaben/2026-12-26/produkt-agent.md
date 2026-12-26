# Arbeitsprobe: produkt-agent

# Produkt-Dossier: Digitales B2B-Infoprodukt

**Erstellt von:** Produkt-Agent, Jarvis GmbH  
**Status:** Verkaufsfertiger Entwurf / Master-Vorlage  
**Zielgruppe:** Inhaber, Geschäftsführer (GF) und Operations-Verantwortliche (COO/Leiter Organisation) im deutschsprachigen Mittelstand (50–500 Mitarbeiter).

---

## 1. Titel & Inhaltsverzeichnis des E-Books

### Produkttitel
**Der KI-Kompass für den Mittelstand**  
*Praxisleitfaden: Wie Sie generative KI und No-Code-Automation ohne IT-Großprojekt, DSGVO-Risiko und Millionenbudget wertschöpfend einführen.*

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Die Mittelstands-Falle – Warum Abwarten teurer ist als Scheitern**
  * Status quo der Prozessautomatisierung im DACH-Raum
  * Die drei typischen Denkfehler mittelständischer Entscheider
* **Kapitel 2: Die rechtliche Brandmauer – DSGVO, AI Act & Datensicherheit pragmatisch lösen**
  * Cloud vs. On-Premises: Wann welche Lösung Pflicht ist
  * Auftragsverarbeitungsverträge (AVV) und Opt-outs für Trainingsdaten richtig konfigurieren
* **Kapitel 3: Quick Wins identifizieren – Die 4-Felder-Potenzialmatrix** *(Muster-Kapitel)*
  * Kriterien für Prozesse mit hohem ROI und geringer Einstiegshürde
  * Die Inventur: Wo im Betrieb täglich wertvolle Arbeitszeit versickert
* **Kapitel 4: Der Werkzeugkasten – Tools, Schnittstellen und No-Code-Stacks**
  * Enterprise-LLMs (OpenAI, Anthropic, Aleph Alpha) im B2B-Einsatz
  * Middleware & Automatisierungstools (Make, n8n) vs. Eigenprogrammierung
* **Kapitel 5: Drei Blaupausen aus der Praxis**
  * Case A: Automatisierte Angebotserstellung aus unstrukturierten Kundenanfragen
  * Case B: Intelligentes Wissensmanagement für Servicetechniker
  * Case C: Rechnungsprüfung und Dokumentenextraktion im ERP-Vorfeld
* **Kapitel 6: Mensch & Kultur – Akzeptanz bei der Belegschaft sichern**
  * Ängste vor Rationalisierung proaktiv begegnen
  * Etablierung interner „KI-Champions“ statt externer Dauerberatung
* **Kapitel 7: Der 90-Tage-Rollout-Plan**
  * Phase 1 (Tag 1–30): Proof of Concept (PoC)
  * Phase 2 (Tag 31–60): Testbetrieb und Metriken
  * Phase 3 (Tag 61–90): Freigabe und Skalierung
* **Kapitel 8: Metriken, Controlling & ROI-Berechnung**
  * Time-to-Value messen: Wann amortisiert sich die Investition?
  * KPI-Dashboard für die Geschäftsführung

---

## 2. Muster-Kapitel: Kapitel 3 (ca. 500 Wörter)

### Kapitel 3: Quick Wins identifizieren – Die 4-Felder-Potenzialmatrix

Wenn mittelständische Unternehmen an Automatisierung scheitern, liegt das fast nie an unzureichender Technologie – es liegt an der falschen Prozessauswahl. Der häufigste Fehler: Die Geschäftsleitung versucht sofort das „Herzstück“ des Unternehmens zu automatisieren, etwa die Kernfertigungsplanung oder die sensible Bonitätsprüfung von Schlüsselkunden. Die Folge sind endlose Risikoanalysen, Reibungsverluste mit Betriebsräten und Projekte, die nach sechs Monaten im Sande verlaufen.

Erfolgreiche Transformation beginnt nicht beim Kernprozess, sondern an den lästigen Randzonen: den sogenannten „Reibungsverlust-Prozessen“. Um diese zielsicher zu identifizieren, nutzen wir in der Praxis die Jarvis-4-Felder-Potenzialmatrix.

```
       ▲  Hoch
       │   [Feld 2: Strategische Projekte]    │   [Feld 1: Die Quick Wins]
       │   Hohe Komplexität / Hoher Nutzen   │   Geringe Komplexität / Hoher Nutzen
NUTZEN │   (Projektzeit: 6–12 Monate)        │   (Projektzeit: 2–4 Wochen)
       ├─────────────────────────────────────┼─────────────────────────────────────
       │   [Feld 4: Zeitfresser / Meiden]    │   [Feld 3: Digitale Spielereien]
       │   Hohe Komplexität / Geringer Nutzen│   Geringe Komplexität / Geringer Nutzen
       │   (Sofort stoppen)                  │   (Keine Priorität)
       └─────────────────────────────────────┴─────────────────────────────────────
                                             ►
                      KOMPLEXITÄT (Daten, Schnittstellen, Regulierung)
                      [Niedrig / Standardisiert] ────────► [Hoch / Fragmentiert]
```

#### Die drei Kriterien für echte Feld-1-Prozesse (Quick Wins)

Ein Prozess qualifiziert sich nur dann als Pilotprojekt, wenn er drei Bedingungen erfüllt:

1. **Unstrukturierter Input, strukturierter Output:** Der Eingang besteht aus Freitext-E-Mails, PDFs oder handschriftlichen Notizen; das Ziel ist ein fester Datensatz (z. B. ERP-Ticket, CRM-Eintrag, tabellarische Übersicht).
2. **Fehlertoleranz mit Zwischenschritt („Human-in-the-Loop“):** Ein kleiner Fehler führt nicht zum Produktionsstillstand oder zu Regressansprüchen. Ein Mitarbeiter prüft das KI-Ergebnis vor dem finalen Klick nur noch ab (z. B. Angebotsentwurf statt direkter automatisierter Mailversand).
3. **Hohe Frequenz bei messbarem Zeitaufwand:** Der Ablauf findet mindestens 10-mal pro Woche statt und bindet jedes Mal 15 bis 45 Minuten qualifizierte Arbeitszeit.

#### Die Praxis-Inventur: In drei Schritten zur Priorisierung

Führen Sie zur Identifikation keine wochenlangen Workshops durch. Gehen Sie stattdessen pragmatisch vor:

* **Schritt 1: Die 1-Wochen-Stoppuhr.** Bitten Sie Ihre Teamleiter im Innendienst, Vertrieb und Kundenservice, fünf Arbeitstage lang jede Tätigkeit zu notieren, die aus reinem „Copy-Paste zwischen zwei Programmen“ oder dem „Zusammenfassen von Dokumenten“ besteht.
* **Schritt 2: Datenlage prüfen.** Liegen die Informationen digital vor? Wenn Dokumente zuerst gescannt werden müssen, ist die Hürde für den ersten Piloten bereits zu hoch.
* **Schritt 3: Das 1-Prozess-Mandat.** Wählen Sie exakt **einen** Prozess aus Feld 1 aus. Die Zielvorgabe: Innerhalb von 14 Tagen muss ein lauffähiger Prototyp stehen, der mindestens 50 % der Bearbeitungszeit einspart.

Erst wenn dieser erste Pilot messbar Zeit spart und die beteiligten Mitarbeiter begeistert statt überfordert, wird das nächste Projekt freigegeben. So finanzieren die Einsparungen des ersten Quick Wins die Entwicklung der strategischen Folgeprojekte.

---

## 3. Verkaufspreis-Vorschlag & Plattform-Strategie

### Preisgestaltung E-Book

* **Basis-Version (Reines E-Book als PDF/ePub):** **69,00 € zzgl. USt.**
  * *Positionierung:* Bewusst oberhalb klassischer B2C-Fachbücher (19–29 €), da B2B-Kunden nach Return on Investment kaufen und der Preis als Betriebsausgabe abgesetzt wird.
* **Premium-Bundle (E-Book + 12 Notion-/Excel-Vorlagen, DSGVO-Checklisten & Prompt-Bibliothek):** **149,00 € zzgl. USt.**
  * *Strategie:* Dient als Standard-Auswahloption; erzeugt einen spürbar höheren durchschnittlichen Bestellwert (AOV).

### Plattform-Empfehlung: **Copecart** oder **Digistore24**

* **Empfehlung:** **Copecart** (Alternativ: Digistore24).
* **Begründung:**
  * **Reseller-Modell:** Die Plattform übernimmt Rechnungsstellung, Mehrwertsteuer-Abführung im EU-Ausland und den automatisierten Zahlungsverkehr vollständig. Das minimiert den buchhalterischen Aufwand der Jarvis GmbH.
  * **B2B-Fokus:** Unterstützung von Netto-Preisen, Rechnungs-/Lastschriftkauf (hohe Akzeptanz im DACH-Mittelstand) und EU-USt-IdNr.-Validierung.
  * **Integrierter Upsell-Funnel:** Nahtloses Einbinden von 1-Click-Upsells (für den Kurs, siehe Punkt 4) direkt im Checkout-Prozess.

---

## 4. Upsell-Produkt: Kurs-Gliederung (5 Module)

**Titel des Upsell-Kurses:**  
**„Mittelstand Automation Masterclass: In 6 Wochen zur produktiven KI-Pipeline“**  
**Zielpreis:** **990,00 € zzgl. USt.** (Selbstlernkurs mit Video-Lektionen, Worksheets und wöchentlichem Q&A-Call).

### Modul 1: Readiness-Check & DSGVO-konforme Infrastruktur
* **Lektion 1.1:** Bestandsaufnahme der IT-Systemlandschaft (ERP, CRM, Mailserver).
* **Lektion 1.2:** DSGVO-Audit: Erstellung der Verfahrensdokumentation und AVVs mit Tool-Anbietern.
* **Lektion 1.3:** Setup des Jarvis-Sicherheits-Gateways (Zugriffsrechte, Rollen, Datenklassifizierung).
* *Asset/Template:* Rechtssichere Betriebsvereinbarungs-Vorlage für den Betriebsrat.

### Modul 2: No-Code-Middleware als Integrationsschicht
* **Lektion 2.1:** Architektur: Warum No-Code die interne IT entlastet und nicht gefährdet.
* **Lektion 2.2:** Einrichtung von n8n (selbst gehostet) bzw. Make Enterprise.
* **Lektion 2.3:** Sicherer Datenaustausch via Webhooks und REST-APIs ohne Programmierkenntnisse.
* *Asset/Template:* Vorkonfiguriertes Docker-Compose-File für ein autarkes n8n-Setup.

### Modul 3: Das Dokumenten-Genie (Eingangsverarbeitung & Extraktion)
* **Lektion 3.1:** Unstrukturierte Daten strukturieren: Lieferscheine, Rechnungen und E-Mail-Anhänge.
* **Lektion 3.2:** Einsatz von Vision- und OCR-Modellen zur fehlerfreien Texterkennung.
* **Lektion 3.3:** Validierungslogik und Abgleich mit bestehenden Stammdaten.
* *Asset/Template:* Fertiger n8n-Workflow: „PDF-Eingangsrechnung zu ERP-Datensatz“.

### Modul 4: Kundeninteraktion & Support-Automatisierung
* **Lektion 4.1:** Intelligentes Ticket-Routing im Kundenservice anhand von Dringlichkeit und Tonalität.
* **Lektion 4.2:** KI-gestützte Beantwortung von Standardanfragen mit RAG (Retrieval-Augmented Generation).
* **Lektion 4.3:** Das Freigabe-Cockpit: Qualitätskontrolle durch menschliche Mitarbeiter.
* *Asset/Template:* RAG-Wissensdatenbank-Template für Firmen-Handbücher und Produktdatenblätter.

### Modul 5: Skalierung, Change Management & ROI-Nachweis
* **Lektion 5.1:** Befähigung der Fachabteilungen: Aufbau einer internen „KI-Taskforce“.
* **Lektion 5.2:** Kontinuierliches Monitoring: Fehlerquoten, Laufzeiten und Kostenüberwachung.
* **Lektion 5.3:** Reporting an Gesellschafter und Banken: Automatisierung als Werttreiber des Unternehmens.
* *Asset/Template:* Excel/PowerBI-Dashboard zur Erfassung eingesparter Vollzeitäquivalente (FTE-Hours).

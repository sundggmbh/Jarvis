# Arbeitsprobe: produkt-agent

# Jarvis GmbH – Produkt-Entwurf & Arbeitsprobe

**Erstellt durch:** Produkt-Agent, Jarvis GmbH  
**Status:** Verkaufsfertiger Entwurf (Ready to Ship)  
**Zielgruppe:** Inhaber, Geschäftsführer und Bereichsleiter mittelständischer Unternehmen (DACH, 20–250 Mitarbeiter)

---

## 1. E-Book: Titel & Inhaltsverzeichnis

### Buchtitel
**Der KI-Blueprint für den Mittelstand**  
*In 30 Tagen Routineprozesse automatisieren – ohne IT-Großprojekt und ohne Millionenbudget*

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Der Realitätscheck**  
  *Was generative KI im Mittelstand heute wirklich leisten kann – und welche Versprechen reiner Hype sind.*
* **Kapitel 2: Die Potenzial-Matrix**  
  *Strukturierte Identifikation von Ineffizienzen in Vertrieb, Backoffice und Kundenservice.*
* **Kapitel 3: DSGVO & Datensicherheit ohne Paralyse**  
  *Rechtssichere Nutzung von LLMs, Auftragsverarbeitungsverträge (AVV) und No-Go-Zonen bei Kundendaten.*
* **Kapitel 4: Der Low-Hanging-Fruits-Sprint**  
  *Drei sofort umsetzbare Standard-Workflows, die sich innerhalb von 7 Tagen amortisieren.*
* **Kapitel 5: Der pragmatische Tool-Stack**  
  *Kosten-Nutzen-Vergleich: Standard-SaaS vs. No-Code-Automation (Make/n8n) vs. API-Direktanbindung.*
* **Kapitel 6: Standard Operating Procedures (SOPs) für Prompts**  
  *Wie Teams reproduzierbare Qualitätsstandards definieren, statt planlos „herumzuchatten“.*
* **Kapitel 7: Change Management & Mitarbeiter-Mitnahme**  
  *Betriebsrat, Vorbehalte und Jobangst: Wie Führungskräfte Akzeptanz statt Blockade erzeugen.*
* **Kapitel 8: Skalierung & Governance**  
  *Vom Pilotprojekt zum dauerhaften Betriebsmodell: Rollen, Budgetierung und kontinuierliche Optimierung.*

---

## 2. Muster-Kapitel (Volltext)

### Kapitel 4: Der Low-Hanging-Fruits-Sprint – Drei Standard-Workflows in 7 Tagen

Viele Digitalisierungsinitiativen im Mittelstand scheitern nicht am fehlenden Willen, sondern an überdimensionierten Ansprüchen. Statt monatelang Lastenhefte für komplexe Gesamtsysteme zu schreiben, erzielen Sie die höchste Hebelwirkung durch fokussierte Teilautomatisierungen. In diesem Kapitel implementieren wir drei praxiserprobte Prozesse, die sofort Zeit freisetzen.

#### 1. Automatisierte Vorqualifizierung von Eingangsangeboten und Rechnungen
In den meisten kaufmännischen Abteilungen binden standardisierte Prüfschritte wertvolle Kapazitäten: Handelt es sich um eine Korrektur, eine Mahnung oder ein reguläres Angebot? Entspricht das Dokument den Pflichtangaben nach § 14 UStG?

**Die Umsetzung:**
Über eine Webhook-Schnittstelle leitet Ihr Postfach eingehende PDF-Anhänge an eine OCR-fähige KI-Pipeline (beispielsweise via Make und OpenAI-API) weiter. Das Modell extrahiert strukturierte JSON-Daten: Rechnungsnummer, IBAN, Leistungszeitraum und Einzelpositionen. Stimmen die Werte mit den hinterlegten Bestelldaten überein, wird die Buchung im ERP-System vorbereitet; bei Diskrepanzen erhält der Sachbearbeiter einen Hinweis mit konkreter Fehlerbeschreibung. 

*Ergebnis:* Bis zu 70 % weniger manuelle Erfassungszeit im Posteingang ab Tag 3.

#### 2. KI-gestützte Beantwortung von Standard-Kundenanfragen (Tier 1 Support)
Der Kundendienst verbringt oft Stunden damit, identische Fragen zu Lieferzeiten, Produktspezifikationen oder Reklamationsabläufen zu beantworten. 

**Die Umsetzung:**
Bauen Sie keinen unkontrollierten Chatbot auf Ihre Website. Nutzen Sie stattdessen ein geschlossenes System („Retrieval-Augmented Generation“ / RAG), das ausschließlich auf Ihren freigegebenen Handbüchern und FAQs operiert. Geht eine E-Mail ein, generiert das System einen präzisen Antwortentwurf im CRM. Der Servicemitarbeiter prüft den Text, passt Nuancen an und versendet ihn mit einem Klick.

*Ergebnis:* Die Reaktionszeit sinkt von 24 Stunden auf unter 30 Minuten, während die volle menschliche Kontrolle erhalten bleibt.

#### 3. Meeting-Synthese und automatische Aufgabenverteilung
Geschäftsführungs- und Abteilungsleiter-Meetings produzieren selten verbindliche Ergebnisse, wenn die Protokollierung nachlässig erfolgt.

**Die Umsetzung:**
Führen Sie ein striktes Protokollierungs-Setup ein. Lokale oder DSGVO-konforme Transkriptionstools erfassen das gesprochene Wort. Ein vordefinierter System-Prompt filtert irrelevantes Geplänkel heraus und generiert drei Ausgaben:
1. Das 5-Punkte-Management-Summary (Was wurde entschieden?).
2. Eine Action-Item-Tabelle (Wer macht was bis wann?).
3. Den direkten Export als Tickets in Ihr Projektmanagement-Tool (z. B. Asana oder Jira).

*Ergebnis:* Mindestens zwei Stunden wöchentliche Nachbereitungszeit pro Führungskraft gespart – bei 100 % klarer Zuweisung von Verantwortlichkeiten.

#### Der 7-Tage-Aktionsplan
* **Tag 1–2:** Wählen Sie **einen** der drei Prozesse aus. Definieren Sie die Eingabe (Input) und das gewünschte Zielformat (Output).
* **Tag 3–4:** Bauen Sie den Prototyp im Sandbox-Betrieb auf. Testen Sie mit 20 echten, anonymisierten Datensätzen aus dem Vormonat.
* **Tag 5:** Schulung der zwei betroffenen Kernmitarbeiter (Dauer: maximal 45 Minuten).
* **Tag 6–7:** Live-Gang unter enger Begleitung. Messen Sie die Zeitersparnis direkt in Stunden.

Erfolg im Mittelstand bedeutet nicht Perfektion im ersten Schritt, sondern Geschwindigkeit bei verlässlicher Qualität. Starten Sie mit Prozess 1 am kommenden Montag.

*(Wortanzahl Kapitel: ca. 460 Wörter)*

---

## 3. Preis- und Vertriebsstrategie

### Empfohlener Verkaufspreis
* **Regulärer Preis:** **69,00 € zzgl. USt.** (Nettopreis-Positionierung für B2B)
* **Launch-Preis (ersten 14 Tage):** **49,00 € zzgl. USt.**
* **Begründung:** Der Preis liegt bewusst über typischen B2C-Ratgebern (9–29 €), signalisiert ROI-fokussierten Fachinhalt und liegt dennoch unter der Freigabegrenze der meisten Firmenkreditkarten bzw. Budgets für Fachliteratur.

### Empfohlene Plattform
* **Primärempfehlung: Digistore24 oder Copecart**
  * *Vorteile:* Vollautomatisierte B2B-Rechnungsstellung (inkl. USt-IdNr.-Prüfung für DACH/Reverse Charge), integrierter Reseller-Vertrag (minimiert rechtliches Haftungsrisiko bei Steuern) und native 1-Klick-Upsell-Trichter für Folgeprodukte.
* **Alternative (bei vorhandener Infrastruktur):** Eigener WooCommerce-/Shopify-Shop mit Stripe, wenn bereits eine Domain mit hoher B2B-Autorität existiert.

---

## 4. Upsell-Produkt: Kurs-Gliederung

### Produkttitel
**Die KI-Implementierungs-Masterclass für den Mittelstand**  
*In 6 Wochen vom E-Book zur operativen Automatisierungs-Pipeline*  
**Preispunkt:** 890,00 € bis 1.490,00 € zzgl. USt.

### Modul-Struktur (5 Module)

* **Modul 1: Infrastruktur, DSGVO & Governance-Setup**
  * Konfiguration sicherer API-Zugänge (Data-Opt-Out, EU-Hosting).
  * Muster-Betriebsvereinbarungen, Datenschutzfolgenabschätzung und Richtlinien für Mitarbeiter.
  * Bereitstellung von Rollen- und Rechtemodellen.

* **Modul 2: No-Code-Workflows mit Make und n8n bauen**
  * Schritt-für-Schritt-Bau robuster Integrations-Pipelines ohne Programmierkenntnisse.
  * Fehlerbehandlung, Logging und Fallback-Systeme bei API-Ausfällen.
  * Praxis-Templates zum Direktimport.

* **Modul 3: Dokumentenverarbeitung & Extraktion im operativen Betrieb**
  * Verträge, Angebote, Lieferscheine: Intelligente Texterkennung statt händischem Abtippen.
  * Validierungslogiken zur Vermeidung von Halluzinationen bei Finanzkennzahlen.
  * Anbindung an Standard-Mittelstands-Software (DATEV, Lexware, Personio).

* **Modul 4: Interne Wissensdatenbanken (RAG) aufbauen**
  * Strukturierung von Unternehmensdaten (Handbücher, SharePoint, Confluence).
  * Aufbau einer internen Suchmaschine für Mitarbeiter zur Halbierung der Einarbeitungszeit neuer Fachkräfte.
  * Vermeidung von Informationsabfluss und Absicherung vertraulicher Daten.

* **Modul 5: Skalierung, KPI-Tracking & Team-Enablement**
  * Messung des ROI: Eingesparte Stunden vs. Tool- und API-Kosten.
  * Aufbau interner „KI-Champions“ pro Abteilung.
  * Kontinuierlicher Review-Prozess zur laufenden Anpassung an neue LLM-Modelle.

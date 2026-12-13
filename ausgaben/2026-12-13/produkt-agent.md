# Arbeitsprobe: produkt-agent

# Produkt-Dossier: Digitales B2B-Infoprodukt
**Agentur:** Jarvis GmbH  
**Produkt-Agent:** Jarvis AI  
**Zielgruppe:** Inhaber, Geschäftsführer und Operations-Leiter im deutschen Mittelstand (50–500 Mitarbeiter)

---

## 1. E-Book: Titel & Inhaltsverzeichnis

### Produkttitel
**Pragmatische KI im Mittelstand: Der Umsetzungsleitfaden**  
*Untertitel: Wie Sie Routineprozesse in 90 Tagen automatisieren – rechtssicher, kosteneffizient und ohne eigene Data-Science-Abteilung.*

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Bestandsaufnahme ohne Hype**  
  *Warum 80 % der KI-Initiativen scheitern und wie mittelständische Entscheider echte Hebel von Spielereien trennen.*
* **Kapitel 2: Die Prozess-Inventur (Audit)**  
  *Strukturierte Identifikation von Engpässen in Verwaltung, Vertrieb und Kundenservice.*
* **Kapitel 3: DSGVO, Datensicherheit und EU AI Act**  
  *Rechtssicherer Einsatz von LLMs und Automations-Tools im DACH-Raum ohne Haftungsrisiken.*
* **Kapitel 4: Quick Wins in Administration & Kundenservice**  
  *Drei sofort umsetzbare Automationsstrecken mit messbarem ROI in unter 30 Tagen.*
* **Kapitel 5: Der moderne B2B-Tool-Stack**  
  *Auswahl und Verzahnung von Standard-Tools (Make/n8n, lokale vs. Cloud-Modelle, Middleware).*
* **Kapitel 6: Change Management: Belegschaft mitnehmen statt verunsichern**  
  *Führung, Abbau von Abstiegsängsten und Etablierung pragmatischer KI-Richtlinien im Betrieb.*
* **Kapitel 7: Das 90-Tage-Pilotprojekt**  
  *Der Schritt-für-Schritt-Sprint: Vom Scope über den Testlauf bis zum Produktivbetrieb.*
* **Kapitel 8: Skalierung & Vendor-Lock-in vermeiden**  
  *Wie Sie Ihre Prozesslandschaft modular halten und unabhängig von einzelnen Plattformen bleiben.*

---

## 2. Muster-Kapitel (Auszug aus Kapitel 4)

### Kapitel 4: Quick Wins in Administration & Kundenservice

Mittelständische Unternehmen müssen das Rad nicht neu erfinden, um spürbare Entlastung zu schaffen. Wer versucht, von Tag eins an die gesamte ERP-Architektur mit generativer KI zu transformieren, verbrennt Budget und überfordert die Mannschaft. Der Schlüssel zum Erfolg liegt in fokussierten, abgegrenzten Workflows, die zwei Kriterien erfüllen: hohes manuelles Volumen und geringe logische Varianz.

Im Folgenden betrachten wir drei Hebel, die sich in Dutzenden mittelständischen Projekten als ideale Einstiegspunkte bewährt haben.

#### 1. Die automatisierte Eingangspost- und Dokumentenklassifizierung
In vielen mittelständischen Betrieben bindet die manuelle Vorsortierung von Anfragen, Ausschreibungsunterlagen und Eingangsrechnungen täglich wertvolle Stunden qualifizierter Sachbearbeiter. 

**Die Umsetzung:** E-Mails an Sammelpostfächer (z. B. `info@` oder `bestellungen@`) werden über eine Middleware-Schnittstelle (wie das selbst gehostete Open-Source-Tool n8n) abgefangen. Ein spezialisiertes Sprachmodell extrahiert die Kernmetadaten: Absender, Dringlichkeit, Vorgangsart und – bei Rechnungen – Betrag sowie Zahlungsziel. Auf Basis dieser Extraktion wird der Vorgang nicht nur mit dem passenden Tag versehen, sondern direkt im CRM oder ERP dem zuständigen Sachbearbeiter zugewiesen. 

*Ergebnis:* Die Durchlaufzeit von Kundenanfragen sinkt im Schnitt um 65 Prozent; Übertragungsfehler durch manuelles Copy-Paste entfallen vollständig.

#### 2. Der interne Wissens-Bot (Retrieval-Augmented Generation / RAG)
Technischer Vertrieb und Servicetechniker verbringen bis zu 20 Prozent ihrer Arbeitszeit mit dem Suchen nach Dokumenten: Maschinenspezifikationen, veraltete PDF-Handbücher oder interne Freigabeprozesse.

**Die Umsetzung:** Statt ein Modell mit sensiblen Daten neu zu trainieren, wird eine isolierte Vektordatenbank mit internen Richtlinien, PDF-Anleitungen und FAQs gespeist. Mitarbeiter stellen Fragen in natürlicher Sprache („Welches Drehmoment gilt für Bauteil X bei Modellreihe 2021?“) und erhalten sekundenschnell eine präzise Antwort inklusive direkter Quellenangabe zur Original-PDF-Seite.

*Sicherheitsaspekt:* Durch rollenbasierte Zugriffskontrollen (RBAC) sieht der Anfragende ausschließlich Informationen, für die er laut Active-Directory-Berechtigung freigeschaltet ist.

#### 3. Standardisierte Angebotserstellung im B2B-Vertrieb
Reine Standardangebote binden Vertriebsressourcen, die für die persönliche Betreuung strategischer Großkunden fehlen.

**Die Umsetzung:** Aus strukturierten Notizen des Außendienstes oder aus Formulardaten generiert das System standardisierte Erstentwürfe für Angebote inklusive Leistungsbeschreibung. Der Vertriebsmitarbeiter fungiert als Kontrollinstanz (*Human-in-the-Loop*), prüft den Entwurf in wenigen Minuten und gibt ihn frei.

#### Die goldene Regel für Quick Wins:
> **Führen Sie keine vollautomatische Dunkelverarbeitung ein, bevor ein Prozess nicht mindestens 60 Tage stabil mit menschlicher Endkontrolle gelaufen ist.** 

Der Hebel der ersten Phase ist nicht die Einsparung von Personal, sondern die radikale Steigerung von Durchlaufgeschwindigkeit und Mitarbeiterkapazität für wertschöpfende Aufgaben.

*(Wortanzahl Kapitel 4: ca. 490 Wörter)*

---

## 3. Pricing- und Distributionsstrategie

### Ziel-Positionierung & Preis
* **Produkt-Format:** E-Book (PDF + ePub) inklusive 3 Notfall-Checklisten (DSGVO-Prüfung, Tool-Auswahl-Matrix, ROI-Rechner als Excel/Google Sheet).
* **Verkaufspreis:** **69,00 € zzgl. MwSt.** (B2B-Standard-Kaufschwelle; kann von Teamleitern/Geschäftsführern ohne Gremiumsbeschluss über die Firmenkreditkarte abgerechnet werden).

### Plattform-Wahl
* **Empfehlung:** **Digistore24** oder **CopeCart** (als Reseller)
  * *Begründung:* Im deutschen Mittelstand ist eine ordnungsgemäße B2B-Rechnung mit ausgewiesener Umsatzsteuer und Reverse-Charge-Unterstützung (für AT/CH) zwingend erforderlich. US-orientierte Plattformen wie Gumroad erzeugen bei traditionellen deutschen Buchhaltungsabteilungen regelmäßig Rückfragen bezüglich Rechnungsformat und Steuerkonformität.
* **Alternative (bei vorhandener Infrastruktur):** **Eigener Webshop via WordPress/WooCommerce** + *German Market* / *Germanized* in Kombination mit **Stripe** für maximale Margenkontrolle (Auszahlung ohne Reseller-Abschlag).

---

## 4. Upsell-Produkt: Kurs-Gliederung

### Produkttitel
**Die Mittelstand-KI-Masterclass: Vom Piloten zum operativen Betrieb**  
*Format: 5-Wochen-Praxis-Videokurs mit Live-Q&A-Sessions und vorkonfigurierten Workflows (n8n/Make).*  
*Upsell-Preis: **690,00 € zzgl. MwSt.***

```
E-Book (69 €) ──[Checkout-Upsell / E-Mail-Funnel]──> Masterclass (690 €)
```

### Modul-Übersicht

* **Modul 1: Strategische Roadmap & Business-Case-Kalkulation**
  * Wirtschaftlichkeitsberechnung von Prozessautomatisierungen (Build vs. Buy).
  * Erstellung des internen Projekt-Scopes zur Vorlage bei Beirat/Geschäftsführung.

* **Modul 2: Compliance, IT-Security & Infrastruktur-Setup**
  * DSGVO-konforme Architektur: OpenAI Enterprise vs. Microsoft Azure OpenAI vs. lokale Open-Source-Modelle (Ollama/vLLM).
  * Auftragsverarbeitungsverträge (AVV) und Datenschutz-Folgenabschätzung (DSFA) in der Praxis.

* **Modul 3: Hands-on Automation: Workflows ohne Code bauen**
  * Schritt-für-Schritt-Aufbau von Prozesspipelines mit n8n/Make.
  * Anbindung von ERP/CRM per REST-API und Webhooks.
  * Inklusive Download von 5 fertigen Workflow-Blueprints.

* **Modul 4: Prompting & RAG-Systeme für Unternehmen**
  * Fortgeschrittenes Prompt-Engineering für konsistente, deterministische JSON-Ausgaben.
  * Aufbau einer isolierten Unternehmens-Wissensdatenbank (Vector DBs wie Qdrant oder Pinecone).

* **Modul 5: Change Management, Rollout & Qualitätskontrolle**
  * Formulierung verbindlicher Betriebsvereinbarungen für den KI-Einsatz.
  * Mitarbeiter-Schulungskonzepte zur Vermeidung von Schatten-IT.
  * Kontinuierliches Monitoring: Error-Handling, Fallback-Strategien und Qualitätsmetriken.

# Arbeitsprobe: produkt-agent

# Jarvis GmbH – Produktkonzeption & Arbeitsprobe

**Projekt:** Digitales B2B-Infoprodukt  
**Lead:** Produkt-Agent, Jarvis GmbH  
**Zielgruppe:** Inhaber, Geschäftsführer (GF) sowie Operations-/IT-Leiter im deutschen Mittelstand (KMU: 20–250 Mitarbeiter)  

---

## 1. E-Book: Titel & Inhaltsverzeichnis

**Titel:**  
*Pragmatische KI im Mittelstand: Der 90-Tage-Fahrplan zur Prozessautomatisierung ohne Enterprise-Budget*  

**Untertitel:**  
*Wie mittelständische Unternehmen interne Workflows verschlanken, Fachkräftelücken abfedern und DSGVO-konform generative KI implementieren.*

### Inhaltsverzeichnis

* **Vorwort:** Warum der Mittelstand jetzt handeln muss – ohne in Aktionismus zu verfallen
* **Kapitel 1: Realitätscheck – Was KI im KMU leisten kann (und was Hype ist)**  
  *Abgrenzung LLMs, Workflow-Automatisierung und Robotic Process Automation (RPA).*
* **Kapitel 2: Datenschutz & Compliance nach EU-Recht**  
  *DSGVO-konforme Setups, Auftragsverarbeitungsverträge (AVV) mit US-Anbietern und der EU AI Act in der Praxis.*
* **Kapitel 3: Die Use-Case-Matrix: Renditestarke Prozesse identifizieren**  
  *Vom Posteingang bis zur Angebotskalkulation: Wo sich Automatisierung ab Tag 1 amortisiert.*
* **Kapitel 4: Der Tech-Stack für den Mittelstand**  
  *Auswahl bezahlbarer Tools: Make/Zapier, OpenAI/Claude API, lokale Open-Source-Modelle via Azure/Hetzner.*
* **Kapitel 5: Die Pilotphase (Tage 1–30): Ein schmerzhafter Prozess, ein schneller Sieg**  
  *Schritt-für-Schritt-Umsetzung des ersten internen Piloten ohne externe Beratungsagentur.*
* **Kapitel 6: Mitarbeiter mitnehmen statt blockieren**  
  *Change-Management: Ängste vor Jobverlust abbauen, KI-Champions im Team aufbauen, Richtlinien etablieren.*
* **Kapitel 7: Skalierung & Integration in bestehende ERP/CRM-Systeme (Tage 31–90)**  
  *Schnittstellen-Architektur, Fallback-Mechanismen und Qualitätskontrolle (Human-in-the-Loop).*
* **Kapitel 8: Messung, KPIs und Governance**  
  *ROI-Formel, Monitoring der Fehlerquoten und quartalsweise Neubewertung von Tools.*
* **Bonus-Anhang:** Checklisten, Prompts für Fachabteilungen & Vorlage: „Interne KI-Betriebsvereinbarung“

---

## 2. Ausgeschriebenes Muster-Kapitel

### Kapitel 3: Die Use-Case-Matrix: Renditestarke Prozesse identifizieren

Die größte Fehlerquelle mittelständischer KI-Initiativen ist nicht die Technologie, sondern die falsche Projektauswahl. Häufig starten Unternehmen mit Prestigeprojekten – etwa einem kundenorientierten Chatbot auf der Website. Das Resultat: Hohe Haftungsrisiken, Reputationsgefahr bei Halluzinationen und unklarer wirtschaftlicher Nutzen. 

Für den Mittelstand gilt ein anderer Grundsatz: **Beginnen Sie immer intern, standardisiert und textlastig.**

#### Die 4-Quadranten-Bewertungsmatrix

Um belastbare Pilotprojekte zu isolieren, bewerten Sie bestehende Arbeitsschritte anhand zweier Achsen:
1. **Frequenz & Zeitaufwand** (Wie viele Stunden pro Woche bindet dieser Vorgang?)
2. **Fehlertoleranz & Standardisierungsgrad** (Folgt der Prozess festen Regeln und verzeiht Zwischenentwürfe?)

Prozesse, die sich im Quadranten *„Hoher Zeitaufwand + Hohe Standardisierung / Interne Nutzung“* befinden, sind Ihre „Quick Wins“.

```
                 HOHE FEHLERTOLERANZ (Intern)
                           │
       2. Sekundär-Fokus   │   1. QUICK WINS (Start hier)
       (z.B. Meeting-Notes,│   (z.B. Eingangsrechnungs-Abgleich,
        Social Posts)      │    Angebotsentwürfe aus Ausschreibungen)
───────────────────────────┼───────────────────────────
                           │
       4. Eliminieren      │   3. Spätere Phase / Riskant
       (Niedriger Hebel)   │   (z.B. Autonome Kundenberatung,
                           │    finale Freigaben ohne Mensch)
                           │
                 GERINGE FEHLERTOLERANZ (Kunde/Recht)
```

#### Drei praxiserprobte Standard-Use-Cases

##### 1. Semistrukturierte Belegverarbeitung im Einkauf
* **Ist-Zustand:** Lieferantenscheine und Rechnungen treffen per Mail (PDF) ein. Eine Fachkraft liest manuell Positionen ab und tippt diese in das Warenwirtschaftssystem.
* **KI-Einsatz:** Ein regelbasierter Workflow extrahiert via OCR und LLM-Parsing Artikelnummer, Stückzahl und Einzelpreise und vergleicht diese mit der Bestellung im ERP.
* **Human-in-the-Loop:** Die Fachkraft prüft lediglich farblich markierte Diskrepanzen.
* **Typischer ROI:** 65 % Zeitersparnis ab Woche 3.

##### 2. Vorqualifizierung von Leistungsverzeichnissen (Vertrieb/Kalkulation)
* **Ist-Zustand:** Ausschreibungsunterlagen mit 100+ Seiten werden manuell nach Ausschlusskriterien durchsucht (z. B. Haftungsobergrenzen, Lieferfristen, geforderte Zertifikate).
* **KI-Einsatz:** Ein lokales oder datenschutzkonformes Dokumenten-Modell extrahiert definierte Parameter und erstellt eine Ampel-Zusammenfassung für den Kalkulator.
* **Typischer ROI:** Beschleunigung der Go/No-Go-Entscheidung von 2 Tagen auf 30 Minuten.

##### 3. Strukturierter First-Level-IT- & HR-Support
* **Ist-Zustand:** Personalabteilung und IT beantworten wöchentlich dieselben 20 Routinefragen (z. B. Reisekostenabrechnung, VPN-Zugang).
* **KI-Einsatz:** Ein interner RAG-Assistent (*Retrieval-Augmented Generation*), trainiert auf Betriebsvereinbarungen und Handbüchern, beantwortet Mitarbeiterfragen inklusive Quellenangabe.
* **Typischer ROI:** Entlastung des Verwaltungspersonals um 4–6 Stunden pro Woche.

#### Die Amortisationsformel für Ihren Business Case

Bevor Sie eine einzige Codezeile schreiben oder ein Tool abonnieren, berechnen Sie den ROI konservativ:

$$\text{Monatliche Ersparnis (€)} = (\text{Eingesparte Stunden pro Woche} \times 4{,}2) \times \text{Vollkostensatz Fachkraft (€/h)} - \text{Tool-/Wartungskosten (€)}$$

Liegt dieser Wert unter 800 Euro netto pro Monat, wählen Sie einen anderen Prozess. Ihr erster Anwendungsfall muss spürbare Ressourcen für das Kerngeschäft freisetzen, um intern Akzeptanz zu schaffen.

---

## 3. Verkaufspreis-Vorschlag & Plattform

### Preisstrategie

| Format | Preis (netto) | Begründung |
| :--- | :--- | :--- |
| **Standard (E-Book)** | **79,00 €** | Schwellenpreis für unternehmerische Spesen; kann per Firmenkreditkarte ohne Freigabeprozess gekauft werden. |
| **Business-Bundle** (+ Checklisten, Prompt-Bibliothek, Muster-Betriebsvereinbarung als .docx) | **149,00 €** | Hoher wahrgenommener Mehrwert durch sofort einsetzbare Vorlagen; spart Rechtsberatungskosten. |

### Plattform-Empfehlung

* **Empfehlung:** **Eigener Checkout via Lemon Squeezy oder Shopify + Stripe (inkl. MoR-Setup)**
  * *Begründung:* Im deutschen Mittelstand ist eine saubere B2B-Rechnung mit korrekter Ausweisung der USt-ID und Reverse-Charge (bei EU-Transaktionen) kaufentscheidend. Gumroad eignet sich eher für B2C/Kreative und wirkt im konservativen Mittelstand oft zu informell. 
  * *Alternative:* Eigener WooCommerce-Shop mit deutschem Rechnungs-Plugin (z. B. Germanized) für maximale Markenkontrolle durch die Jarvis GmbH.

---

## 4. Upsell-Produkt: Kurs-Gliederung (5 Module)

**Titel:**  
*KI-Operations Bootcamp: Der Umsetzungs-Sprint für Führungskräfte*  
**Format:** Asynchroner Video-Kurs mit wöchentlichem Q&A-Call, Miro-Templates und Code-freien Workflow-Bauplänen.  
**Zielpreis:** 990,00 € – 1.490,00 € netto pro Unternehmenslizenz (bis zu 3 Teilnehmer).

### Modulübersicht

* **Modul 1: Architektur & Enterprise-Datenschutz**
  * DSGVO, Auftragsdatenverarbeitung und Datenspeicherung in der EU.
  * API-basierte Nutzung vs. Web-Interfaces (Warum ChatGPT Plus für sensible Daten ungeeignet ist).
  * Berechtigungskonzepte und Datensicherheit.

* **Modul 2: No-Code-Automatisierung mit Make & n8n**
  * Grundlagen der Schnittstellen-Verbindung (Webhooks, JSON für Nicht-Programmierer).
  * Aufbau einer stabilen Dokumenten-Pipeline: E-Mail-Eingang $\rightarrow$ KI-Klassifizierung $\rightarrow$ Datenbank.
  * Fehlerbehandlung, Monitoring und Notfall-Abschaltung.

* **Modul 3: Dokumentenanalyse & RAG-Systeme implementieren**
  * Eigene Unternehmensdaten nutzbar machen (PDFs, ERP-Exporte, Intranet).
  * Vector Databases verständlich erklärt (Pinecone / Qdrant im KMU-Maßstab).
  * Qualitätssicherung: Halluzinationen eliminieren und Quellenprüfung erzwingen.

* **Modul 4: Change-Management, Betriebsrat & Prompting-Standards**
  * Leitfaden zur Betriebsratsvereinbarung bei KI-Systemen.
  * Rollenbasierte Prompt-Bibliotheken für Einkauf, Vertrieb und HR.
  * Schulungsmethoden: Wie man Mitarbeiter von Skeptikern zu Power-Usern macht.

* **Modul 5: Skalierung, KPI-Tracking & Ausblick**
  * Laufende Kostenkontrolle (Token-Monitoring, API-Budgets).
  * Auswertung der Zeitersparnis und Reporting an die Geschäftsleitung.
  * Strategischer 12-Monats-Entwicklungsplan für automatisierte KMU-Geschäftsprozesse.

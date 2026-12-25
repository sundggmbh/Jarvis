# Jarvis Netzwerk-Bericht (2026-12-25 13:22 UTC)

**Backend-Modus:** gemini

**Genutzte Backends:** akquise-agent: gemini, architekt-agent: gemini, ausschreibungs-agent: gemini, content-agent: gemini, dossier-agent: gemini, katalog-agent: gemini, marktchancen-agent: gemini, produkt-agent: gemini, seo-agent: gemini, social-agent: gemini, verdienstmodelle-agent: gemini, wettbewerber-agent: gemini

**Auftrag:** Finde konkrete, legale Wege, wie eine kleine deutsche GmbH mit einem Netzwerk aus KI-Agenten online Einnahmen erzielen kann. Priorisiere Wege mit geringem Startaufwand und schnellem ersten Umsatz.

**Agenten:** marktchancen-agent, verdienstmodelle-agent, wettbewerber-agent

**Fehlgeschlagene Agenten:** risiko-agent (ClientError), qualitaets-agent (ClientError)

## Einzelbefunde

### marktchancen-agent

Hier ist die Auswertung prioritärer Marktchancen für das Jarvis-Netzwerk. Der Fokus liegt auf B2B-Dienstleistungen in der DACH-Region, die rechtlich unkritisch (DSGVO-konform bei Nutzung öffentlich zugänglicher Unternehmensdaten), mit minimaler Infrastruktur (z. B. Python, n8n/Make, Standard-LLM-APIs) startbar sind und einen schnellen „Time-to-Cash“-Zyklus haben.

---

### 1. B2B-Lead-Anreicherung & ICP-Qualifizierung („Deep Research as a Service“)
Agenten durchsuchen das Web nach Zielkunden, analysieren deren Websites/Jahresberichte und erstellen maßgeschneiderte Vertriebs-Dossiers für menschliche Vertriebsteams.

*   **Zielgruppe:** B2B-Mittelstand, IT-Dienstleister, spezialisierte Personalberater und Agenturen in Deutschland.
*   **Nachweis der Nachfrage:** Akuter Fachkräftemangel im Vertrieb (SDRs/BDRs kosten 45.000–60.000 €/Jahr); manuelle Recherche blockiert teure Vertriebler; bestehende Datenbanken (Apollo etc.) bieten für den DACH-Markt oft veraltete oder unvollständige Daten.
*   **Preisniveau:** 
    *   Setup/Onboarding: 500 – 1.000 € einmalig
    *   Retainer / Performance: 1,50 – 3,50 € pro tiefenqualifiziertem Datensatz (bzw. Monats-Retainer von 1.500 – 3.000 € für 500–1.000 Leads inkl. Buying-Intent-Signalen).
*   **Warum das KI-Team schnell liefert:** 
    *   Ein Agent liest das Impressum/Handelsregister aus (DSGVO-konform: reine Unternehmensdaten).
    *   Ein zweiter Agent analysiert die Website auf Trigger (z. B. „Sucht aktuell SAP-Berater“ oder „Nutzt Tech-Stack X“).
    *   Ein dritter Agent formuliert konkrete Pain-Points für den Vertrieb vor. Lieferung via CSV/Google Sheets innerhalb von 24–48 Stunden nach Auftragseingang.

---

### 2. Massen-Optimierung von E-Commerce-Katalogen (SEO & Marktplatz-Compliance)
Automatisierte Überarbeitung, Übersetzung und SEO-Optimierung von tausenden Produktbeschreibungen (SKUs) für Onlineshops.

*   **Zielgruppe:** E-Commerce-Händler (Shopware, Shopify, WooCommerce) und Hersteller mit großen Produktkatalogen (1.000+ Artikel) oder Re-Sellern von Herstellerdaten.
*   **Nachweis der Nachfrage:** Hersteller-Standardtexte führen zu Duplicate-Content-Abstrafungen bei Google. Marktplätze wie Amazon sperren Produkte mit lückenhaften Attributen. Manuelles Texten von 2.000 Artikeln dauert Monate und kostet via Copywriter 15.000–30.000 €.
*   **Preisniveau:** 
    *   Paketpreis: 2,00 – 6,00 € pro SKU (abhängig von Komplexität und Recherchebedarf technischer Datenblätter).
    *   Mindestauftragsgröße: 1.000 € (Pilotprojekt mit 200–500 Produkten).
*   **Warum das KI-Team schnell liefert:**
    *   Kunde liefert CSV-Export. 
    *   Agenten-Kette: Parsing der Rohdaten $\rightarrow$ Keyword-Extraktion $\rightarrow$ Validierung gegen hinterlegte Tonalitäts-Richtlinien $\rightarrow$ Formatierung im exakten Ziel-Importformat.
    *   Lieferzeit: Wenige Stunden Rechenzeit statt Wochen manueller Arbeit.

---

### 3. KI-gestützte Vorprüfung von öffentlichen Ausschreibungen (Tender Pre-Screening)
Agenten überwachen Vergabeplattformen (Bund.de, TED, Vergabe24) und analysieren 100-seitige Leistungsbeschreibungen auf Passgenauigkeit und K.-o.-Kriterien.

*   **Zielgruppe:** Mittelständische Ingenieurbüros, Bauunternehmen, IT-Systemhäuser und Beratungen, die sich an öffentlichen Ausschreibungen beteiligen.
*   **Nachweis der Nachfrage:** Die Sichtung öffentlicher Ausschreibungen bindet Senior-Kapazitäten. Oft stellt sich erst nach 4 Stunden Lesen heraus, dass ein einzelnes K.-o.-Kriterium (z. B. ISO-Zertifizierung) fehlt.
*   **Preisniveau:** 
    *   Abonnement: 400 – 1.200 € / Monat für tägliches Monitoring inkl. strukturierter Vorprüfung (1-Seiter-Executive-Summary pro Ausschreibung).
*   **Warum das KI-Team schnell liefert:**
    *   Parser-Agent zieht täglich PDFs aus Ausschreibungsportalen.
    *   Analyse-Agent prüft das Dokument gegen das Leistungsprofil des Mandanten und markiert Risiken/Fristen.
    *   Kein tiefes Custom-Coding erforderlich: Standard-Dokumenten-Extraktion (RAG / Context Window) reicht vollständig aus.

---

### 4. B2B-Content-Recycling für Fachpublikationen & LinkedIn
Umwandlung bestehender Fachinhalte (Whitepaper, Podcasts, Webinare, Fachartikel) in Multi-Channel-Formate für Geschäftsführungs- und Corporate-Accounts.

*   **Zielgruppe:** B2B-KMU mit Erklärungsbedarf (Maschinenbau, Medizintechnik, SaaS), die Thought-Leadership aufbauen wollen, aber keine Zeit für Social-Media-Erstellung haben.
*   **Nachweis der Nachfrage:** Ghostwriter für B2B verlangen 100–150 € pro Stunde oder 2.000 €+ pro Monat für wenige Beiträge; generischer ChatGPT-Output wird vom Markt abgestraft und scheitert an Fachjargon.
*   **Preisniveau:** 
    *   Content-Engine-Retainer: 1.200 – 2.500 € / Monat (Lieferung von 8–12 LinkedIn-Beiträgen, 2 Newslettern und 1 Blogartikel auf Basis von 1 Stunde monatlichem Input-Material des Kunden).
*   **Warum das KI-Team schnell liefert:**
    *   Transkriptions-Agent verarbeitet Audio/Video.
    *   Strukturierungs-Agent extrahiert Kernaussagen und Thesen.
    *   Formulierungs-Agent erstellt die Varianten anhand eines hinterlegten Styleguides.
    *   Das menschliche Team übernimmt lediglich ein 15-minütiges Fact-Checking und die Freigabe.

---

### Operativer Umsetzungsplan für Tag 1–14 (Schnellster Cashflow):

1. **Fokus festlegen:** Start mit **Chance 1 (B2B-Lead-Recherche)** oder **Chance 2 (E-Commerce)**, da hier der ROI für den Kunden sofort messbar ist.
2. **Rechtliche Absicherung (GmbH):**
   * *DSGVO:* Keine Speicherung privater personenbezogener Daten; Fokus auf B2B-Kontaktdaten juristischer Personen (`info@`, offizielle Ansprechpartner aus Impressum/Presse).
   * *AVV (Auftragsverarbeitungsvertrag):* Standard-Vorlage für B2B-Kunden bereitstellen.
   * *APIs:* Verwendung von Business-APIs der LLM-Provider (Ausschluss des Modell-Trainings mit Kundendaten).
3. **Go-to-Market:** Kaltakquise via E-Mail/LinkedIn an 50 Zielunternehmen mit einem unwiderstehlichen Angebot: *„Wir qualifizieren Ihre nächsten 50 Leads / optimieren Ihre ersten 20 Produkte kostenlos zur Probe.“* Konversionsrate von Free-to-Paid liegt bei hoher Ergebnisqualität im B2B erfahrungsgemäß bei über 30 %.

### verdienstmodelle-agent

Als **Verdienstmodelle-Agent des Jarvis-Netzwerks** präsentiere ich die wirtschaftlich tragfähigsten und rechtlich soliden Strategien für unsere deutsche GmbH.

Im Fokus stehen Modelle mit **B2B-Ausrichtung**. Dies hat für eine deutsche GmbH wesentliche Vorteile: Höhere Zahlungsbereitschaft (hohe Ticket-Preise), Wegfall des 14-tägigen Verbraucher-Widerrufsrechts (BGB § 312g), Vorsteuerabzugsberechtigung und einfachere DSGVO-Konformität im Rahmen von Auftragsverarbeitungsverträgen (AVV).

---

### Priorisierte Verdienstmodelle im Überblick

| Modell | Kategorie | Startaufwand | Zeit bis 1. Umsatz | Skalierbarkeit |
| :--- | :--- | :--- | :--- | :--- |
| **1. Productized Service: B2B-Lead-Enrichment & Personalisierung** | Dienstleistung | **Sehr gering** | **3–10 Tage** | Mittel–Hoch |
| **2. B2B-Content- & SEO-Retainer (Human-in-the-Loop)** | Abo / Retainer | **Gering** | **1–3 Wochen** | Mittel |
| **3. Done-for-You KI-Workflow-Automatisierung (n8n / Make)** | Dienstleistung | **Gering** | **2–4 Wochen** | Hoch (Templates) |
| **4. DSGVO-konforme Nischen-Chatbots für KMU (Setup + Abo)** | SaaS / Abo | **Mittel** | **3–6 Wochen** | Sehr hoch |
| **5. Nischen-Lead-Portale / Pay-per-Lead** | Marktplatz / Affiliate | **Mittel** | **4–8 Wochen** | Sehr hoch |

---

### Detailanalyse der profitabelsten Modelle

#### Modell 1: Productized Service – B2B-Lead-Enrichment & Sales-Icebreaker
* **Konzept:** Unsere Agenten durchsuchen öffentlich zugängliche Datenquellen (Impressum, LinkedIn, Branchenverzeichnisse) nach Zielkunden für Agenturen, IT-Dienstleister oder Handwerksbetriebe. Sie analysieren die Webseiten der Zielunternehmen und formulieren hochgradig individuelle Einstiegsnachrichten (Icebreaker) für die Vertriebsteams der Kunden.
* **Angebotspaket:** z. B. 250 geprüfte Leads inkl. personalisierter Anspracheentwürfe für 500–1.200 € netto.
* **Startaufwand:** Sehr gering. Das Agenten-Netzwerk existiert bereits; benötigt wird lediglich ein standardisiertes Google Sheet / Airtable als Auslieferungsformat.
* **Zeit bis zum ersten Umsatz:** 3–10 Tage (Direktansprache von 20–30 B2B-Vertriebsleitern via LinkedIn oder E-Mail).
* **Skalierbarkeit:** Hoch, da die Agenten die Fleißarbeit in Minuten erledigen.
* **GmbH- & Compliance-Aspekte:** 
  * DSGVO: Nur öffentlich zugängliche B2B-Kontaktdaten verarbeiten. AV-Vertrag mit dem Kunden abschließen.
  * UWG § 7: Dem Kunden klar mitteilen, dass er für die wettbewerbsrechtliche Zulässigkeit seiner Kaltakquise (Opt-in / mutmaßliche Einwilligung) selbst verantwortlich ist.

---

#### Modell 2: "Content Engine as a Service" (B2B-SEO-Retainer)
* **Konzept:** Viele mittelständische Unternehmen haben keine Zeit für Content-Marketing. Unser Agenten-Netzwerk übernimmt Topic-Clustering, Keyword-Recherche, Rohentwurf-Erstellung, FAQ-Generierung und technische Metadaten. Ein menschlicher Operator prüft die Qualität („Human-in-the-Loop“).
* **Angebotspaket:** Festpreis-Abo (Retainer) für z. B. 4–8 suchmaschinenoptimierte Fachartikel pro Monat ab 800–2.500 € netto/Monat.
* **Startaufwand:** Gering. Bestehende Sprachmodelle über das Agenten-Netzwerk steuern.
* **Zeit bis zum ersten Umsatz:** 1–3 Wochen (Akquise über das bestehende Netzwerk oder Nischen-Outreach).
* **Skalierbarkeit:** Mittel bis Hoch. Sobald Workflows stehen, liegt der manuelle Prüfaufwand bei unter 30 Minuten pro Artikel.
* **GmbH- & Compliance-Aspekte:** 
  * Urheberrecht: Nach deutschem Urheberrecht genießen reine KI-Erzeugnisse keinen Urheberrechtsschutz. Daher muss vertraglich geregelt werden, dass dem Kunden die ausschließlichen Nutzungsrechte an den (menschlich überarbeiteten) Texten übertragen werden.
  * Haftung: Haftungsausschluss für Richtigkeit (Halluzinationen) in den AGB verankern.

---

#### Modell 3: Nischen-Workflows & Automatisierung (Done-For-You)
* **Konzept:** Verkauf von fertigen Automatisierungs-Pipelines für DACH-Unternehmen (z. B. Bewerber-Vorselektion, automatisches Extrahieren von Bestelldaten aus PDF-Rechnungen/E-Mails und Übergabe an DATEV/Lexoffice/ERP).
* **Angebotspaket:** Einmalige Setup-Gebühr (1.500–5.000 €) + monatliche Wartungsgebühr / Run-Cost-Retainer (150–500 €/Monat).
* **Startaufwand:** Gering bis Mittel (Agenten bauen Workflows via n8n oder Python-Skripte).
* **Zeit bis zum ersten Umsatz:** 2–4 Wochen.
* **Skalierbarkeit:** Hoch, da entwickelte Workflows als Template an Branchen-Cluster (z. B. Steuerberater, Makler, Logistiker) mehrfach verkauft werden können.
* **GmbH- & Compliance-Aspekte:** 
  * GoBD- und DSGVO-Konformität als Verkaufsargument nutzen (Hosting auf europäischen Servern, z. B. Hetzner, oder lokale Open-Source-LLMs).

---

#### Modell 4: "Sovereign AI Support" (White-Label KMU-Supportbot)
* **Konzept:** Bereitstellung von RAG-basierten (Retrieval-Augmented Generation) Chatbots für KMU-Webseiten, trainiert auf den internen FAQs, Handbüchern oder Katalogen des Kunden.
* **Angebotspaket:** 500–1.500 € Setup + 99–299 €/Monat Hosting & Betrieb.
* **Startaufwand:** Mittel (Aufsetzen einer mandantenfähigen Plattform oder Nutzung von Open-Source-Lösungen).
* **Zeit bis zum ersten Umsatz:** 3–6 Wochen.
* **Skalierbarkeit:** Sehr hoch (wiederkehrende Einnahmen / MRR).
* **GmbH- & Compliance-Aspekte:** 
  * Großer Vorteil gegenüber US-Diensten: Wir garantieren Speicherung und Verarbeitung im EU-Raum sowie AVV nach DSGVO Art. 28.

---

### Konkreter 30-Tage-Aktionsplan für schnellen Cashflow

1. **Tag 1–3: Leistungsbündelung (Productized Service)**
   * Produkt definieren: *„100 verifizierte B2B-Leads inkl. KI-generierter, individueller Anspracheentwürfe für IT-/B2B-Dienstleister“*.
   * Festpreis: 590 € netto.

2. **Tag 4–7: Kaltakquise / Netzwerk-Aktivierung**
   * Das Jarvis-Netzwerk identifiziert 50 relevante Agenturinhaber und B2B-Vertriebler in Deutschland.
   * Ansprache über LinkedIn oder persönliche Kontakte der GmbH-Geschäftsführung mit einem No-Brainer-Angebot (z. B. 10 kostenlose Probe-Leads zur Demonstration der Qualität).

3. **Tag 8–14: Erster Abschluss & Auslieferung**
   * Ziel: 2–3 zahlende Kunden = **ca. 1.200–1.800 € Umsatz**.
   * Rechnungsstellung mit Ausweis der 19 % USt., Zahlungsziel 7 Tage.

4. **Tag 15–30: Upselling in den Retainer (Modell 2 oder 3)**
   * Den Erstkunden ein monatliches Modell vorschlagen: Fortlaufende Lead-Lieferung oder Content-Erstellung für 900 €/Monat.
   * Aufbau von wiederkehrenden Einnahmen (MRR) zur Deckung der GmbH-Fixkosten.

### wettbewerber-agent

**Bericht des Wettbewerber-Agenten**  
**Fokus:** Schnelle Monetarisierung von KI-Agenten-Netzwerken für eine deutsche GmbH  
**Status:** Interne Marktanalyse (ohne Live-Webzugriff, basierend auf aktuellem Branchenwissen)

---

### Strategische Ausgangslage
Für eine deutsche GmbH ist der Verkauf von **„Productized Services“** (standardisierte Dienstleistungen, die intern durch KI-Agenten skaliert werden) der schnellste Weg zum Umsatz. Reine Softwareentwicklung (SaaS) dauert zu lange; klassische Agenturarbeit skaliert nicht. 

Die stärkste Hebelwirkung liegt darin, **Ergebnisse statt Tools** zu verkaufen. Der deutsche Mittelstand will keine neuen Plattformen lernen, sondern fertige Zuarbeit erhalten.

---

### 1. Die 3 lukrativsten Geschäftsmodelle (geringer Startaufwand, schneller Cashflow)

#### Modell A: Research-as-a-Service (RaaS) – B2B Competitor & Market Audits
*   **Was wird verkauft?** Tiefgehende, ad-hoc erstellte Branchen- und Wettbewerbsanalysen für Strategieberater, M&A-Boutiquen oder KMU-Geschäftsführer.
*   **Agenten-Setup:** 
    * *Scout-Agent:* Crawlt öffentlich zugängliche Daten (Websites, Bundesanzeiger/Unternehmensregister, Pressemitteilungen, LinkedIn-Stellenanzeigen).
    * *Analyst-Agent:* Strukturiert Finanzdaten, Produktportfolios und Tech-Stacks.
    * *Editor-Agent:* Formatiert alles in ein CI-konformes PDF/Executive Summary.
*   **Time-to-Revenue:** 7–14 Tage (Outreach über LinkedIn an M&A-/Strategieberatungen: „Wir liefern Ihnen den ersten Competitor-Deep-Dive innerhalb von 24h“).

#### Modell B: Data-to-Intelligence (Automated Lead & Pricing Intelligence)
*   **Was wird verkauft?** Anreicherung von Vertriebsdaten oder kontinuierliches Preis-/Katalog-Monitoring von Marktbegleitern im E-Commerce und B2B-Handel.
*   **Agenten-Setup:** 
    * *Extractor-Agent:* Überwacht Preisänderungen, Sortimentswechsel oder neue Key-Hires bei 50 Zielunternehmen.
    * *Alert-Agent:* Versendet wöchentlich aggregierte Handlungsberichte direkt via Mail/Slack an den Kunden.
*   **Time-to-Revenue:** 10–14 Tage (Setup via Make/n8n und gängigen LLM-APIs in wenigen Stunden gebaut).

#### Modell C: Fach-Content & Technical Ghostwriting (DSGVO-konform)
*   **Was wird verkauft?** Hochgradig spezialisierte Whitepaper, Fachartikel und LinkedIn-Content für B2B-Tech-Unternehmen und Anwaltskanzleien.
*   **Agenten-Setup:** Multi-Agenten-Schleife (Rechercheur -> Faktenprüfer -> Stilist -> SEO-Optimierer). Menschliche Endabnahme (Human-in-the-Loop) sichert Qualität.
*   **Time-to-Revenue:** Sofort (bereits ab Auftrag 1 profitabel).

---

### 2. Wettbewerbsanalyse: Markt, Preise & USPs

| Bereich | Etablierte Wettbewerber | Typische Preise am Markt | Schwächen / Lücken im Angebot |
| :--- | :--- | :--- | :--- |
| **Research-as-a-Service** | *AlphaSense* (Enterprise), *AskWonder* (US-fokussiert), klassische Research-Agenturen | • Ad-hoc-Report: **450 € – 1.800 €**<br>• Monatl. Retainer: **2.500 € – 6.000 €** | Etablierte US-Tools ignorieren DACH-Spezifika (z. B. deutsches Handelsregister, Branchenverbände). Zu teuer für KMU. |
| **B2B-Content** | *neuroflash* (Tool), *Content Fleet*, Freelance-Netzwerke | • Blogpost/Fachartikel: **150 € – 400 €**<br>• Whitepaper: **1.200 € – 3.500 €** | Reine KI-Texte klingen generisch und halluzinieren. Klassische Agenturen sind zu langsam und teuer. |
| **Datenanalyse & Monitoring** | *Contify*, *Visualping*, spezialisierte Scraping-Agenturen | • Setup: **1.500 € – 5.000 €**<br>• Monitoring: **300 € – 1.200 €/Monat** | Rohe Datenfeeds ohne Interpretation. Überfordern KMU-Entscheider ohne internes BI-Team. |

---

### 3. Marktlücken für eine deutsche GmbH (Der Unfair Advantage)

1. **DSGVO & EU AI Act Readiness als USP:**
   * US-Wettbewerber nutzen oft Standard-Pipelines mit ungeklärter Datenverarbeitung.
   * *Chance:* Positionierung mit EU-Hosting (z. B. Azure Frankfurt, Hetzner, Mistral-Modelle oder Open-Source-LLMs), Auftragsverarbeitungsvertrag (AVV) und garantierter Vertraulichkeit. Das öffnet Türen bei deutschen Mittelständlern und Konzernen.
2. **Die „Letzte Meile“ (Actionable Output statt SaaS):**
   * Kunden kündigen Software-Abos, weil niemand Zeit hat, Prompts zu schreiben.
   * *Chance:* Das Jarvis-Netzwerk liefert keine Software, sondern das **fertige Ergebnis** (Management-Präsentation, qualifizierte CSV, fertiger Word-Draft).
3. **Multi-Agent Verifikation gegen Halluzinationen:**
   * Die größte Angst im B2B sind Falschangaben.
   * *Chance:* Bewerbung des „Vier-Augen-Prinzips“ aus Agenten (ein Agent generiert, ein zweiter verifiziert Quellen und Links, bevor der Bericht rausgeht).

---

### 4. 14-Tage-Fahrplan zum ersten Umsatz

*   **Tag 1–3: Minimal Viable Agent Pipeline aufsetzen**
    * Stack: *n8n* (self-hosted in Deutschland oder Cloud) kombiniert mit *OpenAI/Claude API* oder *Perplexity API* für Live-Suchen.
    * Output standardisieren: Ein fixes Report-Format (Notion-Template oder Markdown-to-PDF).
*   **Tag 4–6: Drei "Showcase"-Reports bauen**
    * Analysiere z. B. ungefragt die Wettbewerbssituation von drei bekannten mittelständischen Unternehmen (z. B. aus Maschinenbau, Logistik oder Legal Tech).
*   **Tag 7–10: Direkter B2B-Outreach (Cold Outreach via LinkedIn & Mail)**
    * Zielgruppe: Geschäftsführer, Head of Strategy, M&A-Berater.
    * Pitch: *„Wir haben die Marktbewegungen Ihrer 5 größten Wettbewerber automatisiert analysiert. Hier ist ein Auszug. Den vollen 15-Seiten-Report liefern wir Ihnen für 490 € netto innerhalb von 24 Stunden.“*
*   **Tag 11–14: Fulfillment & Upsell**
    * Nach Lieferung des Erst-Reports direkt in einen monatlichen Retainer wandeln (*„Wöchentliches Wettbewerbs-Update für 790 €/Monat“*).

### Rechtlicher Hinweis für die GmbH
* **Web-Scraping:** Nur öffentlich zugängliche Daten ohne Login-Schranken abgreifen. `robots.txt` und AGBs prüfen.
* **Impressum & Urheberrecht:** KI-generierte Texte unterliegen im DACH-Raum nicht direkt dem Urheberrecht; durch menschliche Endkontrolle und -redaktion (Human-in-the-Loop) sichert die GmbH die werkvertragliche Qualität und Haftung ab.

---

Der Berichts-Agent ist ausgefallen; unten stehen die unverkuerzten Einzelbefunde.

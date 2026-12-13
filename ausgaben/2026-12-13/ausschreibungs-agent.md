# Arbeitsprobe: ausschreibungs-agent

# Internes Dossier: Öffentliche Ausschreibungen & KI-Dienstleistungen
**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Vorbereitung & Entwurfskonzept *(Reine interne Recherche & Skizze – keine finale Angebotsabgabe)*

---

## 1. Fünf typische Portale für öffentliche Ausschreibungen in Deutschland

| Portal | Träger / Betreiber | Typischer Fokus / Vergabestellen |
| :--- | :--- | :--- |
| **1. e-Vergabe (Bund)** (`evergabe-online.de`) | Beschaffungsamt des BMI / Bund | Zentrale Plattform für Bundesbehörden (Ministerien, Bundeswehr, Bundesämter) sowie überregionale Institutionen. |
| **2. Bund.de** (`service.bund.de`) | Bundesverwaltungsamt | Öffentlicher Aggregator für Stellen- und Ausschreibungsbekanntmachungen von Bund, Ländern und Kommunen. |
| **3. Deutsches Vergabeportal (DTVP)** (`dtvp.de`) | DTVP GmbH / Bundesanzeiger Verlag | Sehr hohe Verbreitung auf kommunaler Ebene, Stadtwerke, Landesbetriebe und Zweckverbände; viele Unterschwellenvergaben. |
| **4. Landesportale (z. B. Vergabe.NRW, Vergabe Bayern, HAD Hessen)** | Jeweilige Landesregierungen / Dataport | Spezifisch für Vergaben von Ministerien, Universitäten, Schulen und Landesanstalten der jeweiligen Bundesländer. |
| **5. TED (Tenders Electronic Daily)** (`ted.europa.eu`) | Amt für Veröffentlichungen der EU | EU-weite Ausschreibungen oberhalb der Schwellenwerte (oft relevant für Bundesministerien oder große IT-Rahmenverträge). |

*Hinweis:* Neben DTVP existieren private Aggregatoren/Netzwerke wie *subreport ELViS* oder *Vergabe24*, die Bekanntmachungen mehrerer Plattformen bündeln.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Für eine kleine GmbH sind Großvergaben mit geforderten Millionen-Umsätzen oder 50+ Vollzeit-Beratern ungeeignet. Gewinnbar sind Nischen, Unterschwellenvergaben oder spezialisierte Subunternehmer-Lose:

### A. Konzeption & Umsetzung DSGVO-konformer Assistenzsysteme (Chatbots / RAG für Fachämter)
* **Begründung:** Kommunen und Landesämter ersticken in Bürgerservice-Anfragen oder komplexen Satzungen/Richtlinien. Häufig werden hier Pilotprojekte („Proof of Concept“ oder Pilot-Einführungen im Wert von 30.000 bis 100.000 €) vergeben.
* **Vorteil der Jarvis GmbH:** Agilität, proprietäre RAG-Pipelines (Retrieval-Augmented Generation) mit lokaler/europäischer Hosting-Garantie, schnelle Umsetzung ohne bürokratischen Overhead.

### B. Intelligente Dokumentenextraktion & Posteingangsklassifizierung (IDP)
* **Begründung:** Verwaltungen digitalisieren Akten (PDF, Scans, Formulare), müssen diese aber automatisiert verschlagworten, prüfen und an Fachverfahren übergeben. 
* **Vorteil der Jarvis GmbH:** Oft reichen standardisierte Enterprise-Software-Suiten der Großkonzerne nicht aus, da spezielle Fachformate vorliegen. Maßgeschneiderte Vision- & NLP-Modelle bieten hier einen konkreten Mehrwert.

### C. KI-Readiness-Assessments, Schulungen & Machbarkeitsstudien (Vorstudien)
* **Begründung:** Bevor öffentliche Auftraggeber Großprojekte ausschreiben, vergeben sie Beratungs- und Konzeptaufträge (oft freihändige Vergabe oder Verhandlungsvergabe ohne Teilnahmewettbewerb bei Werten < 25.000 € bis 50.000 €).
* **Vorteil der Jarvis GmbH:** Geringe Einstiegshürden bei den Eignungskriterien; Positionierung als Technologie-Experte; Festlegung von Standards für eventuelle Folgeausschreibungen.

---

## 3. Angebots-Skizze (Fiktives Vergabeverfahren)

**Fiktiver Auftrag:**  
*„Pilotprojekt: Konzeption und Bereitstellung eines KI-gestützten Recherche-Assistenten für interne Bau- und Satzungsdokumente der Kreisverwaltung Musterkreis“* (VOL/VgV, Verhandlungsvergabe).

---

### I. Verständnis der Aufgabenstellung
Die Kreisverwaltung Musterkreis verfügt über ein heterogenes Archiv an Bebauungsplänen, Satzungen und rechtlichen Richtlinien. Sachbearbeiter benötigen derzeit erhebliche Recherchezeiten zur Klärung baurechtlicher Voranfragen.  
**Ziel:** Einführung eines datensouveränen, intuitiven RAG-Systems, das Dokumenteninhalte präzise zusammenfasst, Quellennachweise (Seitenzahlen/Paragraphen) liefert und Falschinformationen (Halluzinationen) nachweisbar minimiert.

### II. Lösungskonzept & Methodik
1. **Architektur:**
   * Einsatz einer RAG-Architektur (Retrieval-Augmented Generation) mit Open-Source-LLM (z. B. Llama 3 / Mistral) oder Hosting über BSI-C5-zertifizierte deutsche Cloud-Rechenzentren (keine Datenabflüsse in Drittstaaten).
   * Chunking und Vektorisierung via `pgvector` (PostgreSQL) oder dedizierte Vector Database.
2. **Datenschutz & Informationssicherheit:**
   * Vollständige Einhaltung DSGVO und BSI-Grundschutzempfehlungen.
   * Rollen- und Rechtemanagement (Sachbearbeiter sieht nur freigegebene Dokumente).
3. **Qualitätssicherung:**
   * Deterministisches Prompt-Engineering mit striktem Zitiergebot.
   * Feedback-Schleife (Thumb-up/down) für Sachbearbeiter zur kontinuierlichen Optimierung.

### III. Meilenstein- & Zeitplan (Gesamtdauer: 12 Wochen)

* **Woche 1–2: Discovery & Anforderungsanalyse (M1)**  
  Workshop mit Kernteam, Bereitstellung Beispieldatenbestand, Definition Bewertungsmetriken.
* **Woche 3–6: Datenaufbereitung & Pipeline-Aufbau (M2)**  
  OCR-/Parsing-Pipeline für PDF/Scans, Vektorisierung, initiales Setup der Embedding-Modelle.
* **Woche 7–9: UI-Anpassung & Systemintegration (M3)**  
  Entwicklung Frontend (Web-Client im Kommunal-Design), Integration Quellenzitate.
* **Woche 10–11: Pilotbetrieb & Fachevaluation (M4)**  
  Testphase mit 15 Pilotnutzern, Feintuning der Retrieval-Parameter.
* **Woche 12: Dokumentation, Schulung & Übergabe (M5)**  
  Systemdokumentation, Administrator-/Anwenderschulung, Übergabe des Abschlussberichts.

### IV. Indikativer Preisrahmen

| Position | Leistung | Aufwand (PT) | Betrag (netto) |
| :--- | :--- | :--- | :--- |
| **Pos. 1** | Fachkonzept, Architektur & Datenschutzkonzept | 6 PT | 7.200,00 € |
| **Pos. 2** | Datenpipeline & Modellintegration (RAG) | 16 PT | 19.200,00 € |
| **Pos. 3** | UI-Bereitstellung, Rollen/Rechte-System | 10 PT | 12.000,00 € |
| **Pos. 4** | Pilot-Testing, Prompt-Tuning & Evaluation | 6 PT | 7.200,00 € |
| **Pos. 5** | Dokumentation, Onboarding & Nutzertraining | 4 PT | 4.400,00 € |
| **Gesamt** | *(Tagessatz-Mischkalkulation: 1.200 € / Tag)* | **42 PT** | **50.000,00 €** |

*(Optionale Wartung & Updates nach dem Pilotbetrieb: 1.500,00 € / Monat)*

---

## 4. Checkliste: Registrierung & Bieter-Readiness für eine GmbH

Bevor konkrete Angebote abgegeben werden können, muss die GmbH auf den Portalen verifiziert sein und die formale Eignung nachweisen können:

### A. Technische Voraussetzungen & Portal-Zugänge
- [ ] **ELSTER-Unternehmenskonto / Organisationskonto:** Für viele bundes- und landesweite Portale der Standard zur Authentifizierung.
- [ ] **Digitale Signatur / Siegel:** Mindestens fortgeschrittene, besser **qualifizierte elektronische Signatur (qeS)** bzw. qualifiziertes Siegel (z. B. via D-Trust, Sign-Me oder Telesec), da manche Vergabeunterlagen signiert zurückgesendet werden müssen (Textform reicht oft, aber nicht immer).
- [ ] **Bieter-Accounts auf Hauptportalen:** DTVP, e-Vergabe (Bund), jeweiliges Landesportal des Heimatbundeslandes.

### B. Rechtliche & administrative Unternehmensunterlagen
- [ ] **Handelsregisterauszug (HRB):** Aktuell (nicht älter als 3 bis 6 Monate).
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** In Kopie.
- [ ] **Eintragung im Wettbewerbsregister:** Wird von Auftraggebern abgefragt; eigene Transparenz sicherstellen.
- [ ] **Unternehmensdaten:** Angabe zu wirtschaftlich Berechtigten (Transparenzregister).

### C. Behördliche Bescheinigungen (Gültigkeit max. 3–6 Monate)
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:** Ausgestellt vom zuständigen Finanzamt.
- [ ] **Bescheinigung der Krankenkassen (Beitragsnachweis):** Bescheinigung über die ordnungsgemäße Abführung der Sozialversicherungsbeiträge für angestellte Mitarbeiter (von der Krankenkasse mit den meisten Versicherten).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über Mitgliedschaft und Beitragszahlung (z. B. BG ETEM / VBG).

### D. Standard-Eigenerklärungen (Template-Sammlung bereithalten)
- [ ] **Eigenerklärung Ausschlussgründe:** Erklärung, dass keine schweren Verfehlungen, Insolvenztatbestände oder Verurteilungen nach §§ 123, 124 GWB vorliegen.
- [ ] **Mindestlohngesetz (MiLoG):** Verpflichtung zur Einhaltung des Mindestlohns / Tariftreueerklärung.
- [ ] **Russland-Sanktionen:** Eigenerklärung zur Einhaltung der EU-Verordnung 833/2014 (keine russische Beteiligung).
- [ ] **Betriebshaftpflichtversicherung:** Deckungsnachweis für Personen-, Sach- und echte Vermögensschäden (meist mind. 1–2 Mio. € Deckung gefordert).

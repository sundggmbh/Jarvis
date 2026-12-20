# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Monitoring & -Vorbereitung

**Erstellt durch:** Ausschreibungs-Agentur der Jarvis GmbH  
**Status:** Nur Entwurfs- und Recherchestadium (Keine Angebotsabgabe)  
**Vertraulichkeit:** Intern

---

## 1. Top 5 Portale für öffentliche Ausschreibungen in Deutschland

Die Vergabeplattformen in Deutschland sind föderal stark fragmentiert. Für die Jarvis GmbH sind insbesondere Plattformen relevant, die Bund, Länder und Kommunen abdecken:

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * *Zielgruppe:* Bundesministerien, Bundesämter (z. B. BSI, BAFA, Bundeswehr), bundesunmittelbare Körperschaften.
   * *Relevanz:* Zentrale Plattform für bundesweite IT- und Beratungsleistungen.
2. **Deutsches Vergabeportal (DTVP) (`dtvp.de`)**
   * *Zielgruppe:* Kommunen, Städte, Landesbehörden und Zweckverbände.
   * *Relevanz:* Sehr hoher Anteil kommunaler IT-Projekte, Digitalisierungsinitiativen und Smart-City-Aufträge.
3. **Vergabe.NRW (`vergabe.nrw.de`)** *(Beispiel für ein großes Landesportal)*
   * *Zielgruppe:* Landesbehörden, Universitäten, IT.NRW und nachgelagerte Dienststellen in Nordrhein-Westfalen.
   * *Hinweis/Offen:* Fast jedes Bundesland betreibt ein eigenes Portal (z. B. Vergabe Bayern, Hessischer Ausschreibungsdienst); NRW dient hier als Referenz für ein besonders auftragsstarkes Flächenland.
4. **TED (Tenders Electronic Daily) (`ted.europa.eu`)**
   * *Zielgruppe:* EU-weite Oberschwellenvergaben (für IT-Dienstleistungen meist ab 221.000 € netto, Schwellenwert variiert je nach Sektor/Zeitraum).
   * *Relevanz:* Wichtig, um größere Konsortialprojekte oder Unteraufträge von Generalübernehmern frühzeitig zu identifizieren.
5. **Subreport ELViS (`subreport.de`)**
   * *Zielgruppe:* Sektorenauftraggeber (z. B. Stadtwerke, Energieversorger, Verkehrsbetriebe), Hochschulen und Kommunen.
   * *Relevanz:* Viele Stadtwerke suchen hier nach KI- und Prozessautomatisierungslösungen (z. B. Chatbots für Kundenservice, Zählerstands-OCR).

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Für eine junge/kleine GmbH scheiden Mammutprojekte (z. B. SAP-Migrationen für Bundeswehr) aus. Erfolgsaussichten bestehen vor allem bei spezialisierten Dienstleistungen im Unterschwellenbereich (UVgO) oder als innovative Verhandlungsvergabe:

### A. Konzeption & Implementierung interner Wissens- und Recherche-Assistenten (RAG / LLMs)
* **Beispiel-Titel:** *„Pilotprojekt: DSGVO-konforme KI-gestützte Dokumentenrecherche für das Amt für Stadtplanung“*
* **Warum gewinnbar?**
  * Behörden verfügen über unstrukturierte PDF-/Aktenberge und suchen nach praxistauglichen RAG-Lösungen (Retrieval-Augmented Generation).
  * Große Systemhäuser bieten oft überteuerte Standardsoftware ohne Anpassung an spezifische Behörden-Workflows.
  * Eine kleine GmbH punktet mit Agilität, Datenschutzkompetenz (lokales Hosting/Open-Source-Modelle) und schnellem Prototyping.

### B. Intelligente Posteingangsverarbeitung & Formular-Extraktion (KI/OCR)
* **Beispiel-Titel:** *„KI-basierte Vorstrukturierung und Klassifizierung von Bürgeranträgen im PDF-/Scan-Format“*
* **Warum gewinnbar?**
  * Konkret umrissener Scope (Computer Vision / NLP zur Feldauslese und Klassifizierung).
  * Eignet sich hervorragend für ein Festpreis-Paket oder kleinere Ausschreibungen unterhalb der EU-Schwellenwerte.
  * Schneller ROI für den Auftraggeber nachweisbar.

### C. Machbarkeitsstudien, Data-Readiness-Assessments & Prototypen (PoC)
* **Beispiel-Titel:** *„Machbarkeitsstudie und Erstellung eines Proof-of-Concept zur KI-gestützten Verkehrsflussanalyse“*
* **Warum gewinnbar?**
  * Auftraggeber dürfen Pilotprojekte oft beschränkt ausschreiben (wenige Bieter direkt ansprechen).
  * Geringe Anforderungen an jahrelange Unternehmenshistorie; stattdessen zählen CVs, Methodenkompetenz und wissenschaftliche/technische Exzellenz der Schlüsselpersonen.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

* **Auftragstitel:** *„Pilotierung eines DSGVO-konformen KI-Recherche-Assistenten für interne Richtlinien und Beschlussvorlagen“*
* **Auftraggeber:** *Fiktives Landesamt für Digitalisierung und Verwaltung*

### I. Verständnis der Aufgabenstellung
* **Problemstellung:** Mitarbeiter der Verwaltung verbringen unverhältnismäßig viel Zeit mit der manuellen Suche in tausenden heterogenen PDF- und Word-Dokumenten (Amtsblätter, Richtlinien, Ratsbeschlüsse).
* **Herausforderung:** Höchste Anforderungen an Datenschutz (keine Abflüsse an Drittstaaten), Halluzinationsfreiheit und Nachvollziehbarkeit (Quellennachweise mit Seitenzahlen).
* **Ziel:** Bereitstellung eines internen RAG-Systems für 50 Test-User, das fundierte Antworten ausschließlich auf Basis der internen Datenbasis generiert.

### II. Technischer Lösungsansatz (Jarvis AI-Core)
1. **Datenpipeline & Ingestion:**
   * Automatisierter Import und Parsing von PDF/DOCX/Scan-Dateien inkl. OCR-Bereinigung.
   * Semantisches Chunking und Vektorisierung.
2. **Architektur:**
   * Lokales Embedding-Modell und Open-Source-LLM (z. B. Mixtral/Llama-basiert) oder Azure OpenAI im EU-Datacenter (je nach Vorgabe).
   * Vektordatenbank (z. B. Qdrant / pgvector) on-premise oder im BSI-zertifizierten deutschen Rechenzentrum.
3. **Sicherheit & Usability:**
   * Quellenangabe per Klick auf die exakte Originalstelle (Audit-Trail).
   * Rollen- und Rechtesystem zur Wahrung bestehender Zugriffsgrenzen.

### III. Zeit- und Meilensteinplan (Laufzeit: 12 Wochen)
* **Woche 1–2 (M1): Kick-off & Infrastruktur**
  * Bereitstellung der Systemumgebung, Sicherheitsabnahme, Festlegung der Testdatenmenge (ca. 10.000 Dokumente).
* **Woche 3–6 (M2): Pipeline-Setup & Embedding**
  * Anbindung der Datenquellen, Feintuning des Retrievals (Hybrid Search: BM25 + Dense Vectors).
* **Woche 7–9 (M3): Bereitstellung des MVP & User Interface**
  * Bereitstellung der Weboberfläche, Start des internen Testbetriebs mit 50 Schlüsselnutzern.
* **Woche 10–12 (M4): Evaluation, Feinschliff & Abschlussbericht**
  * Auswertung anhand quantitativer KPIs (Präzision, Antwortzeit) und qualitativer Feedbacks; Übergabe Dokumentation und Betriebshandbuch.

### IV. Preisrahmen & Vergütungsmodell
* *Modell:* Pauschaler Festpreis für den PoC (inkl. Dienstleistung und Setup-Aufwänden).
* **Aufwandskalkulation:**
  * Konzeption, Architektur & Setup: 10 Beratertage à 1.100 € = 11.000 €
  * Implementierung Datenpipeline & RAG: 20 Entwicklungstage à 950 € = 19.000 €
  * Testbegleitung, Training & Abschlussbericht: 6 Tage à 950 € = 5.700 €
* **Gesamtpreisrahmen (Netto):** **35.700 € bis 42.000 €** (zzgl. MwSt. und kundenseitig bereitzustellender Hosting-/GPU-Infrastruktur).

---

## 4. Checkliste: Was benötigt eine GmbH für die Vergabeportal-Registrierung?

Bevor Jarvis GmbH an elektronischen Vergabeverfahren (e-Vergabe) teilnehmen kann, müssen folgende Dokumente und Nachweise vorbereitet sein:

### A. Rechtliche und steuerliche Nachweise
- [ ] **Aktueller Handelsregisterauszug (HRB):** Nicht älter als 3–6 Monate (Amtsgericht).
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Kopie der Bestätigung des Gewerbeamts.
- [ ] **Bescheinigung in Steuersachen (Finanzamt):** Nachweis, dass Steuern pünktlich gezahlt werden (Unbedenklichkeitsbescheinigung, max. 3 Monate alt).
- [ ] **Unbedenklichkeitsbescheinigung der Krankenkassen:** Von den Einzugsstellen, bei denen Mitarbeiter versichert sind (sozialversicherungsrechtliche Konformität).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über Beitragszahlung zur gesetzlichen Unfallversicherung.

### B. Bonität und Versicherungen
- [ ] **Betriebs- & IT-Haftpflichtversicherung:** Bestätigung der Deckungssummen (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 500.000 € bis 1 Mio. € für echte Vermögensschäden/IT-Risiken).
- [ ] **Bonitätsauskunft (optional, aber empfohlen):** Creditreform-Auskunft oder BWA der letzten 1–2 Jahre.

### C. Standard-Eigenerklärungen (oft als Vordrucke im Verfahren)
- [ ] **Eigenerklärung zu Ausschlussgründen:** Erklärung nach §§ 123, 124 GWB (keine Insolvenz, keine schwere Verfehlung, keine Bestechung etc.).
- [ ] **Erklärung zum Mindestlohngesetz (MiLoG)** und landesspezifischen Tariftreuegesetzen.
- [ ] **Sanktionslistenerklärung:** (z. B. EU-Russland-Sanktionen).

### D. Technische & Identitäts-Voraussetzungen
- [ ] **Unternehmenskonto / ELSTER-Unternehmenszertifikat:** Wichtig für Bund.ID / Unternehmenskonto zur Authentifizierung auf Bundes- und Landesportalen.
- [ ] **Signaturkarte / Fernsignatur (qeS):** Eine *Qualifizierte elektronische Signatur* ist zwar nicht mehr bei allen Ausschreibungen Pflicht (oft reicht Textform), wird bei manchen Verfahren oder höheren Summen jedoch zwingend verlangt.
- [ ] **Funktionspostfach:** Separate E-Mail-Adresse (z. B. `vergabe@jarvis-gmbh.de`), auf die mehrere Mitarbeiter Zugriff haben, da Fristen für Bieterfragen und Nachforderungen streng sind.

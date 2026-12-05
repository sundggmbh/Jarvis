# Arbeitsprobe: ausschreibungs-agent

# Ausschreibungs-Agenturbericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Rolle:** Ausschreibungs-Agent (Recherche & Angebotskonzeption)  
**Status:** Entwurf / Internes Arbeitspapier (Keine Abgabe)

---

## 1. Fünf typische Portale für öffentliche Ausschreibungen in Deutschland

| Portal | Ebene / Fokus | Anmerkung / Relevanz |
| :--- | :--- | :--- |
| **1. e-Vergabe des Bundes** (`e-vergabe-online.de`) | Bund / Bundesbehörden | Zentrales Portal für Aufträge des Beschaffungsamts des BMI, der Bundeswehr und oberster Bundesbehörden. |
| **2. TED (Tenders Electronic Daily)** (`ted.europa.eu`) | EU-weit (inkl. DE) | Pflichtplattform für Vergaben oberhalb der EU-Schwellenwerte (z. B. IT-Dienstleistungen ab 221.000 € bzw. 143.000 € für zentrale Bundesbehörden *– Stand 2024/2025, Schwellenwerte periodisch prüfen*). |
| **3. Deutsches Ausschreibungsblatt** (`deutsches-ausschreibungsblatt.de`) | Bund, Länder, Kommunen | Etablierter Aggregator für bundesweite Ausschreibungen, stark genutzt von Kommunen und Zweckverbänden. |
| **4. Landesvergabeplattformen** (z. B. *vergabe.nrw.de*, *vergabe.bayern.de*, *vergabe.hessen.de*) | Bundesländer & Kommunen | Viele Länder betreiben eigene Vergabeportale. Viele Unterschwellenvergaben (z. B. Pilotprojekte) werden ausschließlich hier publiziert. *(Offener Punkt: Je nach Bundesland existieren teils redundante Subsysteme wie subreport oder Staatsanzeiger).* |
| **5. subreport ELViS** (`subreport.de`) | Kommunen, Stadtwerke, Körperschaften | Sehr weit verbreitetes elektronisches Vergabe-Informations-System für kommunale IT-Projekte und Versorgungsunternehmen. |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

Aufgrund begrenzter Unternehmensgröße und fehlender jahrzehntelanger Historie muss die Jarvis GmbH Aufträge fokussieren, bei denen Agilität, Innovationsgrad und Spezialwissen höher gewichtet werden als reine Personalstärke.

### A. Entwicklung von RAG-basierten Wissensassistenten (Verwaltungs-Bots)
* **Auftragsbeispiel:** Konzeption und Implementierung eines internen Recherche-Assistenten für Verwaltungsrichtlinien, Satzungen oder Aktenarchive.
* **Begründung:** Behörden stehen unter Druck, GenAI einzusetzen, scheitern aber oft an Datenschutz und Halluzinationen. Eine kleine GmbH kann hier mit datenschutzkonformen On-Premise- oder Sovereign-Cloud-Lösungen (Retrieval-Augmented Generation) punkten. Das Budget liegt häufig im Unterschwellenbereich (Verhandlungsvergabe ohne Teilnahmewettbewerb oder beschränkte Ausschreibung).

### B. Automatisierte Dokumentenklassifikation und Posteingangsextraktion
* **Auftragsbeispiel:** Vorverarbeitung und semantische Extraktion von Daten aus Förderanträgen, Bauanträgen oder Bürgeranfragen per NLP/OCR.
* **Begründung:** Klar abgrenzbarer Scope, messbare Leistungskennzahlen (Precision/Recall). Öffentliche Auftraggeber vergeben solche Teilkomponenten gerne als Innovationsprojekt oder Proof-of-Concept (PoC), wofür KMU besonders geeignet sind.

### C. Machbarkeitsstudien, Prompt-Engineering-Leitfäden & KI-Schulungen
* **Auftragsbeispiel:** Erstellung einer Potenzialanalyse zur Einführung von KI-Werkzeugen inklusive Schulungsworkshops für Mitarbeiter.
* **Begründung:** Sehr geringe Hürden bezüglich finanzieller Leistungsfähigkeit (keine Millionengarantien nötig). Dient der Jarvis GmbH als strategischer Türöffner: Wer die Machbarkeitsstudie durchführt, versteht die Folgebedarfe der Behörde am besten.

---

## 3. Angebots-Skizze (Fiktives Projekt)

* **Projektbezeichnung:** Implementierung eines datenschutzkonformen KI-Suchassistenten für das Bauaktenarchiv der Stadtverwaltung Musterstadt  
* **Referenznummer:** VG-2025-KI-089  

### I. Verständnis der Ausgangslage & Problemstellung
Die Stadtverwaltung Musterstadt verfügt über einen heterogenen, digitalisierten Datenbestand an Bauakten, Bebauungsplänen und Ratsbeschlüssen. Mitarbeiter benötigen derzeit durchschnittlich 25 Minuten pro Vorgang für die manuelle Aktenrecherche. 
* **Kernziel:** Reduktion der Recherchezeit um mindestens 60 % durch eine semantische, KI-gestützte Suche.
* **Kernanforderung:** Vollständige Einhaltung der DSGVO; keine Weitergabe von Daten an Drittstaaten; präzise Quellenangaben für jede Antwort.

### II. Lösungskonzept (Architektur & Methodik)
1. **Technischer Ansatz:** Bereitstellung einer RAG-Architektur (Retrieval-Augmented Generation) betrieben in einer BSI-C5-zertifizierten deutschen Cloud-Umgebung oder der kommunalen Infrastruktur (On-Premise).
2. **Komponenten:**
   * *Ingestion Pipeline:* Anbindung an das Dokumentenmanagementsystem (DMS), automatische Textextraktion, Chunking und Vektorisierung via Open-Source-Embedding-Modell.
   * *Vector Store:* Selbst gehostete Vektordatenbank (z. B. Qdrant / Milvus) mit strikter Zugriffskontrolle (Rollen- und Rechtesystem).
   * *LLM-Inferenz:* Betrieb eines quelloffenen, performanten Sprachmodells (z. B. Llama-3- oder Mistral-Derivat) im isolierten Rechenzentrum.
3. **Sicherheit:** Zero-Retention-Garantie, Audit-Logging aller Abfragen, Ausweisung von Konfidenzwerten und direkten Dokument-Referenzen (Deeplinks zur PDF-Seite).

### III. Vorläufiger Zeit- und Meilensteinplan (Dauer: 14 Wochen)

| Phase | Zeitraum | Inhalt / Meilenstein |
| :--- | :--- | :--- |
| **M1: Kick-off & Anforderungsschärfung** | Woche 1–2 | Schnittstellendefinition zum DMS, Festlegung Testdatensatz, Datenschutzfreigabe. |
| **M2: Pipeline-Setup & Indexierung** | Woche 3–6 | Bereitstellung Vektorinfrastruktur, Indexierung der Test-Akten, Embedding-Tuning. |
| **M3: Prototyp & User Interface** | Woche 7–9 | MVP-Bereitstellung, Web-GUI für Sachbearbeiter, Integration von Rechtematrizen. |
| **M4: Testphase & Evaluierung** | Woche 10–12 | Pilotbetrieb mit 10 Sachbearbeitern, Messung von Latenz & Treffgenauigkeit (Benchmarking). |
| **M5: Abnahme, Schulung & Rollout** | Woche 13–14 | Übergabe der Dokumentation, Durchführung von 2 Multiplikatorenschulungen, finale Abnahme. |

### IV. Preisrahmen (Kalkulation)

*Hinweis: Reines Dienstleistungs- und Einführungspaket (exkl. etwaiger Hardware-/Rechenzentrumskosten).*

| Position | Leistung | Aufwand / Tage | Netto-Betrag (€) |
| :--- | :--- | :--- | :--- |
| **1. Konzeption & Setup** | Systemdesign, Datenschutzkonzept, Setup Infrastruktur | 8 MT | 8.800,– |
| **2. KI-Pipeline & Backend** | Chunking, Vektorisierung, RAG-Logik, DMS-Konnektor | 18 MT | 21.600,– |
| **3. Frontend & Integration** | UI-Anpassung, Rollen/Rechte-Integration | 9 MT | 9.900,– |
| **4. Testing, QA & Schulung** | Pilotbegleitung, Prompt-Optimierung, 2 Workshops | 7 MT | 7.700,– |
| **Gesamtsumme (Dienstleistung):** | **42 MT** | **48.000,– €** *(zzgl. USt.)* |

---

## 4. Checkliste: Was benötigt die Jarvis GmbH zur Portal-Registrierung?

Bevor wir rechtsgültige Angebote abgeben können, müssen folgende Unterlagen und Konten zentral vorbereitet sein:

### A. Technische Zugänge & Signaturen
- [ ] **ELSTER-Unternehmenskonto / MStR:** Für viele neuere Vergabeplattformen (Single Sign-On für Behördendienste).
- [ ] **Qualifizierte Elektronische Signatur (qeS):** Signaturkarte oder Fernsignatur (z. B. via D-Trust, Bundesdruckerei) für vertretungsberechtigte Geschäftsführer (auf vielen Portalen zwingend für Angebotsabgaben gefordert).
- [ ] **Portal-Accounts:** Zentral angelegte Firmenprofile (nicht auf private E-Mail-Adressen von Mitarbeitern lauten).

### B. Register- & Unternehmensnachweise (nicht älter als 3–6 Monate)
- [ ] **Handelsregisterauszug (HRB):** Aktueller Auszug aus dem Registerportal.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Kopie der zuständigen Behörde.
- [ ] **Auszug aus dem Gewerbezentralregister:** Nachweis der persönlichen Zuverlässigkeit der Geschäftsführung (wird oft nachgefordert).

### C. Steuerliche & Sozialversicherungs-Bescheinigungen
- [ ] **Unbedenklichkeitsbescheinigung des Finanzamts:** Bestätigung über ordnungsgemäße Steuerzahlung.
- [ ] **Unbedenklichkeitsbescheinigungen der Krankenkassen:** Von den Krankenkassen, bei denen die Mitarbeiter angemeldet sind (Einzugsstellen der Sozialversicherungsbeiträge).
- [ ] **Bescheinigung der Berufsgenossenschaft (BG):** Mitgliedschaft und Beitragszahlung (z. B. BG ETEM / VBG).

### D. Finanzielle Leistungsfähigkeit & Versicherungen
- [ ] **Betriebs- & IT-Haftpflichtversicherung:** Bestätigung des Versicherers mit adäquaten Deckungssummen (für IT-Projekte üblich: mind. 2–5 Mio. € Personen-/Sachschäden, mind. 500k–1 Mio. € echte Vermögensschäden).
- [ ] **Umsatzangaben der letzten 3 Geschäftsjahre:** Aufgeschlüsselt nach Gesamtumsatz und Umsatz im Tätigkeitsbereich der Ausschreibung.

### E. Eigenerklärungen (Standard-Vorlagen erstellen)
- [ ] Eigenerklärung zu Ausschlussgründen nach §§ 123, 124 GWB (z. B. keine Insolvenz, keine schweren Verfehlungen).
- [ ] Verpflichtungserklärung zur Einhaltung von Mindestlohn- und Tariftreuegesetzen.
- [ ] Erklärung zu Sanktionsmaßnahmen (z. B. EU-Russland-Sanktionspaket).

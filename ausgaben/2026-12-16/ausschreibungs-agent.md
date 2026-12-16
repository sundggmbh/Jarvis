# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Agentur der Jarvis GmbH
*Stand: Interner Arbeitsentwurf – keine verbindliche Abgabe nach außen.*

---

## 1. Fünf typische Vergabeportale in Deutschland

*Hinweis: Plattformstrukturen und Betriebsmodelle basieren auf dem hinterlegten Wissensstand. Einzelne Bundesländer migrieren punktuell auf neuere Vergabeplattformen.*

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * *Fokus:* Zentrale Vergabeplattform der Bundesverwaltung (z. B. Beschaffungsamt des BMI, Bundeswehr, Bundesämter).
   * *Relevanz:* Große Bandbreite an IT- und Beratungsprojekten, standardisierte elektronische Angebotsabgabe.
2. **Bund.de (`bund.de/Ausschreibungen`)**
   * *Fokus:* Zentrales Dienstleistungsportal des Bundes mit Aggregation von Ausschreibungen aus Bund, Ländern und Kommunen.
   * *Relevanz:* Dient primär als Recherche- und Einstiegsportal für Bekanntmachungen, verlinkt oft auf die jeweiligen Vergabeplattformen.
3. **Deutsches Vergabeportal / DTVP (`dtvp.de`)**
   * *Fokus:* Plattform für Kommunen, Landesbehörden und sonstige öffentliche Auftraggeber.
   * *Relevanz:* Hohe Dichte an kommunalen Aufträgen (z. B. Smart-City-Initiativen, Digitalisierungsprojekte kleinerer Behörden).
4. **Vergabeportal eines Bundeslandes (z. B. `vergabe.nrw.de` oder `auftraege.bayern.de`)**
   * *Fokus:* Landesministerien, nachgeordnete Landesoberbehörden, Universitäten und Landesbetriebe.
   * *Relevanz:* Oft regional begrenzte Pilotprojekte und Digitalisierungsinitiativen der Länder mit geringeren Hürden als Bundes-Großprojekte.
5. **TED – Tenders Electronic Daily (`ted.europa.eu`)**
   * *Fokus:* Amtsblatt der Europäischen Union für EU-weite Oberschwellenvergaben (Vergaben oberhalb der EU-Schwellenwerte, z. B. ab 140.000 € / 215.000 € im IT-Dienstleistungsbereich).
   * *Relevanz:* Frühzeitiges Screening von Großausschreibungen, Markterkundungen (Prior Information Notices) und Konsortialchancen.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

### A. Machbarkeitsstudien & Proof-of-Concepts (PoC) für KI-Einsatz in Fachbereichen
* **Typischer Scope:** Evaluierung von Use Cases (z. B. „Einsatzmöglichkeiten generativer KI in der Bauantrags-Vorprüfung“), Technologie-Screening, Prototyp-Entwicklung.
* **Warum gewinnbar?** 
  * Meist Unterschwellenvergaben oder Verhandlungsvergaben mit 3–5 Bietern.
  * Öffentliche Auftraggeber suchen hier Innovationsgeist und Agilität, keine 100-köpfigen Beraterteams.
  * Geringe Anforderungen an Umsatzmindestgrößen in den Eignungskriterien.

### B. DSGVO-konforme interne Assistenzsysteme / RAG-Wissensdatenbanken
* **Typischer Scope:** Aufbau eines Retrieval-Augmented-Generation-Systems auf Basis kommunaler Satzungen, Leitfäden oder Beschlussvorlagen für Verwaltungsmitarbeiter.
* **Warum gewinnbar?**
  * Datenschutz und lokale/deutsche Serverstandorte (z. B. BSI-zertifizierte Cloud oder On-Premise) sind Ausschlusskriterien für Standard-US-SaaS.
  * Eine spezialisierte KMU kann maßgeschneiderte, schlanke Open-Source-LLM-Pipelines anbieten, bei denen große Systemhäuser oft überdimensioniert und zu teuer anbieten.

### C. KI-gestützte Dokumenten- und Altaktenklassifizierung (OCR / Datenbereinigung)
* **Typischer Scope:** Halbautomatisierte Extraktion von Metadaten, Schwärzung sensibler Daten nach DSGVO oder Digitalisierung strukturierter Formulare für E-Akte-Systeme.
* **Warum gewinnbar?**
  * Klar umrissene Leistungsbeschreibung mit messbaren Gütekriterien (z. B. Fehlerrate < 2 %).
  * Kleine KI-Boutiquen können mit modernen State-of-the-Art-Modellen schneller und passgenauer liefern als träge Legacy-Dienstleister.

---

## 3. Entwurf einer Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibungstitel:** *„Pilotprojekt: Konzeption und prototypische Umsetzung eines datenschutzkonformen KI-Suchassistenten für das Baurechtsamt Musterstadt“*  
**Auftraggeber:** Stadt Musterstadt – Referat für Digitalisierung  
**Bieterin:** Jarvis GmbH  

---

### 1. Verständnis der Ausgangslage & Zielsetzung
Die Stadt Musterstadt beabsichtigt, die Recherche in umfangreichen historischen Bebauungsplänen, Ratsbeschlüssen und Baurechtsvorschriften für Fachkräfte zu beschleunigen. 
* **Herausforderung:** Heterogene Dateiformate (gescannte PDFs, Flurkarten, Textdateien) und strikte Vorgaben bezüglich Datenschutz (keine Abflüsse an Dritte) sowie Halluzinationsrisiken generativer Systeme.
* **Ziel des Pilotprojekts:** Bereitstellung eines funktionstüchtigen Prototyps (RAG-basiert), der Quellenbelege direkt verlinkt, innerhalb von 12 Wochen evaluiert wird und von bis zu 25 Mitarbeitenden getestet werden kann.

### 2. Technisches Lösungskonzept
* **Architektur:** 
  * Dokumentenverarbeitung über OCR-Pipeline mit Tabellenerkennung.
  * Lokales bzw. souveränes Embedding-Modell, Speicherung in DSGVO-konformer Vektordatenbank (z. B. Qdrant / PostgreSQL pgvector auf deutscher Gov-Cloud-Infrastruktur).
  * Anbindung an ein quelloffenes, in Deutschland gehostetes Sprachmodell (z. B. deutsches Open-Weights-Modell via zertifiziertem Rechenzentrum).
* **Funktionsweise:** 
  * Mitarbeiter stellen Fragen in natürlicher Sprache.
  * System antwortet mit präzisen Textstellen inklusive Quellendokument, Seitenzahl und Konfidenzwert.
  * Keine Speicherung von Prompts zu Trainingszwecken.
* **Schnittstellen:** Bereitstellung über ein intuitives Web-Frontend mit Anbindung an das behördliche Single-Sign-On (SSO / SAML 2.0).

### 3. Zeit- und Meilensteinplan (Laufzeit: 12 Wochen)

| Phase | Zeitraum | Inhalt / Meilenstein |
| :--- | :--- | :--- |
| **M1: Kick-off & Ingestion** | Woche 1–3 | Datenübergabe Testdatensatz, Aufbau Daten-Pipeline, Datenschutz-Freigabe |
| **M2: Prototyp & Evaluation** | Woche 4–7 | Bereitstellung Alpha-System, Prompt-Tuning, Blindtest mit 50 Testfragen |
| **M3: Pilotbetrieb** | Woche 8–10 | Freigabe für 25 Tester im Amt, Schulung der Fachanwender, Feedback-Schleife |
| **M4: Abschlussbericht** | Woche 11–12 | Auswertung KPI (Genauigkeit, Zeiteinsparung), Handlungsempfehlung für Rollout |

### 4. Preisrahmen & Vergütungsstruktur (Festpreisangebot Pilot)

*Alle Preise zzgl. gesetzlicher USt.*

* **Initiales Setup & Pipeline-Implementierung:** 14.500 €
* **Modell-Integration, RAG-Optimierung & Frontend-Setup:** 16.000 €
* **Pilotbetrieb-Betreuung, Schulung & Auswertung:** 8.500 €
* **Infrastruktur/Compute (Hosting in zertifiziertem DE-Rechenzentrum für 3 Monate):** ca. 1.800 € (nach Aufwand)
* **Gesamtbudgetrahmen Pilotphase:** **39.000 € – 40.800 € netto**

---

## 4. Checkliste: Was benötigt eine GmbH zur Portal-Registrierung?

Bevor Angebote eingereicht werden können, müssen die Formalia auf den Portalen vollständig hinterlegt sein:

### A. Technische & Administrative Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto (Organisationszertifikat):** Zunehmend zwingender Standard für Bundes- und Landesportale zur sicheren Authentifizierung.
- [ ] **Signaturmittel:** Je nach Vergabeform mind. fortgeschrittene, teils qualifizierte elektronische Signatur (qeS) für die Angebotsabgabe erforderlich.
- [ ] **Bietertool-Software:** Installation systemspezifischer Softwarekomponenten (z. B. Bieter-Client der e-Vergabe oder Desktop-Client bei bestimmten Plattformen).

### B. Gesellschafts- und Steuerunterlagen
- [ ] **Aktueller Handelsregisterauszug (HRB):** Nicht älter als 3–6 Monate.
- [ ] **Gewerbeanmeldung / Ummeldung.**
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung des Finanzamts:** Bestätigung, dass keine Steuerrückstände vorliegen (Gültigkeit i. d. R. 3 Monate).
- [ ] **Bescheinigung in Steuersachen / Nachweis USt-IdNr.**

### C. Sozialversicherungs- und Arbeitsrechtliche Nachweise
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis der ordnungsgemäßen Beitragszahlung zur gesetzlichen Unfallversicherung.
- [ ] **Krankenkassen-Unbedenklichkeitsbescheinigungen:** Von allen gesetzlichen Krankenkassen, bei denen Mitarbeiter gemeldet sind (Alternativ: Bescheinigung des Steuerberaters/Lohnbüros über Beitragsabführung).
- [ ] **Erklärung zur Einhaltung des Mindestlohngesetzes (MiLoG)** und ggf. landesspezifischer Tariftreue- und Vergabegesetze.

### D. Betriebliche Nachweise & Kompetenzen
- [ ] **Betriebs- und Vermögensschadens-Haftpflichtversicherung:** Bestätigung der Versicherung über Deckungssummen (Personen-, Sach- und insb. IT-Vermögensschäden).
- [ ] **Eigenerklärungen zum Nichtvorliegen von Ausschlussgründen:** (z. B. §§ 123, 124 GWB – keine Insolvenz, keine schweren Verfehlungen, keine Geldwäsche).
- [ ] **Erarbeitetes Referenzprofil:** Projektbeschreibungen bisheriger KI-/Softwareprojekte inklusive Nennung von Ansprechpartnern und Volumina.
- [ ] *(Optional, aber empfehlenswert):* Eintragung in die **Präqualifikationsdatenbank (AVPQ / PQ-VOL)** der IHKs, um viele Einzelnachweise durch ein Zertifikat zu ersetzen.

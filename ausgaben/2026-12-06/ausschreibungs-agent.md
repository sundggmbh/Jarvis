# Arbeitsprobe: ausschreibungs-agent

# Internes Briefing & Arbeitsprobe: Öffentliche Ausschreibungen

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Entwurf / Recherche (Keine finale Abgabe von Angeboten)  
**Ziel:** Evaluierung des Vergabemarkts für KI-Dienstleistungen und Aufbau standardisierter Akquiseprozesse.

---

## 1. Fünf typische Portale für öffentliche Ausschreibungen in Deutschland

| Portal | Betreiber / Ebene | Typische Beschaffungen / Relevanz |
| :--- | :--- | :--- |
| **1. e-Vergabe des Bundes** (`evergabe-online.de`) | Beschaffungsamt des BMI / Bund | Zentrale Plattform für Bundesministerien, Bundesämter und Bundeswehr. Häufig Vergaben von Rahmenverträgen und IT-Dienstleistungen. |
| **2. TED (Tenders Electronic Daily)** (`ted.europa.eu`) | Amt für Veröffentlichungen der EU | EU-weite Ausschreibungen ab Überschreiten der Schwellenwerte (z. B. IT-Dienstleistungen ab 221.000 € für klassische öffentliche Auftraggeber; *Hinweis: Schwellenwerte werden turnusmäßig angepasst*). |
| **3. DTVP (Deutsches Vergabeportal)** (`dtvp.de`) | Regional / Kommunal / Länder | Sehr hohe Dichte an kommunalen Auftraggebern, Landesbehörden und Stadtwerken. Ideal für mittelgroße und regionale KI-Pilotprojekte. |
| **4. Auftragsberatungsstellen / Landesspezifische Portale** (z. B. `vergabe.nrw.de`, `auftraege.bayern.de`) | Einzelne Bundesländer | Plattformen der Bundesländer für landeseigene Behörden, Universitäten und Landesbetriebe; wichtig für Vergaben unterhalb der EU-Schwellenwerte. |
| **5. subreport ELViS** (`subreport.de`) | Bund, Länder, Kommunen, Energieversorger | Breites Feld privater und öffentlich-rechtlicher Auftraggeber, insbesondere Kommunen, Schulen und öffentliche Träger. |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

Für eine junge oder kleine GmbH sind Großaufträge (hohe Mindestumsatzanforderungen, jahrelange Referenzen) meist unerreichbar. Folgende drei Nischen bieten realistische Zuschlagschancen:

### A. Machbarkeitsstudien & KI-Readiness-Analysen
* **Beispiel:** Konzeptionelle Voruntersuchung zur Automatisierung von Bürgerservices oder Aktenanalysen mittels LLMs.
* **Begründung:** 
  * Meist unterhalb der EU-Schwellenwerte (oft als Direktauftrag oder Verhandlungsvergabe ohne Teilnahmewettbewerb vergeben).
  * Behörden suchen Orientierung bei Datenschutz, DSGVO und Cloud vs. On-Premises. 
  * Der Schwerpunkt liegt auf aktuellem Fachwissen und Agilität statt auf Firmengröße.

### B. Prototyping / MVP für dokumentenbasierte Prozesse (RAG-Systeme)
* **Beispiel:** Entwicklung eines DSGVO-konformen Wissensassistenten für Bauvorschriften, Kommunalarchive oder Satzungen.
* **Begründung:** 
  * Klar umrissener Leistungsgegenstand (Proof-of-Concept, 3 bis 6 Monate Laufzeit).
  * Große Systemhäuser bieten oft standardisierte, teure Enterprise-Suites an, die für kleinere Fachbereiche überdimensioniert sind. Eine kleine GmbH kann hier mit maßgeschneiderten Open-Source-LLM-Lösungen punkten.

### C. Automatisierte Datenextraktion & -strukturierung
* **Beispiel:** Intelligente OCR- und NLP-Extraktion von Daten aus Altakten, Förderanträgen oder Rechnungsbelegen.
* **Begründung:** 
  * Das Problem ist akut (Digitalisierungsschulden der Verwaltung nach OZG – Onlinezugangsgesetz).
  * Klare Bewertungskriterien (Genauigkeit, Verarbeitungsgeschwindigkeit, Datensicherheit), bei denen moderne KI-Architekturen herkömmliche Regelsysteme schlagen.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Pilotprojekt: Konzeption und Implementierung eines DSGVO-konformen KI-Assistenten zur internen Recherche in Verwaltungsvorschriften“*  
**Auftraggeber:** Amt für Digitalisierung der Modellkommune X  
**Bieter:** Jarvis GmbH  

```
+-----------------------------------------------------------------------------+
|                           ANGEBOTS-SKIZZE                                   |
+-----------------------------------------------------------------------------+
```

### 3.1 Verständnis der Aufgabenstellung
Die Verwaltung der Modellkommune X steht vor der Herausforderung, dass Fachangestellte erhebliche Arbeitszeit für das manuelle Suchen und Querlesen von Satzungen, Verordnungen und Richtlinien aufwenden. 

**Kernziele:**
* Bereitstellung einer semantischen KI-Suche mit Quellenbelegen („Chat mit der Verwaltungsvorschrift“).
* Keine Weitergabe sensibler Daten an US-Cloudanbieter ohne DSGVO-Garantien (Anforderung: Souveräner Betrieb via Self-Hosted Open-Source-Modell oder zertifiziertem EU-Rechenzentrum).
* Schnelle Einsatzfähigkeit ohne Eingriff in Kern-Fachanwendungen.

### 3.2 Lösungskonzept
* **Architektur:** Retrieval-Augmented Generation (RAG). Dokumente werden lokal vektorisiert (z. B. Qdrant / pgvector) und über ein Open-Source-LLM (z. B. Mistral- oder Llama-basiert auf Servern im deutschen Rechenzentrum) abgefragt.
* **Sicherheit & Datenschutz:**
  * Rollen- und Rechtekonzept (RBAC).
  * Vollständige Protokollierung und Halluzinationsbremse durch strikte Prompt-Constraints und verpflichtende Quellenverweise.
* **Lieferumfang:**
  1. Containerisiertes System (Docker / Kubernetes-ready).
  2. Schlankes Web-UI für Fachanwender.
  3. Administrations-Dashboard für Daten-Uploads und Re-Indizierung.

### 3.3 Vorgehens- und Zeitplan (Laufzeit: 10 Wochen)

```
Woche 01 - 02: [Phase 1: Anforderungsanalyse, Datenaufnahme & Sicherheitskonzept]
Woche 03 - 06: [Phase 2: Aufbau Pipeline (Embedding, Chunking) & Modellintegration]
Woche 07 - 08: [Phase 3: Testbetrieb mit 15 Pilotnutzern & Feinjustierung]
Woche 09 - 10: [Phase 4: Schulung, Abschlussdokumentation & Übergabe]
```

### 3.4 Preisrahmen (Festpreismodell)
* **Phase 1 (Konzeption & Setup):** 6.500 €  
* **Phase 2 (Implementierung MVP):** 16.000 €  
* **Phase 3 (Pilotierung & Evaluierung):** 5.500 €  
* **Phase 4 (Deployment & Übergabe):** 4.000 €  
* **Gesamtpreis (netto):** **32.000 €** *(zzgl. gesetzl. USt.)*  
* *Optionaler Support & Wartung (nach Abnahme):* 950 € / Monat.

---

## 4. Checkliste: Was benötigt die Jarvis GmbH zur Registrierung & Teilnahme?

Um handlungsfähig zu sein, wenn relevante Ausschreibungen erscheinen, müssen folgende Voraussetzungen proaktiv vorliegen:

### A. Technische & Digitale Identifikation
- [ ] **ELSTER-Unternehmenskonto (Mein Unternehmenskonto - MUK):** Notwendig für den Login auf modernen Vergabeplattformen und staatlichen Portalen.
- [ ] **Elektronische Signatur:** Mindestens eine fortgeschrittene, besser eine **qualifizierte elektronische Signatur (qeS)** für Geschäftsführer / Prokuristen (z. B. via Signaturkarte oder Fernsignatur wie D-Trust), da Angebote sonst formal ausgeschlossen werden können.
- [ ] **Bietertools:** Installation und Funktionstest der Bietertools (z. B. *e-Vergabe Bietertool*, *GovDataClient* o. ä., teils Java-basiert).

### B. Rechtliche & Formale Basisdaten
- [ ] **Handelsregisterauszug (aktuell):** Nicht älter als 3 bis 6 Monate.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung.**
- [ ] **Umsatzsteuer-Identifikationsnummer (USt-IdNr.).**
- [ ] **EUID / DUNS-Nummer:** Hilfreich für internationale und EU-Ausschreibungen.

### C. Nachweise & Unbedenklichkeitsbescheinigungen (turnusmäßig zu erneuern)
- [ ] **Bescheinigung in Steuersachen (Finanzamt):** Bestätigung, dass keine Steuerschulden vorliegen.
- [ ] **Unbedenklichkeitsbescheinigung der Krankenkassen:** Von den Krankenkassen, bei denen die meisten Mitarbeiter versichert sind.
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über ordnungsgemäße Beitragszahlung (z. B. BG ETEM).
- [ ] **Gewerbezentralregisterauszug:** Für das Unternehmen und die vertretungsberechtigten Personen.

### D. Versicherungs- & Eignungsnachweise
- [ ] **Betriebs- & IT-Haftpflichtversicherung:** Police über branchenübliche Deckungssummen (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 500.000 € bis 1 Mio. € für Vermögensschäden).
- [ ] **Standardisierte Eigenerklärungen vorbereiten:**
  * Ausschlussgründe nach §§ 123, 124 GWB (Gleichbehandlung, keine schweren Verfehlungen).
  * Einhaltung des Mindestlohngesetzes (MiLoG) bzw. Tariftreuegesetze der Länder.
  * Russland-Sanktionen (Erklärung gem. VO (EU) Nr. 833/2014 Art. 5k).

### E. Strategischer Vorteil (Optional, aber empfohlen)
- [ ] **AVPQ-Zertifizierung (Amtliches Verzeichnis präqualifizierter Unternehmen):** Hinterlegung aller Standardnachweise bei der IHK. Ersetzt bei Teilnahmen viele Einzelbescheinigungen durch eine Zertifikatsnummer.

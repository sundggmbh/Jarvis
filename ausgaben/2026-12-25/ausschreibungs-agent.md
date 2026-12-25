# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Monitoring & Angebotskonzeption
**Rolle:** Ausschreibungs-Agent der Jarvis GmbH  
**Status:** Internes Arbeitsdokument / Recherche & Skizzierung (Keine rechtsverbindliche Angebotsabgabe)

---

### Hinweis zur Rolle & Richtlinie
Als Ausschreibungs-Agent der Jarvis GmbH dient dieses Dokument ausschließlich der **Vorbereitung, Marktsondierung und internen Entscheidungsfindung**. Es erfolgt **keine** eigenständige Abgabe von Angeboten auf Vergabeplattformen. Alle Preis- und Konzeptangaben sind Richtwerte und bedürfen der finalen Freigabe durch die Geschäftsführung.

---

## 1. Fünf typische Vergabeportale in Deutschland

| Portal | Ebene / Betreiber | Beschreibung & Relevanz für Jarvis GmbH |
| :--- | :--- | :--- |
| **1. e-Vergabe des Bundes** (`evergabe-online.de`) | Bund / Beschaffungsamt des BMI | Zentrale Plattform für Bundesbehörden (Ministerien, Bundesämter). Hohes Volumen, oft Rahmenverträge für IT-Dienstleistungen. |
| **2. bund.de – Verwaltung Online** (`bund.de`) | Bund / Länder / Kommunen | Aggregiert Ausschreibungen aller Ebenen. Dient als Metasuchmaschine für Bekanntmachungen im gesamten Bundesgebiet. |
| **3. TED (Tenders Electronic Daily)** (`ted.europa.eu`) | EU-weit (inkl. Deutschland) | Gesetzlich vorgeschrieben für Vergaben oberhalb der EU-Schwellenwerte (z. B. IT-Dienstleistungen ab 221.000 € für klassische öffentliche Auftraggeber; *Hinweis: Schwellenwerte ändern sich turnusmäßig alle 2 Jahre*). |
| **4. Landesvergabeportale** (z. B. `vergabe.nrw.de`, `vergabe.hessen.de`, `auftraege.bayern.de`) | Bundesländer & deren Kommunen | Fokus auf Landesministerien, Universitäten, Landesbetriebe und angeschlossene Kommunalverwaltungen. Ideal für regionale Mittelstandsaufträge. |
| **5. Deutsches Vergabeportal (DTVP)** (`dtvp.de`) / **Subreport ELViS** (`subreport.de`) | Kommunen, Zweckverbände, Stadtwerke | Weit verbreitete privatwirtschaftliche E-Vergabe-Dienstleister für kleinere und mittlere Kommunen, Landkreise und kommunale Eigenbetriebe. |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

Für eine kleine GmbH sind Großausschreibungen (z. B. 5-jährige IT-Rahmenverträge mit Millionenumsatz) meist durch Eignungskriterien (Mindestjahresumsatz, 10+ Referenzen) versperrt. Folgende Nischen bieten die besten Zuschlagschancen:

### Auftragsart A: Machbarkeitsstudien & Proof of Concepts (PoC) für generative KI
* **Beispiel:** *„Erstellung einer Machbarkeitsstudie zur Einführung eines DSGVO-konformen Sprachmodells im Bürgerservice der Stadt XY“.*
* **Begründung:** Öffentliche Auftraggeber müssen den KI-Einsatz vor großen Rollouts evaluieren. Diese Aufträge liegen oft im Unterschwellenbereich (Verhandlungsvergabe oder beschränkte Ausschreibung). Hier punkten Agilität, Innovationsgrad und Methodik einer spezialisierten Boutique-GmbH stärker als formale Unternehmensgröße.

### Auftragsart B: KI-gestützte Dokumentenanalyse & Aktenextraktion
* **Beispiel:** *„Entwicklung einer KI-Pipeline zur automatischen Texterkennung, Klassifizierung und Metadaten-Extraktion für historische Bauakten“.*
* **Begründung:** Kommunale Verwaltungen und Landesarchive stehen vor massiven Digitalisierungsstaus. Standard-OCR greift oft zu kurz. Spezialisierte Lösungen (OCR + Named Entity Recognition + LLM-Strukturierung) lösen ein konkretes Problem, ohne dass ein vollständiger IT-Dienstleister für den Betrieb der gesamten Behörden-IT benötigt wird.

### Auftragsart C: KI-Readiness, Prompt-Engineering & Inhouse-Schulungen
* **Beispiel:** *„Konzeption und Durchführung von Qualifizierungsmaßnahmen zum sicheren Einsatz von KI-Tools am Arbeitsplatz für Mitarbeitende eines Landkreises“.*
* **Begründung:** Geringes Haftungsrisiko, keine komplexe IT-Infrastruktur-Integration erforderlich. Die Vergabe erfolgt primär über Trainerprofile, CVs und didaktische Konzepte. Sehr gute Marge und Eintrittskarte für spätere Implementierungsprojekte.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Entwicklung und Pilotierung eines datenschutzkonformen RAG-Systems (Retrieval-Augmented Generation) zur internen Wissensrecherche in Richtlinien und Verwaltungsvorschriften für das Bauordnungsamt Musterstadt“*

### 3.1. Verständnis der Aufgabenstellung
Die Sachbearbeitenden des Bauordnungsamts verbringen signifikante Arbeitszeit mit der manuellen Suche in teils widersprüchlichen Vorschriften (Landesbauordnung, Bebauungspläne, interne Erlasse). Ziel ist es, eine KI-gestützte Such- und Antwortplattform bereitzustellen, die:
- Antworten auf Fachfragen generiert und **zwingend mit Quellnachweisen (Absatz/Seite)** belegt (Halluzinationsvermeidung).
- Ausschließlich auf **freigegebenen Dokumentenbeständen** operiert.
- Vollständig den Anforderungen der **DSGVO** und des **BSI-Grundschutzes** (On-Premises oder souveräne Behörden-Cloud) entspricht.

### 3.2. Technischer Lösungsvorschlag
1. **Architektur:**
   * **Ingestion Pipeline:** Automatisierter Parser für PDF-, Word- und Scan-Dokumente inkl. Chunking-Strategie für juristische Fachtexte.
   * **Retrieval-Schicht:** Open-Source-Vektordatenbank (z. B. Qdrant / pgvector) kombiniert mit hybrider Suche (Keyword/BM25 + Dense Retrieval).
   * **Modell-Integration:** Anbindung eines lokal gehosteten Open-Source-LLMs (z. B. Mixtral/Llama-3-Derivat im behördeneigenen Rechenzentrum) oder über DSGVO-konforme Enterprise-Endpoints (z. B. zertifizierte EU-Cloud).
2. **Benutzeroberfläche:**
   * Schlanke Web-Oberfläche mit Chat- und Suchmaske, Rollen-/Rechtesystem und direktem Link zum Originaldokument.
3. **Datenschutz & Sicherheit:**
   * Kein Abfluss von Prompts oder Trainingsdaten an Dritte; Zero-Retention-Policy.

### 3.3. Zeitplan & Meilensteine (12 Wochen Gesamtzeitraum)

```
Woche 1-2:   [M1] Anforderungsanalyse, Bereitstellung Testdaten & Infrastruktur-Setup
Woche 3-6:   [M2] Entwicklung Ingestion-Pipeline & Retrieval-System (Prototyp)
Woche 7-9:   [M3] UI-Integration, Reranking & Feinschliff Guardrails (Präzisionsoptimierung)
Woche 10-11: [M4] Testbetrieb / Pilotgruppe (15 Anwender), Feedback-Iterationen
Woche 12:    [M5] Sicherheitsabnahme, Übergabe Dokumentation, Schulung & Projektabschluss
```

### 3.4. Preisrahmen (Kostenschätzung netto)

| Position | Aufwand | Tagessatz | Gesamtpreis |
| :--- | :--- | :--- | :--- |
| **Konzeption, Architektur & Datenschutzkonzept** | 5 PT | 1.300 € | 6.500 € |
| **Entwicklung Datenpipeline, Vektor-DB & LLM-Anbindung** | 16 PT | 1.300 € | 20.800 € |
| **UI-Anpassung, Rollenmodell & Integration** | 7 PT | 1.100 € | 7.700 € |
| **Testing, Pilotevaluation & Dokumentation** | 4 PT | 1.100 € | 4.400 € |
| **Abschlussschulung (2 Workshops à 4h)** | Pauschal | – | 2.500 € |
| **GESAMT (netto, zzgl. USt.)** | **32 PT** | | **41.900 €** |

---

## 4. Checkliste: Registrierungs- & Eignungsvoraussetzungen für die Jarvis GmbH

Bevor konkrete Angebote abgegeben werden können, müssen die formalen Bietervoraussetzungen geschaffen sein:

### A. Unternehmensdaten & Stammdaten
- [ ] **Handelsregisterauszug (HRB):** Aktuell (nicht älter als 3–6 Monate).
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Aktuelle Bestätigung der Stadt/Gemeinde.
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:**
  - [ ] Vom zuständigen Finanzamt.
  - [ ] Von der Stadt/Gemeinde (Gewerbesteuer).
- [ ] **Unbedenklichkeitsbescheinigung der Sozialversicherungsträger:**
  - [ ] Krankenkassen (von allen Kassen, bei denen Mitarbeitende gemeldet sind).
  - [ ] Berufsgenossenschaft (BG).
- [ ] **Eintrag ins Wettbewerbsregister:** Nachweis der Zuverlässigkeit (wird meist durch die Vergabestelle abgefragt, Selbsterklärung bereithalten).

### B. Technische & Formale Portal-Infrastruktur
- [ ] **Unternehmenskonto (ELSTER):** Mittlerweile Standard für den Login auf Bund- und Länderplattformen.
- [ ] **Elektronische Signatur:**
  - [ ] Je nach Vergabeform reicht Textform (§ 126b BGB), bei höheren Anforderungen wird eine **fortgeschrittene** oder **qualifizierte elektronische Signatur (qeS)** benötigt.
- [ ] **Bietertools installiert:** z. B. *Bieter-Cockpit* (für e-Vergabe / DTVP) auf den Rechnern der Verantwortlichen eingerichtet und getestet.

### C. Nachweise zur Leistungsfähigkeit (Bewerberprofil)
- [ ] **Betriebshaftpflichtversicherung:** Deckungszusage über übliche Mindestsummen (oft: 2–3 Mio. € für Personen-/Sachschäden, 500k–1 Mio. € für Vermögensschäden).
- [ ] **Mitarbeiterprofile (CVs):** Anonymisierte und nicht-anonymisierte Profile der Schlüsselpersonen mit Zertifikaten (z. B. Datenschutz, Cloud-Architektur, Scrum).
- [ ] **Referenzliste:** Mindestens 2–3 projektnahe Referenzen (Kunde, Projektinhalt, Volumen, Ansprechpartner) – bei Neu-GmbH ggf. Erfahrung der Gründer/Mitarbeiter aus Vorprojekten darlegen.
- [ ] **Erklärungen zur Tariftreue & Mindestlohn:** Standardisierte Eigenerklärungen (gem. Mindestlohngesetz bzw. Landestariftreuegesetzen) vorbereiten.

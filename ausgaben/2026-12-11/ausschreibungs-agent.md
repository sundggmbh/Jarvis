# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Recherche & Angebotsvorbereitung

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Arbeitsentwurf / Rechercheergebnis (Keine rechtsverbindliche Angebotsabgabe)  
**Hinweis zur Datenaktualität:** Portale, Vergabeplattformen und Formblätter unterliegen stetigen gesetzlichen und technischen Anpassungen (z. B. Umstellung auf eForms). Details sind vor einer konkreten Teilnahme am jeweiligen Portal zu verifizieren.

---

## 1. Top 5 Portale für öffentliche Ausschreibungen in Deutschland

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * *Fokus:* Zentrale Vergabeplattform von Bundesministerien und nachgeordneten Bundesbehörden (z. B. Beschaffungsamt des BMI, Bundeswehr, Bundesagentur für Arbeit).
   * *Relevanz für uns:* Sehr hohe Auftragsvolumina; häufig Rahmenverträge und IT-Projekte.

2. **Bund.de (`service.bund.de` / Rubrik Ausschreibungen)**
   * *Fokus:* Zentrales Dienstleistungsportal des Bundes, bündelt Ausschreibungen aus Bund, Ländern und teils Kommunen.
   * *Relevanz für uns:* Gute Einstiegsübersicht für die tägliche Recherche, verlinkt oft auf die eigentlichen Vergabeportale.

3. **TED – Tenders Electronic Daily (`ted.europa.eu`)**
   * *Fokus:* EU-weite Vergaben oberhalb der EU-Schwellenwerte (für Dienstleistungen im IT-Bereich meist ab ca. 221.000 EUR bzw. 143.000 EUR für zentrale Bundesbehörden – *Schwellenwerte variieren je nach Zweijahreszyklus*).
   * *Relevanz für uns:* Wichtig für das Monitoring größerer Konsortialaufträge oder Nachunternehmer-Chancen.

4. **Vergabemarktplatz NRW / Plattformen der Bundesländer (z. B. `vergabe.nrw`, `vergabe.bayern.de`, `had.de`)**
   * *Fokus:* Landes- und Kommunalverwaltungen der jeweiligen Bundesländer.
   * *Relevanz für uns:* Hier finden sich kleinere IT-Aufträge und Pilotprojekte von Kommunen und Landesämtern, die unterhalb der EU-Schwellenwerte vergeben werden (Unterschwellenvergabe) und ideal für ein agiles KMU sind.

5. **Deutsches Ausschreibungsblatt / Subreport (`deutsches-ausschreibungsblatt.de` / `subreport.de`)**
   * *Fokus:* Private Aggregatoren und spezialisierte Vergabeplattformen mit breiter Abdeckung kommunaler Träger, Zweckverbände und Stadtwerke.
   * *Relevanz für uns:* Sehr guter Zugriff auf Ausschreibungen regionaler Versorger und mittelgroßer Städte.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

| Auftragsart | Typischer Umfang / Schwellenwert | Begründung & Erfolgschancen für Jarvis GmbH |
| :--- | :--- | :--- |
| **1. Machbarkeitsstudien & KI-Potenzialanalysen** | Oft Direktvergabe oder Verhandlungsvergabe ohne Teilnahmewettbewerb (< 25.000 – 100.000 EUR) | **Geringe Hürden:** Behörden müssen Bedarfe vor Großprojekten erst definieren. Hier zählt nicht Unternehmensgröße, sondern methodische Expertise und Geschwindigkeit. Ideal als Türöffner für Folgeprojekte. |
| **2. DSGVO-konforme RAG-Systeme für Archive & Bürgerberatung** | Typischerweise Unterschwellenvergabe (50.000 – 150.000 EUR) oder Losvergabe | **Agilitätsvorteil:** Mittelgroße Städte suchen oft Spezialisten, die Open-Source-LLMs lokal (On-Premises oder in kommunalen Rechenzentren) anbinden. Großkonzerne sind hier oft zu träge oder bieten nur US-Cloud-Lösungen an. |
| **3. Automatisierte Dokumentenextraktion / OCR-Pipeline** | Meist Pilotprojekte oder Fachverfahrenserweiterungen (30.000 – 80.000 EUR) | **Fokussierter Scope:** Klare Erfolgsparameter (Genauigkeit, Durchlaufzeit). Ein kleines Spezialistenteam kann durch moderne Transformer-Modelle Standardlösungen großer Alt-Anbieter schlagen. |

---

## 3. Fiktive Angebots-Skizze

**Fiktiver Auftrag:** *„Pilotprojekt: Implementierung eines KI-gestützten Recherche-Assistenten (RAG) für das Bau- und Satzungsarchiv der Stadt Musterhausen“*

### 3.1. Verständnis der Aufgabenstellung
Die Stadtverwaltung Musterhausen steht vor der Herausforderung, dass Satzungen, Bebauungspläne und historische Beschlüsse über heterogene PDF-Bestände verteilt sind. Die manuelle Recherche bindet qualifizierte Personalkapazitäten.  
Ziel des Vorhabens ist die Realisierung eines datenschutzkonformen internen KI-Assistenten (Retrieval-Augmented Generation), der Mitarbeitenden via Weboberfläche fundierte Antworten inklusive Quellverweisen auf kommunale Dokumente liefert, ohne dass Daten unkontrolliert an Drittanbieter abfließen.

### 3.2. Technische & fachliche Lösung
* **Architektur:** On-Premises- oder Private-Cloud-Installation im Rechenzentrum des kommunalen IT-Dienstleisters (DSGVO- und BSI-konform).
* **Datenpipeline:** Automatisierte OCR-Vorverarbeitung, semantisches Chunking und Vektorisierung via Open-Source-Embedding-Modellen (z. B. BAAI/BGE oder europäische Alternativen).
* **Vektor-Datenbank:** Qdrant oder pgvector (PostgreSQL) zur performanten Speicherung und Suche.
* **LLM-Inferenz:** Lokales Open-Weight-Modell (z. B. Mistral / Llama-3-Derivate mit optimierter deutscher Sprachkompetenz) mit striktem Prompt-Design zur Verhinderung von Halluzinationen (Zitierpflicht).
* **Benutzeroberfläche:** Schlankes, barrierearmes Web-Frontend mit Authentifizierung (SAML/LDAP-Anbindung) und rollenbasierter Zugriffskontrolle (RBAC).

### 3.3. Zeitplan (Gesamtlaufzeit: 14 Wochen)

```
[Woche 01-02] Anforderungsanalyse & IT-Sicherheitsabstimmung
[Woche 03-05] Aufbau Datenpipeline & Vector Database (Ingestion)
[Woche 06-08] Modell-Setup & Feinschliff des Retrieval-Systems (RAG)
[Woche 09-11] Frontend-Integration & Testbetrieb mit Fokusgruppe
[Woche 12-13] Mitarbeiterschulung & Dokumentation
[Woche 14]    Abnahme & Übergabe in den Regelbetrieb
```

### 3.4. Preisrahmen (Kalkulationsansatz)
*Hinweis: Nettopreise zzgl. gesetzlicher USt.*

* **Phase 1: Konzeption & IT-Sicherheitskonzept:** ca. 8 PT á 1.100 € = 8.800 €
* **Phase 2: Datenintegration, OCR & Vektordatenbank:** ca. 18 PT á 1.100 € = 19.800 €
* **Phase 3: RAG-Pipeline, UI & Schnittstellen:** ca. 22 PT á 1.100 € = 24.200 €
* **Phase 4: Testing, Dokumentation & Schulung:** ca. 8 PT á 1.100 € = 8.800 €
* **Gesamt-Dienstleistungsrahmen:** **61.600 €** *(Hardware/Infrastruktur wird bauseits durch die Stadt gestellt)*

---

## 4. Checkliste: Was benötigt die Jarvis GmbH zur Registrierung auf Vergabeportalen?

### A. Unternehmensdaten & Formelles
- [ ] **Aktueller Handelsregisterauszug (HRB):** Nicht älter als 3 bis 6 Monate.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Nachweis der Betriebsstätte.
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:** Ausgestellt vom zuständigen Finanzamt.
- [ ] **Unbedenklichkeitsbescheinigungen der Sozialkassen:** Bescheinigungen der Krankenkassen über fristgerechte Beitragsabführung (mindestens für die Mehrheit der Beschäftigten).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis der Mitgliedschaft und Beitragszahlung (z. B. BG ETEM).
- [ ] **Auszug aus dem Gewerbezentralregister:** Zur Vorlage bei Behörden gem. § 150 Abs. 5 GewO.

### B. Technische Voraussetzungen & Bieter-Accounts
- [ ] **Organisationskonto / Unternehmenskonto (BundID / Elster):** Viele Plattformen verlangen die Authentifizierung via ELSTER-Unternehmenskonto.
- [ ] **Signaturmittel:** 
  - Meist reicht heute die reine elektronische Textform nach § 126b BGB.
  - Für sicherheitskritische oder EU-Vergaben: **Fortgeschrittene oder Qualifizierte Elektronische Signatur (QES)** (z. B. via Signaturkarte/D-Trust oder Fernsignatur).
- [ ] **Plattform-Software:** Installation lokaler Bieterassistenten (z. B. *Bieter-Client* des Beschaffungsamts / AI-VergabeManager), sofern vom Portal vorgegeben.

### C. Nachweise für Eignung & Leistungsfähigkeit (Vorbereitung für die "Bietereignung")
- [ ] **Betriebshaftpflichtversicherung:** Bestätigung des Versicherers mit adäquater Deckungssumme für Vermögens- und IT-Schäden (üblich: mind. 1,5 bis 3 Mio. EUR pauschal).
- [ ] **Referenzliste (mind. 2–3 Referenzen):** Ähnliche Leistungen der letzten 3 Jahre inkl. Ansprechpartner, Auftragsvolumen und Kurzbeschreibung.
- [ ] **Eigenerklärungen (Standardformulare):** Vorbereitetes Archiv zu:
  - Erklärung zum Nichtvorliegen von Ausschlussgründen (§§ 123, 124 GWB).
  - Erklärung zur Einhaltung des Mindestlohngesetzes (MiLoG).
  - Sanktionserklärungen (z. B. EU-Russland-Sanktionen).

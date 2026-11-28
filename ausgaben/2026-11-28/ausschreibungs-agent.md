# Arbeitsprobe: ausschreibungs-agent

# Internes Dossier: Öffentliche Ausschreibungen & KI-Dienstleistungen
**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Nur Recherche- und Entwurfsebene (Keine finale Angebotsabgabe)  
**Hinweis zur Aktualität:** Plattformfunktionen, Formulare und Schwellenwerte basieren auf dem hinterlegten Wissensstand und unterliegen laufenden rechtlichen/technischen Anpassungen (im Einzelfall vor Verfahrensbeginn final zu verifizieren).

---

## 1. Fünf typische Vergabeportale in Deutschland

Für IT- und KI-Dienstleistungen relevante Plattformen auf Bundes-, Länder- und Kommunalebene:

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * *Fokus:* Zentrale Plattform der Bundesverwaltung (z. B. Beschaffungsamt des BMI, Bundesministerien, Bundeswehr, Bundesagenturen).
   * *Relevanz:* Sehr hohe Dichte an software- und beratungsbezogenen IT-Ausschreibungen.

2. **TED – Tenders Electronic Daily (`ted.europa.eu`)**
   * *Fokus:* Amtliche EU-weite Vergabeplattform für Ausschreibungen oberhalb der EU-Schwellenwerte (auch aus Deutschland).
   * *Relevanz:* Gesetzlich verpflichtend für Großaufträge; dient als Frühwarnsystem für strategische Marktbewegungen und Konsortialpartnerschaften.

3. **Deutsches Ausschreibungsblatt (`deutsches-ausschreibungsblatt.de`)**
   * *Fokus:* Überregionales, privates Bekanntmachungsorgan für Bund, Länder und Kommunen.
   * *Relevanz:* Aggregiert viele unterschwellige Ausschreibungen aus Städten, Landkreisen und Zweckverbänden.

4. **Vergabeportal NRW (`vergabe.nrw.de`) / Länderportale (z. B. Hessen, Bayern)**
   * *Fokus:* Landesbehörden, Hochschulen, Universitätskliniken und Landesbetriebe der jeweiligen Bundesländer.
   * *Relevanz:* Besonders Hochschulen und Landes-IT-Dienstleister (z. B. Dataport, IT.NRW) suchen vermehrt Pilotprojekte und Machbarkeitsstudien im KI-Bereich.

5. **subreport ELViS (`subreport.de`)**
   * *Fokus:* Weitverbreitete elektronische Vergabeplattform, stark genutzt von Kommunalverwaltungen, Stadtwerken und Verkehrsbetrieben.
   * *Relevanz:* Viele Aufträge für Prozessoptimierung, Dokumentenmanagement und Bürgerservice-Chatbots.

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

| Auftragsart | Typischer Umfang / Verfahren | Warum für die Jarvis GmbH gewinnbar? |
| :--- | :--- | :--- |
| **1. KI-Machbarkeitsstudie & Proof-of-Concept (PoC)** | Unterschwellenvergabe / Verhandlungsvergabe (ca. 25.000 – 60.000 €) | **Geringe Markteintrittshürde:** Öffentliche Auftraggeber testen KI-Einsatz oft in kleinen Pilotprojekten. Großkonzerne meiden diese Budgets wegen geringer Marge. Hier punkten wir mit Agilität, Fachexpertise und direkter Betreuung. |
| **2. Automatisierte Dokumenten- & Antragsverarbeitung (OCR / LLM / NLP)** | Beschränkte Ausschreibung oder Losvergabe (ca. 50.000 – 120.000 €) | **Spezialisierung schlägt Größe:** Typische Schmerzpunkte in Behörden (z. B. Förderanträge, Posteingang). Kleine Anbieter können mit Open-Source-Modellen (on-premise / DSGVO-konform) schneller maßgeschneiderte RAG-Pipelines liefern als träge Systemhäuser. |
| **3. KI-Schulungen, Leitfäden & Prompt-Engineering für Fachbereiche** | Rahmenvereinbarung / Direktauftrag (ca. 10.000 – 40.000 €) | **Referenzen über Personenprofil:** Bewertet werden Lebensläufe und Didaktik der Dozenten, nicht die Bilanzsumme des Unternehmens. Ideal, um Folgeaufträge und Vertrauen im öffentlichen Sektor aufzubauen. |

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Konzeption und Prototyping eines DSGVO-konformen KI-Bürgerassistenten für die Stadtverwaltung Musterstadt“*  
**Vergabenummer:** *MS-2024-IT-042 (Fiktiv)*

### 1. Verständnis der Aufgabenstellung
Die Stadtverwaltung Musterstadt beabsichtigt, den Bürgerservice durch eine automatisierte Auskunft für Standardanfragen (z. B. Personalausweisbeantragung, Ummeldung, Gebühren) zu entlasten. 
* **Kernherausforderung:** Strengste Einhaltung der DSGVO, kein Datenabfluss an Drittstaaten (Ausschluss standardmäßiger US-Cloud-APIs ohne Auftragsverarbeitung), Anbindung an bestehende Redaktionssysteme (z. B. OpenCivic / Service-Portal) sowie Vermeidung von Halluzinationen bei Rechtsauskünften.

### 2. Lösungskonzept
* **Architektur:** Implementierung einer Retrieval-Augmented Generation (RAG) Architektur.
* **Modellansatz:** Hosting eines europäischen bzw. quelloffenen Sprachmodells (z. B. Mixtral / Llama-3-Derivate auf zertifizierter BSI-C5-Cloud in Deutschland oder lokaler Behördeninfrastruktur).
* **Datenbasis:** Indexierung der Satzungen, Formulare und Webseiteninhalte der Stadt via Vektordatenbank.
* **Sicherheit:** Role-Based Access Control, Filterung von PII (Personally Identifiable Information) vor der Verarbeitung, Quellenangaben zu jeder Antwort zur manuellen Verifikation.

### 3. Phasen- und Zeitplan (Laufzeit: 10 Wochen)
* **Woche 1–2 (Initialisierung & Anforderungsanalyse):** Definition der Anwendungsfälle, Schnittstellenklärung, Datenschutz-Folgenabschätzung (DSFA-Check).
* **Woche 3–5 (Pipeline-Aufbau & Indexierung):** Aufsetzen der RAG-Architektur, Bereinigung und Vektorisierung der kommunalen Wissensdatenbank.
* **Woche 6–8 (MVP & Feedbackschleife):** Bereitstellung des Prototyps im geschützten Testbetrieb für ausgewählte Mitarbeiter des Bürgeramts; Prompt-Tuning.
* **Woche 9–10 (Abschlussbericht, Evaluation & Rollout-Roadmap):** Übergabe von Code, Dokumentation, BSI-Konformitätsbericht und Schulung der Redakteure.

### 4. Preisrahmen (Kalkulation Unterschwelle)
* *Senior KI-Consultant / Projektleitung:* 15 PT à 1.250 € = 18.750 €
* *KI-Engineer / Machine Learning Specialist:* 20 PT à 1.050 € = 21.000 €
* *Workshops, Dokumentation & Übergabe:* Pauschal 4.500 €
* **Gesamtpreis (netto): 44.250 €** *(zzgl. gesetzl. MwSt.)*

---

## 4. Checkliste: Was benötigt die Jarvis GmbH zur Registrierung auf Vergabeportalen?

### A. Rechtliche und formelle Nachweise (Bereithalten als PDF)
- [ ] **Aktueller Handelsregisterauszug (HRB):** Nicht älter als 3 bis 6 Monate.
- [ ] **Gewerbeanmeldung / -ummeldung:** Nachweis über den aktuellen Sitz und Gegenstand.
- [ ] **Gesellschafterliste:** Aktueller Stand gemäß Handelsregister.
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:** Ausgestellt durch das zuständige Finanzamt (Gültigkeit i. d. R. 3 Monate).
- [ ] **Unbedenklichkeitsbescheinigung der Sozialversicherung:** Von allen Krankenkassen, bei denen Mitarbeiter versichert sind.
- [ ] **Nachweis der Berufsgenossenschaft (BG):** Mitgliedsbescheinigung und Nachweis der Beitragsentrichtung (z. B. BG ETEM oder VBG).

### B. Wirtschaftliche & finanzielle Leistungsfähigkeit
- [ ] **Betriebs- & Vermögensschadenhaftpflicht:** Bestätigung des Versicherers mit Deckungssummen (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 1 Mio. € für echte Vermögensschäden).
- [ ] **Umsatzangaben:** Erklärung über den Gesamtumsatz sowie den spezifischen Umsatz im Tätigkeitsbereich der Ausschreibung (der letzten drei Geschäftsjahre; bei Neugründung: Gründungserklärung).

### C. Standard-Eigenerklärungen (Ausschreibungs-Compliance)
- [ ] Eigenerklärung zum **Nichtvorliegen von Ausschlussgründen** gem. §§ 123, 124 GWB (z. B. keine Insolvenz, keine schweren Verfehlungen, keine Geldwäsche).
- [ ] Verpflichtungserklärung zur Einhaltung des **Mindestlohngesetzes (MiLoG)** bzw. landesspezifischer Tariftreuegesetze.
- [ ] Erklärung zu **Sanktionen (z. B. Russland-Embargo)** gem. EU-Verordnung 833/2014.
- [ ] **DSGVO-Konformitätskonzept:** Basis-AVV-Vorlage (Auftragsverarbeitungsvertrag) und Dokumentation der TOM (Technisch-organisatorische Maßnahmen).

### D. Technische Zugangsvoraussetzungen
- [ ] **ELSTER-Unternehmenskonto / MUK (Mein Unternehmenskonto):** Zunehmend zwingend für die Authentifizierung auf Plattformen des Bundes und der Länder.
- [ ] **Elektronische Signatur:** Mindestens fortgeschrittene, besser **qualifizierte elektronische Signatur (QES)** (z. B. via D-Trust, Sign-ID oder USB-Token), falls Angebote signiert werden müssen (viele Plattformen erlauben mittlerweile die Textform nach § 126b BGB).
- [ ] **Bieter-Software:** Installation plattformspezifischer Clients (z. B. *Bieter-Client* des Beschaffungsamts / AI Web-Oberflächen).

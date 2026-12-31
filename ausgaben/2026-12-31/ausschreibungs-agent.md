# Arbeitsprobe: ausschreibungs-agent

# Internes Briefing: Ausschreibungs-Monitoring & Akquise-Vorbereitung

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Entwurf / Recherche (Keine verbindliche Angebotsabgabe)  
**Hinweis zur Datenbasis:** Erstellt auf Basis des internen Wissensstandes ohne Live-Internetzugang. Plattform-URLs und exakte Schnittstellenanforderungen unterliegen stetigen behördlichen Aktualisierungen und sind vor finaler Registrierung gegenzuprüfen.

---

## 1. Top 5 Portale für öffentliche Ausschreibungen in Deutschland

Um Bund, Länder und Kommunen lückenlos abzudecken, empfiehlt sich die Beobachtung folgender Kernplattformen:

1. **e-Vergabe des Bundes (`evergabe-online.de` / `service.bund.de`)**  
   * **Fokus:** Zentrale Vergabeplattform für Bundesministerien, Bundesämter und Bundesanstalten.  
   * **Relevanz für Jarvis GmbH:** Häufige Ausschreibungen von F&E-Projekten, Machbarkeitsstudien und IT-Rahmenverträgen des Bundes.

2. **TED (Tenders Electronic Daily – EU-Amtsblatt)**  
   * **Fokus:** EU-weite Ausschreibungen oberhalb der Schwellenwerte (für Liefer- und Dienstleistungen aktuell meist ab 221.000 € bzw. 143.000 € für oberste Bundesbehörden).  
   * **Relevanz:** Größere Digitalisierungsinitiativen, Verbundprojekte oder Innovationspartnerschaften.

3. **Vergabeportale der Bundesländer (z. B. `vergabe.nrw`, `vergabe.bayern.de`, `vergabeplattform.berlin.de`)**  
   * **Fokus:** Landesbehörden, Universitäten, Unikliniken und Landespolizeien.  
   * **Relevanz:** Mittlere Auftragsvolumina; Landesministerien vergeben hier oft Digitalisierungsprojekte im Rahmen des Onlinezugangsgesetzes (OZG).

4. **subreport ELViS (`subreport.de`)**  
   * **Fokus:** Stark bei Kommunen, Städten, Stadtwerken und kommunalen Eigenbetrieben.  
   * **Relevanz:** Kommunale IT-Projekte, Assistenzsysteme für Bürgerservices und Pilotprojekte für Landkreise.

5. **Deutsches Ausschreibungsblatt (`deutsches-ausschreibungsblatt.de`)**  
   * **Fokus:** Aggregator und Vergabeplattform für Bund, Länder und insbesondere kleinere Kommunen/Zweckverbände im Unterschwellenbereich.  
   * **Relevanz:** Ideal für Verhandlungsvergaben und beschränkte Ausschreibungen im regionalen Raum.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Große Systemhäuser dominieren Großprojekte durch schiere Personalstärke. Als schlanke KI-Spezialistin kann die Jarvis GmbH insbesondere in folgenden Nischen punkten:

### Auftragsart 1: Machbarkeitsstudien & Prototyping (PoC) zur KI-Einführung
* **Beispiel:** „Machbarkeitsstudie zur automatisierten Analyse von Ratsdokumenten für eine Stadtverwaltung“.
* **Begründung:** 
  * Meist unterhalb der EU-Schwellenwerte vergeben (Unterschwellenvergabeordnung – UVgO).
  * Behörden suchen hier Methodenkompetenz, Tempo und Agilität, keine 50-köpfigen Projektteams.
  * Hohe Gewinnchance durch maßgeschneiderte Fachkonzepte statt standardisierter Großanbieter-Folien.

### Auftragsart 2: Spezialisierte KI-Module zur Dokumentenverarbeitung & Extraktion
* **Beispiel:** „Entwicklung eines Fachmoduls zur DSGVO-konformen Schwärzung und Extraktion von Antragsdaten (z. B. Wohngeld, Baugenehmigungen)“.
* **Begründung:** 
  * Konkreter, abgrenzbarer Scope mit klaren Bewertungsmetriken (Präzision/Recall, Verarbeitungszeit).
  * Große Systemintegratoren greifen hier oft auf überdimensionierte Standard-Suiten zurück; eine KMU kann mit datensparsamen Open-Source-LLMs oder hybriden Modellen (on-premise / Sovereign Cloud) punkten.

### Auftragsart 3: Qualifizierung, KI-Readiness-Assessments & Prompt-Engineering-Workshops
* **Beispiel:** „Befähigung der Fachbereichsleitungen im Umgang mit generativer KI inklusive Use-Case-Priorisierung“.
* **Begründung:** 
  * Häufig über Direktvergaben (Bagatellgrenzen) oder Verhandlungsvergaben ohne Teilnahmewettbewerb vergeben.
  * Hohe Margen, kurze Durchlaufzeiten und hervorragender Hebel, um Folgeaufträge (Konzeption & Implementierung) vorzubereiten.

---

## 3. Entwurf einer Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Pilotprojekt: KI-basierte Vor-Kategorisierung und Zusammenfassung von Bürgeranliegen für das zentrale Service-Center der Stadt Musterstadt“*  
**Verfahren:** Verhandlungsvergabe nach UVgO (Auftragswert ca. 50.000 €)

### 1. Verständnis der Ausgangslage & Zielsetzung
* **Situation:** Die Stadt Musterstadt verzeichnet ein stetig wachsendes Aufkommen unstrukturierter Bürgeranfragen via E-Mail und Webformular. Die manuelle Weiterleitung bindet qualifizierte Sachbearbeiter-Kapazitäten.
* **Problemstellung:** Medienbrüche, Spitzenlastzeiten und strenge Datenschutzauflagen (kein Datenabfluss an Drittstaaten außerhalb EU/EWR).
* **Ziel:** Implementierung einer datenschutzkonformen KI-Pipeline, die Anfragen semantisch analysiert, Fachbereichen vorschlägt und für die Sachbearbeitung eine stichpunktartige Zusammenfassung liefert („Human-in-the-Loop“-Ansatz).

### 2. Technisches & Fachliches Lösungskonzept
* **Architektur:** 
  * Lokales Hosting oder Nutzung einer Bundes-/Gov-Cloud-Umgebung (z. B. IONOS / STACKIT) mittels containerisierter Open-Source-Modelle (z. B. Mistral/Llama-basierte spezialisierte Modelle).
  * Hybride Pipeline: Regelbasierte Vorfilterung (PII-Maskierung zur DSGVO-Compliance), gefolgt von Embeddings-basierter Klassifikation und LLM-gestützter Zusammenfassung.
* **Qualitätssicherung & Schnittstellen:** 
  * Bereitstellung einer REST-API zur Integration in das bestehende Dokumentenmanagementsystem (DMS).
  * Einbindung einer Feedbackschleife für die Fachbereiche (Aktives Lernen / Feedback-Loop zur kontinuierlichen Modellverbesserung).

### 3. Projekt- und Zeitplan (Laufzeit: 14 Wochen)
* **Phase 1 (Woche 1–3):** Kick-Off, Datenschutzfolgenabschätzung (DSFA), Bereitstellung & Bereinigung von Beispieldatensätzen.
* **Phase 2 (Woche 4–7):** Modell-Feinabstimmung, Prompt-Engineering, Aufbau der API-Schnittstelle in isolierter Testumgebung.
* **Phase 3 (Woche 8–11):** Pilotbetrieb mit dem Service-Center, A/B-Testing, Validierung der Genauigkeitsmetriken (Ziel: > 85 % Trefferquote bei Kategorievorschlägen).
* **Phase 4 (Woche 12–14):** Systemübergabe, Dokumentation nach BSI-Standards, Schulung der Administratoren und Key-User.

### 4. Preisrahmen & Wirtschaftlichkeit
* **Aufwandsschätzung:** 38 Personentage (PT)
* **Kalkulation:**
  * Senior AI Engineer / ML Architect: 20 PT à 1.250 € = 25.000 €
  * IT-Consultant / Integration & Training: 18 PT à 1.050 € = 18.900 €
  * Lizenz-/Infrastrukturpauschale (Testphase): 1.500 €
* **Gesamtpreis (Festpreisangebot):** **45.400 € netto** (zzgl. gesetzl. MwSt.)

---

## 4. Checkliste: Was benötigt eine GmbH für die Vergabeportal-Registrierung?

Bevor Angebote eingereicht werden können, müssen die formalen Eignungsnachweise und technischen Zugangsvoraussetzungen vorliegen.

### A. Technische Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto / Zertifikat:** Zunehmend Pflicht für die Authentifizierung auf deutschen Vergabeportalen.
- [ ] **Elektronische Signatur:** Mindestens fortgeschrittene elektronische Signatur (FES); für viele Verfahren wird eine **qualifizierte elektronische Signatur (QES)** der Geschäftsführer benötigt (z. B. via Signaturkarte oder Fernsignatur/D-Trust).
- [ ] **Vergabeplattform-Accounts:** Registrierung von zentralen Funktions-Postfächern (z. B. `vergabe@jarvis-gmbh.de`), um Fristen nicht an Einzelpersonen zu binden.

### B. Gesellschaftsrechtliche & Steuerliche Nachweise (aktuell halten!)
- [ ] **Handelsregisterauszug (HRB):** Nicht älter als 3–6 Monate.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Kopie des aktuellen Scheins.
- [ ] **Bescheinigung in Steuersachen (Finanzamt):** Nachweis über pünktliche Steuerzahlung (Gültigkeit meist 3 Monate).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über ordnungsgemäße Beitragsentrichtung.
- [ ] **Unbedenklichkeitsbescheinigungen der Krankenkassen:** Mindestens von den 2–3 Kassen, bei denen die meisten Mitarbeiter versichert sind.

### C. Nachweise zur Leistungsfähigkeit & Vergabe-Compliance
- [ ] **Betriebs- und Vermögensschadenhaftpflichtversicherung:** Nachweis ausreichender Deckungssummen (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 500.000 € bis 1 Mio. € für echte Vermögensschäden/IT-Risiken).
- [ ] **Eigenerklärungen (Standard-Formblätter der VgV/UVgO):**
  * Erklärung zum Nichtvorliegen von Ausschlussgründen (§§ 123, 124 GWB).
  * Erklärung zur Einhaltung des Mindestlohngesetzes (MiLoG) bzw. Tariftreuegesetze der Länder.
  * Erklärung Sanktionspaket Russland (EU-Verordnung 833/2014).
- [ ] **Referenzliste (Projektsteckbriefe):** 2 bis 3 aufbereitete Referenzen über vergleichbare Leistungen aus den letzten 3 Jahren (Kunde, Scope, Auftragswert, Ansprechpartner für Rückfragen).
- [ ] **Mitarbeiterprofile (Qualifikationsprofile):** DSGVO-konforme CVs der Kernmitarbeiter im standardisierten Format (Rolle, Projekterfahrung, Zertifikate).

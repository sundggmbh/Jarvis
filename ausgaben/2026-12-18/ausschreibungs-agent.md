# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Recherche & Konzeption
**Rolle:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Interner Arbeitsentwurf (Recherche & Skizzierung – keine Abgabe/Einreichung)  
**Hinweis zur Datenaktualität:** Erstellt auf Basis von internem Stand; konkrete Portal-Schnittstellen und Formularanforderungen sind vor einer tatsächlichen Bewerbung tagesaktuell gegen die Vergabeunterlagen zu verifizieren.

---

## 1. Fünf typische Vergabeportale für öffentliche Ausschreibungen in Deutschland

| Portal | Träger / Ebene | Relevanz für IT/KI-Dienstleistungen |
| :--- | :--- | :--- |
| **1. [evergabe-online.de](https://www.evergabe-online.de)** | Bund (Beschaffungsamt des BMI) | Zentrale Plattform für Bundesbehörden; häufige Ausschreibungen für Softwareentwicklung, Digitalisierungsprojekte und Machbarkeitsstudien. |
| **2. [bund.de](https://www.bund.de) (Verwaltungssuche / Vergaben)** | Bund & bundesweite Behörden | Aggregator für Ausschreibungen auf Bundes-, Landes- und teils Kommunalebene; sehr gute Filterung nach CPV-Codes (z. B. 72000000-5 IT-Dienste). |
| **3. Deutsches Vergabeportal (DTVP / [dtvp.de](https://www.dtvp.de))** | Überregional / Kommunen & Länder | Weit verbreitet bei Städten, Landkreisen, Stadtwerken und Hochschulen; ideal für regionale und mittelgroße Digitalisierungsprojekte. |
| **4. Auftragsberatungsstellen / Regionale Vergabeplattformen** (z. B. *vergabe.nrw*, *vergabe.bayern.de*, *Hessische Ausschreibungsdatenbank HAD*) | Bundesländer & Kommunen | Konzentriert sich auf Landesministerien und Kommunalverwaltungen. Oft geringere Hürden (Unterschwellenvergaben) als bei Großprojekten des Bundes. |
| **5. TED (Tenders Electronic Daily - Version für DE)** | Europäische Union (Oberschwellenbereich) | Pflicht für Vergaben oberhalb der EU-Schwellenwerte (z. B. IT-Dienstleistungen ab 221.000 € bzw. 143.000 € je nach Auftraggeber-Typ; Schwellenwerte vorab validieren). Geeignet für Konsortien/Bietergemeinschaften. |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

### A. Machbarkeitsstudie & Prototyping (Proof of Concept – PoC)
* **Beispiel:** *„Machbarkeitsstudie und Erstellung eines Funktionsprototyps zur KI-gestützten Dokumentenklassifizierung und Informationsextraktion im Bürgerbüro.“*
* **Begründung:** 
  * Meist unterhalb der EU-Schwellenwerte (oft freihändige Vergabe oder beschränkte Ausschreibung mit Teilnahmewettbewerb).
  * Große Systemhäuser bewerben sich hierauf selten, da der Initialaufwand im Verhältnis zum Budget zu hoch ist.
  * Eine agile, spezialisierte KI-GmbH punktet durch Schnelligkeit, technologische Tiefe (z. B. Open-Source-LLMs, OCR-Pipelines) und Kosteneffizienz.

### B. Implementierung DSGVO-konformer, lokaler Assistenzsysteme (On-Premise / Sovereign AI)
* **Beispiel:** *„Einführung eines verwaltungsinternen Wissensmanagement-Assistenten auf Basis lokaler Open-Source-LLMs (RAG) für die Bauakten-Recherche.“*
* **Begründung:** 
  * Der öffentliche Sektor fordert strikte Datensouveränität (BSI IT-Grundschutz, DSGVO, Hosting in Bundes-/Landes-Rechenzentren).
  * Die Jarvis GmbH kann maßgeschneiderte Architekturen (Retrieval-Augmented Generation mit Vektordatenbanken) liefern, ohne Abhängigkeit von US-Hyperscalern aufzubauen.
  * Klare Leistungsabgrenzung verhindert unkontrolliertes Scope-Creep.

### C. KI-Schulungen, Leitfäden & Prompt-Engineering für Fachbereiche
* **Beispiel:** *„Konzeption und Durchführung von Trainingsmodulen zum sicheren Einsatz von Generativer KI in der kommunalen Verwaltung.“*
* **Begründung:** 
  * Geringe Haftungsrisiken und keine komplexe Softwarewartung/SLA-Garantien gefordert.
  * Hervorragender Hebel zum Vertrauensaufbau: Dient als Türöffner für spätere Implementierungsaufträge.
  * Kleine Firmen können individualisierte Schulungskonzepte flexibler gestalten als Standard-Trainingsanbieter.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibungstitel:**  
*„Pilotprojekt: Konzeption und Implementierung eines KI-basierten Assistenten zur Vorfilterung und Zuweisung von Bürgereingaben (Poststelle/Ticketsystem)“*  
**Auftraggeber:** Stadtverwaltung Musterstadt (Referat für Digitalisierung)  
**Bieter:** Jarvis GmbH

---

### I. Leistungs- und Problemverständnis
Die Stadtverwaltung Musterstadt verzeichnet jährlich ca. 120.000 digitale und digitalisierte Eingaben über Bürgerportale und E-Mail. Die manuelle Sichtung, Zuweisung zu den 42 Fachämtern und Extraktion von Stammdaten bindet qualifiziertes Personal und führt zu Durchlaufzeiten von durchschnittlich 4–6 Werktagen vor Erstbearbeitung.

**Zielsetzung:**
* Reduzierung der Zuweisungsdauer um mindestens 70 %.
* Automatische Vorkategorisierung mit einer Trefferquote von > 85 % bei vollständiger Transparenz (Human-in-the-Loop-Prinzip).
* 100 % DSGVO-Konformität (keine Abflüsse personenbezogener Daten an Drittstaaten).

### II. Lösungskonzept
1. **Architektur:** 
   * Deployment einer containerisierten Pipeline (Docker/Kubernetes) im Rechenzentrum des kommunalen IT-Dienstleisters.
   * Verwendung eines quelloffenen, feingetunten Sprachmodells (z. B. Mistral- oder Llama-Derivat im BSI-konformen Betriebsmodus).
2. **Methodik:**
   * **Stufe 1 (OCR & Bereinigung):** Text- und Metadatenextraktion unter Schwärzung besonders schützenswerter Daten (PII-Masking).
   * **Stufe 2 (Klassifikation & Zuweisung):** RAG-gestützte Kategorisierung anhand des kommunalen Geschäftsverteilungsplans.
   * **Stufe 3 (Human-in-the-Loop):** Vorschlagssystem für Sachbearbeitende (inkl. Konfidenzwert-Anzeige) zur Freigabe mit 1-Klick-Bestätigung.
3. **Sicherheit & Datenschutz:**
   * Vollständige Protokollierung; keine Weiterverarbeitung von Trainingsdaten ohne explizite Anonymisierung.

### III. Meilensteine & Zeitplan (Gesamtlaufzeit: 16 Wochen)
* **Phase 1 (Woche 1–3):** Anforderungsanalyse, Datenanalyse (anonymisierte historische Tickets) & Feinkonzept.
* **Phase 2 (Woche 4–8):** Modell-Setup, Pipeline-Entwicklung, Integration der Test-Schnittstellen (REST-API).
* **Phase 3 (Woche 9–12):** Pilotbetrieb in zwei Fachämtern (Bürgeramt, Ordnungsamt), Feinjustierung des Modells.
* **Phase 4 (Woche 13–16):** Schulung der Poststellen-Mitarbeitenden, Erstellung Betriebshandbuch, Rollout-Freigabe.

### IV. Preisrahmen (Kalkulationsbeispiel)

| Position | Leistung | Aufwand / Tage | Satz (netto) | Gesamt (netto) |
| :--- | :--- | :--- | :--- | :--- |
| **Pos. 1** | Konzeption, Datenschutzfolgenabschätzung-Unterstützung | 8 PT | 1.150 € | 9.200 € |
| **Pos. 2** | Modell-Setup, RAG-Pipeline & REST-Integration | 22 PT | 1.250 € | 27.500 € |
| **Pos. 3** | Pilotphase, Testläufe & Hyperparameter-Optimierung | 10 PT | 1.250 € | 12.500 € |
| **Pos. 4** | Dokumentation, Schulung & Projektabschluss | 4 PT | 1.100 € | 4.400 € |
| **Summe** | **Festpreisangebot (Projektbasis)** | **44 PT** | | **53.600 €** |

*(Optionale Wartung/SLA: 1.200 € / Monat ab Monat 5 – separat beauftragbar).*

---

## 4. Checkliste: Registrierungs- & Eignungsvoraussetzungen für die GmbH

Um sich auf Vergabeplattformen zu registrieren und an Ausschreibungen teilzunehmen, müssen formale, steuerliche und betriebliche Nachweise vorliegen:

### A. Technische Registrierungsvoraussetzungen
- [ ] **ELSTER-Unternehmenskonto:** Für viele Plattformen (z. B. Bund.de, DTVP) heute zwingender Single-Sign-On-Standard.
- [ ] **Signaturmedium:** 
  - Meist reicht heute Textform nach § 126b BGB.
  - Für bestimmte Oberschwellenvergaben weiterhin: **Qualifizierte elektronische Signatur (qeS)** bzw. Signaturkarte/Fernsignatur (z. B. D-Trust).
- [ ] **Benennung eines Bieter-Administrators:** Feste Funktionsadresse (z. B. `vergabe@jarvis-gmbh.de`), um Fristnachrichten nicht zu verpassen.

### B. Gesellschafts- und Stammdaten
- [ ] **Handelsregisterauszug (aktuell, max. 3–6 Monate alt)** (Amtsgericht).
- [ ] **Gewerbeanmeldung / Gewerbeummeldung**.
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung** des zuständigen Finanzamts.
- [ ] **Umsatzsteuer-ID & Steuernummer**.

### C. Nachweise zur Eignung & Ausschlussgründe
- [ ] **Bescheinigung in Steuersachen** der Krankenkassen (Beitragskonto aller gesetzlichen Kassen, bei denen MA gemeldet sind).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft** (BG ETEM o. ä.).
- [ ] **Auszug aus dem Gewerbezentralregister** (Belegart 9, zur Vorlage bei einer Behörde) bzw. Selbstauskunft zur Vermeidung von Ausschlussgründen gem. §§ 123, 124 GWB.
- [ ] **Eigenerklärungen (Standardformulare der Vergabehandbücher, z. B. Formblatt 124 VHB):**
  - Erklärung zum Mindestlohngesetz (MiLoG).
  - Tariftreue- und Vergabegesetze der jeweiligen Bundesländer.
  - Sanktionserklärungen (z. B. EU-Russland-Sanktionspaket).

### D. Fachliche Eignung & Versicherung
- [ ] **Betriebs- und IT-Berufshaftpflichtversicherung:** Deckungssummenbestätigung (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 1–2 Mio. € für echte Vermögens-/IT-Schäden).
- [ ] **Referenzliste:** Mindestens 2–3 vergleichbare Kundenprojekte der letzten 3 Jahre (inkl. Ansprechpartner, Umfang, Zeitraum; bei jungen GmbHs ggf. Projekte der Gründer aus vorherigen Tätigkeiten mit Freigabe/Nachweis).
- [ ] **Datenschutz- & IT-Sicherheitskonzept:** Vorhandensein eines internen Informationssicherheits-Konzepts (z. B. angelehnt an ISO 27001 oder BSI IT-Grundschutz) erhöht die Zuschlagswahrscheinlichkeit erheblich.

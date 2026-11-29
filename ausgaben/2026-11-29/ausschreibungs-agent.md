# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Agentur Jarvis GmbH

**Rolle:** Ausschreibungs-Agent der Jarvis GmbH  
**Status:** Interne Ausarbeitung (Recherche & Konzeptentwurf – **keine** Angebotsabgabe)

---

## 1. Fünf typische Portale für öffentliche Ausschreibungen in Deutschland

1. **eVergabe / Bund.de (Vergabeplattform des Bundes)**  
   * **Fokus:** Zentrale Plattform für Bundesbehörden, Ministerien und nachgeordnete Dienststellen.  
   * **Relevanz:** Größter Einzelauftraggeber; zunehmend KI- und Digitalisierungsinitiativen über das Beschaffungsamt des BMI (BeschA).
2. **DTVP (Deutsches Vergabeportal)**  
   * **Fokus:** Bundesweit, stark genutzt von Landes- und Kommunalverwaltungen sowie Eigenbetrieben.  
   * **Relevanz:** Sehr hohe Dichte an IT- und Beratungsdienstleistungen im kommunalen Umfeld.
3. **Subreport ELViS**  
   * **Fokus:** Eines der ältesten und weitverbreitetsten elektronischen Vergabeportale in Deutschland für Bund, Länder und Kommunen.  
   * **Relevanz:** Häufig Vergaben im Bereich Dienstleistungen und kleinere kommunale Digitalisierungsprojekte.
4. **Vergabeplattformen der Bundesländer (z. B. Vergabe.NRW, Vergabe.Bayern, Vergabe.Hessen)**  
   * **Fokus:** Landeseigene Verwaltungen, Hochschulen und Landesbetriebe.  
   * **Relevanz:** Hochschulen und Landesrechenzentren schreiben hier häufig Forschungs- und Erprobungsprojekte für KI-Technologien aus.
5. **TED (Tenders Electronic Daily) / SIMAP**  
   * **Fokus:** EU-weites Portal für Ausschreibungen oberhalb der EU-Schwellenwerte.  
   * **Relevanz:** Primär für Großprojekte; für eine kleine GmbH insbesondere interessant zur Identifikation von **Teillosen** (Losvergaben) oder für Konsortialpartnerschaften mit Generalunternehmern.

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

### Auftragsart 1: Machbarkeitsstudien & Prototypenentwicklung (PoC) für Verwaltungsprozesse
* **Hintergrund:** Behörden wollen KI einsetzen, dürfen jedoch ohne vorherige Risikobewertung und Machbarkeitsnachweis keine Großinvestitionen tätigen. Häufig vergeben als freihändige Vergabe oder Verhandlungsvergabe unterhalb der Schwellenwerte.
* **Warum gewinnbar?** Große IT-Systemhäuser bieten hier oft zu starre, teure Standardberatungen an. Eine agile KI-GmbH punktet mit technischer Tiefe, schnellen Pilot-Ergebnissen (z. B. binnen 6–8 Wochen) und maßgeschneiderten Lösungsansätzen.

### Auftragsart 2: DSGVO-konforme Dokumentenanalyse & automatisierte Aktenstrukturierung (OCR + LLM)
* **Hintergrund:** Hohe Arbeitsbelastung in Bauämtern, Archiven oder Ausländerbehörden durch unstrukturierte PDFs, Scans und Formulare.
* **Warum gewinnbar?** Es handelt sich um ein klar abgegrenztes Problemfeld. Kleine Spezialisten können maßgeschneiderte Open-Source-Pipelines (z. B. lokal gehostete Sprachmodelle auf behördeneigener Infrastruktur) anbieten, die Datenschutzanforderungen exakt erfüllen, ohne Lizenzkosten für US-Cloudanbieter zu verursachen.

### Auftragsart 3: Implementierung interner Wissensassistenten (RAG-Systeme) für Spezialabteilungen
* **Hintergrund:** Kommunen und Landesanstalten suchen Werkzeuge, um Fachwissen (z. B. Bauordnungen, interne Richtlinien, Ratsinformationssysteme) für Sachbearbeiter semantisch durchsuchbar zu machen.
* **Warum gewinnbar?** Konzerne verkaufen oft überdimensionierte Plattformen. Eine kleine GmbH kann hier schlüsselfertige, modulare Lösungen (Retrieval-Augmented Generation) mit persönlicher Schulung und Begleitung zu wettbewerbsfähigen Pauschalpreisen anbieten.

---

## 3. Fiktive Angebots-Skizze

**Auftragstitel (fiktiv):** *Pilotprojekt: KI-basierter RAG-Wissensassistent zur internen Recherche in Bebauungsplänen und Satzungen der Stadtverwaltung Musterstadt*

### 1. Verständnis der Aufgabenstellung
Die Stadtverwaltung Musterstadt steht vor der Herausforderung, dass Fachprüfer viel Zeit für die manuelle Recherche in hunderten PDF-Dokumenten (Bebauungspläne, Ratsbeschlüsse, Ortssatzungen) aufwenden müssen. Ziel ist es, diese Zeit durch einen datenschutzkonformen, KI-gestützten Assistenten um mindestens 40 % zu reduzieren, ohne dass vertrauliche Daten an externe Dritte abfließen.

### 2. Lösungskonzept
* **Architektur:** Aufbau einer RAG-Pipeline (Retrieval-Augmented Generation) auf Basis eines quelloffenen, performanten Sprachmodells (z. B. Mistral oder Llama-3-Derivat), gehostet im BSI-zertifizierten deutschen Rechenzentrum oder On-Premise.
* **Funktionsweise:** 
  1. Automatisches Parsen und Indexieren von Satzungen und B-Plänen (inkl. OCR-Korrektur).
  2. Semantische Suche via Vektordatenbank.
  3. Quellengenaue Antwortgenerierung mit direkter Verlinkung auf Paragraf und Seitenzahl (Audit-Trail/Halluzinationsvermeidung).
* **Datenschutz:** 100 % DSGVO-konform, kein Modelltraining mit Behördendaten, granulare Rollen- und Rechteverwaltung.

### 3. Zeit- und Meilensteinplan (Laufzeit: 10 Wochen)
* **Woche 1–2 (Sprint 1):** Anforderungsanalyse, Schnittstellendefinition und Datenübernahme (Testkorpus ca. 500 Dokumente).
* **Woche 3–6 (Sprint 2):** Aufbau der RAG-Pipeline, Vektorisierung und Bereitstellung einer intuitiven Web-Benutzeroberfläche.
* **Woche 7–8 (Sprint 3):** Testphase mit einer Pilotgruppe (Bauamt), Feinjustierung des Prompts und der RAG-Genauigkeit.
* **Woche 9–10 (Sprint 4):** Bereitstellung der Dokumentation, Anwenderschulung (2 Workshops) und Übergabe des Systems.

### 4. Preisrahmen (Kompaktangebot)
* **Setup, Datenpipeline & Modellintegration:** 18.500,00 €
* **UI-Anpassung & Rollen-/Rechtesystem:** 8.000,00 €
* **Testing, Schulung & Dokumentation:** 4.500,00 €
* **Gesamtpreis (Pilotphase, Festpreis netto):** **31.000,00 €** zzgl. USt.  
*(Optional: Monatlicher Wartungs- & Supportvertrag nach Abnahme: 1.200,00 €/Monat)*

---

## 4. Checkliste: Was benötigt die Jarvis GmbH für die Portal-Registrierung?

Bevor Angebote eingereicht werden können, müssen die formalen Eignungskriterien und technischen Zugänge vorbereitet sein:

### A. Technische & Administrative Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto / BundID für Unternehmen:** Gesetzlicher Standard für viele deutsche Behördenportale.
- [ ] **Signaturkarte oder qualifiziertes Softwarezertifikat (QES):** Viele Vergaben erfordern bei der Angebotsabgabe mindestens eine fortgeschrittene oder qualifizierte elektronische Signatur nach eIDAS-Verordnung.
- [ ] **Bietertools installieren:** Manche Portale (z. B. eVergabe des Bundes) erfordern den lokalen "Angebotsassistenten" (JAVA-basiert).

### B. Standard-Nachweise (Eignungsleihe / Ausschlusskriterien)
- [ ] **Handelsregisterauszug (aktuell):** Nicht älter als 3 bzw. 6 Monate.
- [ ] **Gewerbeanmeldung / Ummeldung.**
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:**
  - Vom zuständigen Finanzamt.
  - Von den jeweiligen Krankenkassen (für angestellte Mitarbeitende).
  - Der Berufsgenossenschaft (BG).
- [ ] **Betriebs- und Vermögensschadenshaftpflichtversicherung:** Nachweis über ausreichende Deckungssummen (typisch: mind. 1,5–3 Mio. € für Personen-/Sachschäden, 250k–500k € für IT-Vermögensschäden).

### C. Standard-Eigenerklärungen (oft als Vordruck gefordert)
- [ ] Erklärung zum Nichtvorliegen von Ausschlussgründen (§§ 123, 124 GWB – z. B. Insolvenz, schwere Verfehlungen).
- [ ] Erklärung zur Einhaltung des Mindestlohns / Tariftreueerklärung.
- [ ] Russland-Sanktionserklärung (gemäß EU-Verordnung 2022/576).
- [ ] Datenschutz- und Vertraulichkeitsverpflichtungen (DSGVO).

### D. Profil & Referenzen (Vertriebliche Vorbereitung)
- [ ] **Unternehmensprofil (One-Pager / Deck):** Fokus auf KI-Kompetenz, Souveränität und Sicherheit.
- [ ] **Referenzübersicht (anonymisiert oder freigegeben):** 2–3 aussagekräftige Projekte der letzten 3 Jahre mit ähnlichem Schwerpunkt (inkl. Ansprechpartner, falls gefordert).
- [ ] *Optional, aber empfehlenswert:* Eintragung im **Amtlichen Verzeichnis präqualifizierter Unternehmen (AVPQ)** bei der IHK – erspart bei vielen Vergaben das wiederholte Hochladen von Einzelnachweisen.

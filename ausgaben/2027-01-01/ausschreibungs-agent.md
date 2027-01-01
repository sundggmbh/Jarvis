# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Screening & Angebotsvorbereitung

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Interner Entwurf / Recherche (Keine verbindliche Abgabe)  
**Datum:** [Aktueller Tag]  
**Hinweis zum Datenstand:** Erstellt auf Basis des internen Wissensstands. Gesetzliche Schwellenwerte (EU-Schwellenwerte für Liefer- und Dienstleistungen) sowie spezifische Portal-Schnittstellen (z. B. Anbindung an *Mein Unternehmenskonto* via ELSTER) unterliegen regelmäßigen Aktualisierungen und sind vor finaler Nutzung fallbezogen zu verifizieren.

---

## 1. Top 5 Vergabeportale in Deutschland

Für IT- und KI-Dienstleistungen der Jarvis GmbH sind folgende Vergabeplattformen von Bund, Ländern und Kommunen primär relevant:

| Portal | Träger / Zielgruppe | Relevanz & Profil für die Jarvis GmbH |
| :--- | :--- | :--- |
| **1. e-Vergabe des Bundes** (`evergabe-online.de`) | Bund, Bundesministerien, Bundesamt für Ausrüstung (BAAINBw), Beschaffungsamt des BMI | **Sehr hoch:** Zentrale Plattform für Bundesbehörden. Regelmäßige Ausschreibungen zu Digitalisierung, KI-Pilotprojekten und IT-Beratung. |
| **2. TED (Tenders Electronic Daily)** (`ted.europa.eu`) | Europäische Union (oberhalb der EU-Schwellenwerte) | **Mittel bis Hoch:** Relevanz bei Großaufträgen oder zur frühzeitigen Identifikation von Rahmenvereinbarungen (oft als Nachunternehmer oder Bietergemeinschaft interessant). |
| **3. DTVP (Deutsches Vergabeportal)** (`dtvp.de`) | Kommunen, Landesbehörden, öffentliche Unternehmen deutschlandweit | **Sehr hoch:** Stark frequentiert von Städten, Landkreisen und Stadtwerken für regional begrenzte Digitalisierungsvorhaben (oft unterhalb des EU-Schwellenwerts). |
| **4. Auftragsberatungsstellen / Landesportale** (z. B. `vergabe.nrw.de`, `vergabe.hessen.de`, `vergabe.bayern.de`) | Spezifische Bundesländer und deren Kommunen | **Hoch:** Landesinitiativen treiben KI-Leuchtturmprojekte und E-Government-Lösungen voran; oft geringere Bieterkonkurrenz als im Bund. |
| **5. subreport ELViS** (`subreport.de`) | Kommunen, Sektorenauftraggeber, Hochschulen | **Mittel:** Etablierter privater Dienstleister für öffentliche Auftraggeber, besonders im Bereich Hochschulen, Forschungsinstitute und kommunale Eigenbetriebe. |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

Als spezialisierte Boutique-GmbH können wir nicht über Mitarbeiterzahlen mit IT-Konzernen konkurrieren, wohl aber über Fachkompetenz, Agilität und Datenschutzexpertise. Folgende Auftragsarten bieten die besten Zuschlagschancen:

### Auftragsart 1: Machbarkeitsstudien & Proof of Concept (PoC) für KI-Einsatz
* **Beispiel:** *„Erstellung einer Machbarkeitsstudie inkl. PoC zur KI-unterstützten Posteingangsklassifikation und Metadaten-Extraktion für ein Landesamt.“*
* **Warum gewinnbar?**
  * Liegt meist im Unterschwellenbereich (UVgO, Auftragsvolumen ca. 30.000 – 90.000 €), daher vereinfachte Vergabeverfahren (z. B. Verhandlungsvergabe ohne Teilnahmewettbewerb mit 3 Angeboten).
  * Große Systemhäuser bieten hier oft zu teuer oder mit Standard-Folien an. Eine kleine GmbH überzeugt mit maßgeschneiderten Prototypen und methodischer Tiefe.

### Auftragsart 2: Datenschutzkonforme On-Premise- / Sovereign-Cloud-Wissensassistenten (RAG)
* **Beispiel:** *„Entwicklung und Bereitstellung eines internen KI-Chatbots zur semantischen Durchsuchung interner Dienstvorschriften auf Basis von Open-Source-LLMs.“*
* **Warum gewinnbar?**
  * Öffentliche Auftraggeber dürfen oft keine US-Cloud-APIs (OpenAI, Anthropic) für vertrauliche Daten nutzen.
  * Gefragt ist Know-how in Retrieval-Augmented Generation (RAG), lokalen Deployments (z. B. via vLLM, Ollama Enterprise, Hugging Face) und Absicherung (DSGVO, BSI IT-Grundschutz). Dies ist eine technische Nische, in der kleine Spezialisten flexibler sind.

### Auftragsart 3: Prompt-Engineering, KI-Qualifizierung & KI-Governance-Workshops
* **Beispiel:** *„Konzeption und Durchführung einer Schulungsreihe zu generativer KI und Erarbeitung von internen Nutzungsleitlinien für eine Stadtverwaltung.“*
* **Warum gewinnbar?**
  * Geringe formale Eignungshürden (keine jahrelangen Millionen-Bilanzen nötig; persönliche Referenzen der Berater zählen).
  * Behörden suchen pragmatische Wege, die eigene Belegschaft zu befähigen, ohne sich an starre Curricula binden zu müssen.

---

## 3. Entwurf einer Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibungstitel:**  
*„Pilotprojekt: KI-gestützte Vorfilterung und Bürgeranfragen-Triage für die Stadtverwaltung Musterstadt“*  
**Auftraggeber:** Stadt Musterstadt – Amt für Bürgerservice & Digitalisierung  
**Verfahren:** Verhandlungsvergabe ohne Teilnahmewettbewerb (Unterschwelle)

---

### I. Verständnis der Ausgangslage & Zielsetzung
Die Stadt Musterstadt verzeichnet ein stetig steigendes Aufkommen unstrukturierter Bürgeranfragen über Webformulare und E-Mail. Dies führt zu manuellen Sortieraufwänden und Verzögerungen bei der Zuweisung an die Fachämter.
* **Ziel des Projekts:** Entwicklung und Erprobung eines KI-basierten Prototyps zur automatisierten Erkennung von Anliegen, Extraktion wesentlicher Parameter (z. B. Aktenzeichen, Fristen, Ansprechpartner) und Erstellung von Routing-Empfehlungen.
* **Kritische Erfolgsfaktoren:** DSGVO-Konformität (kein Transfer schutzwürdiger Daten an Dritte), Vermeidung von „Halluzinationen“, hohe Akzeptanz bei den Sachbearbeitenden durch transparente Konfidenzwerte.

---

### II. Lösungskonzept der Jarvis GmbH
1. **Architekturansatz:**
   * Einsatz eines quelloffenen, lokal bzw. im Rechenzentrum der Stadt/des kommunalen IT-Dienstleisters betriebenen Sprachmodells (z. B. Llama-3-basiert oder Mistral, angepasst auf deutsche Verwaltungssprache).
   * Deterministisches Regelwerk kombiniert mit Few-Shot-Klassifikatoren für höchste Zuverlässigkeit.
2. **Datenschutz & Informationssicherheit:**
   * Vorverarbeitung mit integrierter Pseudonymisierung/PII-Redaction (Entfernung von Namen, IBANs, Telefonnummern vor Modellinferenz).
   * Vollständige Einhaltung der BSI-Empfehlungen für generative KI.
3. **Mensch-Maschine-Schnittstelle:**
   * Der Prototyp agiert als *Human-in-the-Loop*-System: Vorschlag an Sachbearbeiter inkl. Begründung; Freigabe erfolgt stets manuell.

---

### III. Meilenstein- und Zeitplan (Laufzeit: 10 Wochen)

| Phase | Dauer | Inhalte / Deliverables |
| :--- | :--- | :--- |
| **Phase 1: Anforderungsanalyse & Setup** | Woche 1–2 | Kick-off, Schnittstellendefinition, Übergabe anonymisierter Trainings-/Testdaten, Bereitstellung Testumgebung. |
| **Phase 2: Modellkonfiguration & Pipeline** | Woche 3–6 | Aufbau der Inferenz-Pipeline, Prompt-Optimierung, PII-Filterung, Anbindung an Test-E-Mail-Postfach. |
| **Phase 3: Testbetrieb & Feinschliff** | Woche 7–8 | Evaluierung mit echten Testfällen, Messung von F1-Score/Genauigkeit, Usability-Feedback der Sachbearbeiter. |
| **Phase 4: Abschlussbericht & Übergabe** | Woche 9–10 | Ergebnisdokumentation, Wirtschaftlichkeitsbetrachtung für Rollout, Präsentation vor dem Lenkungsausschuss. |

---

### IV. Preisrahmen & Vergütungsmodell

*Die Abrechnung erfolgt nach Erreichen definierter Meilensteine als Festpreis:*

| Leistungspaket | Aufwand (PT) | Betrag (netto) |
| :--- | :--- | :--- |
| **LP 1:** Konzeption, Datenschutzkonzept & Setup | 6 PT | 7.200,00 € |
| **LP 2:** Entwicklung Pipeline & Modellabstimmung | 14 PT | 16.800,00 € |
| **LP 3:** Pilotphase, Test & Evaluierung | 6 PT | 7.200,00 € |
| **LP 4:** Dokumentation, Workshop & Abschlussbericht | 4 PT | 4.800,00 € |
| **Gesamtvolumen (Festpreis):** | **30 PT** | **36.000,00 € zzgl. USt.** |

*(Kalkulatorischer Tagessatz Jarvis GmbH: 1.200,00 € netto für Senior AI Engineers/Consultants).*

---

## 4. Checkliste: Registrierung & Bieter-Eignung für die Jarvis GmbH

Öffentliche Auftraggeber prüfen strikt in zwei Schritten: erst die **formale Eignung** des Unternehmens, dann das **fachliche Angebot**. Vor der Abgabe müssen folgende Voraussetzungen erfüllt und dokumentiert sein:

### A. Technische Registrierungsvoraussetzungen
- [ ] **Unternehmenskonto / ELSTER-Zertifikat:** Registrierung bei *Mein Unternehmenskonto* (MUK) für juristische Personen zwecks bundesweitem Single-Sign-On.
- [ ] **Elektronische Signatur:** Fortgeschrittene elektronische Signatur (FES) oder qualifizierte elektronische Signatur (QES), je nach Vergabeunterlage (z. B. via Signaturkarte oder Software-Zertifikat/D-Trust).
- [ ] **Funktionspostfach:** Einrichtung einer stabilen Adresse wie `ausschreibungen@jarvis-gmbh.de` (wichtig für fristgebundene Rügen und Bieterfragen).

### B. Formale Nachweise (Eignungsleihe / Ausschlusskriterien)
- [ ] **Handelsregisterauszug:** Aktueller Auszug (Amtsgericht, nicht älter als 6 Monate).
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Nachweis über den aktuellen Gegenstand des Unternehmens.
- [ ] **Unbedenklichkeitsbescheinigungen:**
  - [ ] Zuständiges Finanzamt (Bescheinigung in Steuersachen; max. 3 Monate alt).
  - [ ] Berufsgenossenschaft (BG; Nachweis der Beitragsentrichtung).
  - [ ] Krankenkassen (von allen Kassen, bei denen Mitarbeiter versichert sind, meist der Einzugsstelle mit den meisten Beschäftigten).
- [ ] **Eigenerklärung nach §§ 123, 124 GWB:** Standard-Dokument, dass keine schweren Verfehlungen (Geldwäsche, Bestechung, Insolvenzverfahren etc.) vorliegen.

### C. Wirtschaftliche & Finanzielle Leistungsfähigkeit
- [ ] **Betriebs- und Vermögensschadens-Haftpflichtversicherung:**
  - Deckungszusage über übliche Mindestsummen (Standard im IT-Bereich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 1–2 Mio. € für reine Vermögensschäden/IT-Fehler).
- [ ] **Bankauskunft / Bonitätsnachweis:** Optional, aber bei manchen Stellen gefordert (z. B. Creditreform-Auskunft oder formlose Bestätigung der Hausbank).

### D. Fachliche Eignung & Zertifikate (Wettbewerbsvorteile)
- [ ] **Referenzliste:** Mindestens 2–3 aussagekräftige Projekte der letzten 3 Jahre (auch aus dem privatwirtschaftlichen Sektor zulässig) mit Nennung von Auftraggeber, Ansprechpartner, Volumen und Leistungsbeschreibung.
- [ ] **Mitarbeiterprofile / CVs:** Qualifikationsnachweise, Hochschulabschlüsse und Zertifizierungen des Kernteams (z. B. Cloud-Zertifikate, Datenschutz-Zertifikate).
- [ ] **Datenschutz- & IT-Sicherheitskonzept (TOMs):** Ausgearbeitete Technische und Organisatorische Maßnahmen nach Art. 32 DSGVO; bei KI-Projekten zwingend erforderlich.

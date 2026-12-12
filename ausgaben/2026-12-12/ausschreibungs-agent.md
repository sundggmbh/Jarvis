# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Recherche & Angebotsvorbereitung

**Rolle:** Ausschreibungs-Agentur / Jarvis GmbH  
**Status:** Interner Entwurf (Nur Recherche & Skizze – **keine** verbindliche Angebotsabgabe)  
**Datum:** [Aktueller Bearbeitungsstand]

---

## 1. Übersicht: 5 typische Vergabeportale in Deutschland

| Nr. | Portal / Plattform | Zielgruppe / Ebene | Besonderheiten / Typische Ausschreibungen |
| :--- | :--- | :--- | :--- |
| **1** | **e-Vergabe des Bundes** (`evergabe-online.de`) | Bund & Bundesoberbehörden (z. B. BAAINBw, Beschaffungsamt des BMI) | Zentrale Plattform des Bundes. Sehr formalisiert; viele IT-Dienstleistungen und Software-Beschaffungen. |
| **2** | **TED (Tenders Electronic Daily)** / Ergänzend: **Bund.de** | EU-weit (Oberschwellenbereich) / Metasuche Bund | Pflichtportal für alle Ausschreibungen oberhalb der EU-Schwellenwerte (für Dienstleistungen aktuell ca. 221.000 €; *Hinweis: genauer Schwellenwert ändert sich turnusmäßig alle 2 Jahre*). |
| **3** | **Länderportale** (z. B. `vergabe.nrw.de`, `vergabe.bayern.de`, `vergabe.hessen.de`) | Bundesländer & Landesministerien | Landesweite Beschaffungen (z. B. Digitalisierung der Justiz, IT-Infrastruktur an Hochschulen, Ministeriumsprojekte). |
| **4** | **subreport ELViS** (`subreport-elvis.de`) | Kommunen, Stadtwerke, Körperschaften | Weit verbreitet auf kommunaler Ebene und bei öffentlichen Unternehmen. Häufig kleinere, spezialisierte Aufträge. |
| **5** | **Deutsches Ausschreibungsblatt** (`deutsches-ausschreibungsblatt.de`) | Aggregator / Bund, Länder, Kommunen | Kommerzielle Plattform/Bekanntmachungsorgan. Hohe Abdeckung im Unterschwellenbereich (VOL/A bzw. UVgO). |

---

## 2. Drei Beispiel-Auftragsarten für eine spezialisierte KI-GmbH

Für eine kleine GmbH sind Großaufträge (Rahmenverträge > 1 Mio. €) oft wegen harter Ausschlusskriterien (Mindestumsatz, Mitarbeiteranzahl, Referenzen > 3 Jahre) unzugänglich. Folgende Nischen bieten realistische Gewinnchancen:

### Auftragstyp A: Machbarkeitsstudie & Proof-of-Concept (PoC)
* **Beispiel:** „Machbarkeitsstudie zur Implementierung von Open-Source-LLMs zur Extraktion von Fachdaten aus eingescannten Bauanträgen“.
* **Vergabeart:** Verhandlungsvergabe oder beschränkte Ausschreibung ohne Teilnahmewettbewerb (Unterschwelle, z. B. Budget 25.000 – 60.000 €).
* **Begründung für Gewinnchance:** Öffentliche Auftraggeber suchen hier Innovationskraft, Methodenkompetenz und Agilität, keine Großkonzerne. KMU können mit spezialisiertem Deep-Tech-Wissen und schneller Umsetzbarkeit punkten.

### Auftragstyp B: Lokales RAG-System / Fachbereichs-Chatbot (DSGVO-konform)
* **Beispiel:** „Entwicklung eines datenschutzkonformen KI-Wissensmanagementsystems für die interne Richtlinien-Recherche im Rechtsamt“.
* **Vergabeart:** Öffentliche Ausschreibung nach UVgO (Auftragswert ca. 50.000 – 120.000 €).
* **Begründung für Gewinnchance:** Behörden haben strenge Auflagen (Betrieb im eigenen Rechenzentrum/On-Premise oder souveräner Cloud, kein Abfluss an US-Hyperscaler). Eine kleine GmbH kann maßgeschneiderte Architekturen (z. B. Mistral/Llama via Ollama/vLLM) anbieten, bei denen Standard-SaaS-Anbieter durch das Raster fallen.

### Auftragstyp C: Trainingsdaten-Vorbereitung, Pseudonymisierung & Feintuning
* **Beispiel:** „Aufbau einer Daten-Pipeline zur automatisierten Schwärzung und Pseudonymisierung personenbezogener Daten in Altdokumenten“.
* **Vergabeart:** Verhandlungsvergabe / Direktauftrag im Rahmen von Innovationsfonds.
* **Begründung für Gewinnchance:** Dies sind oft vorbereitende Teilpakete größerer Digitalisierungsstrategien. Sie erfordern spezialisiertes Handwerk im Bereich NLP/Computer Vision. Geringeres Haftungsrisiko für die Behörde, daher niedrigere Eignungshürden.

---

## 3. Entwurf einer Angebots-Skizze (Fiktiver Fall)

* **Fiktiver Auftrag:** „Entwicklung eines KI-Assistenten zur automatisierten Vorprüfung von Förderanträgen (Wirtschaftsförderung Region X)“
* **Auftraggeber:** Wirtschaftsförderungsgesellschaft Region X mbH
* **Vergabenummer (fiktiv):** WFG-2024-KI-04

---

### I. Leistungsverständnis
Die Wirtschaftsförderung Region X verzeichnet ein stetig wachsendes Antragsaufkommen im Bereich Innovationszuschüsse. Die manuelle Vollständigkeits- und Plausibilitätsprüfung bindet wertvolle Ressourcen und führt zu Bearbeitungszeiten von über 6 Wochen.  
**Ziel:** Einführung einer datenschutzkonformen KI-Assistenzlösung, die eingereichte Anträge (PDF) extrahiert, formal prüft, gegen Förderrichtlinien abgleicht und für Sachbearbeiter eine Ampel-Zusammenfassung mit Prüfhinweisen erstellt. **Der Mensch bleibt die finale Entscheidungsinstanz (Human-in-the-Loop).**

### II. Lösungskonzept
1. **Architektur:**
   * **Extraktion:** OCR- und Textparsing-Pipeline für unstrukturierte PDFs/Scans.
   * **Prüf-Engine:** Retrieval-Augmented Generation (RAG) gekoppelt mit regelbasierten Vorprüfungen (z. B. Fristen, Pflichtfelder, KMU-Status).
   * **Datenschutz & Hosting:** Lokales Deployment via Docker auf Servern des Auftraggebers (oder BSI C5-zertifizierter deutscher Cloud). Vollständige Mandantentrennung; keine Trainingsnutzung externer Modelle.
2. **Schnittstellen:** Leichtgewichtige REST-API zur Integration in das bestehende Fachverfahren.
3. **Erklärbarkeit:** Jeder Prüfhinweis wird mit Verweis auf die konkrete Stelle in der Förderrichtlinie belegt (Anti-Halluzinations-Maßnahme).

### III. Meilensteine & Zeitplan (Gesamtlaufzeit: 14 Wochen)

| Phase | Inhalt | Dauer | Meilenstein |
| :--- | :--- | :--- | :--- |
| **M1: Analyse & Setup** | Anforderungs-Workshop, Datenübergabe, Bereitstellung Testumgebung | Woche 1–2 | Pflichtenheft & Testdatensatz freigegeben |
| **M2: PoC / Kern-Pipeline** | Integration Text-Extraktion & RAG-Pipeline für Top-3-Prüfkriterien | Woche 3–6 | Funktionsfähiger Alpha-Prototyp |
| **M3: Feinabstimmung & UI** | Regelerweiterung, Sachbearbeiter-Dashboard, Integration API | Woche 7–10 | Beta-Version für Testbetrieb |
| **M4: Pilotierung & Übergabe** | Testbetrieb mit echten Altfällen, Feedbackschleife, Schulung | Woche 11–14 | Abnahme & Go-Live |

### IV. Preisrahmen (Kalkulatorische Schätzung)

*Hinweis: Reines Kalkulationsmodell, keine bindende Preisangabe.*

* **Aufwand:** ca. 35 bis 42 Personentage (PT)
* **Kalkulierter Tagessatz (KMU-typisch IT/KI):** 1.100 € bis 1.300 € netto
* **Positionen:**
  * Konzeption & Architektur: 6 PT (~ 7.200 €)
  * Technische Entwicklung (KI-Pipeline, Backend, UI): 22 PT (~ 26.400 €)
  * Testing, Datenschutz-Dokumentation & Deployment: 6 PT (~ 7.200 €)
  * Schulung & Supportübergabe: 3 PT (~ 3.600 €)
* **Geschätzter Gesamtfestpreis:** **44.400 € zzgl. MwSt.** *(Optional: Wartungsvertrag 650 €/Monat)*

---

## 4. Checkliste: Was benötigt die Jarvis GmbH zur Portal-Registrierung?

Bevor Angebote eingereicht werden können, müssen Stammdaten und Eignungsnachweise vorliegen.

### A. Technische & Administrative Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto / Software-Zertifikat:** Für viele deutsche Vergabeplattformen zwingend zur Identifikation und elektronischen Signatur (oft fortgeschrittene oder qualifizierte elektronische Signatur – qeS via Signaturkarte/Fernsignatur erforderlich).
- [ ] **Registrierung auf den Portalen:** Anlage von Unternehmenskonten auf Bund.de/e-Vergabe, subreport und landesspezifischen Plattformen.
- [ ] **Benennung eines Bieter-Administrators:** Feste Zuordnung einer Person (Name, E-Mail-Adresse, Vertretungsbefugnis).

### B. Standardisierte Eignungsnachweise (Formalia)
- [ ] **Handelsregisterauszug (HRB):** Aktuell (nicht älter als 3–6 Monate).
- [ ] **Gewerbeanmeldung / Ummeldung.**
- [ ] **Unbedenklichkeitsbescheinigungen (Gültigkeit i. d. R. 3 Monate):**
  - [ ] Finanzamt (in Steuersachen)
  - [ ] Krankenkasse(n) (für beitragspflichtige Mitarbeiter)
  - [ ] Berufsgenossenschaft (BG)
- [ ] **Betriebshaftpflichtversicherung:** Nachweis über Mindestdeckungssummen (üblich: 2 bis 3 Mio. € für Personen-/Sachschäden, 1 Mio. € für Vermögensschäden).
- [ ] **Eigenerklärung zur Eignung:** Vordrucke nach Formblatt 124 (VHB Bund) oder Einheitliche Europäische Eigenerklärung (EEE).

### C. Fachliche Vorbereitung (KI-Spezifisch)
- [ ] **Referenzliste (mind. 2–3 Projekte):** Kurzbeschreibungen abgeschlossener Projekte (Kunde, Leistungszeitraum, Auftragswert, Ansprechpartner für Rückfragen).
- [ ] **Mitarbeiterprofile / CVs:** Nachweise über Zertifizierungen (z. B. Python, Cloud-Plattformen, Datenschutz/DSGVO, KI-Modelle).
- [ ] **Datenschutz- & IT-Sicherheitskonzept:** Vorhandensein grundlegender TOMs (Technische und organisatorische Maßnahmen) nach DSGVO; idealerweise ISO 27001-Zertifizierung oder Anlehnung an BSI IT-Grundschutz (wird zunehmend gefordert).

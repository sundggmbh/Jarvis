# Arbeitsprobe: ausschreibungs-agent

# Ausschreibungs-Dossier: Öffentliche Vergabe von KI-Dienstleistungen
**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Interner Entwurf / Recherche- und Skizzenstand (Keine Angebotsabgabe)

---

## 1. Top 5 Portale für öffentliche Ausschreibungen in Deutschland

| Nr. | Portal / Plattform | Zielgruppe / Ebene | Besonderheiten / Typische Ausschreibungen |
|---|---|---|---|
| **1** | **e-Vergabe des Bundes** (`evergabe-online.de`) | Bund, Bundesministerien, Bundeswehr, Bundesämter | Zentrale Plattform für Bundesbehörden. Häufig IT-Großprojekte, aber auch Fachlos-Vergaben im Bereich Software und Digitalisierung. |
| **2** | **service.bund.de** | Bund, Länder, Kommunen | Bekanntmachungsplattform des Bundesverwaltungsamts. Aggregiert Vergaben und Stellenangebote aus allen Verwaltungsebenen. |
| **3** | **TED (Tenders Electronic Daily)** (`ted.europa.eu`) | EU-weit (inkl. Deutschland) | Verbindlich für alle Vergaben **oberhalb der EU-Schwellenwerte** (aktuell für Liefer-/Dienstleistungen i. d. R. ab 221.000 € für klassische Auftraggeber; *Hinweis: Schwellenwerte ändern sich alle 2 Jahre, bitte tagesaktuell prüfen*). |
| **4** | **Regionale Landesportale** (z. B. `vergabe.nrw.de`, `vergabe.bayern.de`, `vergabeplattform.berlin.de`) | Bundesländer, Landesministerien, nachgeordnete Behörden | Ideal für Digitalisierungsprojekte der Landesverwaltungen (z. B. Digitalpakte, Landes-IT-Dienstleister wie Dataport, IT.NRW, ITZBund-Landeskooperationen). |
| **5** | **DTVP (Deutsches Vergabeportal)** (`dtvp.de`) / kommunale Vergabeplattformen | Kommunen, Landkreise, Stadtwerke, Universitäten | Stark im kommunalen Bereich und für Unterschwellenvergaben (UVgO). Hohe Relevanz für Pilotprojekte und Proof-of-Concepts (PoCs). |

---

## 2. Drei realistische Auftragsarten für eine kleine KI-GmbH

Kleine Unternehmen scheitern bei öffentlichen Vergaben oft an harten Eignungskriterien (z. B. Mindestumsatz > 5 Mio. €, Referenzen über Großprojekte, Teamgröße > 50 FTEs). Daher muss die Jarvis GmbH gezielt auf Nischen setzen:

### A. Machbarkeitsstudien & Proof of Concepts (PoC) zur Prozessautomatisierung
* **Beschreibung:** Öffentliche Auftraggeber möchten z. B. prüfen, ob KI-gestützte Dokumentenextraktion (OCR + LLM) für den Posteingang oder für Bauanträge machbar und datenschutzkonform ist.
* **Warum gewinnbar?** 
  * Meist unterhalb der EU-Schwellenwerte (z. B. 30.000 € bis 80.000 € Budget).
  * Vergabe erfolgt oft im Wege einer Verhandlungsvergabe mit wenigen Bietern oder über einen Ideenwettbewerb.
  * Agilität, State-of-the-Art-Know-how und Schnelligkeit schlagen hier die Trägheit von Großkonzernen.

### B. Spezialisierte RAG-Assistenten (Retrieval-Augmented Generation) für Facharchive
* **Beschreibung:** Entwicklung eines internen Chat-/Recherchesystems für hochspezifische Datenbestände (z. B. Satzungen, Stadtratsbeschlüsse, Umweltberichte, Rechtsvorschriften).
* **Warum gewinnbar?**
  * Behörden suchen konkrete, DSGVO-konforme Lösungen (On-Premises oder Sovereign Cloud), keine generischen US-SaaS-Tools.
  * Geringer Eignungsnachweis-Aufwand bei Fachlosen.
  * Kleine GmbHs können flexibel Open-Source-Modelle (z. B. Mistral, Llama auf europäischen Servern) implementieren.

### C. KI-Readiness-Assessments und Befähigung/Schulung von Fachabteilungen
* **Beschreibung:** Prüfung der Datenqualität in einer Behörde und Befähigung der Mitarbeitenden zur Identifikation sinnvoller KI-Anwendungsfälle inkl. Erstellung eines Umsetzungskonzepts.
* **Warum gewinnbar?**
  * Reine Dienstleistung nach Tagessätzen (geringes Haftungsrisiko).
  * Vergaben erfolgen häufig auf Basis des besten Konzepts und der Qualifikation der eingesetzten Experten (CVs) und nicht rein über den Firmennamen.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Konzeption und Umsetzung eines KI-gestützten Recherche-Assistenten für das digitale Satzungs- und Beschlussarchiv der Stadtverwaltung Musterstadt“*  
**Auftraggeber:** Stadt Musterstadt (Amt für Digitalisierung und IT)  
**Auftragnehmer:** Jarvis GmbH  

```
+-----------------------------------------------------------------------------------+
|                            STRUKTUR DES ANGEBOTS                                  |
+-----------------------------------------------------------------------------------+
| 1. Verständnis & Ziele   --> Problemstellung & Mehrwert                           |
| 2. Technische Lösung     --> RAG-Architektur & Datenschutz (DSGVO/BSI)            |
| 3. Zeit- & Meilensteinplan --> 12 Wochen Pilotierung                              |
| 4. Preisrahmen           --> Feste Pauschale / Tagessätze                         |
+-----------------------------------------------------------------------------------+
```

### 1. Verständnis der Ausgangslage & Zielsetzung
* **Herausforderung:** Mitarbeiter und Bürger verbringen viel Zeit mit der manuellen Suche in tausenden heterogenen PDF-Dokumenten (Beschlüsse, Satzungen seit 1990). Schlagwortsuchen liefern unpräzise Treffer.
* **Ziel:** Bereitstellung eines intuitiven, semantischen Assistenzsystems, das komplexe Anfragen in natürlicher Sprache beantwortet, genaue Quellenangaben mit Seitenzahl liefert und Falschaussagen (Halluzinationen) nachweisbar minimiert.

### 2. Lösungskonzept
* **Architektur:** Retrieval-Augmented Generation (RAG).
  * *Ingestion:* Automatisierte Pipeline zur Extraktion, Bereinigung und Chunking von Beschluss-PDFs.
  * *Vektordatenbank:* Open-Source-Vektor-Engine (z. B. Qdrant / Chroma), gehostet im BSI C5-zertifizierten Rechenzentrum oder in der Rechenzentrums-Infrastruktur der Stadt.
  * *KI-Modell:* Datenschutzkonformes Open-Source-LLM (z. B. Mistral Large / Llama 3) via deutschem Hosting; keine Datenweitergabe an Drittstaaten.
* **User Interface:** Leichtgewichtiges Web-UI mit Zitierfunktion und Quellen-Verlinkung, barrierefrei nach BITV 2.0.

### 3. Zeit- und Meilensteinplan (Laufzeit: 12 Wochen)

| Phase | Zeitraum | Inhalt / Meilenstein |
|---|---|---|
| **Phase 1: Setup & Datenanalyse** | Woche 1–3 | Datenextraktion, Parsing-Pipelines, Datenschutz-Auditierung |
| **Phase 2: RAG-Pipeline & Modell-Setup** | Woche 4–7 | Embedding-Generierung, Vektordatenbank, Prompt-Engineering, Halluzinations-Guardrails |
| **Phase 3: UI-Entwicklung & Pilot-Test** | Woche 8–10 | Anbindung Web-Frontend, geschlossener Beta-Test mit 15 Power-Usern der Stadt |
| **Phase 4: Abnahme, Schulung & Rollout** | Woche 11–12 | Schulung der Key-User, Dokumentation, Betriebsübergabe |

### 4. Preisrahmen (Kalkulation)

*Kalkuliert als Festpreisangebot im Rahmen einer Unterschwellenvergabe:*

* **Senior AI Engineer / Lead Architect:** 22 Personentage (PT) à 1.300 € = **28.600 €**
* **Full-Stack Developer (UI/Integration):** 16 PT à 1.050 € = **16.800 €**
* **Projektleitung & Schulung/Dokumentation:** 7 PT à 950 € = **6.650 €**
* **Gesamtpreis (Dienstleistung, netto):** **52.050 €** *(zzgl. 19 % USt.)*  
*(Optionale Wartung/Betrieb nach Ablauf des Piloten: ca. 1.200 € / Monat netto).*

---

## 4. Checkliste: Was braucht eine GmbH zur Portal-Registrierung?

Bevor Jarvis GmbH an Ausschreibungen teilnehmen kann, müssen folgende organisatorische und technische Grundlagen vorbereitet werden:

### A. Rechtliche und steuerliche Nachweise (Bereitstellen als PDF, max. 3–6 Monate alt)
- [ ] **Handelsregisterauszug (HRB):** Aktueller Auszug (Amtsgericht).
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:** Ausgestellt vom zuständigen Finanzamt.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Nachweis des aktiven Gewerbes.
- [ ] **Auszug aus dem Gewerbezentralregister (GZR):** Zur Vorlage bei Behörden (Nachweis der Zuverlässigkeit).
- [ ] **Unbedenklichkeitsbescheinigungen der Sozialversicherungsträger:** Von allen Krankenkassen, bei denen Mitarbeiter gemeldet sind, sowie der Berufsgenossenschaft (z. B. BG ETEM / VBG).

### B. Technische Voraussetzungen & Digitale Identität
- [ ] **Unternehmenskonto / ELSTER-Zertifikat:** Viele Portale nutzen das „Mein Unternehmenskonto“ (MUK) auf ELSTER-Basis für die Authentifizierung.
- [ ] **Elektronische Signatur:** Mindestens fortgeschrittene, oft sogar **qualifizierte elektronische Signatur (QES)** (z. B. D-Trust, Sign-Me oder Signaturkarte) für die rechtsverbindliche Angebotsabgabe ohne Medienbruch.
- [ ] **Bieter-Software:** Installation gängiger Bietertools (z. B. *Bietercockpit* der e-Vergabe, *AI Vergabemanager* Java-Clients).

### C. Versicherung & Finanzen
- [ ] **Betriebs- & IT-Haftpflichtversicherung:** Deckungsbestätigung (üblich: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 500.000 € bis 1 Mio. € für echte Vermögensschäden).
- [ ] **Bankauskunft / Bonitätsnachweis:** Teilweise formlose Bestätigung der Hausbank oder Creditreform-Auskunft.

### D. Inhaltliche Vorbereitung (Bieter-Baukasten)
- [ ] **Einheitliche Europäische Eigenerklärung (EEE):** Vorgefertigtes Formular zur schnellen Eigenerklärung bzgl. Ausschlussgründen und Eignung.
- [ ] **Standard-Unternehmensprofil:** 1–2 Seiten mit Kernkompetenzen, Mitarbeiterprofilen (anonymisierte CVs nach BSI- oder Standard-Vorgaben) und Tools.
- [ ] **Referenzmatrix:** Aufbereitung bisheriger Projekte (Kunde, Leistungszeitraum, Auftragswert, eingesetzte Technologien) mit Ansprechpartner für Rückfragen.

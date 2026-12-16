# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Vergaberecherche & Angebotsvorbereitung

**Erstellt durch:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Entwurf / Recherche (Keine finale Abgabe / reine Vorbereitung)  
**Datum:** Aktueller Bearbeitungsstand  

---

## 1. Fünf typische Vergabeportale in Deutschland

*Hinweis: Vergabeplattformen unterliegen kontinuierlichen Konsolidierungen (u. a. durch das Onlinezugangsgesetz und Standards wie XVergabe). URLs und Detailmasken können sich ändern.*

1. **e-Vergabe des Bundes (`evergabe-online.de` / `bund.de`)**  
   * **Ebene:** Bund und nachgeordnete Bundesbehörden (z. B. Beschaffungsamt des BMI, Bundeswehr, Bundesnetzagentur).  
   * **Relevanz:** Größter bundesweiter Marktplatz; hier finden sich auch Digitalisierungsprogramme von Ministerien.
2. **Deutsches Vergabeportal (`dtvp.de`) / Regionale Vergabemarktplätze (z. B. NRW, Hessen)**  
   * **Ebene:** Kommunen, Landkreise, Landesbehörden.  
   * **Relevanz:** Technisch führendes Netzwerk für Unterschwellen- und Oberschwellenvergaben vieler Städte und Zweckverbände.
3. **TED (Tenders Electronic Daily / `ted.europa.eu`)**  
   * **Ebene:** EU-weit (für Deutschland ab den EU-Schwellenwerten, aktuell ca. 221.000 € für Dienstleistungen im klassischen Bereich; Schwellenwerte ändern sich turnusmäßig alle zwei Jahre).  
   * **Relevanz:** Pflichtplattform für größere IT- und KI-Projekte sowie Rahmenverträge.
4. **Auftragsberatungsstellen / Landesportale (z. B. `auftraege.bayern.de` oder `vergabe.hessen.de`)**  
   * **Ebene:** Bundesländer und deren Kommunen.  
   * **Relevanz:** Starker Fokus auf den regionalen Mittelstand; oft vereinfachte Verfahren für kleinere Auftragsvolumina.
5. **Subreport ELViS (`subreport-elvis.de`) / Deutsches Ausschreibungsblatt**  
   * **Ebene:** Gemischt (viele Stadtwerke, Universitäten, kommunale IT-Dienstleister).  
   * **Relevanz:** Häufige Ausschreibungen von Pilotprojekten und Forschungs-/Innovationsaufträgen durch Hochschulen und kommunale Eigenbetriebe.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Für eine kleine GmbH sind generalistische Großausschreibungen (z. B. "Gesamterneuerung Fachverfahren") unrealistisch. Erfolgversprechend sind spezialisierte Nischen mit Fokus auf Agilität, Prototyping und Datenschutz:

### A. Machbarkeitsstudien & Proof of Concept (PoC) für GenAI / NLP
* **Beispiel:** *„Erstellung einer Machbarkeitsstudie und eines PoC zur automatisierten Triage von Bürgeranliegen per E-Mail für die Kreisverwaltung X.“*  
* **Begründung:** Diese Aufträge liegen oft im Unterschwellenbereich (20.000 € bis 80.000 €) und werden teils über Verhandlungsvergaben ohne Teilnahmewettbewerb vergeben. Große Systemhäuser meiden diese Volumina wegen zu hoher Gemeinkosten. Eine agile GmbH kann hier mit Fachkompetenz, schneller Lieferfähigkeit und individueller Betreuung punkten.

### B. Konzeption und Implementierung DSGVO-konformer interner Wissensassistenten (RAG-Systeme)
* **Beispiel:** *„Einführung eines semantischen Suchassistenten über das interne Vorschriften- und Archivwesen der Anstalt öffentlichen Rechts Y.“*  
* **Begründung:** Der öffentliche Sektor darf Standard-Cloud-Lösungen (wie reguläres ChatGPT) aus Datenschutzgründen selten einsetzen. Eine kleine GmbH, die Open-Source-Modelle (z. B. Mistral, Llama-Derivate) auf deutschen/europäischen Servern (z. B. IONOS Cloud, Open Telekom Cloud) oder On-Premise orchestriert (Retrieval-Augmented Generation), besitzt ein klares Differenzierungsmerkmal.

### C. Datenaufbereitung, Anonymisierung und synthetische Daten für Open-Data-Projekte
* **Beispiel:** *„Entwicklung einer Pipeline zur automatischen Schwärzung und DSGVO-konformen Pseudonymisierung von Ratsdokumenten.“*  
* **Begründung:** Öffentliche Stellen stehen unter Druck, Daten bereitzustellen (Open Data / Transparenzgesetze), scheitern aber am manuellen Aufwand der Anonymisierung. Dies ist ein klar umrissenes, technisches Arbeitspaket, das wenig Schnittstellenrisiko birgt und sich ideal für Spezialisten eignet.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibungstitel:** *Pilotprojekt: KI-gestützte Vorqualifizierung und Textanalyse im Posteingang der Beispielland-Behörde*  
**Auftraggeber:** Digitalisierungsstab der Landesdirektion Musterstadt  
**Bieter:** Jarvis GmbH  

---

### I. Verständnis der Ausgangslage & Zielsetzung
* **Ausgangslage:** Die Landesdirektion verzeichnet täglich hunderte unstrukturierte E-Mail- und PDF-Eingänge. Die manuelle Zuweisung an die zuständigen Referate bindet qualifiziertes Fachpersonal und führt zu Verzögerungen.
* **Problem:** Medienbrüche, strenge Datenschutzauflagen (Verarbeitung von Bürgerdaten/Bescheiden) und unvollständige Metadaten bei Eingang.
* **Ziel:** Etablierung eines automatisierten Assistenzsystems, das:
  1. Dokumente einliest und vorklassifiziert (Kategorie, Dringlichkeit, Zuständigkeit),
  2. Personenbezogene Daten automatisch erkennt und maskieren kann,
  3. Dem Sachbearbeiter strukturierte Routing- und Antwortvorschläge unterbreitet (Human-in-the-Loop-Prinzip).

### II. Lösungskonzept (Technologie & Vorgehen)
* **Architektur:** 
  * Einsatz eines containerisierten Open-Source-LLM (z. B. Mistral/Llama), gehostet im BSI-zertifizierten Rechenzentrum des Kunden oder eines deutschen Cloud-Anbieters.
  * Integration eines vortrainierten Named-Entity-Recognition-Modells (NER) zur DSGVO-konformen Schwärzung/Kennzeichnung sensitiver Daten vor der Weiterverarbeitung.
* **Schnittstellen:** REST-API zur Übergabe der Klassifikationsergebnisse an das bestehende Dokumenten-Management-System (DMS).
* **Betriebsmodell:** Vollständige Datenhoheit beim Auftraggeber. Kein Abfluss von Trainings- oder Inferenzdaten an US-Hyperscaler.
* **Qualitätssicherung:** Human-in-the-Loop – die KI fällt keine automatischen Verwaltungsakte, sondern macht strukturierte Vorschläge, die vom Personal freigegeben werden.

### III. Zeitplan & Meilensteine (Projektlaufzeit: 12 Wochen)
* **Woche 1–2 (Kick-off & Spezifikation):** Anforderungsabgleich, Bereitstellung anonymisierter Testkorpora, Definition der Klassifikations-Taxonomie.
* **Woche 3–6 (Entwicklung PoC & Pipeline):** Aufbau der Extrahierungs- und Klassifikationspipeline; Feinabstimmung der Prompt-Templates und Klassifikatoren.
* **Woche 7–9 (Pilotbetrieb / Shadow-Run):** Parallelbetrieb zum manuellen Eingang im Referat X; Messung von Präzision (Precision) und Trefferquote (Recall) (Ziel: > 85 % korrekte Erstzuweisung).
* **Woche 10–11 (Iterative Optimierung & DMS-Anbindung):** Feedback-Schleife mit den Endanwendern, Anpassung der Heuristiken.
* **Woche 12 (Abnahme, Schulung & Übergabe):** Bereitstellung der Dokumentation, Übergabe des Betriebsleitfadens, 1-tägige Schulung des IT- und Fachpersonals.

### IV. Indikativer Preisrahmen
*Berechnungsgrundlage: Feste Tagessätze für Fachexperten (Senior AI Consultant / Data Engineer: 1.150 €; Junior Developer: 850 €).*

| Position | Leistung | Aufwand (PT) | Betrag (netto) |
| :--- | :--- | :--- | :--- |
| **Pos. 1** | Konzeption, Datenanalyse & Datenschutzabstimmung | 8 PT | 9.200 € |
| **Pos. 2** | Entwicklung Pipeline, Klassifikation & Prompt-Eng. | 22 PT | 23.500 € |
| **Pos. 3** | Integration (API), Shadow-Run & Tuning | 14 PT | 14.300 € |
| **Pos. 4** | Dokumentation, Abnahmebegleitung & Schulung | 6 PT | 6.200 € |
| **Gesamt** | **Festpreisrahmen (netto zzgl. USt.)** | **50 PT** | **53.200 €** |

---

## 4. Checkliste: Was benötigt eine GmbH für die Vergabe-Registrierung?

Bevor Angebote eingereicht werden können, müssen die formalen und technischen Eignungskriterien zwingend erfüllt sein:

### A. Unternehmensdaten & Rechtliches
- [ ] **Aktueller Handelsregisterauszug (HRB):** Nicht älter als 6 Monate.
- [ ] **Gewerbeanmeldung:** Für die Jarvis GmbH am aktuellen Firmensitz.
- [ ] **Auszug aus dem Transparenzregister:** Nachweis der wirtschaftlich Berechtigten.
- [ ] **Gewerbezentralregisterauszug (Belegart 9):** Behördliches Führungszeugnis zur Prüfung, dass keine Ausschlussgründe (z. B. Korruption, Subventionsbetrug) vorliegen.

### B. Steuer- & Sozialversicherungsnachweise (Eigenerklärungen / Bescheinigungen)
- [ ] **Unbedenklichkeitsbescheinigung des Finanzamts:** Bestätigung über pünktliche Steuerzahlung (nicht älter als 3 Monate).
- [ ] **Unbedenklichkeitsbescheinigungen der Krankenkassen:** Von allen gesetzlichen Kassen, bei denen Mitarbeitende versichert sind.
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über gezahlte Beiträge zur gesetzlichen Unfallversicherung.

### C. Versicherungen & Finanzdaten
- [ ] **Betriebs- & IT-Haftpflichtversicherung:** Bestätigung der Deckungssummen (oft gefordert: mind. 2–3 Mio. € für Personen-/Sachschäden, mind. 500.000 € bis 1 Mio. € für echte Vermögens-/IT-Schäden).
- [ ] **Umsatzerklärungen:** Angabe des Gesamtumsatzes und des tätigkeitsspezifischen Umsatzes der letzten 3 Geschäftsjahre (für junge GmbHs ggf. Rumpfjahre darlegen).

### D. Technische & Fachliche Eignung
- [ ] **Referenzliste:** 2–3 vergleichbare Projekte (Titel, Auftraggeber, Volumen, Leistungszeitraum). *Tipp: Auch private Kundenprojekte oder Förderprojekte zählen oft.*
- [ ] **Mitarbeiterprofile / Berater-CVs:** Nachweis relevanter Qualifikationen (z. B. Informatik-Studium, Zertifizierungen wie Cloud-Architekt, Datenschutzbeauftragter).
- [ ] **Sicherheits- & Datenschutzkonzept:** Nachweis über DSGVO-Konformität (z. B. Standard-AVV, IT-Sicherheitsleitfaden; ISO 27001 / BSI IT-Grundschutz ist oft von Vorteil).

### E. Portal-Infrastruktur & Signaturwerkzeuge
- [ ] **Unternehmenskonto / ELSTER-Zertifikat:** Zur eindeutigen Unternehmensauthentifizierung auf Plattformen wie der Bundes-eVergabe.
- [ ] **Qualifizierte Elektronische Signatur (qeS):** Signaturkarte/Fernsignatur (z. B. über D-Trust oder Bundesdruckerei) für Verträge, die eine formstrenge Signatur verlangen (viele Portale erlauben heute alternativ die Textform nach § 126b BGB, die qeS bleibt jedoch für bestimmte Verfahren Pflicht).
- [ ] **Installierte Bietertools:** z. B. Bieter-Client der e-Vergabe oder Java-Umgebungen, falls von älteren Portalen gefordert.

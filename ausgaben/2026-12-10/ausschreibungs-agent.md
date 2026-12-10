# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Recherche & Angebotsvorbereitung
**Organisation:** Jarvis GmbH  
**Rolle:** Ausschreibungs-Agent (Recherche & Konzeption)  
**Status:** Interner Bericht / Entwurf (Keine verbindliche Abgabe)

---

## 1. Fünf typische Portale für öffentliche Ausschreibungen in Deutschland

| Portal | Betreiber / Ebene | Typische Ausschreibungsinhalte |
| :--- | :--- | :--- |
| **1. e-Vergabe des Bundes** (`evergabe-online.de`) | Beschaffungsamt des BMI / Bundesverwaltung | Bundesweite IT-Dienstleistungen, Digitalisierungsprojekte von Bundesministerien und -behörden. |
| **2. bund.de (Verwaltungsportal des Bundes)** | Bundesverwaltungsamt | Aggregator für Ausschreibungen des Bundes, der Länder und Kommunen; gute zentrale Recherchebasis. |
| **3. Vergabemarktplatz NRW** (`vergabe.nrw.de` / regional) *(stellvertretend für Landesportale)* | Land Nordrhein-Westfalen (d-NRW) | Landesbehörden, Kommunen, Hochschulen; stark bei regionalen Digitalisierungs- und Beratungsaufträgen. *(Hinweis: Andere Bundesländer betreiben analoge Plattformen wie z. B. Auftragsberatungsstellen oder vergabe.bayern.de).* |
| **4. Subreport ELViS** (`subreport.de`) | Subreport Verlag (privater Plattformbetreiber) | Sehr verbreitet bei Stadtwerken, Kommunalverwaltungen und Körperschaften öffentlichen Rechts für Fachdienste und IT. |
| **5. TED (Tenders Electronic Daily)** | Amt für Veröffentlichungen der EU | EU-weite Ausschreibungen oberhalb der Schwellenwerte; Pflicht für große Rahmenverträge, aber auch zur Identifikation von Subunternehmer-Chancen bei Generalübernehmern. |

---

## 2. Drei gewinnbare Auftragsarten für eine KI-Boutique-GmbH

Kleine Dienstleister scheitern oft an den Eignungskriterien großer Rahmenverträge (z. B. 10 Mio. € Mindestumsatz). Folgende Nischen bieten jedoch realistische Erfolgschancen:

### Auftragsart 1: Machbarkeitsstudien & Proof of Concepts (PoC) für KI-Anwendungsfälle
* **Typischer Rahmen:** Unterschwellenvergabe / Verhandlungsvergabe ohne Teilnahmewettbewerb (Volumen: 15.000 € – 60.000 €).
* **Begründung:** Behörden müssen vor großen Investitionen den Nutzen und Datenschutz risikofrei evaluieren. Für kleine GmbHs ist das ideal: Es wird spezialisiertes Expertenwissen gefordert, agile Methoden sind erwünscht, und formale Umsatzhürden sind gering.

### Auftragsart 2: Konzeption & Umsetzung DSGVO-konformer RAG-Systeme (Wissensmanagement / FAQ-Chatbots)
* **Typischer Rahmen:** Beschränkte Ausschreibung oder Verhandlungsvergabe von Kommunen / Landkreisen.
* **Begründung:** Kommunale Verwaltungen stehen unter Druck, Bürgerservices zu digitalisieren (OZG) und Personalmangel auszugleichen. Große Systemhäuser bieten oft starre Standardsoftware an. Eine spezialisierte KI-GmbH kann hier mit On-Premises- oder datenschutzkonformen Sovereign-Cloud-Lösungen (Hosting in Deutschland) und schneller Anpassbarkeit punkten.

### Auftragsart 3: KI-Readiness-Assessments, Schulungen & Prompt-Engineering-Workshops
* **Typischer Rahmen:** Direktauftrag / Freihändige Vergabe (unter 25.000 € bzw. länderspezifischen Wertgrenzen).
* **Begründung:** Der Vergabeaufwand ist minimal. Öffentliche Auftraggeber suchen praxiserfahrene Referenten, die Mitarbeitenden den sicheren Umgang mit GenAI vermitteln. Die Zuschlagskriterien stützen sich fast vollständig auf Trainer-Profile und Didaktik statt auf Unternehmensgröße.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung (fiktiv):** *„Konzeption und PoC-Implementierung einer KI-gestützten Vorsortierung und Extraktion für den zentralen Posteingang des Landkreises Musterstadt“*  
**Auftraggeber:** Landkreis Musterstadt  
**Verfahren:** Verhandlungsvergabe nach UVgO

---

### I. Verständnis der Ausgangslage & Zielsetzung
* **Status quo:** Hohes tägliches Aufkommen an unstrukturierten Bürgeranfragen und Anträgen per E-Mail und Scan-PDF. Manuelle Zuordnung an Fachämter bindet erhebliche Personalkapazitäten.
* **Problemstellung:** Fehleranfällige Zuweisung bei bereichsübergreifenden Themen, Medienbrüche und strenge Datenschutzanforderungen bezüglich personenbezogener Daten (Art. 9 DSGVO).
* **Ziel:** Entwicklung eines funktionsfähigen PoC zur automatisierten Textklassifikation (Routing) und Extraktion von Kernmetadaten (Aktenzeichen, Name, Anliegen) unter strikter Einhaltung von Sicherheitsstandards („Human-in-the-Loop“).

### II. Lösungskonzept & Methodik
1. **Technologiewahl:**
   * Einsatz eines quelloffenen, lokal betriebenen Sprachmodells (z. B. europäische/Open-Source-Modelle via lokaler GPU oder zertifizierter Gov-Cloud-Umgebung).
   * Verzicht auf externe US-Hyperscaler-APIs zur Gewährleistung vollständiger DSGVO-Konformität.
2. **Architektur:**
   * **Modul 1 (OCR/Parsing):** Extraktion von Rohdaten aus Scans und Mails.
   * **Modul 2 (Klassifikator):** Zuweisung zu vordefinierten Taxonomien der Fachämter inklusive Konfidenzwert.
   * **Modul 3 (Review-Dashboard):** Benutzeroberfläche für das Poststellenpersonal zur Freigabe/Korrektur (Human-in-the-Loop).
3. **Qualitätssicherung & Datenschutz:**
   * Anonymisierungs-/Pseudonymisierungs-Pipeline vor der Modellverarbeitung.
   * Bereitstellung von Logging- und Audit-Mechanismen.

### III. Zeitplan & Meilensteine (Laufzeit: 10 Wochen)
* **Woche 1–2 (M1):** Anforderungserhebung, Datenstichprobe & Datenschutzfreigabe (DSFA-Check).
* **Woche 3–5 (M2):** Modell-Setup, Feinabstimmung (Fine-Tuning/Embedding-Aufbau) auf historische Musterdaten.
* **Woche 6–8 (M3):** Integration des Review-Frontends und interner Testbetrieb im Landkreis.
* **Woche 9–10 (M4):** Evaluierungsbericht, Performance-Messung (F1-Score, Zeitersparnis), Abschlusspräsentation und Empfehlungsbericht für den Rollout.

### IV. Preisrahmen & Aufwandsschätzung
*Kalkulation basiert auf standardisierten Tagessätzen für Senior-KI-Consultants/Engineers:*
* **Senior AI Engineer / Solution Architect:** 18 PT à 1.150 € = 20.700 €
* **Data Privacy / Governance Specialist:** 5 PT à 1.100 € = 5.500 €
* **Projektleitung & Schulung/Dokumentation:** 7 PT à 950 € = 6.650 €
* **Gesamt-Festpreis (Netto):** **32.850 € zzgl. USt.** *(im Rahmen kommunaler Unterschwellenbudgets)*

---

## 4. Checkliste: Was benötigt eine GmbH für die Portal-Registrierung?

Bevor Angebote eingereicht werden können, müssen die Vergabeplattformen freigeschaltet und Unterlagen vorab zusammengestellt werden:

### A. Technische & Administrative Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto / Signaturkarte:** Zwingend notwendig für den Identitätsnachweis und das rechtsgültige digitale Signieren von Angeboten (oft reicht Textform gem. § 126b BGB, viele fordern jedoch die fortgeschrittene oder qualifizierte elektronische Signatur / Zertifikate).
- [ ] **Kompatible Software:** Installation gängiger Bietertools (z. B. *Vergabe-Bietertool / ANACOS*) und Java-Laufzeitumgebungen, sofern vom Portal verlangt.
- [ ] **Zentrale Unternehmensstammdaten:** USt-IdNr., Steuernummer, Amtsgericht & HRB-Nummer, D-U-N-S-Nummer (optional, aber nützlich).

### B. Standard-Eignungsnachweise (Aktualität meist ≤ 3 bis 6 Monate)
- [ ] **Handelsregisterauszug (aktuell):** Nachweis der Vertretungsberechtigung der Geschäftsführer.
- [ ] **Gewerbeanmeldung / Gewerbeummeldung:** Kopie des amtlichen Scheins.
- [ ] **Bescheinigung in Steuersachen:** Vom zuständigen Finanzamt (Nachweis steuerlicher Zuverlässigkeit).
- [ ] **Unbedenklichkeitsbescheinigungen der Sozialversicherungsträger:** Von allen gesetzlichen Krankenkassen, bei denen Mitarbeitende versichert sind, sowie der Minijob-Zentrale.
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft:** Nachweis über gezahlte Beiträge zur gesetzlichen Unfallversicherung.
- [ ] **Betriebshaftpflichtversicherung:** Bestätigung der Versicherung über Deckungssummen für Personen-, Sach- und echte Vermögensschäden (besonders IT-Haftpflicht ist bei IT-Ausschreibungen Pflicht).

### C. Standarderklärungen & Profile (Dokumenten-Repository)
- [ ] **Eigenerklärung zu Ausschlussgründen:** Nachweis, dass keine schweren Verfehlungen (§§ 123, 124 GWB) vorliegen (z. B. Insolvenz, Bestechung, Schwarzarbeit).
- [ ] **Verpflichtungserklärung Mindestlohn & Tariftreue:** Je nach Bundesland spezifische Vordrucke (z. B. TVgG-NRW, LTMG).
- [ ] **Profil- und Referenzblätter:** 2–3 standardisierte Referenzbeschreibungen vergleichbarer Projekte mit Angabe von Ansprechpartnern, Umfang und Leistungszeitraum.
- [ ] **Mitarbeiterprofile / CVs:** Anonymisierte oder standardisierte Qualifikationsprofile der Schlüsselpersonen (wichtig für die Eignungsprüfung).

*(Tipp zur Prozessbeschleunigung: Die Präqualifizierung über das Amtliche Verzeichnis präqualifizierter Unternehmen – AVPQ – spart das wiederholte Hochladen von Einzelnachweisen).*

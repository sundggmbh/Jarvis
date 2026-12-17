# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Ausschreibungs-Monitoring & Angebotsvorbereitung
**Rolle:** Ausschreibungs-Agent der Jarvis GmbH  
**Status:** Interner Entwurf / Recherche- und Skizzenbasis (Keine rechtsverbindliche Angebotsabgabe)

---

## 1. Portale für öffentliche Ausschreibungen in Deutschland

| Portal | Ebene / Träger | Schwerpunkt & Relevanz für IT/KI |
| :--- | :--- | :--- |
| **1. evergabe-online.de** | Bund (Beschaffungsamt des BMI u. a.) | Zentrales Vergabeportal der Bundesverwaltung. Sehr hohe Relevanz für bundesweite IT-Rahmenverträge und Fachanwendungen. |
| **2. service.bund.de** | Bund, Länder, Kommunen | Aggregator für Ausschreibungen und Stellenangebote des gesamten öffentlichen Dienstes; gute Meta-Suche für kleinere Pilotprojekte. |
| **3. DTVP (Deutsches Vergabeportal)** | Kommunen, Länder, Körperschaften | Weit verbreitetes E-Vergabe-Portal für kommunale IT-Ausschreibungen, Stadtwerke und Landesbehörden. |
| **4. Regionale Marktplätze** *(z. B. vergabe.NRW, vergabe.bayern)* | Bundesländer & zugehörige Kommunen | Wichtig für lokale Digitalisierungsinitiativen (z. B. Smart-City-Mittel, Landesförderungen für Verwaltungs-KI). |
| **5. TED (Tenders Electronic Daily)** | EU-weit (inkl. Bund/Länder oberhalb Schwellenwert) | Gesetzlich vorgeschrieben für Vergaben oberhalb der EU-Schwellenwerte (*Hinweis: Für ein KMU relevant bei Losvergaben oder Konsortien*). |

---

## 2. Drei Beispiel-Auftragsarten für eine kleine KI-GmbH

### A. Intelligente Dokumentenextraktion & Posteingangsklassifizierung (IDP)
* **Worum geht es?** Automatisierte Triage, OCR und strukturierte Datengewinnung aus heterogenen Antragsunterlagen (PDFs, Scans) im Bürger- oder Bauamt.
* **Warum gewinnbar?**
  * Behörden suchen oft nach spezialisierten, DSGVO-konformen On-Premise- oder Gov-Cloud-Lösungen.
  * Projekte werden häufig unterhalb der EU-Schwellenwerte (UVgO) als Pilotierung oder Fachlos ausgeschrieben, wo Großkonzerne oft zu starr und teuer sind.

### B. Behördeninterne Wissensassistenz (Souveränes RAG-System)
* **Worum geht es?** Bereitstellung einer internen Such- und Frage-Antwort-Plattform (Retrieval-Augmented Generation) über Dienstanweisungen, Gesetze und Ratsbeschlüsse.
* **Warum gewinnbar?**
  * Hoher akuter Leidensdruck durch Pensionierungswellen (Wissensverlust).
  * Eine agile GmbH kann ein maßgeschneidertes Open-Source-Modell (z. B. Llama/Mistral im behördeneigenen Rechenzentrum) schneller und datenschutzkonformer implementieren als standardisierte US-Cloud-Lösungen.

### C. Machbarkeitsstudien & Prototyping (PoC) zur KI-Readiness
* **Worum geht es?** Evaluierung von KI-Potenzialen für eine spezifische Fachbehörde, Erstellung von Architekturentwürfen und Bau eines "Proof of Concept".
* **Warum gewinnbar?**
  * Geringe Haftungsrisiken, geringes gefordertes Mindestumsatz-Volumen in den Eignungskriterien.
  * Vergabe erfolgt oft über Verhandlungsvergaben ohne Teilnahmewettbewerb oder freihändige Vergaben, bei denen Methodenkompetenz und Agilität überzeugen.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Pilotprojekt: Implementierung eines datenschutzkonformen KI-Assistenten zur automatisierten Vorprüfung von Bauantragsakten“ (Kommune, 100.000 EW)*

### 1. Verständnis der Aufgabenstellung
Die Bauaufsichtsbehörde verzeichnet steigende Bearbeitungszeiten durch unvollständig eingereichte Unterlagen. Ziel ist die Implementierung eines KI-gestützten Assistenzsystems, das eingereichte Unterlagen (PDFs, Pläne, textliche Festsetzungen) semantisch auf Vollständigkeit prüft, Abweichungen zu Bebauungsplänen markiert und die Sachbearbeitung entlastet, ohne hoheitliche Entscheidungen automatisiert zu treffen (*Human-in-the-Loop*).

### 2. Technisches Lösungskonzept
* **Architektur:** On-Premise-Deployment oder Hosting im BSI C5-zertifizierten Rechenzentrum.
* **Modellbasis:** Lokales, offenes Large Language Model (LLM) mit Retrieval-Augmented Generation (RAG) und OCR-Vorverarbeitung.
* **Datenschutz:** 100 % DSGVO-konform, kein Rückfluss von Trainingsdaten an Dritte.
* **Schnittstellen:** Bereitstellung einer standardisierten REST-API zur Übergabe von Metadaten an das bestehende Dokumentenmanagementsystem (DMS).

### 3. Zeit- und Meilensteinplan
* **Woche 1–3 (Phase 1):** Kick-Off, Anforderungsanalyse, Bereitstellung der Testdaten & Infrastruktur.
* **Woche 4–7 (Phase 2):** Modell-Feintuning, Pipeline-Aufbau (OCR + RAG) und Prototyp-Integration.
* **Woche 8–10 (Phase 3):** Testbetrieb mit Referenzfällen, Usability-Feedback durch Sachbearbeiter.
* **Woche 11–12 (Phase 4):** Endabnahme, Dokumentation, Schulung der Key-User, Übergabe.

### 4. Indikativer Preisrahmen *(nach EVB-IT Dienstleistungs-/Erstellungsvertrag)*
* **Initiales Setup & Fachkonzeption:** 8.500 €
* **Implementierung & Daten-Pipeline:** 28.000 €
* **Testbetrieb, Qualitätssicherung & Tuning:** 9.500 €
* **Schulung & Betriebsdokumentation:** 4.000 €
* **Gesamtbudget (netto):** **50.000 €** *(Optional: Wartung/Support ab Monat 4: 1.200 € / Monat)*

---

## 4. Checkliste: Was benötigt die GmbH zur Registrierung auf E-Vergabe-Portalen?

Um bei Vergaben formale Ausschlüsse zu verhindern, müssen folgende Nachweise vorab konsolidiert vorliegen:

### A. Technische & Account-Voraussetzungen
- [ ] **MUK / ELSTER-Unternehmenskonto:** Zentrales Unternehmenskonto (zunehmend bundesweiter Standard für Behördenzugänge).
- [ ] **Signaturmittel:** Je nach Portal fortgeschrittene elektronische Signatur (FES) oder qualifizierte elektronische Signatur (QES) für Geschäftsführer / Prokuristen.
- [ ] **Bietertool-Kompatibilität:** Java-Laufzeitumgebungen bzw. proprietäre Bieter-Clients (z. B. *Governikus / Bietercockpit* für eVergabe-Systeme).

### B. Gesellschafts- & Steuerrechtliche Nachweise
- [ ] **Handelsregisterauszug:** Aktuell (i. d. R. nicht älter als 3–6 Monate).
- [ ] **Gewerbeanmeldung / -ummeldung:** Aktuelle Abschrift.
- [ ] **Umsatzsteuer-ID:** Nachweis der Zuteilung durch das BZSt.
- [ ] **Unbedenklichkeitsbescheinigung des Finanzamts:** Bescheinigung in Steuersachen (nicht älter als 3 Monate).
- [ ] **Unbedenklichkeitsbescheinigung der Krankenkassen:** Von den Einzugsstellen, bei denen die Mehrheit der Mitarbeiter versichert ist.
- [ ] **Bescheinigung der Berufsgenossenschaft:** Nachweis der Mitgliedschaft und Beitragsentrichtung.

### C. Standard-Eigenerklärungen (Ausschreibungs-Readiness)
- [ ] **Eigenerklärung zu Ausschlussgründen:** Erklärung nach §§ 123, 124 GWB (keine Insolvenz, keine schweren Verfehlungen, keine Bestechung).
- [ ] **Nachweis einer Betriebshaftpflichtversicherung:** Deckungssummen für Vermögensschäden, Sach- und Personenschäden (mind. übliche IT-Branchenstandards, oft 1–2 Mio. €).
- [ ] **Erklärungen zur Tariftreue und Mindestlohn:** Spezifisch je nach Bundesland-Vergabegesetz.
- [ ] **Referenzliste:** Mindestens 2–3 anonymisierbare Referenzprojekte im Bereich IT/Software/KI aus den letzten 3 Jahren.

# Arbeitsprobe: ausschreibungs-agent

# Jarvis GmbH – Ausschreibungs-Agenturbericht
**Status:** Internes Arbeitsdokument / Entwurf (Keine verbindliche Einreichung)  
**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Datum:** [Aktueller Bearbeitungsstand]

---

## 1. Top-5 Vergabeportale für öffentliche Aufträge in Deutschland

Für den deutschen Markt sind sowohl bundesweite als auch landes- und europaspezifische E-Vergabe-Plattformen relevant:

1. **e-Vergabe des Bundes (evergabe-online.de / service.bund.de)**
   * *Ebene:* Bund (Bundesministerien, nachgeordnete Behörden wie Beschaffungsamt des BMI, Bundeswehr etc.).
   * *Relevanz:* Zentrales Portal für bundesweite IT-Ausschreibungen.
2. **TED (Tenders Electronic Daily – ted.europa.eu)**
   * *Ebene:* Europäische Union / Deutschland (Oberschwellenbereich).
   * *Relevanz:* Gesetzlich vorgeschrieben für alle Ausschreibungen oberhalb der EU-Schwellenwerte (für IT-Dienstleistungen zzt. ab 221.000 € für die meisten öffentlichen Auftraggeber; *Hinweis: Schwellenwerte ändern sich alle 2 Jahre*).
3. **Deutsches Vergabeportal (DTVP – dtvp.de)**
   * *Ebene:* Bund, Länder und Kommunen.
   * *Relevanz:* Sehr verbreitetes, privatwirtschaftlich betriebenes Portal, das von vielen Kommunen und Landesbetrieben für Ausschreibungen genutzt wird.
4. **Vergabe.NRW (vergabe.nrw.de) bzw. Vergabe24 (vergabe24.de)**
   * *Ebene:* Bundesländer & Kommunen.
   * *Relevanz:* Länderportale bündeln regionale Vorhaben; Vergabe24 aggregiert Ausschreibungen aus mehreren Bundesländern (insb. Süd- und Mitteldeutschland).
5. **subreport ELViS (subreport.de)**
   * *Ebene:* Kommunen, Stadtwerke, Körperschaften des öffentlichen Rechts.
   * *Relevanz:* Etabliertes E-Vergabe-System für kleinere und mittlere Kommunalprojekte sowie Sektorenauftraggeber.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Große Systemintegratoren dominieren Rahmenverträge im zweistelligen Millionenbereich. Eine kleine, hochspezialisierte GmbH kann jedoch in folgenden Nischen erfolgreich punkten:

### Auftragsart 1: Machbarkeitsstudien & Prototyping (PoC) für Generative KI
* **Beschreibung:** Konzeption und Erprobung von Pilotprojekten (z. B. Evaluation von lokalen LLMs vs. Cloud-Lösungen im Behördenumfeld unter DSGVO-Vorgaben).
* **Begründung:** 
  * Meist unterhalb der EU-Schwellenwerte vergeben (Unterschwellenvergabe / Verhandlungsvergabe).
  * Behörden suchen agile Partner mit tiefem technischem Know-how, um schnell handlungsfähig zu sein, ohne sich sofort an Großkonzerne zu binden.
  * Geringe Referenzhürden im Vergleich zu Großprojekten.

### Auftragsart 2: Intelligente Dokumenten-Extraktion & Formularverarbeitung
* **Beschreibung:** Entwicklung von KI-Pipelines zur automatisierten OCR-, Klassifizierungs- und Extraktionsarbeit für eingehende Anträge (z. B. Bauanträge, Wohngeldanträge, Förderanträge).
* **Begründung:**
  * Klar umgrenztes Arbeitspaket mit messbarem ROI für die Verwaltung.
  * Standardisierte Machine-Learning-/NLP-Aufgabe, die mit kleinen, schlagkräftigen Teams schneller und kosteneffizienter gelöst werden kann als durch schwerfällige Großdienstleister.

### Auftragsart 3: Behörden-Interner RAG-Chatbot (Knowledge Retrieval)
* **Beschreibung:** Aufbau eines geschützten Retrieval-Augmented-Generation-Systems auf Basis interner Richtlinien, Verwaltungsvorschriften und Akten zur Entlastung der Sachbearbeiter.
* **Begründung:**
  * Hoher akuter Modernisierungsdruck im Zuge des OZG (Onlinezugangsgesetz).
  * Lokale Deployment-Fähigkeit (On-Premise oder souveräne Cloud/GovCloud) ist hier Kernkriterium, bei dem flexible KI-Boutiquen durch Unabhängigkeit von proprietären Hyperscalern punkten.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Pilotprojekt: KI-basierte Vorprüfung und semantische Verschlagwortung von Bürgeranträgen im Kreis Musterstadt“*  
**Auftraggeber:** Kreisverwaltung Musterstadt – Digitalisierungsbüro  
**Vergabeart:** Verhandlungsvergabe ohne Teilnahmewettbewerb (Unterschwelle)

```markdown
### A. Verständnis der Aufgabenstellung
Die Kreisverwaltung Musterstadt verzeichnet ein steigendes Antragsvolumen bei gleichbleibenden Personalressourcen. Eingehende Anträge (PDF, Scans) müssen bisher manuell gesichtet, auf Vollständigkeit geprüft und dem zuständigen Fachbereich zugewiesen werden.

**Zielsetzung:**
Implementierung eines datenschutzkonformen KI-Moduls, das Antragsunterlagen automatisiert:
1. Klassifiziert (Antragsart zuordnet),
2. Auf Pflichtangaben und Vollständigkeit vorprüft,
3. Die Sachbearbeitung via Dashboard strukturiert unterstützt (Human-in-the-Loop).

### B. Lösungskonzept
* **Architektur:** On-Premise-fähige Pipeline oder Betrieb im BSI C5-zertifizierten deutschen Rechenzentrum.
* **Technologie:** 
  * Open-Source-basierte Transformer-Modelle / multimodale Extraktion (keine Weiterleitung schutzbedürftiger Bürgerdaten an Drittstaaten).
  * Semantische Extraktion über Retrieval-Augmented Generation (RAG) mit lokaler Vektordatenbank.
* **Human-in-the-Loop:** Die KI trifft keine autonomen Verwaltungsentscheidungen; sie liefert Vorschläge und markiert Unstimmigkeiten zur Freigabe durch den Sachbearbeiter.
* **Schnittstellen:** REST-API zur Übergabe an das bestehende Dokumenten-Management-System (DMS).

### C. Zeitplan & Meilensteine (Laufzeit: 14 Wochen)
* **Woche 1–3 (Phase 1):** Anforderungsanalyse, Datensichtung & Bereitstellung der sicheren Infrastruktur.
* **Woche 4–8 (Phase 2):** Modellfeinabstimmung, Pipeline-Entwicklung & Prototypische Integration.
* **Woche 9–11 (Phase 3):** Testphase im Fachbereich, Evaluation von Genauigkeit & Falsch-Positiv-Raten.
* **Woche 12–14 (Phase 4):** Betriebsübergabe, Schulung der Mitarbeitenden & Abschlussbericht.

### D. Indikativer Preisrahmen
Kalkulation basierend auf Zeit- und Materialbasis (Aufwandsschätzung: ca. 45 Personentage à 1.150 €):

| Position | Leistung | Aufwand (PT) | Betrag (netto) |
| :--- | :--- | :--- | :--- |
| 1. Konzeption & Setup | Architektur, Datenschutzkonzept, Setup | 8 PT | 9.200 € |
| 2. KI-Pipeline | Entwicklung Klassifikation & Extraktion | 20 PT | 23.000 € |
| 3. DMS-Integration & UI | Anbindung Schnittstellen / Dashboard | 10 PT | 11.500 € |
| 4. Test, Rollout, Schulung | Validierung, Workshop, Dokumentation | 7 PT | 8.050 € |
| **Gesamtpreis (netto)** | | **45 PT** | **51.750 €** |
*(zzgl. gesetzlicher MwSt. von 19 % = 9.832,50 €; Bruttobetrag: 61.582,50 €)*
```

---

## 4. Checkliste: Registrierungsvoraussetzungen für die Jarvis GmbH

Um an Ausschreibungsverfahren auf Bund-, Länder- und Kommunalebene teilnehmen zu können, müssen vorab folgende Unterlagen und Konten vorbereitet werden:

### 1. Technische & Plattform-Zugänge
- [ ] **Unternehmenskonto / ELSTER-Zertifikat für Organisationen:** Wird für den Login bei `evergabe-online.de` und vielen Landesportalen zwingend benötigt.
- [ ] **Registrierung auf den Kernplattformen:** Benutzerkonten anlegen auf *Bund.de/e-Vergabe*, *DTVP* und dem jeweiligen Landesportal.
- [ ] **Signaturmittel:**
  - Qualifizierte elektronische Signatur (QES) oder fortgeschrittene elektronische Signatur (z. B. via Signaturkarte oder Cloud-Signatur), falls Textform nicht ausreicht.
- [ ] **Bietertool-Software:** Installation eventuell erforderlicher Client-Software (z. B. *Bieter-Cockpit* bei Vergabe.NRW/cosinex oder *Governikus*-Clients).

### 2. Rechtliche & Formale Nachweise (Gültigkeit meist max. 3–6 Monate)
- [ ] **Handelsregisterauszug:** Aktueller Auszug (Amtsgericht).
- [ ] **Gewerbeanmeldung:** Kopie der Bestätigung der Stadt/Gemeinde.
- [ ] **Gewerbezentralregisterauszug:** Nachweis der persönlichen Zuverlässigkeit der Geschäftsführung.
- [ ] **Unbedenklichkeitsbescheinigungen:**
  - Vom Finanzamt (Steuerliche Zuverlässigkeit).
  - Der zuständigen Krankenkasse (Gesamtsozialversicherungsbeiträge).
  - Der Berufsgenossenschaft (BG).
- [ ] **Betriebshaftpflichtversicherung:** Bestätigung über Mindestdeckungssummen (Personen-, Sach- und Vermögensschäden, IT-Risiken meist mind. 1–2 Mio. €).

### 3. Einheitliche Eigenerklärungen (Standardvorlagen vorbereiten)
- [ ] **Eigenerklärung Ausschlussgründe:** Erklärung, dass keine Tatbestände nach §§ 123, 124 GWB vorliegen (keine Insolvenz, schwere Verfehlungen, etc.).
- [ ] **Mindestlohngesetz (MiLoG) & Tariftreue:** Schriftliche Zusicherung der Einhaltung.
- [ ] **Datenschutz & Geheimhaltung:** Verpflichtungserklärung zur DSGVO-Konformität und Vertraulichkeit nach § 78 StGB / behördlichen Vorgaben.

### 4. Fachliche Eignung & Profile
- [ ] **Referenzliste:** Mindestens 2–3 beschriebene Referenzprojekte mit Ansprechpartnern (im Idealfall aus dem Public Sector oder regulierten Industrien).
- [ ] **Mitarbeiterprofile (CVs):** Anonymisierte/formatierte Berater- und Entwicklerprofile mit relevanten Zertifikaten (z. B. Cloud, Scrum, BSI/IT-Grundschutz).

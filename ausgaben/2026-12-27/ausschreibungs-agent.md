# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Monitoring & Angebotsvorbereitung

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Entwurf / Nur für interne Zwecke (Keine rechtsverbindliche Angebotsabgabe)  
**Datum:** Aktueller Stand (Wissensstand ohne externen Live-Datenzugriff)

---

## 1. Fünf typische Vergabeportale in Deutschland

Für öffentliche IT- und Beratungsaufträge auf Bundes-, Länder- und Kommunalebene sind insbesondere folgende Plattformen relevant:

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * *Fokus:* Zentrale Vergabeplattform der Bundesbehörden (Beschaffungsamt des BMI, Bundeswehr, Bundesanstalt für Immobilienaufgaben etc.).
   * *Relevanz:* Große IT-Projekte, Rahmenverträge, aber auch kleinere Beratungslose.
2. **Bund.de (`bund.de/ausschreibungen`)**
   * *Fokus:* Öffentliche Bekanntmachungsdatenbank für den gesamten öffentlichen Dienst (Bundes-, Landes- und Kommunalebene).
   * *Relevanz:* Zentrale Einstiegsseite zur Recherche von Bekanntmachungstexten.
3. **Deutsches Vergabeportal – DTVP (`dtvp.de`)**
   * *Fokus:* Stark genutzt von Kommunen, Landkreisen, Stadtwerken und Landesbehörden (u. a. NRW, Hessen, Rheinland-Pfalz).
   * *Relevanz:* Hoher Anteil an kleineren und mittleren Dienstleistungsausschreibungen unterhalb der EU-Schwellenwerte.
4. **Regionale Vergabeplattformen der Bundesländer (z. B. `vergabe.bayern.de` / `vergabe.nrw.de`)**
   * *Fokus:* Spezifische Plattformen einzelner Landesministerien, nachgeordneter Landesämter und regionaler Schulträger/Hochschulen.
   * *Relevanz:* Pilotprojekte zur Digitalisierung der Landesverwaltung und Hochschul-Forschungsvorhaben.
5. **TED (Tenders Electronic Daily – `ted.europa.eu`)**
   * *Fokus:* EU-weite Ausschreibungen oberhalb der Schwellenwerte (für Liefer- und Dienstleistungen klassischer öffentlicher Auftraggeber i. d. R. ab ca. 221.000 EUR netto; *Hinweis: Schwellenwerte werden zweijährlich angepasst, Stand muss vor Gebot geprüft werden*).
   * *Relevanz:* Größere IT-Vergaben oder Konsortialbeteiligungen als Subunternehmer.

---

## 2. Drei gewinnbare Auftragsarten für eine KI-fokussierte GmbH

Kleine Unternehmen scheitern bei öffentlichen Vergaben oft an unrealistischen Umsatzanforderungen oder Referenzkatalogen. Folgende Nischen bieten für die Jarvis GmbH realistische Zuschlagschancen:

### Auftragsart 1: Machbarkeitsstudie & Prototyping (Proof of Concept – PoC)
* **Beispiel:** *„Erstellung einer Machbarkeitsstudie und Entwicklung eines PoC zur automatisierten Textanalyse von Bürgereingaben für ein Landesamt.“*
* **Begründung:** 
  * Meist unterhalb der EU-Schwellenwerte vergeben (z. B. 30.000 bis 80.000 EUR).
  * Behörden suchen oft methodische und technische Agilität statt Großkonzern-Overhead.
  * Zuschlagskriterien gewichten Innovationskraft, Expertise der Schlüsselpersonen und das methodische Konzept oft höher als formale Kennzahlen.

### Auftragsart 2: DSGVO-konformes RAG-Wissensmanagement / Fachdaten-Assistent
* **Beispiel:** *„Realisierung eines lokalen/souveränen KI-Assistenten zur Recherche in verwaltungsinternen Satzungen und Fachvorschriften.“*
* **Begründung:**
  * Öffentliche Auftraggeber verlangen strenge Datenhaltung (On-Premises, Bundes-Cloud oder datenschutzkonforme EU-Hyperscaler).
  * Große Standardlösungen scheiden oft aus Datenschutzbedenken aus. Eine spezialisierte GmbH mit Know-how in Open-Source-LLMs (z. B. Llama, Mistral) und Vektordatenbanken kann maßgeschneiderte, datensouveräne Lösungen wirtschaftlich und passgenau anbieten.

### Auftragsart 3: Datenaufbereitung, -anonymisierung und OCR-/NLP-Pipeline
* **Beispiel:** *„Automatisierte Schwärzung personenbezogener Daten (DSGVO-Anonymisierung) in Altakten für ein Kommunalarchiv.“*
* **Begründung:**
  * Klar umrissener Leistungsumfang mit messbaren Qualitätskriterien (Precision/Recall).
  * Geringeres Projektrisiko für Auftraggeber und Auftragnehmer im Vergleich zu offenen R&D-Vorhaben.
  * Schnelle Umsetzbarkeit, ideal als Referenzprojekt für Folgeaufträge.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibungstitel:**  
*„Pilotprojekt: KI-basierte Vorprüfung und Extraktion von Antragsdaten für die Wirtschaftsförderung Musterstadt“*  
**Verfahren:** Verhandlungsvergabe ohne Teilnahmewettbewerb (Unterschwellenbereich)

---

### A. Leistungsverständnis
* **Ausgangslage:** Die Wirtschaftsförderung Musterstadt erhält jährlich tausende Förderanträge im PDF- und Scan-Format. Die manuelle Prüfung auf Vollständigkeit und formale Kriterien bindet Fachkräfte.
* **Zielsetzung:** Reduktion der Ersterfassungszeit um mindestens 60 %, Vermeidung von Erfassungsfehlern, 100 % Konformität mit dem Bundesdatenschutzgesetz (BDSG) / DSGVO.
* **Kernanforderung:** Extrahieren von Stammdaten, Projektbeschreibungen und Finanztabellen aus heterogenen PDF-Dokumenten mit anschließender Schnittstellenübergabe an das Fachverfahren (JSON/REST).

### B. Technische & Fachliche Lösung
1. **Architektur:**
   * **Ingestion & OCR:** Einsatz einer hybriden OCR-Pipeline (OCRmyPDF/Tesseract) für Scans und digitale PDFs.
   * **Informations-Extraktion:** Einsatz eines selbst gehosteten, kompakten Sprachmodells (z. B. quantisiertes Open-Source-LLM) im isolierten Rechenzentrum des Auftraggebers (kein Drittanbieter-Datenabfluss).
   * **Human-in-the-Loop-Interface:** Web-UI für Sachbearbeitende zur Validierung unklarer Felder (Confidence-Score-Logik: Scores < 90 % erfordern Bestätigung).
2. **Datenschutz & Informationssicherheit:**
   * Vollständiger Betrieb „On-Premises“ bzw. in der BSI-zertifizierten Rechenzentrumsumgebung der Kommune.
   * Keine Nutzung von Daten zum Nachtrainieren öffentlicher Modelle.

### C. Zeitplan & Meilensteine (Laufzeit: 14 Wochen)

| Phase | Zeitraum | Meilenstein / Liefergegenstand |
| :--- | :--- | :--- |
| **M1: Anforderungsanalyse** | Woche 1–2 | Feinspezifikation & Bereitstellung der Testdaten (anonymisiert) |
| **M2: MVP-Entwicklung** | Woche 3–7 | Basisfunktionalität (Extraktions-Pipeline + Testbench) |
| **M3: UI & Schnittstelle** | Woche 8–10 | Sachbearbeiter-UI & Export-Schnittstelle implementiert |
| **M4: Pilotbetrieb & Test** | Woche 11–12 | Validierungsphase mit echten Anträgen im Parallelbetrieb |
| **M5: Abnahme & Schulung** | Woche 13–14 | Endabnahme, Schulung der Mitarbeitenden, Dokumentation |

### D. Preisrahmen (Kalkulation)

*Kalkulationsbasis: Tagessatz 1.150,00 EUR netto (Senior Consultant / ML-Engineer)*

* **Phase 1 (Analyse & Spezifikation):** 6 PT = 6.900,00 EUR
* **Phase 2 (Modell- & Pipeline-Entwicklung):** 20 PT = 23.000,00 EUR
* **Phase 3 (UI, Integration, Schnittstellen):** 14 PT = 16.100,00 EUR
* **Phase 4 & 5 (Testbetrieb, Schulung, Dokumentation):** 8 PT = 9.200,00 EUR
* **Gesamtpreis (Festpreis netto):** **55.200,00 EUR** *(zzgl. 19 % USt.)*

---

## 4. Checkliste: Registrierungs- & Eignungsvoraussetzungen für die Jarvis GmbH

Bevor konkrete Gebote abgegeben werden können, müssen die formalen Bietervoraussetzungen geschaffen sein:

### A. Technische Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto / MGO (Mein Unternehmenskonto):** Für die Authentifizierung auf vielen Vergabeplattformen.
- [ ] **Signaturkarte / Software-Zertifikat:** Mindestens fortgeschrittene elektronische Signatur (FES), für viele Bundesausschreibungen qualifizierte elektronische Signatur (qeS) z. B. via D-Trust, Reiner SCT o. ä.
- [ ] **Bietertools installiert:** z. B. Java-Laufzeitumgebung und lokaler *Vergabe-Client* (für das e-Vergabe-Portal des Bundes nötig).

### B. Rechtliche & Steuerliche Nachweise (Gültigkeit meist max. 3–6 Monate)
- [ ] **Handelsregisterauszug:** Aktueller Auszug (Amtsgericht).
- [ ] **Gewerbeanmeldung / -ummeldung.**
- [ ] **Unbedenklichkeitsbescheinigung des Finanzamts** (Steuerliche Zuverlässigkeit).
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft** (BG ETEM o. ä.).
- [ ] **Unbedenklichkeitsbescheinigungen der Krankenkassen** (über die Sozialversicherungsbeiträge der Mitarbeitenden; von den relevanten Krankenkassen einholen).
- [ ] **Auszug aus dem Gewerbezentralregister** (Belegart 9, zur Vorlage bei einer Behörde).

### C. Unternehmensprofile & Eigenerklärungen (Template-Vorrat anlegen)
- [ ] **Einheitliche Europäische Eigenerklärung (EEE):** XML/PDF-Profil bereithalten für EU-weite Vergaben.
- [ ] **Eigenerklärung zu Ausschlussgründen:** (§§ 123, 124 GWB – Insolvenzfreiheit, keine schweren Verfehlungen).
- [ ] **Erklärung zur Tariftreue / Mindestlohn:** Je nach Bundesland spezifische Gesetze (z. B. TVgG NRW, LTMG BW).
- [ ] **Betriebshaftpflichtversicherung:** Nachweis über Deckungssummen für Personen-, Sach- und echte Vermögensschäden (meist mind. 1–2 Mio. EUR).
- [ ] **Referenzblätter im Standardformat:** Mindestens 2–3 beschriebene Projekte (Ziel, Rolle, Technologien, Ansprechpartner) aus den letzten 3 Jahren.

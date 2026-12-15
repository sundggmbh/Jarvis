# Arbeitsprobe: ausschreibungs-agent

# Arbeitsbericht & Ausarbeitung: Öffentliche Ausschreibungen für KI-Dienstleistungen
**Organisation:** Jarvis GmbH – Stabsstelle Vergabe & Ausschreibungen  
**Status:** Interner Entwurf / Nur Recherche & Konzeption (Keine Abgabe/kein Gebot)  
**Hinweis zum Datenstand:** Wissensstand ohne Live-Internetzugriff. Plafonds, rechtliche Schwellenwerte und Plattform-URLs unterliegen fortlaufenden Änderungen (Änderungen vorbehalten / offener Prüfpunkt vor finaler Angebotslegung).

---

## 1. Top-5 Vergabeportale in Deutschland

Für IT- und KI-Dienstleistungen sind in Deutschland folgende Plattformen von zentraler Bedeutung:

| Nr. | Portal / Plattform | Zielgruppe / Ebene | Besonderheiten / Typische Ausschreibungen |
| :--- | :--- | :--- | :--- |
| **1** | **e-Vergabe des Bundes** (`evergabe-online.de`) | Bundesministerien, Bundesämter (z. B. Beschaffungsamt des BMI, BSI) | Zentrale Plattform des Bundes. Sehr formalisiert, oft mittlere bis sehr große Auftragsvolumina. |
| **2** | **bund.de – Verwaltung Online** (`bund.de`) | Bund, Länder und teilw. Kommunen | Öffentliche Bekanntmachungsdatenbank; aggregiert Ausschreibungen aus ganz Deutschland. |
| **3** | **Deutsches Vergabeportal (DTVP)** (`dtvp.de`) | Kommunen, Stadtwerke, Landesbehörden | Weit verbreitet auf kommunaler und Landesebene; viele kleinere und mittlere Aufträge (ideal für KMU). |
| **4** | **Regionale Landesportale** (z. B. `vergabe.nrw.de`, `vergabe.hessen.de`, `auftraege.bayern.de`) | Landesministerien, Universitäten, nachgeordnete Behörden | Fokus auf die jeweilige Landesverwaltung. Häufig Vergaben unterhalb der EU-Schwellenwerte. |
| **5** | **TED (Tenders Electronic Daily)** (`ted.europa.eu`) | EU-weit (inkl. Bund/Länder oberhalb EU-Schwellenwert) | Gesetzlich vorgeschrieben für Vergaben oberhalb des EU-Schwellenwerts (bei Liefer-/Dienstleistungen i. d. R. ab 221.000 € bzw. 143.000 € für oberste Bundesbehörden; Stand: zyklisch angepasst). |

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Für eine spezialisierte Boutique-GmbH wie die Jarvis GmbH sind Großausschreibungen (z. B. mehrjährige SAP-Rollouts) unrealistisch. Folgende Nischen bieten jedoch exzellente Chancen:

### A. Intelligente Posteingangs- & Dokumentenanalyse (OCR / LLM-Extraktion)
* **Beispiel:** Automatisierte Vorstrukturierung und Klassifizierung von Bürgeranträgen (z. B. Bauanträge, Wohngeldanträge) für eine Kreisverwaltung.
* **Begründung:**
  * **Klarer Scope:** Prozess ist eng umrissen und messbar (z. B. Genauigkeit der Extraktion).
  * **Volumen:** Oft als Verhandlungsvergabe oder beschränkte Ausschreibung unterhalb des EU-Schwellenwerts (ca. 40.000 – 120.000 €) ausgeschrieben.
  * **Wettbewerbsvorteil KMU:** Schnelle Prototypenentwicklung mit modernen Open-Source- oder DSGVO-konformen Modellen; geringerer bürokratischer Overhead als bei IT-Großberatungen.

### B. Behördeninterner DSGVO-konformer Wissensassistent (RAG-System)
* **Beispiel:** Bereitstellung eines internen KI-Assistenten zur schnellen Recherche in umfangreichen Dienstanweisungen, Verwaltungsvorschriften und Ratsbeschlüssen.
* **Begründung:**
  * **Datenschutz als Hebel:** Kommunen fordern Hosting in deutschen Rechenzentren oder On-Premise. US-Standardlösungen scheiden oft aus.
  * **Hoher Innovationsdruck:** Viele Verwaltungen haben eigene Digitalisierungsbudgets für 2024/2026, um KI-Erfahrungen zu sammeln.
  * **Zuschlagskriterien:** Oft zählt hier technisches Know-how und Agilität mehr als reine Unternehmensgröße.

### C. Machbarkeitsstudie / Proof of Concept (PoC) mit Pilotierung
* **Beispiel:** Vorstudie zur Identifikation von KI-Potenzialen im Workflow eines Landesbetriebs inklusive eines lauffähigen Minimal Viable Product (MVP).
* **Begründung:**
  * **Geringe Eignungshürden:** Für reine Konzeptions- und Pilotaufträge verlangen Auftraggeber meist geringere Mindestumsätze und weniger formale Zertifizierungen als bei Produktivbetriebsverträgen.
  * **Türöffner-Effekt:** Wer den PoC erfolgreich abschließt, besitzt eine hervorragende Ausgangsposition für Folgeausschreibungen (unter Beachtung des Vergaberechts).

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Pilotprojekt: Konzeption und prototypische Umsetzung eines datenschutzkonformen Assistenzsystems zur internen Wissensabfrage auf Basis kommunaler Satzungen“*  
**Auftraggeber:** *Fiktiver Landkreis Musterland*  
**Bieterin:** *Jarvis GmbH*

### 3.1 Verständnis der Aufgabenstellung
Die Sachbearbeiter der Fachbereiche des Landkreises verbringen täglich erhebliche Zeit mit der manuellen Volltextsuche in hunderten PDF-Dokumenten (Satzungen, Ratsbeschlüsse, Dienstanweisungen). 
* **Ziel:** Reduktion der Recherchezeit um mindestens 60 % durch eine Retrieval-Augmented Generation (RAG) Lösung.
* **Kritische Faktoren:** 
  * 100 % DSGVO-Konformität (kein Abfluss von Daten an Drittstaaten).
  * Quellennachweis (Halluzinationsvermeidung durch exakte Angabe von Fundstellen mit Paragraph und Seite).
  * Einfache Nutzbarkeit über einen Standard-Webbrowser ohne Software-Rollout.

### 3.2 Technisches Lösungskonzept
1. **Architektur:** 
   * Vektordatenbank (z. B. Qdrant / Chroma) gepaart mit einem datenschutzkonformen LLM (Betrieb auf BSI-zertifizierten deutschen Cloud-Servern, z. B. IONOS / Hetzner Cloud oder Open-Source-LLM wie *Mistral/Llama-3* on-premise).
2. **Ingestion-Pipeline:** 
   * Automatisierter Parser für PDF- und Office-Dateien inkl. semantischem Chunking und Metadaten-Extraktion (Datum, Rechtsstand).
3. **Sicherheit & Berechtigungen:** 
   * Rollenbasierte Zugriffskontrolle (RBAC) über die bestehende Microsoft/LDAP-Benutzerverwaltung der Verwaltung.

### 3.3 Zeitplan & Meilensteine (Laufzeit: 14 Wochen)
* **Woche 1–2 (M1 – Kick-off & Spezifikation):** Datenaufnahme, Schnittstellendefinition, Feinkonzept Datenschutz.
* **Woche 3–6 (M2 – Prototyp / Alpha):** Aufbau der RAG-Pipeline, Indexierung des ersten Test-Korpus (500 Dokumente).
* **Woche 7–10 (M3 – Pilotbetrieb / Beta):** Testphase mit 20 ausgewählten Sachbearbeitern, Prompt-Tuning, Benchmarking der Antwortgenauigkeit.
* **Woche 11–13 (M4 – Optimierung & Übergabe):** UI-Feinschliff, Logging, Erstellung Betriebshandbuch und Schulungsmaterial.
* **Woche 14 (M5 – Projektabschluss):** Endabnahme, Abschlusspräsentation vor dem Lenkungskreis.

### 3.4 Preisrahmen (Fiktive Kalkulation)

| Leistungsposition | Aufwand (PT) | Tagessatz (netto) | Gesamtpreis (netto) |
| :--- | :--- | :--- | :--- |
| **Konzeption, Architektur & DSFA-Support** | 8 PT | 1.250 € | 10.000 € |
| **Pipeline-Entwicklung & Modellintegration** | 22 PT | 1.150 € | 25.300 € |
| **Frontend-Anpassung & Rechte-Integration** | 10 PT | 950 € | 9.500 € |
| **Testing, Validierung & Feinabstimmung** | 6 PT | 1.150 € | 6.900 € |
| **Schulung & Projektabschluss** | 4 PT | 1.000 € | 4.000 € |
| **Gesamt (Festpreisangebot):** | **50 PT** | | **55.700 € zzgl. USt.** |

*(Infrastrukturkosten für Cloud/Compute werden separat nach tatsächlichem Verbrauch berechnet oder vom Landkreis beigestellt).*

---

## 4. Checkliste: Registrierung & Bieterfähigkeit einer GmbH

Bevor ein rechtsgültiges Angebot abgegeben werden kann, muss die GmbH auf den Plattformen verifiziert sein und die formale Eignung („Bietereignung“) nachweisen können.

### Phase 1: Technische & Organisatorische Registrierung
- [ ] **E-Vergabe-Account anlegen:** Zentrale Bieter-E-Mail-Adresse nutzen (z. B. `vergabe@jarvis-gmbh.de`, personengebundene Mails vermeiden wegen Urlaubs-/Krankheitsvertretung).
- [ ] **Elektronische Signaturkarte / Softwarezertifikat:** 
  - Viele Plattformen verlangen für die Gebotsabgabe ein qualifiziertes Softwarezertifikat oder das Unternehmenskonto (ELSTER-Zertifikat für Organisationen).
- [ ] **Bietertool-Installation:** Einige Plattformen (insb. ältere Bundes-Clients) erfordern den Download spezifischer Java-basierter Bieterassistenten (z. B. *Bieter-Cockpit*).

### Phase 2: Formale Eignungsunterlagen (Bereithalten im „Bewerber-Tresor“)
*Müssen typischerweise rollierend alle 3 bis 6 Monate aktualisiert werden:*
- [ ] **Handelsregisterauszug:** Aktueller Auszug (Amtsgericht, in der Regel nicht älter als 3–6 Monate).
- [ ] **Gewerbeanmeldung:** Kopie der ursprünglichen Gewerbeanmeldung bzw. -ummeldung.
- [ ] **Steuerliche Unbedenklichkeitsbescheinigung:** Ausgestellt durch das zuständige Finanzamt.
- [ ] **Unbedenklichkeitsbescheinigung der Krankenkassen:** Bescheinigung der Krankenkasse mit den meisten versicherten Mitarbeitern über ordnungsgemäße Beitragsabführung.
- [ ] **Berufsgenossenschaftliche Unbedenklichkeitsbescheinigung:** Nachweis der Berufsgenossenschaft (z. B. BG ETEM / VBG).
- [ ] **Gewerbezentralregisterauszug:** Nachweis gem. § 150a GewO (führt oft die Vergabestelle ab bestimmten Schwellenwerten selbst ab, Auszug für das Unternehmen sollte jedoch beantragt vorliegen).
- [ ] **Betriebshaftpflichtversicherung:** Nachweis über ausreichende Deckungssummen für Vermögensschäden (bei IT-Projekten essenziell, oft gefordert: min. 1,5 – 3 Mio. €).

### Phase 3: Typische Eigenerklärungen (Standard-Formblätter)
- [ ] Erklärung zum Nichtvorliegen von Ausschlussgründen (§§ 123, 124 GWB).
- [ ] Verpflichtungserklärung zu Tariftreue, Mindestlohn und Arbeitsbedingungen (landesspezifisch).
- [ ] Vertraulichkeits- und DSGVO-Verpflichtungserklärung (Auftragsverarbeitungsvertrag / AVV vorbereitet).
- [ ] **Referenzliste:** Mindestens 2–3 vergleichbare Referenzprojekte der letzten 3 Jahre (auch aus dem Privatsektor zulässig, sofern fachlich passend) mit Nennung von Ansprechpartnern.

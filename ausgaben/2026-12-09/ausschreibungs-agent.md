# Arbeitsprobe: ausschreibungs-agent

# Internes Arbeitspapier: Ausschreibungs-Recherche & Entwurf

**Erstellt von:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Interner Entwurf (Keine verbindliche Angebotsabgabe)  
**Hinweis zum Datenstand:** Alle Angaben basieren auf internem Stand. Schnittstellen, Formblätter und Schwellenwerte öffentlicher Auftraggeber sind vor finaler Nutzung gegen die aktuellen Vergabeunterlagen abzugleichen.

---

## 1. Fünf typische Vergabeportale in Deutschland

Für öffentliche IT- und Digitalisierungsprojekte sind insbesondere folgende Plattformen relevant:

1. **e-Vergabe des Bundes (`evergabe-online.de` / `service.bund.de`)**
   * *Fokus:* Zentrale Vergabeplattform für Bundesministerien, Bundesoberbehörden und nachgeordnete Dienststellen.
   * *Relevanz:* Große IT-Projekte, aber auch spezialisierte Beratungs- und Innovationsausschreibungen.

2. **DTVP – Deutsches Vergabeportal (`dtvp.de`)**
   * *Fokus:* Bundesweite Plattform, stark genutzt von Kommunen, Landkreisen, Stadtwerken und Landesbehörden.
   * *Relevanz:* Sehr hoher Anteil mittelständischer und regionaler Ausschreibungen unter- und oberhalb der EU-Schwellenwerte.

3. **TED – Tenders Electronic Daily (`ted.europa.eu`)**
   * *Fokus:* Amtsblatt der EU für europaweite Ausschreibungen oberhalb der EU-Schwellenwerte (für Dienstleistungen aktuell i. d. R. ab 221.000 EUR bzw. 143.000 EUR bei obersten Bundesbehörden – *Stand-Hinweis: Genaue Schwellenwerte ändern sich turnusmäßig und sind vorab zu prüfen*).
   * *Relevanz:* Ermöglicht Frühindikation über Großprojekte, strategische Partnerschaften oder Bietergemeinschaften.

4. **Regionale Vergabeplattformen der Bundesländer (z. B. `vergabe.nrw`, `vergabe.bayern.de`)**
   * *Fokus:* Landesministerien, Landesbetriebe (z. B. IT.NRW, IT-Dienstleistungszentrum Berlin) sowie kommunale Körperschaften.
   * *Relevanz:* Verhältnismäßig schlanke Vergabeverfahren, oft Verhandlungsvergaben oder beschränkte Ausschreibungen.

5. **subreport ELViS (`subreport.de`)**
   * *Fokus:* Eines der etabliertesten privaten Vergabeportale für Kommunen, Versorger und Eigenbetriebe.
   * *Relevanz:* Häufig digitalisierungsnahe Dienstleistungen für kommunale Verwaltungen.

---

## 2. Drei gewinnbare Auftragsarten für eine kleine KI-GmbH

Für die Jarvis GmbH eignen sich insbesondere Nischenaufträge, bei denen methodische Tiefe, Agilität und Datenschutz-Know-how schwerer wiegen als bloße Mitarbeiterstärke:

### A. Machbarkeitsstudien & Proof-of-Concepts (PoC) für KI-Einsatz
* **Beispiel:** „Machbarkeitsanalyse zur automatisierten Vorprüfung von Förderanträgen mittels LLMs“.
* **Begründung:** Öffentliche Auftraggeber dürfen Innovationsprojekte oft im Rahmen von Verhandlungsvergaben mit geringerem Volumen ausschreiben. Kleine Spezialisten punkten hier mit aktuellem State-of-the-Art-Wissen, während Großkonzerne für kleine Projektvolumina oft zu hohe Tagessätze oder Mindestteamgrößen verlangen.

### B. RAG-basierte Wissensmanagementsysteme & Behörden-Chatbots
* **Beispiel:** „Implementierung eines DSGVO-konformen On-Premise/Sovereign-Cloud-Assistenten zur internen Vorgangsrecherche“.
* **Begründung:** Verwaltungen fordern strikte Datensouveränität (kein Abfluss an US-Hyperscaler ohne Rechtsgrundlage). Eine agile KI-GmbH kann passgenaue Open-Source-LLMs (z. B. Mistral, Llama auf BSI-zertifizierten deutschen Cloud-Servern) schneller und kostengünstiger integrieren als träge Systemhäuser.

### C. KI-Enablement, Prompt-Engineering & Schulungsprogramme
* **Beispiel:** „Konzeption und Durchführung einer Workshop-Reihe zur produktiven Nutzung generativer KI für Sachbearbeiter“.
* **Begründung:** Die formellen Eignungskriterien (Umsatz, Mitarbeiterzahl der letzten 3 Jahre) sind bei Schulungsleistungen meist deutlich niedriger angesetzt. Entscheidend sind Referenzen der Trainer und das didaktische Konzept.

---

## 3. Fiktive Angebots-Skizze

**Ausschreibung (fiktiv):**  
*„Pilotprojekt: Konzeption und prototypische Umsetzung eines datenschutzkonformen KI-Assistenten zur Kategorisierung von Bürgereingaben für die Stadtverwaltung Musterstadt“*

### I. Verständnis der Ausgangslage & Zielsetzung
* **Bedarf:** Die Stadtverwaltung verzeichnet ein hohes Volumen unstrukturierter Anfragen (E-Mails, Online-Formulare), die manuell gesichtet, vorklassifiziert und an Fachämter weitergeleitet werden müssen.
* **Ziel:** Entlastung der Poststelle durch einen KI-gestützten Klassifikator, der Eingaben semantisch analysiert, Fachbereichen zuordnet und Formulierungsvorschläge für Standard-Eingangsbestätigungen generiert.
* **Kernanforderung:** 100 % DSGVO-Konformität, Vermeidung von Halluzinationen, vollständige Nachvollziehbarkeit („Human-in-the-Loop“).

### II. Lösungskonzept
1. **Architektur:**
   * Einsatz eines quelloffenen, lokal bzw. im kommunalen Rechenzentrum gehosteten Sprachmodells (kein Datentransfer an Dritte).
   * Semantische Klassifizierung über Vektor-Embeddings und strukturierte JSON-Ausgabe zur Anbindung an bestehende DMS-Schnittstellen.
2. **Datenschutz & Sicherheit:**
   * Automatische PII-Maskierung (Entfernung von Klarnamen, IBAN, Adressen) vor der Modellverarbeitung.
   * Rollen- und Rechtesystem mit Prüf-Dashboard für Sachbearbeitende (Freigabe vor Weiterleitung).
3. **Vorgehensmodell:**
   * Agiles Vorgehen in 2-Wochen-Sprints nach Scrum, enge Einbindung der künftigen Nutzer zur Erhöhung der Akzeptanz.

### III. Meilenstein- und Zeitplan (Laufzeit: 12 Wochen)
* **Woche 1–3 (Phase 1: Setup & Anforderungsanalyse):** Anbindung Testdaten, Definition der Taxonomie, Datenschutz-Folgenabschätzung (DSFA-Zuarbeit).
* **Woche 4–7 (Phase 2: Modell-Feinabstimmung & Pipeline-Bau):** PII-Scrubber, Few-Shot-Prompting / Fine-Tuning, DMS-Mockschnittstelle.
* **Woche 8–10 (Phase 3: Pilottest & Human-in-the-Loop-Dashboard):** Testbetrieb mit historischen Daten, iterative Schärfung der Zuordnungsgenauigkeit (> 90 % angestrebt).
* **Woche 11–12 (Phase 4: Abnahme, Schulung, Dokumentation):** Betriebshandbuch, Übergabe an IT-Dienstleister der Stadt, 2 Halbtagsschulungen.

### IV. Preisrahmen & Kalkulationsansatz
*Vergütung nach Aufwand mit vereinbarter Obergrenze (Time & Material capped):*

| Position | Aufwand (PT) | Tagessatz (netto) | Gesamtpreis (netto) |
|---|---|---|---|
| Lead AI Consultant / Projektleitung | 12 PT | 1.300 EUR | 15.600 EUR |
| Senior Machine Learning Engineer | 20 PT | 1.200 EUR | 24.000 EUR |
| Data & Integration Engineer | 14 PT | 1.050 EUR | 14.700 EUR |
| Workshops, Schulung & Dokumentation | 4 PT | 1.100 EUR | 4.400 EUR |
| **Gesamtsumme (netto):** | **50 PT** | | **58.700 EUR** |

*(Zzgl. gesetzl. MwSt.; Infrastrukturkosten für Serverbetrieb trägt der Auftraggeber).*

---

## 4. Checkliste: Was braucht eine GmbH zur Portal-Registrierung?

Bevor Angebote eingereicht werden können, müssen folgende Unterlagen und Konten vorbereitet werden:

### A. Technische & Administrative Voraussetzungen
- [ ] **ELSTER-Unternehmenskonto:** Zentraler Identitätsnachweis für viele deutsche Portale (u. a. BundID/Mein Unternehmenskonto).
- [ ] **Fortgeschrittene / Qualifizierte Elektronische Signatur (QES):** Bei vielen Ausschreibungen (insb. oberhalb des Schwellenwerts) erforderlich (z. B. Signaturkarte oder Fernsignatur via D-Trust, Bundesdruckerei).
- [ ] **Bieter-Software / Bietertool:** Installation lokaler Signatur-Clients (z. B. „eVergabe-Anwendung“ des Bundes).

### B. Standard-Nachweise (Eignungsleihe / Unternehmenseignung)
- [ ] **Handelsregisterauszug:** Aktuell (i. d. R. nicht älter als 3 bis 6 Monate).
- [ ] **Bescheinigung in Steuersachen:** Ausgestellt vom zuständigen Finanzamt (Nachweis steuerlicher Zuverlässigkeit).
- [ ] **Unbedenklichkeitsbescheinigungen:**
  - Krankenkassen (von allen Kassen, bei denen Mitarbeiter versichert sind).
  - Berufsgenossenschaft (BG).
- [ ] **Auszug aus dem Gewerbezentralregister (GZR):** Nachweis, dass keine schweren Verfehlungen vorliegen (i. d. R. nicht älter als 3–6 Monate).
- [ ] **Betriebshaftpflicht-Versicherungsnachweis:** Deckungssummen für Personen-, Sach- und echte Vermögensschäden prüfen (Standard: 2–5 Mio. EUR).

### C. Fachliche Vorlagen & Qualitätsnachweise
- [ ] **Standard-Unternehmensprofil & Kurz-CVs:** Profile der Schlüsselpersonen mit Ausbildung, Zertifikaten (z. B. Cloud, Scrum) und Rollen.
- [ ] **Drei aussagekräftige Projektreferenzen:** Aus den letzten 3 Jahren (Projektumfang, Kunde/Branche, Technologien, Ansprechpartner für Rückfragen).
- [ ] **Erklärungen zur Tariftreue, Mindestlohn & Sanktionslisten:** Standard-Vordrucke bereithalten (werden je nach Bundesland verlangt).
- [ ] **Prüfung Präqualifikation (optional, beschleunigend):** Eintragung in das IHK-Amtliche Verzeichnis präqualifizierter Unternehmen (AVPQ) spart bei späteren Vergaben wiederkehrende Einzelnachweise.

# Arbeitsprobe: ausschreibungs-agent

# Arbeitsprobe: Recherche & Konzeptionierung Öffentliche Ausschreibungen
**Erstellt durch:** Ausschreibungs-Agent, Jarvis GmbH  
**Status:** Interner Entwurf / Vorbereitung (Keine verbindliche Abgabe)  

---

## 1. Typische Vergabeportale in Deutschland (Auswahl)

*Hinweis: Vergabeplattformen und Schnittstellen entwickeln sich durch Initiativen wie den Standard XVergabe und den Datenservice Öffentlicher Einkauf fortlaufend weiter. Angaben basieren auf dem Wissensstand bis 2024.*

1. **e-Vergabe des Bundes (`evergabe-online.de`)**
   * **Ebene:** Bund (Bundesministerien, nachgeordnete Behörden wie BAMF, Bundeswehr, BA).
   * **Relevanz:** Zentrales Portal für bundesweite Beschaffungen. Große IT-Rahmenverträge, aber auch kleinere Beratungs- und Entwicklungslose.

2. **Deutsches Vergabeportal (DTVP – `dtvp.de`)**
   * **Ebene:** Bund, Länder, Kommunen und sonstige öffentliche Auftraggeber.
   * **Relevanz:** Weit verbreitetes privatwirtschaftliches Portal mit vielen kommunalen Ausschreibungen, das häufig von kleineren Trägern für Dienstleistungen genutzt wird.

3. **subreport ELViS (`subreport.de`)**
   * **Ebene:** Kommunen, Stadtwerke, Landesbetriebe.
   * **Relevanz:** Traditionsreiches E-Vergabe-Portal mit hoher Dichte an regionalen und kommunalen Dienstleistungs- und IT-Ausschreibungen.

4. **Länderspezifische Plattformen (z. B. `vergabe.hessen.de` oder `vergabe.bayern.de`)**
   * **Ebene:** Bundesländer und deren Landesämter, Hochschulen, Gerichte.
   * **Relevanz:** Fokus auf Landesbehörden; oft niedrigere Schwellenwerte als im Bund, ideal für regionale Vergaben und Pilotprojekte.

5. **TED (Tenders Electronic Daily – EU-weit)**
   * **Ebene:** Oberschwellige Vergaben (ab Erreichen der EU-Schwellenwerte, z. B. für Dienstleistungen ca. 215.000 € bzw. 140.000 € bei obersten Bundesbehörden – *Werte unterliegen zweijährlichen Anpassungen*).
   * **Relevanz:** Pflichtplattform für Großaufträge, bietet jedoch frühzeitige Vorinformationen über geplante Vergaben und Beteiligungsmöglichkeiten als Nachunternehmer.

---

## 2. Drei Beispiel-Auftragsarten für eine kleine KI-GmbH

Kleine Dienstleister scheitern oft an überzogenen Eignungskriterien (z. B. Umsatzmindestanforderungen von mehreren Millionen Euro). Folgende Auftragsarten bieten realistische Gewinnchancen:

### Auftragsart A: Machbarkeitsstudien & Proof of Concepts (PoC)
* **Beispiel:** „Erstellung einer Machbarkeitsstudie zum Einsatz generativer KI im kommunalen Bürgerservice“.
* **Warum gewinnbar?**
  * Geringeres Vergabevolumen (oft Verhandlungsvergabe ohne Teilnahmewettbewerb oder UVgO-Verfahren unterhalb der Schwellenwerte).
  * Behörden suchen agile Innovationsexpertise, die Großkonzerne oft nur schwerfällig oder überteuert anbieten.
  * Geforderte Referenzen beziehen sich auf Methodik und KI-Know-how, nicht auf Firmenhistorie über 10 Jahre.

### Auftragsart B: RAG-basiertes Wissensmanagement / interne Fachdaten-Assistenten
* **Beispiel:** „Entwicklung eines Pilot-Suchassistenten zur semantischen Erschließung von Bauvorschriften und Ratsbeschlüssen“.
* **Warum gewinnbar?**
  * Typische Losvergabe in Innovationsprojekten („Los 1: Konzeption & KI-Modellierung“).
  * Hohe Relevanz von Datenschutz und Open-Source-Modellen (z. B. Betrieb On-Premise oder in BSI-zertifizierter Bundes-/Landes-Cloud), was spezialisierte Nischenanbieter flexibler lösen können als globale Cloud-Reseller.

### Auftragsart C: Automatisierte Dokumentenklassifikation und Posteingangsverarbeitung
* **Beispiel:** „Intelligente Vorfilterung und OCR-Erkennung von Bürgeranträgen und Fördernachweisen“.
* **Warum gewinnbar?**
  * Konkreter, eng abgegrenzter Leistungsumfang (KPI-basiert messbar, z. B. Treffergenauigkeit > 95 %).
  * Kleine Teams können spezialisierte vortrainierte Transformer-Modelle und pragmatische Schnittstellen (REST-API) schneller und kostengünstiger bereitstellen als Großintegratoren.

---

## 3. Angebots-Skizze (Fiktiver Auftrag)

**Ausschreibung:** *„Entwicklung eines RAG-basierten Assistenzsystems zur internen Beantwortung von Fachfragen für das Personalamt der Stadtverwaltung Musterstadt“*  
**Bieterin:** Jarvis GmbH  

### 3.1. Verständnis der Ausgangslage & Zielsetzung
* **Ausgangslage:** Das Personalamt verfügt über heterogene Dokumentenbestände (Tarifverträge, Betriebsvereinbarungen, FAQs) im PDF- und Word-Format. Die manuelle Beantwortung von Mitarbeiteranfragen bindet erhebliche Ressourcen.
* **Ziel:** Bereitstellung eines datenschutzkonformen, halluzinationsarmen KI-Assistenten, der Mitarbeitenden präzise Auskünfte inklusive Quellenangaben liefert. DSGVO-Konformität und vollständige Datenhaltung in Deutschland sind zwingend.

### 3.2. Lösungskonzept
* **Architektur:** Retrieval-Augmented Generation (RAG).
  1. *Ingestion Pipeline:* Sicheres Parsing der Dokumente, semantisches Chunking und Vektorisierung.
  2. *Retrieval & Reranking:* Einsatz einer selbst gehosteten Vektordatenbank (z. B. Qdrant) mit Hybrid Search (Dense + Sparse).
  3. *Generierung:* DSGVO-konforme LLM-Instanz (z. B. Open-Source-Modell via lokalem Hosting/vLLM oder Anbindung über BSI-zertifizierte souveräne Cloud).
* **Datenschutz & Sicherheit:** Rollen- und Rechtemodell; keine Weitergabe von Prompts an Dritte; Quellennachweis mit Klick auf das Original-PDF (Transparenzgebot).

### 3.3. Zeitplan & Meilensteine (Laufzeit: 12 Wochen)

| Phase | Zeitraum | Inhalt / Meilenstein |
| :--- | :--- | :--- |
| **Phase 1: Setup & Data Prep** | Woche 1–3 | Schnittstellenklärung, Datenpipeline, Vektor-DB-Setup |
| **Phase 2: PoC & Prompting** | Woche 4–7 | Implementierung RAG-Pipeline, Feineinstellung der Suche, UI-Entwurf |
| **Phase 3: Test & Evaluation** | Woche 8–10 | Qualitätstest (Golden Dataset), Security- & DSGVO-Review |
| **Phase 4: Rollout & Übergabe** | Woche 11–12 | Anwenderschulung, Bereitstellung Dokumentation, Betriebsübergabe |

### 3.4. Preisrahmen (Schätzung)
*Konzeption, Implementierung und Testaufwand (Pauschalpreismodell):*
* Setup & Konzeption (12 PT à 1.100 €): **13.200 €**
* Entwicklung Pipeline & Integration (28 PT à 1.100 €): **30.800 €**
* Qualitätssicherung, Schulung, Doku (10 PT à 1.100 €): **11.000 €**
* **Gesamtbudget Dienstleistung:** **55.000 € zzgl. USt.**  
*(Hinweis: Infrastruktur- bzw. Hostingkosten werden nach tatsächlichem Aufwand separat über den städtischen Cloud-Provider abgerechnet.)*

---

## 4. Checkliste: Was braucht die Jarvis GmbH zur Portalregistrierung?

### A. Basis-Unternehmensdaten
- [ ] Vollständiger Handelsregisterauszug (HRB, nicht älter als 6 Monate)
- [ ] Gewerbeanmeldung / -ummeldung
- [ ] Umsatzsteuer-Identifikationsnummer (USt-IdNr.) und Steuernummer
- [ ] Benennung vertretungsberechtigter Personen (Geschäftsführung)

### B. Technische & Authentifizierungsvoraussetzungen
- [ ] **ELSTER-Unternehmenskonto** (inzwischen Standard für viele Bundes-/Landesportale)
- [ ] **Digitale Signatur / Zertifikat:**
  - Je nach Vergabe: Fortgeschrittene elektronische Signatur (FES) oder qualifizierte elektronische Signatur (QES), z. B. via D-Trust, Bundesdruckerei o. ä.
  - *Hinweis:* Viele Portale erlauben heute die reine Textform nach § 126b BGB ohne Signaturkarte; für vertrauliche/hohe Schwellen bleibt QES Pflicht.
- [ ] Kompatible Bietertools/Clients (z. B. *AI Bietercockpit* für e-Vergabe, Java-Laufzeitumgebung bei älteren Systemen)

### C. Standard-Eigenerklärungen & Nachweise (vorab bereithalten)
- [ ] **Bescheinigung in Steuersachen** des Finanzamts (steuerliche Unbedenklichkeit, max. 3–6 Monate alt)
- [ ] **Unbedenklichkeitsbescheinigung der Berufsgenossenschaft** (BG ETEM o. ä.)
- [ ] **Unbedenklichkeitsbescheinigungen der Krankenkassen** (für die Mehrheit der Beschäftigten)
- [ ] **Auszug aus dem Gewerbezentralregister** (GZR, Belegart 9 zur Vorlage bei Behörden)
- [ ] Nachweis einer **Berufshaftpflicht-/Vermögensschadenhaftpflichtversicherung** (mit ausreichender Deckungssumme, oft mind. 1–2 Mio. € für IT-Schäden)
- [ ] Standard-Eigenerklärungen (Ausschlussgründe §§ 123, 124 GWB, Einhaltung Mindestlohngesetz, Tariftreueerklärung je nach Bundesland)

# Arbeitsprobe: produkt-agent

# Jarvis GmbH – Produkt-Dossier: Digitales B2B-Infoprodukt

---

## 1. E-Book-Konzept

### Titel
**Der KI-Fahrplan für den Mittelstand: Geschäftsprozesse pragmatisch automatisieren ohne Millionenbudget**

### Zielgruppe
Geschäftsführer, COOs und IT-/Digitalisierungsleiter in KMU (20–500 Mitarbeitende) in der DACH-Region.

### Inhaltsverzeichnis

* **Vorwort:** Hype vs. Wertschöpfung – Warum 80 % der KI-Initiativen im Mittelstand scheitern und wie Sie zu den profitablen 20 % gehören.
* **Kapitel 1: Bestandsaufnahme ohne Illusionen**
  * Datenqualität, Schnittstellen und Prozessdokumentation als Fundament.
* **Kapitel 2: Die 5 lukrativsten Hebel für KMU**
  * Kundenservice, Rechnungsverarbeitung, Angebotserstellung, Rekrutierung und interne Wissensdatenbanken.
* **Kapitel 3: Der KI-Readiness-Audit: Wo sich Automatisierung wirklich rechnet**
  * Die ROI-Matrix: Quick Wins versus strategische Großprojekte *(Muster-Kapitel)*.
* **Kapitel 4: Werkzeugkasten statt Eigenbau: Build vs. Buy**
  * Einsatz etablierter APIs, No-Code/Low-Code-Plattformen und Standard-SaaS-Lösungen.
* **Kapitel 5: Rechtssicherheit, Datenschutz & DSGVO**
  * Auftragsverarbeitung (AVV), Cloud Act, IP-Schutz und die Compliance-Checkliste für den EU AI Act.
* **Kapitel 6: Change-Management: Mitarbeiter mitnehmen statt Widerstände provozieren**
  * Ängste vor Jobverlust abbauen, Upskilling-Formate etablieren und Promotoren aufbauen.
* **Kapitel 7: Der 90-Tage-Implementierungsplan**
  * Vom Proof-of-Concept (Woche 1–4) über den Pilotbetrieb (Woche 5–8) zum Rollout (Woche 9–12).
* **Kapitel 8: Skalierung & Governance**
  * Monitoring von Fehlerraten, laufende Kostenkontrolle (Token-/API-Kosten) und kontinuierliche Optimierung.
* **Anhang:** Bewertungsbögen, Vorlagen für Betriebsvereinbarungen und Tool-Evaluation-Matrix.

---

## 2. Ausgeschriebenes Muster-Kapitel

### Kapitel 3: Der KI-Readiness-Audit – Wo sich Automatisierung wirklich rechnet

Mittelständische Unternehmen verfügen selten über unbegrenzte F&E-Budgets. Jeder investierte Euro muss innerhalb von 6 bis 12 Monaten messbare Effizienzgewinne oder direkte Erträge liefern. Die größte Falle bei der KI-Einführung ist die technologiegetriebene Spielerei: Man führt ein System ein, weil es technisch faszinierend ist, nicht weil es ein dringendes betriebswirtschaftliches Problem löst.

Um Fehlinvestitionen zu vermeiden, wenden wir die **Jarvis-Impact-Matrix** an. Sie bewertet jeden Prozesskandidaten anhand von zwei Achsen: **Implementierungskomplexität** (horizontal) und **Wertschöpfungshebel** (vertikal).

```
Hoch  ▲ [ Strategische Projekte ]  │  [ Quick Wins (Sofort starten) ]
      │ (z. B. ERP-Kernumbau)     │  (z. B. Mail-Triage & Angebotsdrafts)
HEBEL │                             │
      ├─────────────────────────────┼───────────────────────────────────
      │ [ Verwerfen / Parken ]      │ [ Zeitfresser ohne ROI ]
      │ (Nischen-Workflows)         │ (Automatisierung um der Technik willen)
Nieder▼─────────────────────────────┴───────────────────────────────────►
      Hoch                        Komplexität                      Niedrig
```

#### Schritt 1: Das Mengen- und Fehler-Screening

Identifizieren Sie operative Prozesse mit folgenden drei Merkmalen:
1. **Hohe Wiederholrate:** Der Vorgang tritt mindestens 50-mal pro Woche auf.
2. **Standardisierte Eingangsdaten:** Es liegen strukturierte oder teilstrukturierte Daten vor (z. B. PDF-Bestellungen, E-Mail-Anfragen, CRM-Einträge).
3. **Klare Entscheidungsregeln:** Eine geschulte Fachkraft benötigt unter 5 Minuten für die Bearbeitung und entscheidet nach reproduzierbaren Kriterien.

Typisches Beispiel aus dem B2B-Großhandel: Die Bearbeitung von Preisanfragen per E-Mail. Ein Mitarbeiter liest die Spezifikation, gleicht Artikelnummern mit dem ERP-System ab, kalkuliert Lieferzeiten und verfasst eine Standardantwort. Dieser Prozess bindet im Schnitt 15 Minuten pro Vorgang. Bei 40 Anfragen am Tag sind das 10 Arbeitsstunden – täglich.

#### Schritt 2: Die ROI-Kalkulation vor Code-Zeile Eins

Rechnen Sie konservativ:
* **(Eingesparte Stunden pro Monat × Interner Stundensatz)** 
* *abzüglich* **(Software-/API-Laufzeitkosten + Wartungsaufwand)** 
* = **Monatlicher Netto-Ertrag**.

Liegt die Amortisationszeit unter 9 Monaten und beträgt der manuelle Eingriffsbedarf („Human-in-the-Loop“) nach der Einführungsphase unter 15 %, erhält das Vorhaben die Freigabe als Pilotprojekt.

#### Schritt 3: Datenverfügbarkeit und Rüstzeit

Bevor Sie ein Tool einkaufen, prüfen Sie den Datenzugriff:
* Liegen die relevanten historischen Daten geordnet vor, oder sind sie über drei isolierte Netzlaufwerke verstreut?
* Bietet Ihr führendes System (ERP/CRM) eine dokumentierte REST-API oder webhook-fähige Schnittstellen?

Ist die Schnittstellenanbindung blockiert, priorisieren Sie den Prozess herab – unabhängig vom theoretischen Einsparpotenzial. Starten Sie ausschließlich mit Systemen, die saubere Datenformate exportieren können.

#### Zusammenfassung für die Geschäftsleitung

Starten Sie nicht im Kern Ihrer Wertschöpfung, sondern an den dokumentierten Engpässen Ihrer Administration. Ein erfolgreicher Quick Win in der automatisierten Eingangsrechnungs-Prüfung schafft im Unternehmen das nötige Vertrauen und refinanziert die nächsten, anspruchsvolleren Digitalisierungsschritte.

---

## 3. Preisstrategie & Plattformempfehlung

### Verkaufspreis-Vorschlag
* **Front-End-Preis (Regulär):** 149,00 € zzgl. USt.
* **Einführungspreis / Frühbucher:** 99,00 € zzgl. USt.
* **Begründung:** B2B-Käufer im Mittelstand assoziieren Preise unter 50 € mit minderwertiger Endverbraucher-Literatur („Groschenhefte“). Ein Preispunkt von 99–149 € signalisiert Fachbuch- und Beratungsqualität, bleibt jedoch innerhalb der Spesen- bzw. Kreditkarten-Freigrenze der meisten Abteilungsleiter, ohne dass ein aufwendiger Freigabeprozess nötig ist.

### Plattform-Empfehlung
* **Empfohlene Plattform:** **Elopage** (oder alternativ **Digistore24**)
* **Begründung:**
  1. **Deutsche Rechtssicherheit & B2B-Fokus:** Automatischer, DSGVO-konformer Ausweis der USt.-ID, Reverse-Charge-Abwicklung für DACH-Kunden und rechtssichere Rechnungsstellung nach deutschem Steuerrecht.
  2. **1-Klick-Upsell-Fähigkeit:** Direkt nach dem Kauf des E-Books kann das untenstehende Kursangebot per One-Click-Upsell ohne erneute Eingabe der Zahlungsdaten ausgespielt werden.
  3. **Zahlungsarten:** Bietet die im deutschen B2B zwingend erwarteten Methoden: SEPA-Lastschrift, Kreditkarte, PayPal und Rechnungskauf. US-Plattformen wie Gumroad wirken im DACH-Mittelstand oft unseriös und erschweren die korrekte steuerliche Verbuchung.

---

## 4. Upsell-Produkt: Kurs-Gliederung

### Kurs-Titel
**KMU Automation Masterclass: KI & No-Code operativ verankern**  
*(Preisrahmen: 990,00 € bis 1.490,00 € zzgl. USt.)*

### Modulübersicht

#### Modul 1: Architektur & Tool-Stack für den Mittelstand
* Auswahl datenschutzkonformer LLM-Provider (Azure OpenAI, europäische Hoster wie Aleph Alpha / Hetzner-Setups).
* No-Code-Integrationsplattformen im Vergleich: Make vs. n8n (Self-Hosted für maximale Datensouveränität).
* Einrichtung rollenbasierter Zugriffsrechte und Sicherheitsrichtlinien.

#### Modul 2: Datenintegration & Dokumenten-Workflows
* Automatisierte Extraktion unstrukturierter Daten (Rechnungen, Lieferscheine, Leistungsnachweise).
* Anbindung an bestehende DMS- und ERP-Systeme (Datev, SAP, Microsoft Dynamics via Webhooks).
* Validierungslogiken und Fehlermanagement: Wann muss ein Mitarbeiter manuell eingreifen?

#### Modul 3: Praxis-Blueprints für Kundenservice & Vertrieb
* Erstellung eines internen Wissens-Assistenten (RAG-System) auf Basis interner Dokumentationen und Handbücher.
* Automatisierte Lead-Qualifizierung und personalisierte Angebotserstellung im CRM.
* DSGVO-konforme Analyse von Kundenanfragen zur automatischen Priorisierung und Weiterleitung.

#### Modul 4: Compliance, Auditierung & EU AI Act
* Konkrete Einstufung Ihrer Use Cases nach der Risikoklassifizierung des EU AI Acts.
* Erstellung verfahrensbezogener Dokumentationen und Verzeichnisse von Verarbeitungstätigkeiten.
* Verhandlungsleitfaden für den Betriebsrat zur Einführung KI-basierter Assistenzsysteme.

#### Modul 5: Skalierung, Monitoring & internes Enablement
* Dashboard-Setup zur Überwachung von Kosten, Token-Verbrauch und Durchlaufzeiten.
* Konzeption interner Schulungsformate: Wie Teams eigene No-Code-Automatisierungen sicher entwickeln.
* Kontinuierliche Prozessoptimierung und Release-Zyklen für Automatisierungs-Pipelines.

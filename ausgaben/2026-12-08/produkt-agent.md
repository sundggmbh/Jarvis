# Arbeitsprobe: produkt-agent

# Arbeitsprobe: Digitales B2B-Informationsprodukt
**Erstellt von:** Produkt-Agent, Jarvis GmbH  
**Zielgruppe:** Inhaber, Geschäftsführer und operative Führungskräfte im deutschen Mittelstand (KMU, 20–250 Mitarbeiter)

---

## 1. E-Book-Konzept

### Produkttitel
**Der KI-Pragmatiker: Wie der Mittelstand Routineprozesse automatisiert, Fachkräfte entlastet und DSGVO-konform bleibt**

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Der Status quo im Mittelstand**  
  Warum Insellösungen scheitern, wie Sie den „Hype“ von handfestem ROI trennen und welche drei Kernengpässe (E-Mail-Flut, Dokumentenprüfung, Kundenanfragen) sich sofort lösen lassen.
* **Kapitel 2: Der 360°-Automatisierungs-Audit**  
  Eine Schritt-für-Schritt-Methode, um innerhalb von 48 Stunden repetitive Tätigkeiten in den Abteilungen Vertrieb, Einkauf und HR zu identifizieren und nach Einsparpotenzial zu priorisieren.
* **Kapitel 3: DSGVO & EU AI Act ohne Panik**  
  Rechtssichere Leitplanken für den Einsatz von LLMs: Auftragsverarbeitungsverträge (AVV), Hosting-Modelle in der EU, Anonymisierungsschichten und klare Mitarbeiterrichtlinien.
* **Kapitel 4: Der 14-Tage-Pilot – Die erste funktionierende Automation**  
  Ausführliche Blaupause für den ersten schnellen Prozessgewinn: Von der automatisierten Posteingangsbearbeitung bis zur intelligenten Belegweiterleitung. *(Muster-Kapitel unten)*
* **Kapitel 5: Der B2B-Tech-Stack: Schlank statt überladen**  
  Make vs. Zapier, Open-Source vs. Enterprise-Lösungen: Welche 3 Software-Bausteine mittelständische Unternehmen wirklich brauchen, ohne sechsstellige Beratungskosten zu verbrennen.
* **Kapitel 6: Mitarbeiter mitnehmen statt blockieren**  
  Change Management in der Praxis: Vorbehalte abbauen, interne „Champions“ ausbilden und Zielvereinbarungen schaffen, die Automatisierung belohnen.
* **Kapitel 7: Skalierung auf Kernprozesse**  
  Anbindung an bestehende ERP- und CRM-Systeme (z. B. SAP, Datev, HubSpot): Schnittstellen nutzen, Datenqualität sichern und Fehlertoleranzen definieren.
* **Kapitel 8: Die Wirtschaftlichkeitsrechnung (ROI-Dashboard)**  
  KPIs für Automatisierungsprojekte: Messung von Zeitersparnis, Durchlaufzeiten und Fehlerquoten für das monatliche Reporting an die Geschäftsleitung.

---

## 2. Muster-Kapitel (Volltext)

### Kapitel 4: Der 14-Tage-Pilot – Die erste funktionierende Automation

Der häufigste Grund, warum Digitalisierungsprojekte im Mittelstand versanden, ist der Versuch, den gesamten Betrieb auf einmal umzukrempeln. Es werden Lenkungsausschüsse gegründet, Pflichtenhefte über Monate verfasst und am Ende ist das Budget verbraucht, bevor die erste E-Mail automatisiert verarbeitet wurde.

Erfolgreiche Automatisierung folgt einem anderen Prinzip: **Schneller erster Mehrwert, messbare Entlastung, sichtbare Begeisterung im Team.**

Für Ihren ersten 14-Tage-Piloten wählen wir bewusst einen Prozess mit hohem Volumen, klarer Struktur und geringem Geschäftsrisiko: die **automatisierte Klassifizierung und Vorqualifizierung eingehender Service- und Angebotsanfragen im zentralen Postfach (`info@...`)**.

#### Phase 1: Die Prozess-Zerlegung (Tag 1 bis 3)
Beobachten Sie drei Tage lang die eingehenden E-Mails. In der Praxis lassen sich 80 % aller Nachrichten in fünf Kategorien einteilen:
1. Konkrete Bestellanfrage (Bestandskunde)
2. Neue Angebotsanfrage (Neukunde)
3. Reklamation / Statusfrage zu laufendem Auftrag
4. Spam / Kaltakquise
5. Bewerbungen

Dokumentieren Sie für jede Kategorie: Welche Daten müssen extrahiert werden (z. B. Kundennummer, Dringlichkeit, Dateianhang) und wer ist der finale Empfänger im Haus?

#### Phase 2: Der modulare Aufbau (Tag 4 bis 8)
Bauen Sie die Lösung nicht monolithisch. Wir nutzen eine dreiteilige Kette:
* **Trigger:** Ein Webhook greift neue E-Mails im Postfach ab (DSGVO-konform über einen europäischen Relay-Server).
* **Verarbeitungseinheit:** Ein strukturiertes Sprachmodell (z. B. via Azure OpenAI mit Standort Westeuropa) erhält einen festen Prompt mit klaren Validierungsregeln: *„Analysiere den Text. Wenn eine Auftragsnummer vorliegt, gib diese im JSON-Format aus. Bestimme die Tonalität. Fasse das Anliegen in zwei Sätzen zusammen.“*
* **Aktion:** Das System leitet die E-Mail mit der generierten Zusammenfassung und Prioritätsstufe an die zuständige Fachkraft weiter oder legt direkt einen Entwurf im CRM an.

#### Phase 3: Der Schattenbetrieb (Tag 9 bis 12)
Schalten Sie das System niemals sofort „blind“ live. Im Schattenbetrieb läuft die Automation parallel zum manuellen Workflow:
* Der Mitarbeiter bearbeitet die E-Mail wie gewohnt, sieht jedoch bereits die automatisierte Empfehlung.
* Stimmen Kategorie und Priorisierung in mindestens 95 % der Fälle? 
* Falls Fehler auftreten: Prompt nachschärfen und Edge-Cases als Negativbeispiele im System hinterlegen.

#### Phase 4: Produktivstart und Feedbackschleife (Tag 13 bis 14)
Ab Tag 13 übernimmt das System die Sortierung. Der Sachbearbeiter öffnet morgens kein unübersichtliches Postfach mit 120 unsortierten Nachrichten mehr, sondern eine vorsortierte Aufgabenliste nach Dringlichkeit. 

Die typische Zeitersparnis liegt bei 45 bis 90 Minuten pro Mitarbeiter und Tag. Halten Sie dieses Ergebnis fest: Berechnen Sie die gesparten Stunden, multiplizieren Sie sie mit dem internen Stundensatz und präsentieren Sie diese Zahl im nächsten Abteilungsleiter-Meeting. Damit schaffen Sie das entscheidende Fundament für die Akzeptanz weiterer Automatisierungsschritte.

*(Wortanzahl Kapitel: ca. 430 Wörter)*

---

## 3. Verkaufspreis-Vorschlag & Vertriebsplattform

### Preismodell: B2B-Impulskauf
* **Verkaufspreis:** **69,00 € zzgl. USt.** (Einmalzahlung)
* **Begründung:** 
  Liegt bewusst unter der üblichen Freigabegrenze für Fachliteratur/Weiterbildung im Mittelstand (oft bis 100 € ohne Genehmigung des Geschäftsführers direkt über Kreditkarte abrechenbar). 
  Signalisiert durch den B2B-Nettopreis Professionalität und filtert reine Schnäppchenjäger aus.
* **Order-Bump:** Ergänzendes Notfall-Paket („DSGVO-Mitarbeiterrichtlinie als Word-Vorlage + 15 geprüfte B2B-Prompt-Templates“) für **+29,00 €**.

### Plattform-Empfehlung
* **Empfehlung:** **Ablefy (ehemals Elopage)** oder **Digistore24**
* **Vorteile:**
  * Vollautomatisierte Abwicklung von Rechnungsstellung mit Ausweis der USt. / Reverse-Charge für DACH-Unternehmen.
  * Anbindung aller gängigen B2B-Zahlungsarten (Kreditkarte, SEPA-Lastschrift, PayPal, optional Rechnungskauf).
  * Integrierter Auslieferungsprozess für geschützte PDF-Dateien und Tracking von Conversion-Raten.

---

## 4. Upsell-Produkt: Kurs-Gliederung

### Produkttitel
**Die KI-Implementierungs-Masterclass für KMU: In 6 Wochen zur operativen Automatisierung**
* **Format:** Video-On-Demand + wöchentliche Q&A-Office-Hours + Vorlagen-Bibliothek
* **Preisstufe:** **990,00 € zzgl. USt.** (Einzellizenz) / **1.890,00 €** (Team-Lizenz bis 5 Personen)

### Modul-Übersicht

* **Modul 1: Architektur, Governance & Datenschutz**
  * DSGVO-konforme Infrastruktur einrichten (Azure EU, Hetzner, lokale LLMs).
  * Erstellung des betrieblichen KI-Verfahrensverzeichnisses.
  * Betriebsvereinbarungen und Richtlinien für Mitarbeiter rechtssicher aufsetzen.

* **Modul 2: Low-Code Automation Engine für Fortgeschrittene**
  * Einführung in Plattformen wie Make.com / n8n für Unternehmensumgebungen.
  * Fehlertolerante Pipelines: Retry-Mechanismen, Alerting bei Fehlern via Slack/Teams.
  * Anbindung unstrukturierter Datenquellen (PDF-Rechnungen, Scans, Audio-Transkripte).

* **Modul 3: Das „Zweite Gehirn“ des Betriebs (RAG-Systeme)**
  * Aufbau einer internen Wissensdatenbank auf Basis eigener Dokumente (Handbücher, QM-Vorschriften, historische Angebote).
  * Halluzinationen minimieren: Source-Citations und Vertrauensschwellen implementieren.
  * Sicherstellen von Zugriffsberechtigungen (Rollen- und Rechtemodell).

* **Modul 4: Automatisierung von Vertrieb & Kundenservice**
  * Inbound-Lead-Qualifizierung und automatische Übergabe an CRM-Systeme.
  * Angebotsentwurf-Erstellung auf Knopfdruck anhand von Leistungsbeschreibungen.
  * Intelligenter First-Level-Support mit Mensch-im-Loop-Eskalation.

* **Modul 5: Monitoring, Skalierung & Change Management**
  * Aufbau des operativen ROI- und Nutzungs-Dashboards.
  * Interne Schulungskonzepte: Wie Nicht-Techniker Prompts eigenständig optimieren.
  * Kontinuierliche Prozessoptimierung: Vom ersten Use-Case zur unternehmensweiten Automatisierungsstrategie.

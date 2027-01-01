# Arbeitsprobe: produkt-agent

# Produkt-Dossier: Digitales B2B-Produktportfolio
**Erstellt von:** Produkt-Agent | Jarvis GmbH  
**Status:** Verkaufsfertige Arbeitsprobe (Release Ready)  
**Zielgruppe:** Inhaber, Geschäftsführer und COOs im deutschsprachigen Mittelstand (50–500 Mitarbeiter)

---

## 1. E-Book: Titel & Inhaltsverzeichnis

### Produkttitel
**Pragmatische KI für den Mittelstand**  
*Der No-Nonsense-Leitfaden: Wie Sie ohne Millionenbudget und IT-Großprojekte 30 % Verwaltungskosten einsparen und Routineprozesse automatisieren.*

### Inhaltsverzeichnis (8 Kapitel)

* **Kapitel 1: Die KI-Illusion entzaubert**  
  Warum 85 % aller Mittelstands-Projekte scheitern – und welche 3 Kriterien echte ROI-Treiber von Hype-Spielereien trennen.
* **Kapitel 2: Das 4-Stunden-Prozess-Audit**  
  Strukturierte Identifikation der größten operativen Zeitfresser in Auftragsabwicklung, HR und Buchhaltung.
* **Kapitel 3: DSGVO, Datensicherheit & Compliance im DACH-Raum**  
  Rechtssichere Nutzung von LLMs: Lokale vs. Cloud-Modelle, Auftragsverarbeitungsverträge (AVV) und Schutz von Geschäftsgeheimnissen.
* **Kapitel 4: Backoffice auf Autopilot: Dokumenten- & Rechnungs-Workflows** *(Muster-Kapitel s. u.)*  
  Strukturierte Extraktion aus unstrukturierten Daten: E-Mails, Lieferscheine und Angebote automatisiert verarbeiten.
* **Kapitel 5: KI im B2B-Vertrieb & Kundenservice**  
  24/7-Erstqualifizierung von Anfragen und personalisierte Angebotserstellung ohne zusätzlichen Personalaufbau.
* **Kapitel 6: Der Tech-Stack für Macher: Low-Code statt Eigenentwicklung**  
  Wie Sie mit Standard-Schnittstellen (Make, Zapier, n8n) und fertigen KI-Modellen innerhalb von Tagen live gehen.
* **Kapitel 7: Change Management: Ängste abbauen, Mitarbeiter befähigen**  
  Leitfaden für Führungskräfte: So wird KI intern als Entlastung statt als Bedrohung wahrgenommen.
* **Kapitel 8: Die 30-Tage-Roadmap**  
  Schritt-für-Schritt-Plan vom ersten Testlauf bis zum messbaren Return on Investment.

---

## 2. Ausgeschriebenes Muster-Kapitel

### Kapitel 4: Backoffice auf Autopilot: Dokumenten- & Rechnungs-Workflows

Im deutschen Mittelstand stirbt die Produktivität selten an strategischen Fehlentscheidungen – sie erstickt am „PDF-Pingpong“. Angebote, Lieferscheine, Eingangsrechnungen und Kundenbestellungen treffen täglich über Dutzende Kanäle ein. Was folgt, ist manuelle Fleißarbeit: Sachbearbeiter öffnen Anhänge, tippen Beträge, Bestellnummern und Adressdaten per Hand in das ERP-System ab und leiten die Vorgänge per E-Mail zur Freigabe weiter. 

Dieser Ablauf bindet hochqualifizierte Fachkräfte an monotone Dateneingabe, führt bei Arbeitsspitzen zu Verzug und weist eine durchschnittliche Fehlerquote von 3 bis 5 Prozent auf.

#### Das Prinzip: Intelligent Document Processing (IDP)

Klassische OCR-Software (optische Zeichenerkennung) stieß im Mittelstand bisher an eine harte Grenze: Sie funktionierte nur bei exakt genormten Formularen. Weicht das Layout einer Lieferantenrechnung um zwei Zentimeter ab, versagte die Erkennung. 

Moderne Sprachmodelle (LLMs) brechen diese Limitierung auf. Ein LLM benötigt kein festes Raster. Es versteht semantischen Kontext. Ob auf einem Dokument „Gesamtbetrag“, „Zu zahlen:“, „Total“ oder „Endsumme netto zzgl. MwSt.“ steht: Das Modell extrahiert den korrekten Wert, ordnet ihn dem passenden Buchungskonto zu und gleicht ihn gegen die hinterlegte Bestellnummer ab.

#### Der 3-Schritte-Workflow in der Praxis

Um diesen Ablauf zu implementieren, bedarf es keines sechsmonatigen Softwareprojekts. In der Praxis hat sich ein schlanker Drei-Schritt-Prozess bewährt:

1. **Zentraler Ingestion-Kanal:** Alle relevanten Eingänge laufen auf einem dedizierten Postfach zusammen (z. B. `rechnungseingang@ihre-firma.de`). 
2. **Semantische Extraktion & Validierung:** Eine Integrationsschicht (z. B. via n8n oder Make) übergibt das PDF an eine DSGVO-konforme Schnittstelle. Die KI extrahiert Datum, IBAN, Rechnungsnummer, Einzelpositionen sowie Steuersätze und gibt die Daten in strukturierter Form (JSON) aus.
3. **Plausibilitätsprüfung & ERP-Übergabe:** Vor der finalen Buchung erfolgt ein automatischer Schwellenwert-Check: Liegt der Betrag unter 2.500 Euro und existiert eine freigegebene Bestellung im ERP, wird die Buchung vorbereitet und direkt zur Freigabe vorgelegt. Nur Abweichungen landen im Postkorb des Sachbearbeiters.

#### Der wirtschaftliche Hebel

Ein mittelständischer Betrieb mit 80 Mitarbeitern verarbeitet im Schnitt ca. 600 Eingangsbelege pro Monat. Die manuelle Bearbeitungszeit liegt bei etwa 8 Minuten pro Beleg (Prüfung, Abtippen, Ablage) – das entspricht 80 Arbeitsstunden monatlich.

Durch den Einsatz eines KI-gestützten Extraktions-Workflows sinkt die Bearbeitungszeit auf unter 90 Sekunden pro Dokument (vornehmlich zur Sichtprüfung). 

* **Zeitersparnis:** ~65 Stunden monatlich.
* **Kapazitätsgewinn:** Umgerechnet fast eine halbe Vollzeitstelle (FTE), die sofort für wertschöpfende Aufgaben – etwa Lieferantenverhandlungen oder Mahnwesen – frei wird.

**Praxis-Tipp für Geschäftsführer:** Starten Sie nicht mit dem komplexesten Prozess. Beginnen Sie mit Standard-Eingangsrechnungen von Top-10-Lieferanten. Sobald dieser Kanal stabil läuft, erweitern Sie das System auf Reklamations-E-Mails und Bestelleingänge.

---

## 3. Pricing & Vertriebsstrategie

### Preisgestaltung
* **Einführungspreis (Tripwire / Direktkauf):** **89,- € zzgl. MwSt.**  
* **Regulärer Preis:** **149,- € zzgl. MwSt.**  
* **Begründung:** Der Preis signalisiert Business-Fokus (B2B). Reine E-Books für 19 € wirken im Mittelstand unseriös und „billig“. 89–149 € liegen unterhalb der bürokratischen Freigabegrenze jeder Geschäftsleitung (Kreditkarten-Spontankauf), bieten aber genug Marge für bezahlte Kundenakquise (z. B. via LinkedIn Ads).

### Plattform-Empfehlung
* **Primär-Empfehlung:** **Digistore24** oder **Copecart** (als Reseller)
  * *Vorteile:* Automatische Abwicklung der EU-weiten Umsatzsteuer/Reverse-Charge, Erstellung ordnungsgemäßer B2B-Rechnungen, native Einbindung von 1-Click-Upsells (relevant für Schritt 4) und Affiliate-Netzwerk.
* **Alternative (bei starker Markenidentität):** Eigener Webshop via **Shopify + SendOwl / Lemon Squeezy** (höhere Kontrolle, aber eigener Supportaufwand für Rechnungsstellung bei deutschen Firmenkunden).

---

## 4. Upsell-Produkt: 5-Module Online-Kurs

Als logische Weiterführung des E-Books dient das hochpreisige Upsell-Produkt: Die operative Umsetzung.

### Kurstitel
**KI-Operations Masterclass: Vom Konzept zur fertigen Mittelstands-Automation**  
*(Preisanker: 990,- bis 1.490,- € zzgl. MwSt.)*

### Modul-Übersicht

* **Modul 1: Infrastruktur, Lizenzen & DSGVO-Architektur**  
  *Inhalt:* Einrichtung europäischer Rechenzentrums-Instanzen (Azure OpenAI / Open-Source-LLMs via Hetzner), Muster-Verträge (AVV) und Erstellung einer internen KI-Mitarbeiterrichtlinie.
* **Modul 2: Der Posteingang auf Autopilot (Praxis-Workshop)**  
  *Inhalt:* Schritt-für-Schritt-Bau einer automatisierten Dokumenten-Pipeline mit n8n/Make ohne Programmierung. Inkl. Download von fertigen Workflow-Blueprints.
* **Modul 3: Das unternehmenseigene Wissensmanagement (RAG)**  
  *Inhalt:* Aufbau einer internen KI-Wissensdatenbank. Mitarbeiter können Service-Handbücher, Verfahrensanweisungen und ISO-Dokumente in Sekundenschnelle per Chat abfragen – ohne dass Daten an Dritte abfließen.
* **Modul 4: Sales-Enablement & Inbound-Qualifizierung**  
  *Inhalt:* Anbindung von Webformularen an KI-Validierung. Automatisiertes Vorqualifizieren von Leads, Erstellung von CRM-Einträgen (HubSpot / Salesforce / Pipedrive) und Entwurf von passgenauen Erstangeboten.
* **Modul 5: Monitoring, Fehlerbehandlung & Skalierung**  
  *Inhalt:* Einrichten von Kontroll-Dashboards, Fallback-Mechanismen bei Fehlern und Einführung von Key Performance Indicators (KPIs) zur Erfolgsmessung der Automationen gegenüber der Geschäftsführung.

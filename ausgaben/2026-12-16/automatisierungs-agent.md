# Arbeitsprobe: automatisierungs-agent

# JARVIS GmbH | Enterprise Workflow Automation
**Verkaufs- und Implementierungspaket: KI-Agenten-Netzwerk für KMU**

---

## TEIL 1: One-Pager
### *„Das Jarvis Agenten-Netzwerk für Ihr Unternehmen“*
**Schluss mit manuellen Routineaufgaben. Skalieren Sie Ihr operatives Geschäft ohne zusätzlichen Personalaufwand.**

#### Die Herausforderung im Mittelstand
Fachkräftemangel, steigender Kostendruck und Mitarbeiter, die bis zu 40 % ihrer Arbeitszeit mit Dateneingabe, E-Mail-Sortierung und Standardanfragen verbringen: Herkömmliche Software stößt an Grenzen, wenn Daten unstrukturiert (PDFs, Freitext-Mails, Chats) vorliegen.

#### Die Lösung: Das Jarvis Agenten-Netzwerk
Wir integrieren spezialisierte KI-Agenten direkt in Ihre bestehende Systemlandschaft (ERP, CRM, E-Mail). Unsere Agenten arbeiten wie digitale Sachbearbeiter: Sie verstehen Kontext, treffen regelbasierte Entscheidungen, extrahieren Daten fehlerfrei und arbeiten 24/7 – eigenständig oder in Abstimmung mit Ihrem Team (*Human-in-the-Loop*).

#### Ihr messbarer Nutzen
* **Bis zu 70 % schnellere Durchlaufzeiten:** Vorgänge werden binnen Minuten statt Tagen abgewickelt.
* **Kapazitätsgewinn:** Ihr Team gewinnt pro Kopf 5–10 Stunden pro Woche für wertschöpfende Kernaufgaben zurück.
* **Fehlerrate gegen 0 %:** Automatisierte Plausibilitätsprüfungen eliminieren manuelle Übertragungsfehler.
* **Kein Systemwechsel:** Wir docken an Ihre bestehenden Tools an (Microsoft 365, DATEV, Salesforce, HubSpot, SAP etc.).

---

### Der Weg zur Implementierung (In 4 Schritten live)

```
[1. Potenzial-Audit] ➔ [2. Prototyping] ➔ [3. Rollout & Test] ➔ [4. Managed Service]
     (Woche 1)             (Woche 2-3)           (Woche 4)          (Laufend)
```

1. **Potenzial-Audit (Tag 1–5):** Identifikation des Workflows mit dem höchsten Hebel (ROI).
2. **Prototyping & Anbindung (Woche 2–3):** Konfiguration der Agenten und Schnittstellen-Integration in gesicherter Testumgebung.
3. **Rollout & Enablement (Woche 4):** Go-Live, Feinschliff mit Echtdaten und Schulung Ihres Teams.
4. **Managed Operations (Laufend):** Monitoring, Wartung, laufende Modelloptimierung und Support.

---

### Investitionsübersicht

Transparente Festpreise – modular skalierbar je nach Komplexität und Systemanzahl.

| Stufe | Einmaliges Setup | Laufende Wartung & Betrieb | Geeignet für |
| :--- | :--- | :--- | :--- |
| **Kompakt** | **2.000 € – 3.500 €** | **300 € / Monat** | 1 klar definierter Einzel-Workflow (z. B. Support-Triage), Standard-APIs. |
| **Advanced** | **4.000 € – 6.500 €** | **500 € – 700 € / Monat** | 2–3 vernetzte Workflows (z. B. Rechnungsprüfung inkl. ERP-Abgleich), Custom Logic. |
| **Full Engine** | **7.000 € – 10.000 €** | **800 € – 1.000 € / Monat** | Tief integriertes Multi-Agenten-System, komplexe Legacy-Schnittstellen, Prio-SLA. |

*Inklusive in der Wartung: API-Monitoring, prompt-technische Nachjustierung bei Modelländerungen, Fehlerbehebung, Token-/Infrastruktur-Management bis zum vereinbarten Volumen.*

---

## TEIL 2: Die 3 Kern-Bausteine

Hier sind drei praxiserprobte Module, die typischerweise den schnellsten Return on Investment (ROI) liefern:

### Baustein A: Intelligenter Angebotseingang & Lead-Routing (Sales-Agent)
* **Problem:** Anfragen treffen unstrukturiert über Kontaktformulare, Ausschreibungsportale oder Sammel-Postfächer ein. Die manuelle Vorqualifizierung bindet Senior-Vertriebler und verzögert die Erst-Reaktionszeit.
* **Funktionsweise:** 
  1. Der Jarvis-Agent überwacht den Posteingang (`anfrage@...`).
  2. Eingehende E-Mails und Anhänge (z. B. Leistungsverzeichnisse, Ausschreibungs-PDFs) werden analysiert.
  3. Relevante Stammdaten (Budget, Branche, Bedarfe, Fristen) werden extrahiert und im CRM (z. B. HubSpot, Salesforce, Pipedrive) angelegt.
  4. Die Anfrage wird nach Dringlichkeit/Deal-Größe bewertet und dem passenden Vertriebsmitarbeiter zugewiesen – inklusive eines vorformulierten Antwortentwurfs.
* **Ergebnis:** Reaktionszeit unter 5 Minuten; Erhöhung der Abschlussquote um messbare 15–20 %.

### Baustein B: Autonome Rechnungs-Vorprüfung & ERP-Transfer (Finance-Agent)
* **Problem:** Eingangsrechnungen müssen manuell geöffnet, mit Bestellungen abgeglichen, kontiert und im Buchhaltungssystem abgetippt werden.
* **Funktionsweise:**
  1. Extraktion von Rechnungs-PDFs aus E-Mails oder Netzlaufwerken.
  2. OCR- und LLM-gestützte Extraktion von Rechnungsnummer, Datum, IBAN, Einzelpositionen und Steuersätzen.
  3. Automatischer Abgleich: Stimmt die IBAN mit den Lieferantenstammdaten überein? Stimmt die Rechnungssumme mit der freigegebenen Bestellung überein?
  4. Bei 100 % Match: Automatische Vorbereitung der Buchungszeile (DATEV/Lexware/SAP) und Statusmeldung an die Buchhaltung. Bei Unstimmigkeiten: Eskalation an den Sachbearbeiter mit Markierung der Abweichung.
* **Ergebnis:** Reduzierung des manuellen Prüfaufwands um 85 %; Skonto-Verluste sinken auf null.

### Baustein C: 24/7 Support-Triage & Intent-Routing (Service-Agent)
* **Problem:** Das Support-Postfach quillt über mit einer Mischung aus trivialen Statusfragen („Wo ist meine Sendung?“), Reklamationen und technischen Notfällen.
* **Funktionsweise:**
  1. Der Agent scannt eintreffende Support-Tickets/Mails auf Tonalität (Sentiment) und Intent (Absicht).
  2. **Level 1 (Standard):** Häufige Standardanfragen beantwortet der Agent sofort auf Basis Ihrer internen Wissensdatenbank (FAQ/Wiki) – personalisiert und professionell.
  3. **Level 2 (Komplex):** Reklamationen oder Kündigungsdrohungen werden mit Prio 1 markiert, zusammengefasst und direkt der Teamleitung vorgelegt.
  4. Ticket-Status und Historie werden im Helpdesk (z. B. Zendesk, Freshdesk, Jira) synchronisiert.
* **Ergebnis:** 30–50 % der Standard-Tickets werden ohne menschliches Zutun gelöst; keine Fristversäumnisse bei kritischen Kunden.

---

## TEIL 3: Einwandbehandlung (Objection Handling)

| Einwand des Kunden | Antwortstrategie & Formulierung |
| :--- | :--- |
| **„Wie steht es um Datenschutz und DSGVO?“** | *„Volle Konformität ist unser Fundament. Wir verarbeiten Daten standardmäßig über nach ISO 27001 zertifizierte Server innerhalb der EU (z. B. Frankfurt). Wir nutzen Unternehmensverträge mit strikten Zero-Data-Retention-Klauseln – das bedeutet: Ihre Unternehmens- und Kundendaten werden **niemals** zum Training von KI-Modellen Dritter verwendet. Auf Wunsch integrieren wir auch komplett lokale Open-Source-Modelle auf Ihren Servern.“* |
| **„Können wir uns darauf verlassen, dass die KI nicht halluziniert / Fehler macht?“** | *„Deshalb bauen wir keine Spielereien, sondern deterministische Workflows mit dem **Human-in-the-Loop-Prinzip**. Bei kritischen Schritten (z. B. Freigabe von Zahlungen, finaler Versand an Premiumkunden) trifft die KI keine Letztentscheidung, sondern liefert Ihrem Mitarbeiter eine vorkuratierte Entscheidungsgrundlage. Der Mensch behält die Kontrolle, spart sich aber 90 % der Vorarbeit.“* |
| **„Unsere IT ist veraltet / Wir haben keine modernen APIs.“** | *„Genau hier liegt die Stärke unseres Ansatzes. Moderne Agenten können auch mit Schnittstellen arbeiten, die älter sind: Wir nutzen standardisierte E-Mail-Parser, Webhooks, SFTP-Uploads oder bei Bedarf automatisierte Benutzeroberflächen-Interaktionen (RPA). Sie müssen Ihre funktionierende IT nicht wegwerfen, um von KI zu profitieren.“* |
| **„Das Setup-Budget von bis zu 10.000 € ist aktuell nicht darstellbar.“** | *„Lassen Sie uns mit unserem Kompakt-Paket für 2.000–3.500 € und einem einzigen, hochvolumigen Schmerzpunkt starten (z. B. Eingangsrechnungen). Wenn Ihr Team dadurch monatlich 30 Stunden à 50 € interner Stundensatz einspart, hat sich das Projekt bereits nach 2 bis 3 Monaten voll amortisiert. Die Einsparung refinanziert dann die nächsten Ausbaustufen.“* |

---

## TEIL 4: Kickoff-Checkliste

*Sobald diese Checkliste zu 80 % ausgefüllt ist, startet die Jarvis GmbH mit der technischen Umsetzung.*

### 1. Organisatorisches & Stakeholder
- [ ] **Projekt-Sponsor:** Entscheidungsträger für Budget und Abnahme benannt.
- [ ] **Operativer Product Owner:** Fachansprechpartner für Rückfragen zu Prozessdetails (z. B. Leitung Buchhaltung oder Support).
- [ ] **IT-Kontakt:** Ansprechpartner für Freigaben, API-Keys und Zugriffsrechte.

### 2. Prozess-Definition & Datenbasis
- [ ] **Fokus-Prozess definiert:** Welcher der 3 Bausteine wird zuerst umgesetzt?
- [ ] **Beispieldaten vorhanden:** 
  - [ ] Mindestens 20–50 anonymisierte Beispielfälle (z. B. vergangene Kunden-Mails, typische Rechnungs-PDFs).
  - [ ] Mindestens 3–5 „Edge Cases“ (Sonderfälle, bei denen der Prozess in der Vergangenheit gescheitert ist).
- [ ] **Wissensbasis / Dokumentation:** Zugriff auf vorhandene Richtlinien, FAQs, Textbausteine oder Freigabematrizen.

### 3. Technische Zugänge & System-Readiness
- [ ] **E-Mail-Routing:** Test-Postfach oder Weiterleitungsregel eingerichtet (z. B. `jarvis-test@ihre-domain.de`).
- [ ] **API-Zugänge / Sandbox:**
  - [ ] Lese-/Schreibberechtigung für das Zielsystem (CRM, ERP, Ticketing).
  - [ ] Idealerweise Zugang zu einem Staging-/Test-Mandanten (zur Vermeidung von Tests im Produktivsystem).
- [ ] **Whitelisting:** Freigabe von IP-Adressen bzw. Webhook-Endpoints durch die interne IT.

### 4. Compliance & Rechtliches
- [ ] **AVV (Auftragsverarbeitungsvertrag):** Jarvis-Standard-AVV gegengezeichnet.
- [ ] **Sicherheitsanforderungen:** Klärung, ob On-Premise/Private-Cloud zwingend erforderlich ist oder EU-Cloud-APIs genutzt werden können.

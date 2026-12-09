# Arbeitsprobe: automatisierungs-agent

# Jarvis GmbH – Angebots- & Leistungspaket
**Workflow-Automatisierung & KI-Agenten für den Mittelstand**

---

## 1. One-Pager: Jarvis Agenten-Netzwerk für Ihr Unternehmen

### Mehr Kapazität, null Routine: Skalieren ohne zusätzlichen Personalaufwand

Kleine und mittelständische Unternehmen (KMU) stehen heute vor einer doppelten Herausforderung: Fachkräftemangel auf der einen Seite, wachsender bürokratischer Aufwand und isolierte Datensilos auf der anderen. 

Das **Jarvis Agenten-Netzwerk** verbindet Ihre bestehenden Software-Tools (ERP, CRM, E-Mail, DMS) durch spezialisierte, intelligente Software-Agenten. Diese Agenten übernehmen repetitive Prüf-, Sortier- und Transferarbeiten – rund um die Uhr, fehlerfrei und ohne Medienbrüche.

#### Ihr Nutzen auf einen Blick
* **80 % Zeitersparnis** bei standardisierten Prozessen (z. B. Belegprüfung, E-Mail-Triage).
* **Null Einarbeitungszeit neuer Tools:** Wir setzen auf Ihren bestehenden Systemen auf (DATEV, HubSpot, Salesforce, Microsoft 365, etc.).
* **Reaktionszeit unter 2 Minuten:** Kunden- und Lieferantenanfragen werden in Echtzeit analysiert und vorqualifiziert.
* **Mitarbeiterentlastung:** Ihr Team gewinnt Zeit für wertschöpfende Kernaufgaben zurück.

---

### Unser 4-Stufen-Einführungsmodell

```
[1. Potenzial-Audit] ➔ [2. Blueprint & Sandbox] ➔ [3. Go-Live & Integration] ➔ [4. Jarvis Care]
      (Tag 1-3)               (Woche 1-2)                   (Woche 3-4)           (Fortlaufend)
```

1. **Potenzial-Audit (30–60 Min.):** Strukturierte Analyse Ihrer aktuellen Workflows. Identifikation von Engpässen mit dem schnellsten ROI (Quick Wins).
2. **Blueprint & Sandbox:** Architektur der Agenten, Festlegung von Schnittstellen (APIs/Webhooks) und Aufbau einer geschützten Testumgebung.
3. **Go-Live & Integration:** Anbindung an Produktivsysteme, Implementierung von Fallback-Routinen ("Human-in-the-Loop") und Mitarbeiterschulung.
4. **Jarvis Care:** Laufende Überwachung, Fehlerbehebung bei API-Änderungen der Drittanbieter und kontinuierliche Modelloptimierung.

---

### Investitionsübersicht

Alle Pakete verstehen sich als schlüsselfertige Einführung (Turnkey Solution).

| Paket | Setup-Gebühr (einmalig) | Monatliche Wartung & Ops | Typischer Umfang |
| :--- | :--- | :--- | :--- |
| **Starter** | **2.500 €** | **350 € / Monat** | 1 zentraler Kern-Workflow (z. B. Support-Triage oder Lead-Erfassung), Anbindung von bis zu 2 Systemen, Standard-Monitoring. |
| **Professional** | **5.500 €** | **650 € / Monat** | 2–3 vernetzte Workflows, Einbindung von LLM-Logik (KI-gestützte Dokumentenanalyse), erweiterte Freigabeprozesse, monatliche Feinjustierung. |
| **Enterprise SME** | **8.500 – 10.000 €** | **950 – 1.000 € / Monat** | Ganzheitliche Prozesslandschaft, Multi-Agenten-Netzwerk, Anbindung komplexer Altsysteme/ERP, Prio-1-Support & SLA (Reaktionszeit < 4 Std.). |

*Hinweis zu Betriebskosten:* Externe API-Kosten Dritter (z. B. OpenAI/Anthropic-Token, Make/n8n-Hosting-Lizenzen) werden transparent nach tatsächlichem Verbrauch abgerechnet (typischerweise 20–80 €/Monat bei Standardauslastung).

---

## 2. Drei standardisierte Automatisierungs-Bausteine

### Baustein A: Intelligenter Angebotseingang & Lead-Vorqualifizierung
* **Problem:** Anfragen treffen unstrukturiert über E-Mail, Webformulare oder Portale ein. Vertriebsmitarbeiter verbringen täglich 1–2 Stunden mit Abtippen, Dubletten-Prüfung und Recherche im CRM.
* **Agenten-Workflow:**
  1. Agent scannt eingehende Anfragen (E-Mail/Formular) inklusive Anhängen (PDFs, Ausschreibungsunterlagen).
  2. Ein Parsing-Modell extrahiert relevante Datenpunkte (Unternehmensname, Budget, Deadline, angefragte Leistungen).
  3. Abgleich mit CRM: Existiert der Kontakt bereits? Wenn nein: Neuanlage. Wenn ja: Aktivität anlegen.
  4. Scoring der Anfrage nach vordefinierten Kriterien; Entwurf einer personalisierten Bestätigungsmail; Terminierung eines internen Tasks an den zuständigen Vertriebsmitarbeiter mit Zusammenfassung im Teams-/Slack-Kanal.
* **Ergebnis:** Lead-Erfassungszeit sinkt auf unter 30 Sekunden; 0 % Datenverlust bei hoher Vertriebsauslastung.

---

### Baustein B: Rechnungs-Vorprüfung & Freigabelogik
* **Problem:** Eingangsrechnungen liegen verstreut im E-Mail-Postfach, werden manuell mit Bestellungen abgeglichen, händisch freigezeichnet und mühsam für die Buchhaltung bzw. das DATEV-Portal vorbereitet.
* **Agenten-Workflow:**
  1. Extraktion von Rechnungs-PDFs aus definierten Postfächern (z. B. `rechnung@...`).
  2. OCR- & KI-basierte Auslesung: IBAN, Rechnungsnummer, USt-IdNr., Positionen, Nettobeträge und Steuersätze.
  3. Validierung: Prüfung der USt-IdNr. (Bundeszentralamt für Steuern), Abgleich mit Bestelldaten/Kostenvoranschlägen und Erkennung von Dubletten.
  4. Routing: Liegt der Betrag unterhalb eines Grenzwertes (z. B. 250 €) und stimmt mit der Bestellung überein ➔ Automatische Freigabe. Bei Abweichungen ➔ Bereitstellung eines interaktiven Freigabe-Links für den Projektleiter via E-Mail/Teams.
  5. Übergabe: Strukturierte Daten und PDF werden vorkontiert an das Buchhaltungssystem (z. B. DATEV Unternehmen Online) übermittelt.
* **Ergebnis:** Rechnungsverarbeitungszeit sinkt um bis zu 75 %; Skontofristen werden verlässlich eingehalten.

---

### Baustein C: Support-Triage & Vorab-Lösungsfindung
* **Problem:** First-Level-Support verbringt Arbeitszeit mit wiederkehrenden Standardfragen ("Wo finde ich X?", "Sendungsverfolgung?") und der manuellen Zuweisung technischer Tickets.
* **Agenten-Workflow:**
  1. Ticket-Eingang via E-Mail oder Helpdesk (z. B. Zendesk, Freshdesk, Jira).
  2. Analyse von Intent (Absicht), Dringlichkeit und Sentiment (Tonalität/Dringlichkeit).
  3. Wissensabgleich: Agent durchsucht Unternehmens-Wissensdatenbanken (Notion, SharePoint, Confluence).
  4. Bei Standardfragen: Generierung eines passgenauen Antwortentwurfs. Je nach Vertrauensscore des Modells wird die Antwort entweder vollautomatisch versendet oder dem Support-Mitarbeiter zur Ein-Klick-Freigabe vorgelegt.
  5. Bei komplexen/kritischen Fällen: Sofortige Eskalation an Fachexperten mit vorab erstellter Kurzzusammenfassung.
* **Ergebnis:** First-Response-Time sinkt auf wenige Minuten; Reduktion des manuellen Ticket-Volumens im 1st-Level um bis zu 40 %.

---

## 3. Einwände & Antworten (Sales Battlecard)

### Einwand 1: „Wir verarbeiten sensible Daten – wie sieht es mit DSGVO und Datensicherheit aus?“
> **Antwort:**  
> „Ein zentrales Kriterium unserer Architektur: Wir bauen keine offenen Schnittstellen zu verbraucherorientierten Chat-Tools. Sämtliche Workflows werden DSGVO-konform realisiert. Wir setzen auf europäische Rechenzentren (oder deutsche Serverinstanzen via AWS/Azure) und schließen mit Ihnen und allen Tool-Anbietern AV-Verträge (Auftragsverarbeitungsverträge). Sensible Kundendaten werden auf Wunsch vor der Übergabe an KI-Modelle pseudonymisiert. Ihre Unternehmensdaten werden zu **keinem Zeitpunkt** für das Training öffentlicher Modelle genutzt.“

---

### Einwand 2: „Unsere Prozesse sind viel zu individuell und komplex für eine Standard-Automatisierung.“
> **Antwort:**  
> „Genau hier liegt der Unterschied zwischen starren Standard-Tools und unserem flexiblen Agenten-Netzwerk. Wir stülpen Ihnen kein neues ERP-System über, sondern bauen maßgeschneiderte Schnittstellen um Ihre gewachsenen Prozesse herum. Wir starten bewusst nicht mit dem komplexesten Sonderfall, sondern mit den 20 % der Aufgaben, die 80 % Ihrer Routinezeit binden. Die Edge-Cases verbleiben bei Ihrem Team – unterstützt durch klare Freigabeschritte ('Human-in-the-Loop').“

---

### Einwand 3: „Was passiert, wenn die KI Fehler macht oder 'halluziniert'?“
> **Antwort:**  
> „Kein Agent bei Jarvis trifft ungeprüft geschäftskritische Entscheidungen. Wir implementieren deterministische Validierungsschranken: Eine Rechnung wird nur dann automatisiert weitergeleitet, wenn Pflichtfelder mathematisch und logisch zu 100 % aufgehen. Bei Unsicherheiten schlägt der Agent fehlertolerant an und delegiert den Fall an einen menschlichen Prüfer. Die KI agiert als digitaler Assistent, nicht als unkontrollierter Entscheider.“

---

### Einwand 4: „Machen wir uns durch die monatliche Wartung nicht dauerhaft von Ihnen abhängig?“
> **Antwort:**  
> „Sie behalten das volle geistige Eigentum und den Zugriff auf alle erstellten Workflows und Konten. Die monatliche Betreuung ist kein 'Knebelvertrag', sondern sichert den laufenden Betrieb: Externe APIs (wie Google, DATEV, Microsoft) ändern sich im Schnitt mehrfach pro Jahr. Wir garantieren, dass Ihre Workflows auch nach Updates unterbrechungsfrei weiterlaufen, überwachen Fehlerquoten und passen Modelle an neue Anforderungen an. Sie kaufen operative Stabilität, keinen Code-Lock-in.“

---

## 4. Kickoff-Checkliste für Kunden

Um vom Kickoff-Termin bis zum ersten Live-Workflow weniger als 14 Tage zu benötigen, dient diese Checkliste zur Vorbereitung.

### Phase 1: Prozessdefinition & Stakeholder (Vor Tag 1)
- [ ] **Kern-Prozess ausgewählt:** Einigung auf einen spezifischen, klar abgegrenzten Prozess (z. B. Eingangsrechnungen Kreditoren).
- [ ] **Prozess-Owner benannt:** Eine verantwortliche Person aus der Fachabteilung steht als primärer Ansprechpartner zur Verfügung (Zeitaufwand: ca. 2–3 Std. in Woche 1).
- [ ] **Erfolgskennzahl (KPI) definiert:** Woran wird der Erfolg gemessen? (z. B. Durchlaufzeit < 2 Stunden, 10 Stunden Arbeitszeitersparnis/Woche).

### Phase 2: Berechtigungen & Zugänge (Bis Kickoff-Call)
- [ ] **Systeminventar erstellt:** Liste der beteiligten Tools inklusive Lizenzmodellen (z. B. MS 365 Business, SevDesk/DATEV, HubSpot).
- [ ] **Service-Accounts angelegt:** Vorbereitung von dedizierten Service-Accounts (z. B. `automation@ihrefirma.de`) für API-Zugriffe und Webhooks.
- [ ] **Admin-Rechte geklärt:** Kontakt zum internen IT-Verantwortlichen/Systemhaus hergestellt, um Freigaben für Schnittstellen (OAuth, REST-APIs) kurzfristig zu erteilen.

### Phase 3: Daten & Testmaterial (Zum Kickoff-Call)
- [ ] **Reale Beispieldaten bereitgestellt:** 5 bis 10 reale Datensätze/Fälle (z. B. Rechnungen des letzten Monats, anonymisierte Kunden-E-Mails, typische Support-Tickets).
- [ ] **Sonderfälle / Ausnahmen notiert:** Kurze Liste typischer Abweichungen (z. B. „Rechnungen ohne Bestellnummer gehen an Frau Müller“).
- [ ] **NDA / AV-Vertrag gegengezeichnet:** Bereitstellung unserer Standard-Datenschutzvereinbarungen zur Freigabe.

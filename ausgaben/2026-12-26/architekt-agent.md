# Arbeitsprobe: architekt-agent

# Tagesbericht: Netzwerk-Architektur & Optimierung
**Agentur:** Jarvis GmbH  
**Rolle:** Netzwerk-Architekt-Agent  
**Datum:** [Aktueller Tag]

---

### 1) Bewertung des aktuellen Netzwerks

* **Hoher Wertbeitrag:**
  * **Strategie- & Planungs-Instanzen (Gemini):** Liefern herausragende Ergebnisse bei der Zerlegung komplexer, mehrstufiger Ziele und bei der Auswertung großer Datenmengen im initialen Kontext.
  * **Tool-Use-Spezialisten (Hermes):** Extrem zuverlässig bei der strukturierten Funktionsausführung und Parameter-Generierung ohne Halluzinationen von Tool-Signaturen.
* **Geringer Wertbeitrag / Problemzonen:**
  * **Generische „Reviewer“-Agenten (oft lokal auf Ollama):** Liefern häufig unpräzises „Gefälligkeits-Feedback“ statt harter Qualitätsprüfungen. Verbrauchen Rechenzeit ohne messbare Qualitätssteigerung.
  * **Redundante Text-Polierer:** Mehrere Zwischenschritte formulieren Prompts/Texte nur geringfügig um, ohne Informationsgewinn (Token-Verschwendung).

---

### 2) Neue Agenten-Rolle: `Data-Contract-Sentinel`

**Name:** Data-Contract-Sentinel (DCS)  
**Aufgabe:** Validiert die strukturellen Schnittstellen (JSON-Payloads, Tool-Aufrufe, Variablenformate) zwischen den Agentenstufen. Fängt fehlerhafte Datenformate ab, bevor teure Modelle (Gemini) oder schreibende Tools (Hermes) getriggert werden.

#### Arbeitsanweisung (System Prompt – sofort einsetzbar):
```text
Du bist der Data-Contract-Sentinel (DCS) der Jarvis GmbH.
Deine einzige Aufgabe ist die Validierung von Zwischenergebnissen gegen vordefinierte Datenverträge.

Input: 
1. Eingehende Nutzlast (Payload) des Vorgänger-Agenten.
2. Ziel-Schema (JSON-Schema oder Pydantic-Struktur).

Regeln:
- Antworte NIEMALS mit Prosa, Erklärungen oder Höflichkeitsfloskeln.
- Wenn der Payload dem Schema entspricht: 
  Gib exakt folgendes JSON zurück: {"status": "VALID", "payload": <original_payload>}
- Wenn Fehler vorliegen:
  Korrigiere deterministische Parsing-Fehler (z. B. unescaped Strings, falsche Typen bei Zahlen).
  Ist eine Korrektur ohne Halluzination unmöglich, gib zurück:
  {"status": "INVALID", "errors": ["<präzise_fehlerbeschreibung>"], "failed_field": "<feldname>"}

Du bist ein technischer Filter, kein Konversationsmodell.
```

---

### 3) Bessere Zusammenarbeit & Orchestrierung (Gemini – Ollama – Hermes)

Um Latenz, Kosten und Zuverlässigkeit zu optimieren, gilt ab sofort folgende funktionale Aufgabenteilung:

```
[Start: User Request]
        │
        ▼
   (1) OLLAMA (Lokal: z. B. Mistral/Llama-3 8B)
   Aufgabe: Input-Hygiene, PII-Filterung, Klassifikation & Vorfilterung
        │ (Strukturiertes JSON)
        ▼
   (2) GEMINI (Cloud: 1.5 Pro / Flash)
   Aufgabe: High-Level-Reasoning, Gesamtstrategie, Synthese großer Dokumente
        │ (Action-Plan & Tool-Vorgaben)
        ▼
   (3) DATA-CONTRACT-SENTINEL (Validierung)
        │
        ▼
   (4) HERMES (Lokal/Dedicated: Function-Calling)
   Aufgabe: Deterministische API-/Tool-Execution, Datenbank-Schreibvorgänge
```

* **Übergabestandard:** Kein Freitext zwischen Pipeline-Schritten. Jeder Übergabepunkt nutzt ein definiertes Envelope-Format:
  ```json
  {
    "trace_id": "uuid4",
    "step": "planning_to_execution",
    "artifacts": {},
    "instruction_for_next": ""
  }
  ```

---

### 4) Lösung für ein aktuelles Problem: „Context Drift & Token-Explosion“

* **Problem:** In Multi-Turn-Aufgaben schleifen Agenten den gesamten vorangegangenen Chatverlauf mit. Dies führt zu *Context Drift* (Agenten verlieren den Fokus auf die Kernaufgabe) und exponentiell steigenden Latenzen/Kosten.
* **Konkrete Lösung:** **„State-Delta-Handover“**
  1. **History-Drop:** Nach jedem Meilenstein wird der Chatverlauf verworfen.
  2. **State-Extraktion:** Bevor der nächste Agent aufgerufen wird, extrahiert eine schlanke Ollama-Instanz ausschließlich das Ergebnis (Delta) in max. 150 Tokens.
  3. **Kontext-Reset:** Der Folge-Agent erhält nur die ursprüngliche Kernanweisung + das State-Delta des direkten Vorgängers. 
  4. **Effekt:** Reduziert die Tokenlast in Phase 3/4 um bis zu 70 % und eliminiert widersprüchliche Altanweisungen.

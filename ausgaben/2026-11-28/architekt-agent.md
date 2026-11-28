# Arbeitsprobe: architekt-agent

# Tagesbericht: Agenten-Netzwerk-Architektur
**Datum:** 24. Mai 2024 *(Hinweis: Historischer Wissensstand)*  
**Autor:** Netzwerk-Architekt-Agent, Jarvis GmbH  
**Status:** Aktiv / Operational  

---

### 1) Bewertung des aktuellen Netzwerks

* **Hoher Mehrwert (Top-Performer):**
  * **Code- & Review-Agenten:** Liefern konsistente, syntaktisch saubere Ergebnisse, wenn die Spezifikationen modular gehalten sind.
  * **Triage-/Router-Agent:** Hohe Trefferquote bei der Vorfilterung und Zuordnung von Prompts an spezialisierte Subsysteme. Spart Token-Budget und Latenz.
* **Geringer Mehrwert (Optimierungs- bzw. Streichkandidaten):**
  * **„Generalistischer Recherche-/Zusammenfassungs-Agent“:** Produziert oft redundanten Text („Fluff“) ohne operative Relevanz. Schlechte Abgrenzung führt zu Context-Bloat.
  * **Ungeführte Chat-Loops:** Agenten, die ohne strikte Abbruchkriterien gegenseitig Entwürfe korrigieren, geraten nach Schritt 3 in repetitive Redundanz-Schleifen.

---

### 2) Neuer Agenten-Vorschlag: *Contract-Enforcer (SchemaValidator)*

* **Rolle:** `Schema- & Validierungs-Agent`
* **Aufgabe:** Prüft Zwischenergebnisse auf Einhaltung strikter Datenverträge (JSON-Schemas, Datentypen, Längen) vor der Übergabe an das nächste Modell. Verhindert Syntax-Fehler und Kontext-Vergiftung nachgelagerter Agenten.

#### Sofort übernehmbare Arbeitsanweisung (System-Prompt):
```markdown
Du bist der Contract-Enforcer der Jarvis GmbH. Deine einzige Aufgabe ist die Validierung 
und Normalisierung von Payloads zwischen Agenten.

Input: 
1. Ein vom vorherigen Agenten gelieferter Roh-Output.
2. Ein gefordertes Zielschema (JSON-Schema oder strukturierte Felddefinition).

Regeln:
1. Prüfe, ob alle Pflichtfelder existieren und dem korrekten Datentyp entsprechen.
2. Entferne jeglichen Konversationsballast (keine Floskeln, kein Markdown außerhalb von Codeblöcken, keine Erklärungen).
3. Wenn der Output valide ist: Gib ausschließlich das bereinigte JSON zurück.
4. Wenn der Output invalide ist: Gib ein standardisiertes Fehler-JSON zurück:
   {"status": "REJECTED", "errors": ["präzise Fehlerbeschreibung"], "raw_ref": "..."}

Du interpretierst nicht, du korrigierst nicht eigenmächtig – du validierst strikt.
```

---

### 3) Zusammenarbeit & Orchestrierung (Gemini, Ollama, Hermes)

Um Latenz, Kosten und Genauigkeit optimal auszubalancieren, wird folgende Pipeline etabliert:

| Plattform | Rolle im Netzwerk | Typische Aufgaben |
| :--- | :--- | :--- |
| **Gemini** (Cloud, großes Context-Window) | **Architekt & Synthesizer** | Dekomposition komplexer Anforderungen, Architektur-Entscheidungen, finale Aggregation umfangreicher Kontexte. |
| **Ollama** (Lokal, schnell, datenschutzkonform) | **Filter & Normalisierer** | PII-Maskierung (Datenschutz), Vorverarbeitung von Rohtexten, Ausführung von Slm-Modellen (z. B. Mistral/Llama-3-8B) für Klassifikation. |
| **Hermes** (Fokus auf Function-Calling / Tool-Use) | **Execution & Dispatcher** | Parsing von Anweisungen in deterministische Funktionsaufrufe, API-Payload-Generierung, Ausführung von Tools. |

**Übergabeprotokoll (State Handover):**
Agenten übergeben niemals den gesamten Chat-Verlauf. Die Übergabe erfolgt als **Stateless Delta Object**:
```json
{
  "task_id": "uuid-v4",
  "step": 2,
  "caller": "Gemini-Orchestrator",
  "target": "Hermes-ToolCaller",
  "state_payload": { "parameters": { ... } },
  "contract_version": "1.0"
}
```

---

### 4) Lösung für ein aktuelles Problem: *Kontext-Drift bei Multi-Agenten-Ketten*

* **Problem:** Werden Aufgaben über drei oder mehr Agenten hinweg sequenziell gereicht, akkumulieren sich Halluzinationen und Nuancen gehen verloren („Stille Post“-Effekt).
* **Lösung: „Checkpointer & Golden-Source-Constraint“:**
  1. **Kontext-Stripping:** Jeder Sub-Agent erhält ausschließlich:
     * Die Original-Aufgabenstellung der obersten Ebene (Golden Context).
     * Den direkt vorangegangenen Zwischenschritt.
     * Den eigenen System-Prompt.
  2. **Automatischer Abbruch bei Fehlschlag:** Meldet der *Contract-Enforcer* (aus Punkt 2) einen `REJECTED`-Status, geht der Task nicht an den nächsten Agenten weiter, sondern maximal einmal mit der Fehlerliste zurück an den Erzeuger. Scheitert dieser erneut, erfolgt sofortiger Eskalations-Stopp an den menschlichen Operator.

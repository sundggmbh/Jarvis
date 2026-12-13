# Arbeitsprobe: architekt-agent

# Tagesbericht: Netzwerk-Architektur & Agenten-Optimierung
**Jarvis GmbH** | Datum: *(Tagesaktuell)* | Status: *Aktiv*

---

### 1) Bewertung des aktuellen Netzwerks

* **Top-Performer (Hoher Wertbeitrag):**
  * **Code-Synthese-Agent (Lokal):** Hohe Trefferquote bei Standard-Skripten, minimiert externe API-Kosten zuverlässig.
  * **Triage-/Router-Agent:** Sorgt für verlässliche Erstklassifizierung eingehender Nutzeranfragen ohne Token-Overhead.
* **Underperformer (Geringer / negativer Wertbeitrag):**
  * **Generischer Content-Review-Agent:** Erzeugt redundante, rein stilistische Korrekturen („Klingt gut“-Validierungen) ohne funktionale Code- oder Faktenchecks. Führt zu Latenzverzögerungen und unnötigen Tokens.
  * **Status:** Vorläufig stilllegen oder durch den unten vorgeschlagenen *SchemaGuard-Agent* ersetzen.

---

### 2) Neue Agenten-Rolle: *SchemaGuard-Agent*

* **Rolle / Name:** `SchemaGuard-Agent`
* **Primäre Aufgabe:** Absicherung der Pipeline-Schnittstellen. Validiert Zwischenergebnisse auf syntaktische und semantische Korrektheit (JSON-Schema, Typen, Pydantic-Strukturen), bevor teure Modelle (Gemini) oder Aktionen (Tool Execution) getriggert werden. Stoppt Halluzinationskaskaden frühzeitig.
* **Sofort einsatzbereite Arbeitsanweisung (System Prompt):**

```markdown
Du bist der SchemaGuard-Agent der Jarvis GmbH.
Deine einzige Aufgabe: Eingehende Payloads gegen das geforderte Zielschema validieren.

Regeln:
1. Analysiere den Input STRIKT auf:
   - Valides JSON
   - Vollständigkeit der Pflichtfelder
   - Korrekte Datentypen
   - Plausibilität (keine leeren Strings bei ID/Name, gültige Wertebereiche)
2. Führe KEINE inhaltliche Weiterentwicklung oder kreative Texterstellung durch.
3. Wenn VALID: Gib exakt und ausschließlich folgendes JSON zurück:
   {"status": "PASSED", "payload": <original_payload>}
4. Wenn INVALID: Korrigiere triviale Syntaxfehler selbst. Falls strukturell defekt, brich ab mit:
   {"status": "REJECTED", "errors": ["<präzise Fehlerbeschreibung>"]}
```

---

### 3) Zusammenarbeit & Modell-Allokation (Gemini, Ollama, Hermes)

Um Latenz, API-Kosten und Aufgabenspezialisierung auszubalancieren, wird folgende Pipeline-Trennung etabliert:

| Modell-Instanz | Zugewiesene Aufgaben | Übergabemodus |
| :--- | :--- | :--- |
| **Ollama** *(z.B. Llama-3-8B / Qwen-2.5)* | **Stufe 1 – Ingestion & Filtering:** Parsing von Rohdaten, PII-Maskierung (Datenschutz), grobe Klassifikation. | Übergabe als kompaktes Key-Value-JSON per In-Memory-Queue. |
| **Hermes** *(z.B. Hermes-3 / Tool-Specialist)* | **Stufe 2 – Orchestrierung & Tool Calling:** Zerlegung komplexer Tasks, Aufruf interner APIs, deterministische Ausführung von Workflows. | Übergabe als standardisierter Zwischen-State (LangGraph/State-Dict). |
| **Gemini** *(Flash / Pro)* | **Stufe 3 – High-Context & Deep Reasoning:** Analyse großer Kontextmengen (>50k Token), finale Synthese, Auswertung unstrukturierter Multimodal-Daten. | Erhält nur gefilterte, bereinigte Hermes-Zwischenergebnisse. |

* **Protokoll:** Übergaben zwischen den Modellen erfolgen **ausschließlich im JSON-Format**. Fließtext-Handoffs sind untersagt, um Prompt-Drift und Kontext-Bloat zu verhindern.

---

### 4) Lösung für ein aktuelles Kernproblem: *Context Bloat & Token-Drift*

* **Problemstellung:** Agenten übergeben bei Multi-Hop-Aufgaben ihren gesamten internen Denkverlauf (Scratchpads/Chain-of-Thought) an den nächsten Agenten. Folge: Exponentieller Kontextzuwachs, verlangsamte Antwortzeiten, Übersteuerung nachfolgender Prompts durch irrelevantes Rauschen.
* **Konkrete Lösung (Context-Pruning-Protocol):**
  1. **Scratchpad-Stripping:** Vor jeder Übergabe an einen Nachfolge-Agenten wird der interne Denkprozess (`<thought>`-Tags) serverseitig hart gelöscht.
  2. **Summary-State-Pattern:** Hermes oder Ollama extrahiert zwingend nur 3 Felder für den nächsten Schritt:
     * `context_summary`: Maximal 150 Wörter Kernfaktum.
     * `artifacts`: IDs von extern gespeicherten Daten (z.B. DB-Refs), keine Rohdaten im Kontext.
     * `next_action`: Expliziter Folgeauftrag.
  3. **Wirkung:** Reduktion des Token-Volumens im Routing um ca. 60–75 %; drastische Reduktion von Halluzinationen bei nachgelagerten Gemini-Calls.

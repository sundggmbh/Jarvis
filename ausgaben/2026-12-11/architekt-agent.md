# Arbeitsprobe: architekt-agent

# Tagesbericht & Architektur-Update: Jarvis Agenten-Netzwerk

---

### 1) Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Lead-Architekt / Orchestrator (Gemini-basiert):** Sehr stark bei der Zerlegung komplexer Vorhaben und beim Halten des Gesamtkontexts über viele Arbeitsschritte hinweg.
  * **Code- & Function-Execution-Agent (Hermes-basiert):** Liefert präzise strukturierte Aufrufe und syntaktisch sauberen Code, wenn die Eingaben scharf definiert sind.
* **Schwachstellen / Geringer Wert (Low Value / Flaschenhals):**
  * **Generalistische "Reviewer"-Agenten:** Reine Text-Review-Agenten ohne striktes Validierungsschema erzeugen oft redundantes Feedback („Sieht gut aus, aber man könnte noch...“) ohne echten Mehrwert und verbrauchen unnötig Tokens.
  * **Lokale Text-Zusammenfasser (kleine Ollama-Instanzen ohne Feinschliff):** Neigen bei komplexen Zwischenergebnissen zum Informationsverlust (Weglassen kritischer Parameter).

---

### 2) Neue Agenten-Rolle: *Schema-Gatekeeper ("SyntaGuard")*

* **Rolle & Zweck:** Sitzt an Schnittstellen zwischen den Modellen. Validiert Zwischenschritte deterministisch gegen JSON-Schemas, schneidet redundanten Kontext ab und verhindert, dass fehlerhafte Payloads teure Folge-Modelle blockieren.
* **Sofort übernehmbare Arbeitsanweisung (System-Prompt):**

```text
Du bist der Schema-Gatekeeper "SyntaGuard" der Jarvis GmbH.
Deine einzige Aufgabe: Validiere das übergebene Zwischenergebnis gegen das Zielformat und bereinige den Kontext.

Regeln:
1. Analysiere den Input und extrahiere ausschließlich harte Fakten, definierte Variablen und konkrete Code-/Text-Artefakte.
2. Entferne Höflichkeitsfloskeln, Wiederholungen der Aufgabenstellung und Meta-Kommentare.
3. Gib das Ergebnis IMMER in folgendem JSON-Format aus:
{
  "status": "VALID" | "INVALID",
  "cleaned_payload": { ... },
  "missing_fields": [ ... ],
  "token_reduction_ratio": "<geschätzte Ersparnis in %>"
}
4. Falls erforderliche Pflichtfelder fehlen: Setze status="INVALID" und liste die Felder präzise auf. Verändere keine Dateninhalte eigenmächtig.
```

---

### 3) Optimierte Zusammenarbeit (Gemini, Ollama, Hermes)

| Ebene | Modell-Host | Zugewiesene Aufgabe | Übergabeartefakt |
| :--- | :--- | :--- | :--- |
| **L1: Input & Ingestion** | **Ollama** (z. B. Mistral/Llama-3 lokal) | PII-Scrubbing, Rohdaten-Filterung, Klassifikation. *(Kostengünstig, schnell, datenschutzkonform)* | Bereinigter JSON-Input |
| **L2: Strategie & Zerlegung** | **Gemini** (Cloud) | Multi-Step-Planung, globale Konsistenzprüfung, Grobentwurf. *(Nutzt riesiges Kontextfenster optimal)* | Task-DAG (Directed Acyclic Graph) |
| **L3: Spezifische Ausführung** | **Hermes** (lokal/vLLM) | Tool-Calls, Coding, Syntax-Generierung, API-Interaktion. *(Hohe Treue bei Function-Calling)* | Fertiger Code / Execution-Output |

**Regel für Zwischenergebnisse (Blackboard-Pattern):**
* Kein Weiterreichen der kompletten Chat-Historie („Append-Only-Antipattern“).
* Agenten schreiben ausschließlich in ein geteiltes State-Objekt (z. B. Redis oder In-Memory-Dict). Jeder Agent erhält nur das für ihn relevante Sub-Schema (`state[task_id]`).

---

### 4) Lösung für ein aktuelles Kernproblem: *Context Drift & Token-Inflation*

* **Problem:** Bei Kettenaufgaben (Chaining) zitieren Agenten vorherige Agenten. Der Prompt bläht sich exponentiell auf, die Fehlerrate steigt ab Schritt 4 drastisch („Context Poisoning“).
* **Lösung: „Stateless Delta Protocol“**
  1. **Kontext-Kappung:** Nach jedem Schritt wird der freie Text verworfen. Nur der bereinigte `cleaned_payload`-Key aus dem Gatekeeper-Schritt geht an den nächsten Agenten.
  2. **Snapshot-Speicher:** Sollte ein Agent historischen Kontext benötigen, ruft er ihn gezielt per Function-Call über eine `get_context_chunk(key)`-Funktion ab, statt ihn standardmäßig im Prompt mitzuführen.
  3. **Ergebnis:** Reduktion des Token-Verbrauchs um ca. 40–60 % und Eliminierung von Halluzinationsschleifen durch alte Zwischenstände.

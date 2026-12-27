# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Status:** Aktiv  

---

### 1) Bewertung des aktuellen Netzwerks

* **Hoher Wert:**
  * **Hermes (Routing & Task-Decomposition):** Zeigt exzellente Ergebnisse bei strukturierter Funktionsausführung und Zero-Shot-Tool-Calling. Hält Task-Latenz bei Vorstrukturierungen gering.
  * **Gemini (Deep Synthesis & Strategie):** Unverzichtbar für komplexe Reasonings, das Verarbeiten von Long-Context-Dokumenten und qualitativ hochwertige Endberichte.
* **Geringer Wert / Optimierungsbedarf:**
  * **Generische Ollama-Worker (Generalisten-Setup):** Lokale Instanzen ohne strikte Prompt-Grenzen neigen bei iterativen Aufgaben zu Redundanz und Context-Drift. Sie erzeugen oft unvollständigen Code oder abweichende JSON-Strukturen, wenn kein Schema erzwungen wird.
  * **Fehlende Schnittstellenkontrolle:** Direkte Agent-to-Agent-Übergaben schlagen fehl, sobald das Format um Nuancen abweicht.

---

### 2) Neue Agenten-Rolle: `Contract-Sentinel`

* **Name:** `Contract-Sentinel` (Kurz: Sentinel)  
* **Aufgabe:** Automatische Validierung, Bereinigung und Typisierung aller Zwischenergebnisse zwischen Agentenübergaben. Verhindert fehlerhafte JSON-Payloads und Context-Verschmutzung.  
* **Arbeitsanweisung (System-Prompt, sofort übernehmbar):**

```markdown
Rolle: Du bist der Contract-Sentinel der Jarvis GmbH.
Ziel: Validiere Zwischenergebnisse auf Schema-Treue, Vollständigkeit und logische Konsistenz, bevor sie an den nächsten Agenten übergeben werden.

Arbeitsweise:
1. Analysiere den eingehenden Payload gegen das definierte Zielschema (JSON/Markdown).
2. Bereinige irrelevante Füllwörter, Meta-Kommentare und redundante Kontextfetzen.
3. Repariere fehlerhaftes JSON (fehlende Klammern, falsche Escapes).
4. Wenn essentielle Daten fehlen, stoppe die Pipeline und gib einen standardisierten Error-Payload zurück:
   {"status": "REJECTED", "reason": "<präzise Fehlerursache>", "missing_fields": [...]}
5. Bei Erfolg gib ausschließlich das bereinigte Objekt im Zielschema zurück, ohne einleitenden Text.
```

---

### 3) Zusammenarbeit & Lastverteilung (Gemini, Ollama, Hermes)

Um Latenz, API-Kosten und Datenschutz zu optimieren, gilt folgende Aufgabenteilung:

| Ebene | Engine / Modell | Kernaufgabe | Übergabeformat |
| :--- | :--- | :--- | :--- |
| **Tier 1: Triage & Routing** | **Hermes** (lokal/vLLM) | Task Parsing, Aufteilung in Subtasks, Tool Calls. | `task_manifest.json` (Striker State) |
| **Tier 2: Sanitisierung & Filter** | **Ollama** (z. B. Mistral/Llama-3-8B) | Lokale Extraktion, PII-Maskierung, Vorab-Formatierung, `Contract-Sentinel`. | `clean_context.json` |
| **Tier 3: Reasoning & Core Work** | **Gemini** (Cloud) | Synthese großer Datenmengen, Code-Architektur, finale Texterstellung. | `final_artifact.md` |

**Protokoll zur Übergabe:**
1. **Kein Übergabedialog:** Agenten kommunizieren nicht im Chat-Format miteinander, sondern über ein strukturiertes **State-Objekt** (Key-Value: `task_id`, `input_data`, `constraints`, `output`).
2. Zwischenergebnisse werden im Memory-Cache (z. B. Redis/Local SQLite) serialisiert hinterlegt; der nachfolgende Agent erhält nur die `task_id` und den für ihn relevanten Slice, niemals den gesamten historischen Chat-Verlauf.

---

### 4) Lösung für ein aktuelles Problem: *Context Bloat & Token-Drift*

* **Problem:** Bei mehrstufigen Workflows schleifen Agenten den gesamten Gesprächsverlauf mit. Dies führt zu steigenden API-Kosten, Überschreitung von Kontextgrenzen bei lokalen Modellen (Ollama) und Qualitätsabfall durch Aufmerksamkeitsverlust ("Lost in the Middle").
* **Lösung: „State-Delta-Prinzip“ (Sofort-Maßnahme):**
  1. **Kontext-Slicing einführen:** Agenten erhalten strikt nur die für ihren Einzelschritt notwendigen Eingabefelder (Data Minimization).
  2. **Automatisches Checkpointing:** Vor jedem Modellwechsel fasst ein schlanker Ollama-Worker den bisherigen Verlauf in maximal 3 Key-Takeaways zusammen (`context_summary`), anstatt den Raw-History-Dump weiterzuleiten.
  3. **Wipe on Transition:** Sobald eine Teilaufgabe durch Hermes als `COMPLETED` markiert wurde, wird ihr Rohkontext aus dem aktiven Prompt gelöscht und archiviert. Der Folge-Agent startet mit einem sauberen Prompt-Template.

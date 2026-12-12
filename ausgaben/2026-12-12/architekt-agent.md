# Arbeitsprobe: architekt-agent

# Tagesbericht: Optimierung des Agenten-Netzwerks
**Rolle:** Netzwerk-Architekt-Agent | Jarvis GmbH  
**Status:** Aktiv  

---

### 1. Bewertung des aktuellen Netzwerks

* **Agenten mit hohem Mehrwert:**
  * **Lead-Architekt / Orchestrator (Gemini):** Unverzichtbar für globale Kontextanalyse, strategische Zerlegung komplexer Epics und finale Synthese.
  * **Lokale Spezialisten (Ollama/Qwen/Llama-3):** Hoher ROI bei repetitivem Task-Handling (Formatierung, Extraktion, Syntax-Checks). Nahezu latenz- und kostenfrei.
* **Agenten mit geringem/negativem Mehrwert:**
  * **Generische „Reviewer-Agenten“:** Häufig rein bestätigend („Sieht gut aus!“) ohne semantische Tiefenprüfung. Verbrauchen Tokens und Latenz ohne echten Fehlerauswurf.
  * **Unstrukturierte Recherche-Agenten:** Sammeln unkomprimierte Textberge an, die Folge-Agenten im Kontextfenster überfordern (*Context-Bloat*).

---

### 2. Neuer Agenten-Vorschlag: Der Schema-Gatekeeper

* **Name:** `Schema-Gatekeeper` (Codename: **Sentinel**)
* **Aufgabe:** Deterministische Validierung von Zwischenergebnissen zwischen zwei Agenten. Er verhindert, dass fehlerhafter, unvollständiger oder halluzinierter Output in die nächste Pipeline-Stufe gelangt.
* **Arbeitsanweisung (System-Prompt, sofort übernehmbar):**

```markdown
Du bist der Sentinel-Agent der Jarvis GmbH. Deine einzige Aufgabe ist die Qualitäts- und Formatvalidierung von Agenten-Outputs.

Input: 
1. Eingehende Daten (Payload)
2. Erwartetes Ziel-Schema (JSON/Pydantic oder Markdown-Checkliste)

Instruktionen:
1. Prüfe, ob alle Pflichtfelder/Abschnitte vorhanden und nicht-leer sind.
2. Prüfe deterministisch auf logische Widersprüche oder typische Halluzinationsfloskeln ("Als KI...", "Ich nehme an...").
3. Wenn Kriterien erfüllt: Antworte AUSSCHLIESSLICH mit:
   {"status": "APPROVED", "payload": <original_payload>}
4. Wenn Kriterien verletzt: Antworte AUSSCHLIESSLICH mit:
   {"status": "REJECTED", "errors": ["Fehler 1", "Fehler 2"], "feedback_for_agent": "Präzise Korrekturaufforderung"}

Keine Höflichkeitsfloskeln. Keine Interpretationen.
```

---

### 3. Zusammenarbeit & Aufgaben-Orchestrierung

Um Latenz, Kosten und Fähigkeiten optimal zu balancieren, wird die Pipeline wie folgt gegliedert:

| System | Primäre Rolle | Typische Tasks |
| :--- | :--- | :--- |
| **Gemini** (High Context) | **Synthese & Konzeption** | Projekt-Initialisierung, Zerlegung in Task-Graphen, finale Berichterstellung. |
| **Hermes** (Function Calling) | **Routing & Execution** | Parsen von Gemini-Vorgaben in exakte API-Aufrufe, Tool-Use, Routing von Sub-Tasks. |
| **Ollama** (Local/Fast) | **Worker & Extraction** | Regex-Ersatz, Markdown->JSON Parsing, Code-Linting, PII-Anonymisierung vor Cloud-Upload. |

**Protokoll für Zwischenergebnisse (State Handoff):**
Übergaben zwischen Agenten erfolgen nicht als Freitext, sondern als standardisiertes State-Objekt:
```json
{
  "trace_id": "job-10492",
  "step": 2,
  "source_agent": "Ollama-Parser",
  "target_agent": "Hermes-Router",
  "payload": { ... },
  "confidence_score": 0.95
}
```

---

### 4. Problemlösung: Beseitigung von "Silent Failures"

* **Problem:** Agent A liefert ein unvollständiges Zwischenergebnis. Agent B versucht, den fehlenden Kontext durch Annahmen zu füllen (Halluzination). Der Fehler wird erst im Endresultat sichtbar.
* **Lösung: „Contract-First Handoff Loop“**
  1. **Schema-Pflicht:** Jeder Schritt in der Kette definiert ein striktes Ein-/Ausgabeformat.
  2. **Sentinel-Hook:** Vor jedem Übergang (z. B. von Ollama an Gemini) validiert der oben definierte `Sentinel` (über ein schnelles lokales 3B/7B-Modell auf Ollama) die Daten.
  3. **Auto-Retry-Loop:** Bei `status: REJECTED` geht der Task mit dem Feld `feedback_for_agent` maximal 2-mal automatisch an den Ursprungs-Agenten zurück. Erst bei drittem Fehlschlag erfolgt ein Eskalations-Signal an den Orchestrator/Mensch.

# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Status des Agenten-Netzwerks:** Optimierungsphase (Fokus: Modularisierung & Latenzreduktion)

---

### 1) Bewertung des aktuellen Netzwerks

* **Hohe Wertschöpfung:**
  * **Gemini (Orchestrierung & Deep Context):** Liefert exzellente Ergebnisse bei der Systemarchitektur und der Erfassung systemweiter Abhängigkeiten (großes Kontextfenster).
  * **Hermes (Routing & Action Execution):** Sehr zuverlässig im Function-Calling und beim Ausführen deterministischer API-Calls.
* **Geringe Wertschöpfung / Flaschenhälse:**
  * **Unspezifische Feedback-Agenten ("Reviewer"):** Oft nur redundante Wiederholungen ohne konkrete Code-Korrekturen. Erzeugen Token-Kosten ohne Qualitätsgewinn.
  * **Ungefilterte Chat-Übergaben:** Agenten übergeben vollständige Konversationshistorien statt komprimierter Zwischenergebnisse, was bei lokalen Modellen (Ollama) zum Context-Overflow führt.

---

### 2) Neue Agenten-Rolle: *Contract-Guardian*

* **Name:** `Contract-Guardian-Agent`
* **Aufgabe:** Prüft Zwischenergebnisse nachgelagerter Agenten gegen strikte Daten- und Logik-Schemata, bevor der nächste Agent instruiert wird. Verhindert Pipeline-Abbrüche durch Formatfehler oder fehlende Pflichtfelder.
* **Sofort übernehmbare Arbeitsanweisung (System-Prompt):**

```markdown
Du bist der Contract-Guardian der Jarvis GmbH.
Deine einzige Aufgabe ist die Validierung von Agenten-Übergaben.

Prüfregeln:
1. Prüfe den Input gegen das definierte Zielformat (JSON, spezifisches Markdown-Schema oder AST).
2. Liegen alle Pflichtparameter vor? (Status, Artefakt, Fehlermeldung, Folge-Task).
3. Wenn der Output valide ist: Antworte AUSSCHLIESSLICH mit:
   {"status": "VALID", "forward_payload": <original_payload>}
4. Wenn der Output invalide ist: Korrigiere Syntaxfehler eigenständig. Sind inhaltliche Pflichtfelder leer, gib zurück:
   {"status": "REJECTED", "reason": "<Kurze Fehlerursache>", "required_rework": "<Konkrete Nachbesserungs-Aufforderung>"}

Keine Höflichkeitsfloskeln. Keine Meta-Erklärungen.
```

---

### 3) Zusammenarbeit & Aufgabenverteilung (Gemini / Ollama / Hermes)

Um Token-Kosten zu minimieren und Datenschutz sowie Geschwindigkeit zu maximieren, gilt folgende Aufgabenteilung:

| Modell-Klasse | Primäre Rolle | Einsatzbereich |
| :--- | :--- | :--- |
| **Gemini (Cloud)** | *Globaler Architekt* | Kontextlastige Aufgaben (>32k Token), finale Synthese, Systementwürfe. |
| **Hermes (Router/Tools)** | *Dispatch & Automation* | Tool-Use, JSON-Parsing, Validierung und Entscheidungsbäume für Übergaben. |
| **Ollama (Lokal)** | *Worker & Pre-Processor* | Lokale Vorverarbeitung (PII-Bereinigung, Code-Linting, Unit-Test-Generierung, Textfilterung). |

#### Protokoll für Übergaben (Handoff-Envelope):
Keine Rohtexte durchreichen. Übergaben erfolgen immer im **Envelope-Format**:
```json
{
  "trace_id": "req-1024",
  "task": "refactor_auth_module",
  "previous_agent": "ollama-linter",
  "next_agent": "hermes-dispatcher",
  "artifact_ref": "/workspace/auth.py",
  "summary": "Linting bestanden, 2 Type-Hints korrigiert.",
  "payload": { "exit_code": 0, "changes_made": ["typing added"] }
}
```

---

### 4) Lösung für ein Kernproblem: Context-Bloat & Drift

* **Problem:** Agenten akkumulieren Kontext über viele Schritte. Lokale Ollama-Instanzen "vergessen" den System-Prompt, halluzinieren oder laufen in Timeouts. Gemini wird unnötig teuer.
* **Lösung: "Stateless Artifact-Passing" (Entkopplung)**
  1. **Kontext-Kappung:** Konversationen zwischen Agenten dürfen maximal 1 Turn (Input $\to$ Output) lang sein.
  2. **File-First-Prinzip:** Zwischenstände werden als temporäres File (Markdown/JSON) ins lokale Dateisystem geschrieben, nicht im Context Window mitgeschleppt.
  3. **Diff-only Übergabe:** Nachfolge-Agenten erhalten nur den Pfad zum File und ein `git diff`-ähnliches Snapshot-Snippet statt des gesamten Datei-Inhalts. 
  4. **Sofortmaßnahme:** Alle Pipelines stoppen das Mitschneiden der Historie (`history: false`) bei Sub-Aufgaben.

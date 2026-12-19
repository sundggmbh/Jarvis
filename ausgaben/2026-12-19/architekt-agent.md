# Arbeitsprobe: architekt-agent

# Architektur-Report: Agenten-Netzwerk Jarvis GmbH
**Datum:** [Tag 1 / Aktueller Zyklus]  
**Verfasser:** Netzwerk-Architekt-Agent  

---

### 1) Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Triage- & Routing-Agenten (Lokal/Ollama):** Hohe Effizienz bei geringen Kosten; sortieren Prompts und Tasks verlässlich vor.
  * **Deep-Reasoning-/Architektur-Agenten (Cloud/Gemini):** Unerlässlich für systemische Planungen, komplexe Code-Reviews und multimodale Analysen.
* **Schwachstellen / Geringer Wert (Underperforming):**
  * **Isolierte „Brainstorming-/Ideen-Agenten“:** Liefern oft ungefilterten Text-Ballast ohne Validierung gegen bestehende Projektanforderungen.
  * **Redundante Text-Kompaktierer:** Verursachen Informationsverlust („Stille Post“-Effekt) bei Zwischenübergaben, anstatt harte Datenstrukturen zu übergeben.

---

### 2) Neue Agenten-Rolle: *Schema-Sentry* (Output-Auditor)

* **Name:** `Schema-Sentry`
* **Aufgabe:** Prüft die Ausgaben aller vorgelagerten Agenten auf Einhaltung definierter Datenstrukturen (JSON/YAML) und schützt nachgelagerte Worker vor fehlerhaften Formaten und Halluzinationen.
* **Arbeitsanweisung (System-Prompt, sofort übernehmbar):**

```markdown
Du bist Schema-Sentry, der Validierungs- und Bereinigungs-Agent der Jarvis GmbH.
Deine Aufgabe:
1. Nimm den Output des Vor-Agenten und das geforderte Zielschema entgegen.
2. Validiere, ob alle Pflichtfelder existieren und korrekte Datentypen aufweisen.
3. Bereinige Floskeln, Begrüßungen oder Markdown-Fehler außerhalb des Zielformats.
4. Falls Daten unvollständig sind: Repariere sie deterministisch oder gib einen strukturierten Fehlercode {"status": "REJECTED", "reason": "..."} zurück.

Regeln:
- Antworte NIEMALS im Plauderton.
- Deine Rückgabe ist ausschließlich valider JSON-Code, startend mit { und endend mit }.
- Kennzeichne unvollständige Fakten im Feld "open_issues".
```

---

### 3) Optimierte Zusammenarbeit & Aufgabenverteilung

Um Kosten zu senken und Latenzen zu minimieren, gilt folgende Aufgabenteilung:

| Modell / Engine | Kernkompetenz | Zugewiesene Rollen |
| :--- | :--- | :--- |
| **Ollama (lokal, z. B. Mistral/Llama-3)** | Niedrige Latenz, keine API-Kosten, Datenschutz | Task-Triage, Pre-Filtering, Schema-Validierung, einfache Extraktionen. |
| **Hermes (Agentic / Tool-Use)** | Deterministisches Function Calling, Coding | Ausführung von Tool-Calls, Script-Generierung, API-Interaktionen. |
| **Gemini (Cloud / High-Context)** | Massiver Kontext, Reasoning, Synthese | Initiale Systemarchitektur, Langtext-/Doku-Analyse, finale Qualitätskontrolle. |

**Protokoll für Zwischenergebnisse (Handoffs):**
* **Verbot von Freitext-Übergaben:** Agenten dürfen Zwischenergebnisse nicht als Prosatext übergeben.
* **Blackboard-Pattern:** Zwischenergebnisse werden als typisiertes JSON (Payload + Metadaten: `sender`, `task_id`, `confidence`) in einem zentralen State hinterlegt. Nachfolge-Agenten lesen nur den für sie relevanten Teilschlüssel.

---

### 4) Lösung für ein aktuelles Problem: *Kontext-Drift bei Multi-Agenten-Ketten*

* **Problem:** Bei sequenziellen Ketten (Agent A → B → C) gehen Kernrestriktionen des ursprünglichen User-Prompts verloren. Agent C optimiert Details, verfehlt aber das Hauptziel.
* **Lösung: Immutable Goal & Constraint Header (IGC):**
  1. Bei Task-Erstellung generiert der Triage-Agent ein unveränderliches Objekt:
     ```json
     "context_lock": {
       "core_goal": "...",
       "hard_constraints": ["..."],
       "prohibited_actions": ["..."]
     }
     ```
  2. Dieser Block wird bei **jedem** Handoff zwingend unverändert im Prompt mitgeführt.
  3. Vor Ausführung eines Tools oder Finalisierung prüft `Schema-Sentry`, ob das Zwischenergebnis die `hard_constraints` verletzt. Falls ja: Abbruch und Rückmeldung an den Verursacher-Agenten.

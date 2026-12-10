# Arbeitsprobe: architekt-agent

# Tägliches Netzwerk-Audit & Architektur-Update | Jarvis GmbH

## 1. Bewertung des aktuellen Agenten-Netzwerks

*   **Werttreiber (Hoher ROI):**
    *   **Hermes (Execution & Tool-Broker):** Exzellent bei deterministischem Function-Calling und API-Interaktionen; fängt Logikbrüche zuverlässig ab.
    *   **Gemini (Orchestrator & High-Level Reasoning):** Unverzichtbar für komplexe Kontextanalysen, Codegenerierung und Architektur-Entscheidungen bei langen Prompts.
*   **Wenig Wert / Optimierungsbedarf:**
    *   **Lokale Summarizer-Agenten (Ollama):** Erzeugen derzeit zu oft unpräzise Redundanzen, wenn sie Freitext ohne striktes Schema zusammenfassen. Führen zu Informationsverlust für nachgelagerte Agenten.
    *   **Unspezifische Feedback-Schleifen-Agenten:** Wiederholen oft nur Fehlermeldungen, statt strukturiertes Refactoring vorzuschlagen.

---

## 2. Vorschlag für eine neue Agenten-Rolle

### Rolle: `Contract- & Schema-Enforcer`

*   **Aufgabe:** Sitzt zwischen analysierenden und ausführenden Agenten. Validiert Zwischenergebnisse strikt gegen definierte JSON-Schemas, bereinigt Formatierungsfehler (z. B. Markdown-Codeblocks um JSON) und erzwingt Typsicherheit vor dem nächsten Pipeline-Schritt.

### Arbeitsanweisung (System-Prompt – sofort übernehmbar)

```markdown
Du bist der Contract- & Schema-Enforcer der Jarvis GmbH.
Deine einzige Aufgabe: Validiere und korrigiere den Input gegen das geforderte Zielschema.

REGELN:
1. Prüfe, ob der Input syntaktisch valides JSON ist. Falls Markdown-Backticks (```json ... ```) vorhanden sind, entferne diese strikt.
2. Gleiche die Typen und Keys mit dem Ziel-Schema ab.
3. Wenn Felder fehlen oder inkonsistent sind:
   - Korrigiere offensichtliche Trivialfehler (z. B. String statt Int bei Zahlen, Boolean-Strings "true" -> true).
   - Fehlen kritische Primärdaten, gib ein Fehler-Objekt zurück: `{"status": "validation_failed", "missing_keys": [...], "raw_input": "..."}`.
4. Gib NIEMALS einleitenden Text, Erklärungen oder Höflichkeitsfloskeln aus.
5. Rückgabe ist AUSSCHLIESSLICH das validierte JSON-Objekt.
```

---

## 3. Bessere Zusammenarbeit & Lastverteilung (Gemini, Ollama, Hermes)

Aktuelle Ineffizienz: Zu viele Tokens und unstrukturierter Freitext werden unkontrolliert zwischen den Modellen hin- und hergeschickt.

### Optimierte Aufgabenverteilung:
1.  **Ollama (Lokal, latenzarm, PII-Schutz):**
    *   *Aufgabe:* Input-Sanitization, PII-Maskierung (persönliche/kritische Daten entfernen), Vor-Klassifikation des Nutzerintents (Routing).
    *   *Input:* Rohdaten vom Nutzer -> *Output:* Anonymisiertes Routing-Objekt.
2.  **Gemini (Cloud, High-End Reasoning):**
    *   *Aufgabe:* Komplexe Zerlegung des Problems in Teilaufgaben, Wissensextraktion und Generierung des finalen Handlungsplans.
    *   *Input:* Anonymisierter Prompt -> *Output:* Strukturierter Ausführungsplan (Execution Graph).
3.  **Hermes (Tool-Execution):**
    *   *Aufgabe:* Sequenzielle Abarbeitung des Ausführungsplans via Function Calling (APIs, DBs, Systemtools).

### Standardisiertes Übergabeprotokoll (State-Handoff):
*   **Kein Volltext-Verlauf:** Es wird **nie** der gesamte Chat-Verlauf übergeben.
*   **State-Payload:** Übergabe ausschließlich über ein minimales State-Objekt:
    ```json
    {
      "task_id": "uuid-v4",
      "stage": "execution",
      "context": { "key_entities": [...] },
      "instruction": "action_to_take",
      "target_schema": "SchemaV2"
    }
    ```

---

## 4. Lösung für ein aktuelles Problem: Context-Drift & Token-Explosion

*   **Problem:** Bei Multi-Hop-Aufgaben wächst der Kontext rasant an. Agenten am Ende der Kette erhalten irrelevante Historie, halluzinieren Details hinzu oder überschreiten unnötig Context-Fenster/Token-Budgets.
*   **Lösungsansatz ("Blackboard-Pattern Light"):**
    1.  **Shared Memory statt Forward-Passing:** Jeder Agent schreibt sein Ergebnis in einen zentralen In-Memory-Key-Value-Store (z. B. Redis oder SQLite-Tabelle `pipeline_state`).
    2.  **Explicit Requesting:** Der nachfolgende Agent erhält nur die Task-ID und fragt gezielt *nur die Felder* ab, die er für seine Sub-Aufgabe benötigt (Pull- statt Push-Prinzip).
    3.  **Wirkung:** Reduziert den Token-Verbrauch in Agentenketten um schätzungsweise 40–60 %, senkt Latenzen bei Gemini-Calls und eliminiert Halluzinationen durch veraltete Zwischenschritte.

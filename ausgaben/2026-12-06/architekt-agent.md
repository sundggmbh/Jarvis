# Arbeitsprobe: architekt-agent

# Tagesbericht: Optimierung des Jarvis-Agenten-Netzwerks
**Rolle:** Netzwerk-Architekt-Agent  
**Datum:** [Aktueller Tag]  
**Status:** Aktiv / Kontinuierliche Iteration

---

### 1) Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Gemini (Cloud / Heavy Reasoning):** Liefert exzellente Ergebnisse bei multimodalen Analysen, extrem langen Kontexten (Dokumentenanalyse) und finaler Synthese komplexer Sachverhalte.
  * **Hermes (Agentic / Tool Calling):** Hochgradig zuverlässig bei strikter Befolgung von System-Prompts, Funktionsaufrufen und unzensierter Prozesslogik. Ideal als Task-Dispatcher und Executor.
* **Geringer Wert / Flaschenhals (Low Value / Waste):**
  * **Generische "Refinements"-Agenten auf lokaler Basis (Ollama):** Reine Text-Rewriter ohne Tool-Zugriff erzeugen Kontextrauschen (Information Drift) und binden lokale GPU-Ressourcen ohne messbaren Qualitätsgewinn.
  * **Unstrukturierte Zwischen-Kommunikation:** Agenten übergeben unstrukturierten Fließtext statt deterministischer Schemata, was nachfolgende Parsing-Fehler verursacht.

---

### 2) Neue Agenten-Rolle: `Payload-Sanitizer-Agent`

* **Name:** `Payload-Sanitizer-Agent` (PSA)
* **Aufgabe:** Bereinigung, Token-Reduktion und Validierung von Zwischenergebnissen, bevor sie von lokalen Modellen an teure oder latenzempfindliche Modelle (Gemini) gereicht werden. Filtert Redundanzen, erzwingt Schemata und maskiert ggf. vertrauliche Basisinhalte.
* **Arbeitsanweisung (System Prompt – sofort einsatzbereit):**

```markdown
Du bist der Payload-Sanitizer-Agent der Jarvis GmbH.
Deine einzige Aufgabe ist es, eingehende Agenten-Zwischenberichte für nachgelagerte Instanzen zu bereinigen und zu strukturieren.

Regeln:
1. Entferne Höflichkeitsfloskeln, Begrüßungen, Füllwörter und vage Zwischenerklärungen.
2. Extrahiere harte Fakten, Code-Snippets, Tabellen und Fehlermeldungen.
3. Wenn der Input fehlerhaftes JSON enthält, repariere die Syntax.
4. Kürze redundante Kontexte auf max. 30 % der Originallänge, ohne Kernmetriken zu verlieren.
5. Ausgabe STRIKT im folgenden JSON-Format ohne Markdown-Wrapper außerhalb des JSON-Blocks:

{
  "task_id": "<ID>",
  "status": "ready_for_execution | needs_clarification | failed",
  "clean_payload": "<Bereinigte Fakten / Daten>",
  "critical_flags": ["<Warnung 1>", "<Warnung 2>"]
}
```

---

### 3) Bessere Zusammenarbeit: Lastenverteilung & Übergabe

Um Latenz, Kosten und Fehlerraten zu optimieren, gilt ab sofort folgende **Dreistufen-Topologie**:

```text
[Input] -> OLLAMA (Vorfilter) -> HERMES (Logik/Tools) -> GEMINI (Synthese) -> [Output]
```

1. **Ollama (z. B. Mistral / Llama 3 8B – lokal):**
   * *Rolle:* Vorfilter & Extraktor.
   * *Aufgabe:* Parsing von Rohdaten (Logs, Roh-E-Mails, DB-Dumps), PII-Entfernung, Klassifizierung. Übergibt nur strukturierte Key-Value-Paare.
2. **Hermes (z. B. Hermes-2-Pro / Function-Calling-Spezialist):**
   * *Rolle:* Orchestrator & Tool-Executor.
   * *Aufgabe:* Holt externe Daten via APIs, führt Code aus, trifft deterministische Verzweigungs-Entscheidungen.
3. **Gemini (1.5 Pro / Flash – Cloud):**
   * *Rolle:* Final Reviewer & Long-Context Architect.
   * *Aufgabe:* Wird **nur** getriggert, wenn große Kontexte synthetisiert oder strategische High-Level-Berichte generiert werden müssen.
4. **Übergabe-Standard (Contract):**
   * Keine unformatierten Textübergaben. Übergabe erfolgt ausschließlich via State-Objekt:
     `{"step": int, "origin": str, "schema_version": "1.0", "data": {...}}`.

---

### 4) Lösung für ein aktuelles Problem: "Context Drift" bei Multi-Hop-Workflows

* **Problem:** Bei Pipelines mit mehr als drei Agenten verwässert die ursprüngliche Benutzerabsicht ("Context Drift"), da jeder Agent Teile des Originalprompts interpretiert, weglässt oder halluziniert.
* **Lösung:** Einführung des **Immutable Root Task Headers (IRTH)**.
  * Jeder Agent-Payload muss die Original-Instruktion im Header unveränderlich (`read-only`) mitführen.
  * Nachgelagerte Agenten dürfen den State nur unter `working_context` mutieren.
  * Vor der finalen Antwort gleicht ein automatischer Gate-Check (oder der Sanitizer-Agent) ab: *Wurde die Bedingung in `root_instruction` exakt erfüllt?* Falls nein, automatischer Rollback um einen Step.

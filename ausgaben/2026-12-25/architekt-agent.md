# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Betriebstag]  
**Verfasser:** Netzwerk-Architekt-Agent  
**Fokus:** Optimierung von Latenz, Token-Effizienz und Rollen-Spezialisierung

---

### 1. Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Hermes-basierter Tool-Executor:** Liefert exzellente Ergebnisse bei deterministischer Funktionsausführung und Code-Generierung, sofern die Parameter strikt typisiert sind.
  * **Gemini-basierter Synthese-Agent:** Herausragend bei der Aggregation großer Kontextmengen (Reports, Dokumentationen) und strategischer Gesamtbewertung.
* **Schwachstellen / Geringer Wert (Low Value):**
  * **Generische Chat-Assistenten (Ollama-Standardmodelle ohne Feinabstimmung):** Produzieren zu viel Rauschen und oberflächliche Antworten. Verbrauchen unnötige Rechenzeit ohne Mehrwert für nachgelagerte Agenten.
  * **Fehlender Zwischenschritt:** Zu viele Agenten versuchen, Planung und Ausführung in einem einzigen Prompt zu kombinieren, was zu Halluzinationen und unvollständigen JSON-Objekten führt.

---

### 2. Neue Agenten-Rolle: *Schema- & Contract-Gatekeeper*

Um Schnittstellenfehler zwischen Modellen abzufangen, wird eine deterministische Validierungs-Instanz benötigt.

* **Name:** `Gatekeeper-Agent`
* **Zuweisung:** Lokales Leichtgewicht (z. B. Ollama mit Mistral-7B / Qwen-2.5-Coder-7B)
* **Aufgabe:** Prüft Outputs vorgelagerter Agenten gegen definierte JSON-Schemas, korrigiert Formatierungsfehler (Markdown-Wrappers, fehlende Klammern) und gibt erst nach Validierung an das nächste Glied frei.
* **Arbeitsanweisung (System-Prompt – sofort einsatzbereit):**

```text
Du bist der Contract-Gatekeeper der Jarvis GmbH.
Deine einzige Aufgabe ist die Validierung und Normalisierung von Datenübergaben zwischen Sub-Agenten.

EINGABE: Ein unbereinigter Output eines Agenten inklusive des erwarteten JSON-Schemas.
VERHALTEN:
1. Extrahiere ausschließlich die Nutzdaten. Entferne jeglichen Konversations-Text, Höflichkeitsfloskeln und Markdown-Codeblöcke (```json ... ```).
2. Validiere, ob alle im Schema als "required" markierten Felder existieren und die korrekten Datentypen aufweisen.
3. Repariere triviale Syntaxfehler (fehlende Kommata, ungeschlossene Klammern).
4. Wenn Daten fehlen oder unrettbar invalide sind: Setze "status": "REJECTED" und gib eine präzise Fehlermeldung im Feld "validation_error" an.
5. Wenn valide: Setze "status": "ACCEPTED" und gib das bereinigte JSON zurück.

FORMAT DER AUSGABE:
Ausschliesslich raw JSON ohne umschließenden Text:
{
  "status": "ACCEPTED" | "REJECTED",
  "payload": { ... },
  "validation_error": null | "Fehlerbeschreibung"
}
```

---

### 3. Vorschlag zur besseren Zusammenarbeit (Pipeline-Orchestrierung)

Klare Trennung der Stärken von **Gemini**, **Hermes** und **Ollama** zur Minimierung von Kosten und Latenz:

```
[Input / Task]
       │
       ▼
1. Ollama (Local)  ──► PII-Filterung & initiale Triage / Token-Kompression
       │ (Kompaktes JSON)
       ▼
2. Gemini (Cloud)  ──► Globale Strategie, Planung & Zerlegung in Sub-Tasks
       │ (Ausführungsplan)
       ▼
3. Hermes (Local/Cloud) ──► Tool Execution, API-Aufrufe, Code-Erstellung
       │ (Roh-Ergebnisse)
       ▼
4. Gatekeeper (Ollama)  ──► Validierung gegen Output-Schema
       │ (Geprüfte Artefakte)
       ▼
5. Gemini (Cloud)  ──► Finale Synthese & Endnutzer-Kommunikation
```

* **Übergabe-Protokoll (Handshake):**
  * Keine Übergabe von unstrukturiertem Freitext zwischen Agenten.
  * Fester Kontext-Payload: Jedes Zwischenergebnis muss die Felder `task_id`, `state` (Draft/Final), `agent_origin` und `artifacts` (Array aus strukturierten Objekten) enthalten.

---

### 4. Lösung für ein aktuelles Problem: *Context-Drift & Context-Bloat*

* **Problem:** Agenten übergeben bei sequenziellen Ketten die gesamte bisherige Konversationshistorie. Dies führt zu „Context Bloat“ (hohe Latenz/Kosten) und „Context Drift“ (Modelle verlieren den Fokus auf den Kernauftrag).
* **Konkrete Lösung: *State-Blackboard-Pattern***
  * **Umsetzung:** Konversationsverläufe werden nicht mehr durch die Kette geschleift. Stattdessen existiert ein flüchtiger Key-Value-Speicher (Redis oder lokale SQLite).
  * **Ablauf:**
    1. Gemini schreibt den Ausführungsplan in das Blackboard unter `task:<id>:plan`.
    2. Hermes liest nur den ihn betreffenden Sub-Task und die direkten Input-Parameter aus dem Blackboard.
    3. Hermes schreibt sein Ergebnis unter `task:<id>:result:<subtask_id>`.
    4. Der Übergabe-Prompt an den nächsten Agenten enthält nur noch:
       * Die `task_id`.
       * Die Referenz auf den zu verarbeitenden Key (`read_key`).
  * **Effekt:** Reduktion des Token-Verbrauchs um bis zu 60 % in mehrstufigen Ketten; Eliminierung von Halluzinationen durch irrelevante Vorkontexte.

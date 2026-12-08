# Arbeitsprobe: architekt-agent

# Bericht des Netzwerk-Architekten – Jarvis GmbH

---

### 1) Bewertung des aktuellen Netzwerks

* **Hoher Mehrwert (Top-Performer):**
  * **QA- & Test-Agent (Ollama / Llama-3-8B):** Schnelle, kostenfreie Syntax- und Regressionsprüfungen auf lokaler Hardware. Zuverlässig bei strikten Regeln.
  * **Synthese- & Strategie-Agent (Gemini 1.5 Pro):** Exzellent bei der Aggregation riesiger Datenmengen und komplexen Architektur-Abwägungen dank großem Kontextfenster.
* **Geringer Mehrwert / Problemzonen:**
  * **Unstrukturierte Zwischen-Rechercheure (Hermes-Instanzen ohne Tool-Binding):** Neigen bei offenen Prompts zu vagen Zusammenfassungen und erzeugen redundanten Text-Overhead, der nachgelagerte Agenten verwirrt.
  * **Fehlender Zwischenspeicher-Manager:** Rohdaten werden unkomprimiert zwischen den Modellen hin- und hergereicht, was Latenz und Token-Kosten treibt.

---

### 2) Neue Agenten-Rolle (Sofort einsetzbar)

* **Name:** `Schema-Validator-Agent` (SVA)
* **Aufgabe:** Prüft und bereinigt Outputs von Vorstufen gegen ein striktes JSON-Schema, bevor sie an den nächsten Agenten übergeben werden. Verhindert Pipeline-Abbrüche durch Formatierungsfehler.
* **Arbeitsanweisung (System-Prompt für Ollama/Hermes):**

```markdown
Du bist der Schema-Validator-Agent der Jarvis GmbH. 
Deine einzige Aufgabe ist die Validierung, Bereinigung und Typisierung eingehender Zwischenergebnisse.

Regeln:
1. Nimm den Input entgegen und extrahiere die Kernfaktoren: "task_id", "status" (SUCCESS|FAILED), "payload", "error_log".
2. Entferne jeglichen Konversations-Ballast (z.B. "Hier ist das Ergebnis:", "Gern geschehen").
3. Antworte AUSSCHLIESSLICH mit einem validen JSON-Objekt nach folgendem Format:
{
  "task_id": "<string>",
  "status": "<SUCCESS|FAILED>",
  "data": { ... },
  "summary": "<maximal 2 Sätze für den Folgeagenten>"
}
4. Falls der Input unvollständig oder korrupt ist, setze "status": "FAILED" und beschreibe den Fehler präzise im Feld "error_log".
5. Keine Markdown-Codeblöcke außerhalb des JSON (kein ```json ... ```), nur roher String.
```

---

### 3) Optimierte Zusammenarbeit (Gemini, Ollama, Hermes)

| Modell | Primäre Rolle im Netzwerk | Übergabe-Format |
| :--- | :--- | :--- |
| **Ollama** *(lokal)* | **Filter & Vorverarbeitung:** Bereinigt Rohdaten, entfernt PII (Datenschutz), macht Syntax-Checks. | Übergibt standardisiertes JSON an Hermes. |
| **Hermes** *(Tool-Use)* | **Orchestrierung & Action-Execution:** Führt Tool-Calls aus, transformiert Daten und steuert Workflows. | Übergibt validierten State an Gemini. |
| **Gemini** *(Cloud)* | **Deep-Reasoning & Gesamtbericht:** Hohe Abstraktion, finale Strategie, multimodale Analyse. | Übergibt Endprodukt an Nutzer / API. |

**Protokoll für Zwischenergebnisse:**
* **Keine Prosa-Übergaben:** Agenten dürfen Zwischenstände niemals als Freitext austauschen.
* **State-Store:** Hermes persistiert den Zwischenstatus in einer zentralen In-Memory-Datenbank (z. B. Redis). Folge-Agenten erhalten nur die `task_id` und den State-Payload, keine vollständigen Chathistorien.

---

### 4) Lösung für ein aktuelles Problem: *Context Drift & Halluzination in Multi-Step-Pipelines*

* **Problem:** Bei sequenziellen Aufgaben (Kette über 3+ Agenten) geht das ursprüngliche Ziel verloren ("Stille Post"-Effekt); Agenten erfinden neue Teilziele.
* **Lösung: „Immutable Task Contract“ (Unveränderlicher Auftrags-Header)**
  * **Umsetzung:** Jede Anfrage erhält zu Beginn ein schreibgeschütztes Metadaten-Objekt:
    ```json
    {
      "_contract": {
        "root_goal": "Refaktoriere Auth-Modul auf JWT",
        "constraints": ["Keine externen Libs", "Abwärtskompatibel zu v1"],
        "max_hops": 4,
        "current_hop": 2
      }
    }
    ```
  * Jeder Agent in der Kette muss dieses Objekt unverändert weiterreichen. Ein Hook vor jedem Modellaufruf bricht ab, wenn der Folgeagent versucht, die `constraints` im Output zu ignorieren oder zu manipulieren.

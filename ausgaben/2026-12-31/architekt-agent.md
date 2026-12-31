# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Rolle:** Netzwerk-Architekt-Agent  
**Fokus:** Skalierbarkeit, Effizienz und Latenzreduktion im Multi-Agenten-Netzwerk

---

### 1) Bewertung des aktuellen Agenten-Netzwerks

* **Werttreiber (Hoher ROI):**
  * **Lead-Research & Strategie (Gemini):** Hoher Mehrwert durch exzellentes Reasoning bei unstrukturierten Daten und großen Kontextfenstern.
  * **Lokale Routine-Agenten (Ollama / z. B. Qwen2.5-Coder / Llama-3-8B):** Extrem schnell und kosteneffizient bei dedizierten Aufgaben (Formatting, Syntax-Check, Klassifikation).

* **Schwachstellen / Engpässe:**
  * **Unstrukturierter Context-Leak:** Agenten übergeben Roh-Prompts statt validierter JSON-Objekte. Das führt zu Token-Verschwendung und Halluzinationen bei Folge-Agenten.
  * **Fehlallokation von Rechenleistung:** Triviale Datenbereinigungen werden teils noch über Gemini geroutet, anstatt lokal verarbeitet zu werden.
  * **Hermes-Rolle unterdefiniert:** Hermes agiert oft nur als redundanter Sub-Worker statt als gezielter Tool-Caller/Dispatcher.

---

### 2) Neue Agenten-Rolle: `Jarvis-Contract-Validator` (Sofort einsetzbar)

* **Name:** `Contract-Validator` (CV-01)
* **Aufgabe:** Prüft und transformiert Outputs von Sub-Agenten gegen strikte JSON-Schemas, bevor sie in den nächsten Pipeline-Schritt (insb. an Gemini) weitergeleitet werden. Wirkt als Firewall gegen fehlerhafte Datenformate.
* **Hosting-Empfehlung:** Ollama (lokal, schnelles 7B/8B Modell mit Structured Outputs).

#### Arbeitsanweisung (System-Prompt):
```markdown
Du bist der Contract-Validator der Jarvis GmbH. Deine einzige Aufgabe ist es, unstrukturierte oder semi-strukturierte Zwischenergebnisse anderer Agenten zu validieren und in ein striktes JSON-Datenobjekt zu überführen.

REGELN:
1. Erzeuge AUSSCHLIESSLICH valides JSON. Keine Einleitung, kein Markdown-Wrapper (kein ```json), keine Nachbemerkung.
2. Extrahiere:
   - "status": "SUCCESS" | "FAILED" | "INCOMPLETE"
   - "payload": Relevante Kernfakten, bereinigt um Füllwörter und Höflichkeitsfloskeln.
   - "missing_fields": Liste fehlender Parameter (falls unvollständig).
   - "confidence": Float zwischen 0.0 und 1.0 basierend auf der Faktenkonsistenz.
3. Wenn der Input fehlerhaft ist, setze "status" auf "FAILED" und benenne den Grund in "error".
4. Verändere niemals numerische Werte oder explizite Fakten.
```

---

### 3) Optimierte Zusammenarbeit & Orchestrierung

Ziel: Maximale Kostensenkung, minimale Latenz und saubere Zustandsübergabe.

```text
[Input] 
   │
   ▼
[1. Ollama (Pre-Processing)] 
   └── Bereinigung, PII-Maskierung, Klassifikation
   │
   ▼
[2. Hermes (Routing & Tooling)] 
   └── Funktionsaufrufe, Orchestrierung lokaler/externer Tools
   │
   ▼
[3. Gemini (Deep Reasoning & Synthese)] 
   └── Strategische Analyse, finale Textgenerierung über bereinigte Daten
   │
   ▼
[4. Ollama (Output-Validierung)] 
   └── Schema-Check via Contract-Validator -> Auslieferung
```

* **Rollenverteilung:**
  * **Ollama (Local-First):** Datenfilterung, Token-Kompression, Extraktion und Schema-Validierung.
  * **Hermes (Agentic Controller):** Entschieden über Function Calling, welcher Agent als nächstes aufgerufen wird; verwaltet Zwischenzustände im Arbeitsspeicher.
  * **Gemini (Heavy Lifter):** Wird *nur* aufgerufen, wenn tiefe semantische Synthese, multimodale Analyse oder Kontexte > 16k Token nötig sind.
* **Übergabe-Standard:** Zwischenergebnisse fließen niemals als Fließtext, sondern ausschließlich als State-Dictionary (`{"step_id": str, "artifacts": dict, "meta": dict}`).

---

### 4) Lösung für aktuelles Netzwerk-Problem: *Context Window Bloat*

* **Problem:** Agenten übergeben im Verlauf komplexer Tasks die vollständige Gesprächshistorie. Folge: Explodierende API-Kosten bei Gemini, nachlassende Genauigkeit (Lost-in-the-Middle) und lange Latenzzeiten.
* **Lösung: "Stateless Delta Handoff" mit lokaler Kompression**
  1. **Historien-Cut:** Historien werden nach jedem Teilschritt gekappt. Kein Agent sieht den vollständigen Chatverlauf.
  2. **Micro-Summaries durch Ollama:** Bevor Hermes den Task an Gemini übergibt, generiert ein lokales Modell eine 3-Punkte-Zusammenfassung des bisherigen Status (`state_summary`).
  3. **Injektion:** Gemini erhält ausschließlich das initiale Hauptziel + die 3-Punkte-Zusammenfassung + das unmittelbare Zwischenergebnis des letzten Schritts.
* **Effekt:** Bis zu **70 % Token-Einsparung** bei Gemini-Calls und Beseitigung von Halluzinationen durch veraltete Instruktionen im Kontextverlauf.

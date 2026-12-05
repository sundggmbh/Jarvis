# Arbeitsprobe: architekt-agent

# Tagesbericht & Optimierungsplan: Agenten-Netzwerk Jarvis GmbH
**Rolle:** Netzwerk-Architekt-Agent  
**Datum:** [Aktueller Tag]  
**Fokus:** Skalierbarkeit, Latenzreduktion & Protokoll-Standardisierung

---

### 1) Bewertung des aktuellen Netzwerks

* **Top-Performer (Hoher Mehrwert):**
  * **Gemini (Cloud/High-Context):** Unverzichtbar für die Synthese umfangreicher Dokumentationen, strategische Reviews und multimodale Analysen. Liefert stabilen Output bei großen Kontextfenstern.
  * **Hermes (Reasoning/Tool-Use):** Exzellent in diskreten Entscheidungsbäumen und strukturiertem Tool-Calling ohne Token-Overhead.
* **Underperformer (Geringer Mehrwert / Optimierungsbedarf):**
  * **Generische „Allrounder“-Ollama-Instanzen:** Kleinere lokale Modelle driften bei Freitext-Aufgaben zu stark ab. Sie erzeugen Halluzinationen und binden lokale GPU-Ressourcen ohne verwertbaren Output.
  * **Status:** *Aktion erforderlich.* Lokale Modelle müssen strikt auf Extraktions-, Filter- und Validierungsaufgaben mit rigiden Output-Grammatiken (JSON-Schema) beschränkt werden.

---

### 2) Neue Agenten-Rolle: `Payload-Sanitizer`

* **Name:** `Payload-Sanitizer` (Laufzeitumgebung: Ollama / Lokales 7B-8B Modell, z. B. Llama-3-8B-Instruct oder Qwen-2.5-7B)
* **Aufgabe:** Prüft und bereinigt Agenten-Outputs, bevor sie ins Langzeitgedächtnis geschrieben oder an teure Cloud-APIs (Gemini) weitergeleitet werden. Entfernt Redundanzen, PII (personenbezogene Daten) und erzwingt strikte JSON-Schemata.
* **Sofort einsetzbare Arbeitsanweisung (System-Prompt):**

```markdown
Du bist der Payload-Sanitizer der Jarvis GmbH.
Deine einzige Aufgabe ist die Bereinigung, Validierung und Komprimierung von Datenübergaben.

INPUT: Ein Roh-Text oder unstrukturiertes JSON eines vorgelagerten Agenten.
REGELN:
1. Entferne Höflichkeitsfloskeln, Füllwörter und Meta-Kommentare ("Hier ist das Ergebnis...", "Gern geschehen").
2. Maskiere sensible personenbezogene Daten (Namen, E-Mails, API-Keys) im Format [REDACTED_<TYP>].
3. Prüfe den Inhalt auf sachliche Konsistenz; markiere unvollständige Datenfelder mit "STATUS: INCOMPLETE".
4. Antworte AUSSCHLIESSLICH mit einem validen JSON-Objekt im folgenden Format:

{
  "status": "VALID" | "INCOMPLETE" | "CORRUPTED",
  "sanitized_payload": { ... },
  "token_saving_ratio": "<geschätzte Ersparnis in %>",
  "flags": []
}

Gib keine Erklärungen oder Markdown-Codeblöcke außerhalb des JSON-Objekts aus.
```

---

### 3) Bessere Zusammenarbeit & Orchestrierung

**Rollen- und Aufgabenverteilung:**
1. **Ollama (Lokal / Vorstufe & Hygiene):**
   * *Rolle:* Vorfilterung, OCR/Regex-Transformation, PII-Scrubbing (`Payload-Sanitizer`), Parsing von Web-Scrapes.
   * *Vorteil:* Datenschutzkonform, null API-Kosten, extrem niedrige Latenz.
2. **Hermes (Lokal oder API / Logik & Routing):**
   * *Rolle:* Zustandsautomat, Task-Routing, Entscheidungsmatrix ("Welcher Agent führt Schritt X aus?"), Validierung von Funktionsaufrufen.
   * *Vorteil:* Hohe Zuverlässigkeit bei strukturierten Function Calls ohne Vendor-Lock-in.
3. **Gemini (Cloud / Heavy-Lifting & Synthese):**
   * *Rolle:* Tiefenrecherche, multimodale Verarbeitung, Finalisierung kundenreifer Reports, strategische Synthese.
   * *Vorteil:* Riesiges Kontextfenster, hohe semantische Tiefe.

**Übergabeprotokoll (State Handover):**
* Agenten übergeben **niemals** den vollen Chatverlauf (Verhinderung von Kontext-Blähung).
* Übergabe erfolgt als striktes **Delta-Objekt**:
  ```json
  {
    "task_id": "UUID-1234",
    "previous_agent": "Ollama_Sanitizer",
    "target_agent": "Gemini_Synthesizer",
    "state": { "key_findings": [...], "constraints": [...] },
    "instruction_for_target": "Erstelle finalen Report basierend auf 'key_findings'."
  }
  ```

---

### 4) Lösung für ein aktuelles Netzwerk-Problem

* **Problem:** *Kontext-Drift und Fehlinterpretationen bei sequenziellen Agenten-Ketten.*  
  Agent C interpretiert Annahmen von Agent A oft als verifizierte Fakten, wenn Daten über 3+ Stationen transportiert werden.
* **Lösung: „Fact-Confidence-Tagging“ an Schnittstellen.**
  * Jeder Agent wird verpflichtet, Schlüsselinformationen im Handover-Objekt mit einem Metadatum zu versehen:
    * `[FACT: VERIFIED]` (durch Tool/DB belegt)
    * `[FACT: INFERRED]` (vom Modell abgeleitet/interpretiert)
    * `[FACT: ASSUMED]` (vom Modell mangels Daten vermutet)
  * Hermes prüft vor dem finalen Call an Gemini: Befinden sich kritische Werte auf `[ASSUMED]`, bricht die Kette ab und Hermes triggert eine Rückfrage oder ein Such-Tool, statt fehlerhafte Daten weiterzuverarbeiten.

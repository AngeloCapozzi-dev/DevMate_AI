<img width="719" height="286" alt="Screenshot 2026-12-27 133824" src="https://github.com/user-attachments/assets/28d5c3f4-15e1-42ee-b7a0-3e4f1f6510fd" />

# DevMate AI

Assistente AI da riga di comando per lo sviluppo software: conversa con l'utente, usa
degli strumenti (tool) per lavorare sul file system e sulla shell, e può generare al volo
piccoli progetti (siti web, script Python, cartelle).

> **Progetto sperimentale.** DevMate è nato come esperimento per studiare in pratica il
> *tool calling* dei modelli LLM e la costruzione di un piccolo framework agentico in
> Python. È un prototipo didattico, non un prodotto pronto per la produzione.

## Funzionalità

- **Tool calling reale**: il modello decide quando leggere file, cercare nel codice o eseguire comandi.
- **Multi-provider**: OpenAI, xAI Grok e OpenRouter (API compatibili OpenAI).
- **Modelli locali**: Ollama, LM Studio, llama.cpp, vLLM, LocalAI e in generale
  qualsiasi server con API compatibile OpenAI (nessuna chiave richiesta).
- **Tool integrati**: lettura/scrittura file, ricerca (ripgrep + fallback Python), comandi shell, eliminazione file.
- **Generazione progetti**: crea siti web (HTML/CSS/JS) o progetti Python completi di README e `requirements.txt`.
- **Gestione progetti**: ogni progetto generato viene salvato in `projects/` con timestamp.

## Come funziona (in breve)

```
AI_assistant.py      → entry point: banner, input loop, definizione dei tool (@function_tool)
system_prompt.txt    → istruzioni di sistema dell'agente
agents/
  agent.py           → classe Agent (nome, istruzioni, tool, cronologia)
  ai_service.py      → client OpenAI/xAI/OpenRouter + tool calling + web search
  runner.py          → esegue l'agente turno per turno
  function_tool.py   → decorator @function_tool
  project_manager.py → creazione e organizzazione dei progetti generati
  loading_indicator.py → indicatore di caricamento animato
projects/            → output: progetti generati (ignorata da git)
```

## Requisiti

- Python 3.8+
- Una chiave API di OpenAI, xAI Grok o OpenRouter, **oppure** un modello locale
  (es. Ollama) — opzionale: senza chiave né modello locale il programma parte ma non
  può generare risposte

## Installazione

```bash
git clone <url-del-tuo-repo>
cd Chat-bot_AI-master
pip install -r requirements.txt
```

## Configurazione della chiave API

Crea un file `.env` nella cartella del progetto:

```env
# OpenAI
OPENAI_API_KEY=sk-...

# xAI Grok
OPENAI_API_KEY=xai-...

# OpenRouter
OPENAI_API_KEY=sk-or-...
USE_OPENROUTER=true

# Modelli locali (Ollama e simili) - nessuna chiave richiesta
USE_LOCAL=true
LOCAL_BASE_URL=http://localhost:11434/v1
LOCAL_MODEL=llama3.2
```

In alternativa, se non è presente alcuna chiave, il programma la chiede all'avvio e la
usa per la sessione corrente.

### Modelli locali (Ollama & altri)

DevMate può usare qualsiasi server con API compatibile OpenAI. Esempio con Ollama:

```bash
ollama serve            # avvia il server su http://localhost:11434
ollama pull llama3.2    # scarica il modello
```

Poi nel `.env`:

```env
USE_LOCAL=true
LOCAL_BASE_URL=http://localhost:11434/v1
LOCAL_MODEL=llama3.2
```

Altri server compatibili (imposta `LOCAL_BASE_URL` di conseguenza e `LOCAL_MODEL` con il
nome del modello caricato):

| Server    | `LOCAL_BASE_URL`                        |
|-----------|-----------------------------------------|
| Ollama    | `http://localhost:11434/v1`             |
| LM Studio | `http://localhost:1234/v1`              |
| llama.cpp | `http://localhost:8080/v1`              |
| vLLM      | `http://localhost:8000/v1`              |
| LocalAI   | `http://localhost:8080/v1`              |

Se un server locale richiede comunque una chiave fittizia, imposta `LOCAL_API_KEY`.

## Utilizzo

```bash
python AI_assistant.py
```

Esempi di richieste:

```
creami un sito per la mia palestra chiamata Fit Express
leggi il file config.txt
cerca la funzione "main" nei file Python
esegui il comando dir
crea un progetto Python per gestire un inventario
mostra tutti i progetti creati
```

## Sicurezza — da leggere

DevMate può **eseguire comandi di shell arbitrari** (`run_terminal_cmd`) e **cancellare file**
(`delete_file`). Usalo solo su cartelle di cui hai il controllo e fai attenzione ai comandi
che genera il modello. Non eseguirlo con privilegi elevati e non lasciarlo girare senza
supervisione. Questa è una delle ragioni per cui va considerato un prototipo e non un
prodotto pronto.

## Limiti noti

- L'agente esegue **un solo tool per turno** e non entra in un loop di ragionamento multi-step.
- La qualità delle risposte dipende dal modello configurato.
- La web search si basa sul parsing di DuckDuckGo e può rompersi se cambia il markup.

## Licenza

Rilasciato sotto licenza MIT. Vedi il file [LICENSE](LICENSE).

Autore: **Angelo Capozzi**

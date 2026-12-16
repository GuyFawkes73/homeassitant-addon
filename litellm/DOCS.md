# LiteLLM Proxy Add-on per Home Assistant

## Descrizione
Questo add-on esegue **LiteLLM Proxy** all'interno del tuo ecosistema Home Assistant. LiteLLM funge da gateway unificato per centinaia di modelli LLM (OpenAI, Anthropic, Gemini, modelli locali via Ollama, ecc.), permettendo di gestire il routing, il bilanciamento del carico, il monitoraggio dei costi e la persistenza delle chiavi API in un'unica interfaccia.

Questa versione dell'add-on è progettata per operare con un **database PostgreSQL esterno**, garantendo la persistenza dei log, delle chiavi virtuali e dello stato del router (funzionalità stateful).

## Caratteristiche
- **Gateway Unificato**: Gestione centralizzata di molteplici provider LLM.
- **Persistenza Statefull**: Supporto per database PostgreSQL esterno per log e gestione quote.
- **Configurazione Flessibile**: Gestione completa via YAML direttamente dall'interfaccia di Home Assistant.
- **Sicurezza**: Gestione nativa delle API Key tramite variabili d'ambiente protette.
- **Admin UI**: Master Key dedicata per l'accesso protetto all'interfaccia di amministrazione.

## Installazione
1. Aggiungi il repository dell'add-on al tuo Home Assistant (Supervisor -> Store Add-on -> Menu -> Repositories).
2. Cerca e installa "LiteLLM Proxy".
3. Configura i parametri richiesti nella scheda "Configurazione" dell'add-on.

## Configurazione
I seguenti parametri sono configurabili dalla scheda dell'add-on:

*   **`database_url` (Obbligatorio)**: Stringa di connessione al tuo database PostgreSQL (es. `postgresql://user:pass@host:5432/litellm`).
*   **`port`**: Porta TCP su cui esporre l'API e la Web UI (default: 4000).
*   **`master_key`**: Chiave maestra per l'accesso Admin. Se lasciata vuota, viene generata automaticamente al primo avvio e salvata in `/data/.master_key`.
*   **`env_vars`**: Definisci qui le tue chiavi API (es. `OPENAI_API_KEY=sk-...`). Una chiave per riga.
*   **`litellm_config`**: Incolla qui il contenuto del tuo `config.yaml` (modelli, strategie di routing, fallback). Utilizza la sintassi `os.environ/NOME_VAR` per referenziare le chiavi definite in `env_vars`.

## Note di Utilizzo
- **Segreti**: Si consiglia vivamente di utilizzare il campo `env_vars` per le API Key piuttosto che inserirle direttamente nel file di configurazione YAML.
- **Database**: Assicurati che l'istanza PostgreSQL sia attiva e raggiungibile dall'indirizzo specificato prima di avviare l'add-on.
- **Aggiornamenti**: L'add-on include internamente le ottimizzazioni necessarie per garantire la compatibilità del sistema di logging e routing con le versioni più recenti di LiteLLM.

# LiteLLM Proxy Add-on for Home Assistant

Questo add-on esegue **LiteLLM** con un database **PostgreSQL esterno** per la persistenza di chiavi, limiti di budget, log e routing stateful (richiesto da upstream LiteLLM).

## Caratteristiche
- **Database Esterno**: Connessione tramite URL PostgreSQL (`database_url`) ad un database esterno (es. Home Assistant PostgreSQL add-on, Supabase, Neon o server remoto).
- **Secrets Management**: Le API Keys non vanno nel file YAML. Definiscile nella sezione `env_vars` della configurazione add-on.
- **Configurazione Flessibile**: Incolla la configurazione YAML complessa (model_list, router, fallback) direttamente nella UI.
- **Persistenza**: Config generata in `/data/litellm_config.yaml`.
- **Auto-generazione Master Key**: Master Key generata al primo avvio se ossa.

## Installazione
1. Aggiungi questa repository al tuo Home Assistant (Supervisor -> Add-on Store -> Menu a 3 punti -> Repositories).
2. Installa "LiteLLM Proxy".
3. Configura il parametro `database_url` (es. `postgresql://user:pass@host:5432/litellm`).

## Configurazione

### 1. Database URL (`database_url`)
Imposta l'URL di connessione al tuo database PostgreSQL (es. `postgresql://postgres:password@core-postgresql:5432/litellm`).

### 2. API Keys (`env_vars`)
Nella scheda configurazione, sotto `env_vars`, aggiungi le tue chiavi come mappa chiave/valore:
```yaml
env_vars:
  GEMINI_API_KEY: "AIzaSy..."
  GROQ_API_KEY: "gsk_..."
  OPENROUTER_API_KEY: "sk-or-v1-..."
```

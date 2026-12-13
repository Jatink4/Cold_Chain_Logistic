# Cold Chain Logistics FDE Assistant

A demo dispatch assistant for investigating cold-chain shipment anomalies. It combines fleet telemetry, live corridor weather, and company Standard Operating Procedures (SOPs) to give dispatchers a concise, structured response in a Streamlit chat interface.

## Problem

Cold-chain dispatch information is spread across legacy SQL tables, live weather services, and policy documents. A dispatcher may need to find a shipment, assess its temperature and route risk, check current conditions, and confirm the correct SOP response. Doing those checks separately takes time and can make it harder to apply the same process consistently.

## Solution

The assistant uses Gemini with a LangGraph tool-calling workflow. For a question, it can:

1. Read fleet telemetry through a SQL Server semantic view.
2. Fetch current weather and wind conditions for supplied coordinates from Open-Meteo.
3. Search indexed SOP content in Pinecone using Gemini embeddings.
4. Present an operational summary and action plan in the Streamlit interface.

The SQL agent login is intended to have read access to the curated fleet view, rather than the raw legacy table. The UI also includes an administrator-gated audit log view.

## Workflow and data flow

```mermaid
flowchart LR
    CSV[Sample fleet CSV] -->|ingest_legacy_data.py| RAW[(SQL Server raw table)]
    RAW -->|setup_security_and_view.sql| VIEW[(Read-only fleet view)]
    SOP[SOP documents in data/policy] -->|ingest_sop_pinecone.py| EMB[Gemini embeddings, 768 dimensions]
    EMB --> PC[(Pinecone index)]
    Q[Dispatcher question] --> UI[Streamlit UI]
    UI --> LG[LangGraph orchestrator with Gemini]
    LG --> SQL[Telemetry SQL tool]
    LG --> WX[Open-Meteo weather tool]
    LG --> SEARCH[Pinecone SOP search tool]
    SQL --> LG
    WX --> LG
    SEARCH --> LG
    LG --> UI
    UI --> AUDIT[(SQL audit log table)]
```

### Initial data setup

1. `scripts/ingest_legacy_data.py` loads `data/raw/dynamic_supply_chain_logistics_dataset.csv` into `master.dbo.TBL_SC_FLEET_HIST_RAW` in SQL Server.
2. `scripts/setup_security_and_view.sql` creates `FDE_VIEWS.VW_ACTIVE_FLEET`, maps legacy column names to readable names, and grants the agent access to the view.
3. Create the audit table as described below if you want audit logging and the Audit Logs page to work.
4. `scripts/ingest_sop_pinecone.py` reads supported files from `data/policy/`, chunks their text, creates Gemini embeddings, and upserts them to Pinecone.
5. `src/ui.py` receives questions and displays responses. The orchestrator is in `src/orchestrator.py`; its tools are in `src/agent_tools.py`.

The current SOP ingester creates a Pinecone index named `fde-sop-index-gemini` with 768 dimensions in AWS `us-east-1`. If an index with that name exists at a different dimension, the script deletes and recreates it; check the index before running ingestion if it contains data you need to keep.

## Technologies

| Area | Technology |
| --- | --- |
| User interface | Streamlit |
| Agent workflow | LangGraph and LangChain |
| Language model | Gemini API through `langchain-google-genai` |
| Document embeddings | Gemini `gemini-embedding-001`, 768 dimensions |
| Vector search | Pinecone Python SDK |
| Fleet database | Microsoft SQL Server 2022 |
| SQL access | SQLAlchemy, pyodbc, Microsoft ODBC Driver 18 |
| External weather | Open-Meteo API |
| Tabular data and ingestion | pandas, pypdf, LangChain text splitters |
| Python environment and dependencies | Python 3.15 and uv |

## Requirements

- Git
- Python 3.15 (the project pins this in `.python-version` and requires Python `>=3.15` in `pyproject.toml`)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Docker Desktop or another Docker host running SQL Server 2022
- Microsoft ODBC Driver 18 for SQL Server on the computer running Python ([official installer instructions](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server))
- A Gemini API key with quota for the configured model ([Google AI Studio](https://aistudio.google.com/))
- A Pinecone account and API key

The model call can fail even when the app starts if the Gemini project has no quota for the selected model. Check the account's model access, rate limits, and billing settings if Gemini returns a `429 RESOURCE_EXHAUSTED` error.

## Clone and install

```powershell
git clone https://github.com/Jatink4/Cold_Chain_Logistic.git
cd Cold_Chain_Logistic
uv python install 3.15
uv sync
```

`uv sync` creates or updates the project's `.venv` from `pyproject.toml` and `uv.lock`. On Windows, install the 64-bit Microsoft ODBC Driver 18 before connecting to SQL Server.

## Environment variables

Create a `.env` file in the repository root. Put real secrets only in this local file; do not commit it or paste its values into issue reports.

```dotenv
# Gemini: the application accepts GEMINI_API_KEY or GOOGLE_API_KEY.
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.1-pro-preview

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key

# Used by scripts/ingest_sop_pinecone.py. Keep this spelling and capitalization.
Embeddings_model=GEMINI

# SQL Server address
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433

# SQL administrator used for initial data loading and the Audit Logs page.
# These values must match the SQL Server login you set up.
SQL_ADMIN_USER=sa
SQL_ADMIN_PASSWORD=your_sql_admin_password

# Restricted account used by the agent and audit writer.
# SQL_AGENT_PASSWORD must match the password assigned to USR_FDE_RO
# when scripts/setup_security_and_view.sql is configured and run.
SQL_AGENT_USER=USR_FDE_RO
SQL_AGENT_PASSWORD=your_agent_login_password
```

The setup SQL script currently contains an example password in its `CREATE LOGIN` statement. Before running it, replace that example with a strong password of your choice and use the same value for `SQL_AGENT_PASSWORD` in `.env`. Do not reuse the example password.

## Run the project locally

### 1. Start SQL Server in Docker

In PowerShell, replace the sample password with a strong SQL Server password. Keep it consistent with `SQL_ADMIN_PASSWORD` in `.env`.

```powershell
docker run --name legacy-mssql `
  -e "ACCEPT_EULA=Y" `
  -e "MSSQL_SA_PASSWORD=Replace_With_A_Strong_Password_123!" `
  -p 1433:1433 `
  -v legacy_mssql_data:/var/opt/mssql `
  -d mcr.microsoft.com/mssql/server:2022-latest
```

Wait for SQL Server to finish starting before running the ingestion script. If the container already exists, start it with `docker start legacy-mssql` rather than creating it again.

### 2. Load the sample fleet data

From the repository root, run:

```powershell
uv run python scripts/ingest_legacy_data.py
```

This loads the CSV into `master.dbo.TBL_SC_FLEET_HIST_RAW`. It uses `SQL_ADMIN_USER` and `SQL_ADMIN_PASSWORD` from `.env`.

### 3. Create the curated view and restricted login

Connect to the SQL Server `master` database as an administrator in VS Code's Microsoft SQL Server extension or SQL Server Management Studio. Open `scripts/setup_security_and_view.sql`, replace the example login password as described above, then execute the script once.

The UI writes audit records to `FDE_VIEWS.AgentAuditLog`. Create this table and grant the agent login permission to insert into it:

```sql
CREATE TABLE FDE_VIEWS.AgentAuditLog (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Timestamp DATETIME DEFAULT GETDATE(),
    SessionID VARCHAR(50),
    NodeExecuted VARCHAR(50),
    ToolName VARCHAR(100),
    Content NVARCHAR(MAX)
);

GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```

### 4. Index the SOP documents

Add or confirm policy files in `data/policy/`, then run:

```powershell
uv run python scripts/ingest_sop_pinecone.py
```

The script supports Markdown, text, PDF, CSV, and Excel files. It creates or updates the Pinecone index and stores source-file metadata with each chunk.

### 5. Start the Streamlit app

```powershell
uv run streamlit run src/ui.py
```

Open the local URL printed by Streamlit. Use the Dispatch Console to ask a question about fleet telemetry, weather, or SOP rules. The Security & Audit Logs page checks the administrator credentials from `.env` before querying the audit table.

## Repository layout

```text
src/
  agent_tools.py                 SQL, weather, and Pinecone search tools
  orchestrator.py                Gemini and LangGraph workflow
  ui.py                           Streamlit dispatch and audit interface
  prompts/system_prompt.txt       Agent instructions and answer format
scripts/
  ingest_legacy_data.py           CSV-to-SQL Server ingestion
  ingest_sop_pinecone.py           SOP parsing, embedding, and Pinecone upsert
  setup_security_and_view.sql     Semantic view and restricted SQL login
data/
  raw/                            Sample fleet dataset
  policy/                         SOP documents for vector search
  cache/                          Local ingestion hash cache
requirements.txt                  Pinned Python dependencies
pyproject.toml                    Project metadata and dependency list
uv.lock                           Locked dependency resolution
```

## Optional deployment

The repository includes a manually triggered GitHub Actions workflow at `.github/workflows/deploy.yml`. It expects an AWS EC2 host configured with the GitHub environment secrets `EC2_HOST`, `EC2_USER`, and `EC2_SSH_KEY`. Review the workflow's server directory and service name against your own EC2 setup before using it.

## Security notes

- Keep `.env` and all API keys, database passwords, and SSH private keys out of Git.
- The sample SQL setup creates a restricted agent login and grants access to the curated view. Review the SQL and permissions before using real business data.
- The telemetry tool allows only queries that start with `SELECT`; use the restricted SQL login as an additional database permission boundary.
- Do not expose SQL Server port `1433` publicly. Limit database access to trusted hosts or a private network.
- Treat generated recommendations as decision support and verify critical shipment actions against the source telemetry and approved SOP.


## Acknowledgments

Thanks to **Krish Naik** and **Monal Sir** for their guidance and learning resources that helped inspire and support this project.
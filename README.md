# ReleveDeCompte.fr — MCP Server & Open Data (France)

Free, read-only **remote MCP server** (Streamable HTTP, no API key required) providing live, verified French personal finance data: regulated savings rates, bank fees, loans, life insurance (*assurance-vie*), PER, tax thresholds, upcoming fiscal rules, and calculators — sourced daily from official bank, insurer, and government pages by [ReleveDeCompte.fr](https://relevedecompte.fr/).

*Serveur MCP distant gratuit, sans clé ni inscription, donnant accès aux taux officiels, plafonds, repères fiscaux, évolutions à venir, comparatifs et calculettes de l’épargne et du crédit en France.*

---

## Quick Info

- **Remote MCP URL (Streamable HTTP):** `https://relevedecompte.fr/mcp`
- **Authentication:** None (public, read-only)
- **Official MCP Registry:** `fr.relevedecompte/comparatifs`
- **Glama Directory:** https://glama.ai/mcp/connectors/fr.relevedecompte/comparatifs
- **Site & Methodology:** https://relevedecompte.fr/notre-methode/
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (cite **ReleveDeCompte.fr**)

---

## Connect to the MCP Server

### Cursor / VS Code / Generic MCP Client

```json
{
  "mcpServers": {
    "releve-de-compte": {
      "url": "https://relevedecompte.fr/mcp"
    }
  }
}
```

### Claude (Connectors / Custom Remote MCP)

Add a custom remote MCP connector with the URL:

```text
https://relevedecompte.fr/mcp
```

### Quick Health Check (`curl`)

```bash
curl -X POST https://relevedecompte.fr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Available MCP Tools (10)

| Tool | Description |
| :--- | :--- |
| `lire_taux_et_plafonds` | Live regulated savings rates, ceilings, and French tax thresholds (*en vigueur*). |
| `lire_evolutions_a_venir` | Upcoming rate, ceiling, and fiscal rule changes (*voté*, *projet*, *estimé*). |
| `comparer_livrets_epargne` | Compare French savings accounts (*livrets*) for a given amount and duration (gross & net). |
| `comparer_credits` | Compare loan costs across monitored offers. |
| `comparer_assurances_pret` | Compare mortgage insurance (*assurance emprunteur*) offers. |
| `comparer_frais_assurance_vie` | Compare life insurance (*assurance-vie*) and PER fees. |
| `comparer_cartes_bancaires` | Compare bank card and current account fees. |
| `lire_comparatif` | Read a dated, objective ranking from ReleveDeCompte.fr. |
| `simuler_calculette` | Run a financial calculator simulation and return a pre-filled calculator URL. |
| `suivre_releve_de_compte` | Links to follow ranking changes (newsletter, Google News). |

---

## Open Data, REST API & Spreadsheets

All reference values are also published as open data (rebuilt automatically whenever an official source page changes):

- **Reference Page (HTML):** https://relevedecompte.fr/taux-et-plafonds/
- **Consolidated JSON:** https://relevedecompte.fr/taux-et-plafonds.json
- **CSV Exports:**
  - Official values: https://relevedecompte.fr/taux-et-plafonds-valeurs.csv
  - Rankings: https://relevedecompte.fr/taux-et-plafonds-classements.csv
  - Upcoming rules: https://relevedecompte.fr/taux-et-plafonds-a-venir.csv
- **data.gouv.fr:** https://www.data.gouv.fr/datasets/taux-plafonds-et-reperes-fiscaux-de-lepargne-et-du-credit-en-france
- **Hugging Face:** https://huggingface.co/datasets/ReleveDeCompte/taux-et-plafonds
- **REST API (OpenAPI):** https://relevedecompte.fr/wp-json/rdc/v1/openapi.json
- **`llms.txt`:** https://relevedecompte.fr/llms.txt

### Use Directly in Google Sheets

Ready-to-use, zero-script **French Savings Dashboard** (auto-updated live rates, ceilings, 2026 tax rules, upcoming 2027 changes & charts):

- **Make your own private copy:** https://docs.google.com/spreadsheets/d/1oyu15D_XTZ07DBlQecE5qAHWx6yupd9aqPr42AhQpeg/copy
- **Read-only preview:** https://docs.google.com/spreadsheets/d/1oyu15D_XTZ07DBlQecE5qAHWx6yupd9aqPr42AhQpeg/edit?usp=sharing

*(After making a copy, click **Allow access / Autoriser l’accès** once on the yellow banner so `IMPORTDATA` loads the live CSV feeds.)*

Or pull the official values directly into any spreadsheet:

```excel
=IMPORTDATA("https://relevedecompte.fr/taux-et-plafonds-valeurs.csv")
```

---

## Attribution & Disclaimer

- Every figure includes its official source page and last verification date.
- Rankings are strictly rule-based and independent of any commercial compensation.
- Informational data only — not personalized financial or tax advice.
- Reuse permitted under **CC BY 4.0** with attribution to **ReleveDeCompte.fr** (https://relevedecompte.fr/taux-et-plafonds/).

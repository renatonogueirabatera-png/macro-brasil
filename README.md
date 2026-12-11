# MacroBrasil

Painel de macroeconomia do Brasil estático (`index.html`), sem dependências externas no frontend nem no coletor Python.

## Fontes de dados

- **Banco Central do Brasil (SGS)**: IPCA, IPCA-15, IGP-M, Meta de inflação, Selic, CDI, Dólar PTAX, Euro PTAX, Vendas no varejo, PIB mensal, IBC-Br, Dívida líquida / PIB e Resultado primário 12m / PIB (ao vivo no navegador, com fallback para `data/macro.js`). Na seção **Explore e compare séries**, Selic e CDI utilizam as séries diárias oficiais (`SGS 11` e `SGS 12`) para exibir rendimento acumulado em base 100.
- **Boletim Focus (BCB / Olinda)**: medianas anuais para IPCA, Selic, PIB Total e Câmbio (ao vivo em consulta única, com fallback para snapshot).
- **Curva de juros DI1 futuro (B3)**: vértices futuros ao vivo via endpoint público da B3 com cálculo de dias úteis ANBIMA, taxa a termo composta (base 252 DU) e variação frente ao ajuste anterior, com fallback para snapshot.
- **Calendário econômico (Brasil e EUA)**: eventos dos próximos 7 dias em horário de Brasília coletados por `scripts/collect.py` (TradingView, com fallback na API de calendário do IBGE).

## Como usar localmente

- **Direto no navegador**: abra `index.html` (o snapshot `data/macro.js` é carregado inclusive via `file://`).
- **Com servidor HTTP local**:
  ```bash
  python -m http.server 8765
  ```
  Depois acesse `http://localhost:8765/`.

## Atualização dos snapshots (`data/`)

- **Manual** (Python 3.10+, apenas biblioteca padrão):
  ```bash
  python scripts/collect.py
  ```
  O script atualiza `data/macro.json` e `data/macro.js` somente quando há alteração efetiva nos dados, preservando a seção anterior em caso de falha temporária em alguma fonte.
- **Automática**: o workflow `.github/workflows/collect.yml` executa a coleta de hora em hora (e sob demanda via `workflow_dispatch`) e faz commit em `data/` apenas quando houver mudanças.

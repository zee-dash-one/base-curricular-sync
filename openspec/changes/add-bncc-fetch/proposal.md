# Change: Buscar dados oficiais da BNCC (fetch)

## Why
O pipeline precisa de uma primeira etapa confiável que baixe os documentos oficiais do MEC e os guarde exatamente como vieram, para que as etapas seguintes (clean, validate, diff, upsert) possam rodar de forma repetível.

## What Changes
- Novo script Python `fetch` que roda no servidor do usuário
- Baixa as fontes oficiais listadas em `sources.toml`
- Grava os arquivos brutos em `data/raw/<AAAA-MM-DD>/` (staging em arquivos, não em SQLite)
- Gera `manifest.json` com URL, data/hora, tamanho, SHA-256 e status HTTP de cada fonte
- Não altera nem interpreta o conteúdo baixado

## Decisão de design: staging em arquivos
Arquivos brutos + manifesto, em vez de SQLite temporário:
- o dado bruto fica imutável e auditável (o PDF original é a prova)
- o SHA-256 permite saber se a fonte mudou sem reprocessar
- as etapas seguintes podem ser reexecutadas sem baixar de novo
- o SQLite fica só como destino final (upsert), sem misturar rascunho e dado limpo

## Impact
- Novas capacidades: `fetch`
- Código afetado: `src/fetch.py`, `sources.toml`, `data/raw/` (no .gitignore)

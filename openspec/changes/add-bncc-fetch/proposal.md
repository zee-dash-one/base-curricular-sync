# Change: Buscar dados oficiais da BNCC (fetch)

## Why
O pipeline precisa de uma primeira etapa confiável que baixe os documentos oficiais do MEC e os guarde exatamente como vieram, para que as etapas seguintes (clean, validate, diff, upsert) possam rodar de forma repetível.

## What Changes
- Novo script Python `fetch` que roda no servidor do usuário
- Baixa as fontes oficiais listadas em `sources.toml`
- Grava os arquivos brutos em `data/raw/<AAAA-MM-DD>/` (staging em arquivos, não em SQLite)
- Mantém um `state.json` só com a **última versão boa** de cada fonte e a sua origem (PDF oficial ou repositório, versão, data, hash)
- Erros não são registrados; só um contador `falhas_consecutivas` por fonte
- Não altera nem interpreta o conteúdo baixado

## Decisões de design
**Staging em arquivos, não em SQLite.** O dado bruto fica imutável e auditável, o SHA-256 mostra se a fonte mudou, as etapas seguintes rodam sem baixar de novo, e o SQLite fica só como destino final.

**Rastro mínimo.** O que importa é saber qual versão deu certo por último e de onde veio. Logs de erro não ajudam nessa decisão, então só se guarda o contador de falhas.

**Testes primeiro.** Os testes vermelhos (caminhos de erro) e verdes (caminhos de sucesso) estão definidos em `tests.md` antes do código; o azul é a refatoração final.

## Impact
- Novas capacidades: `fetch`
- Código afetado: `src/fetch.py`, `sources.toml`, `data/raw/` e `state.json` (no .gitignore)

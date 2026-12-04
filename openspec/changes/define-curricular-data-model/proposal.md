# Change: Definir o modelo curricular comum e a consolidação de fontes

## Why
Fontes diferentes podem descrever os mesmos itens curriculares, com formatos, cobertura e datas diferentes. Antes de implementar, precisamos definir identidade, normalização, proveniência, validação e regras para consolidar sem perder os originais.

## What Changes
- Definir um esquema comum e versionado; preservar originais e afirmações individuais de cada fonte.
- Identificar itens por currículo, jurisdição, edição, etapa e código, evitando fusões apenas por código.
- Comparar afirmações e criar visão canônica derivada, rastreável e reproduzível.
- Aplicar prioridade contextual por autoridade, escopo e vigência; datas de download ou alteração, isoladamente, não decidem precedência.
- Registrar conflitos e encaminhar casos ambíguos à revisão humana.
- Especificar responsabilidades para LLMs e cenários de teste antes da implementação.

## Non-goals
Não implementar fetch, parser ou SQLite neste change. A ordem concreta de fontes será definida por currículo e escopo após verificar as fontes oficiais; não substituir uma fonte normativa por um derivado sem decisão explícita.

## Impact
Nova capacidade curricular; integração futura com fetch, normalização, validação, comparação e SQLite. Ver `design.md`, `tasks.md`, `tests.md` e `specs/curriculum-data-model/spec.md`.

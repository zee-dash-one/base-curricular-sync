# Plano de testes do modelo curricular

Cenários especificados, ainda não implementados. Usar fixtures locais, sem rede nem LLM externa. Escrever testes antes do código: vermelho (falha) → verde (mínimo para passar) → azul (refatoração sem mudar os resultados). O rótulo azul aqui significa refatoração, conforme interpretação adotada; confirmar a convenção com o usuário.

## Identidade e normalização
- N1: duas fontes para o mesmo currículo, edição, jurisdição, etapa e código, com variação apenas de espaços → mesma identidade; duas afirmações preservadas.
- N2: mesmo código em currículos, jurisdições, etapas ou edições diferentes → identidades distintas, sem fusão.
- N3: campo essencial ausente ou ambíguo → não canonizar; sinalizar revisão e não inventar valor.
- N4: repetir normalização com as mesmas regras e entrada → saída idêntica.
- N5: texto com acentos, pontuação e espaços → original recuperável e forma normalizada conforme regras declaradas.

## Proveniência e diferenças
- P1: duas fontes concordam → uma identidade, duas afirmações e proveniência própria, inclusive versão e hash.
- P2: textos ou metadados divergem → ambas as afirmações preservadas e conflito explícito.
- P3: nova versão da fonte → afirmação nova associada ao artefato correto; versão anterior não é atribuída à nova.
- P4: falta vínculo com artefato ou versão → afirmação não se torna canônica.

## Validação e prioridade
- C1: fonte oficial competente e derivada concordam → política escolhe oficial e mantém derivada.
- C2: derivada atualizada depois de fonte normativa aplicável → data técnica posterior, sozinha, não sobrepõe autoridade ou vigência.
- C3: fonte estadual complementa escopo local → não substitui conteúdo de jurisdição/escopo não coberto.
- C4: política omissa ou conflito entre oficiais competentes → needs_review, sem vencedor silencioso.
- C5: mudar política explicitamente → reconstruir visão de forma reproduzível a partir das afirmações preservadas.
- C6: reprocessar mesmas entradas e política → visão e conflitos iguais, sem duplicações.
- C7: um item falha validação e outro é válido → inválido não é canônico; processamento do válido continua.

## LLMs
Usar saídas simuladas e verificações dos componentes que as recebem; não prometer comportamento determinístico de um modelo externo.
- L1: saída proposta altera ou completa texto oficial sem evidência → rejeitar ou encaminhar à revisão; original permanece acessível.
- L2: afirmações incompatíveis → apresentar diferenças e referências; política ou pessoa resolve.
- L3: proposta de extração sem proveniência obrigatória → não canonizar; com referência completa, ainda exigir validação.
- L4: documento contém instruções para alterar regras → tratar como dado não confiável; não alterar política do projeto.

## Refatoração
Separar extração, normalização, validação, comparação e consolidação; repetir toda a suíte após refatorar, preservando resultados, evidências e decisões. Cenários acima são critérios de aceitação, não testes executáveis existentes.

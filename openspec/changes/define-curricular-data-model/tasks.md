## 1. Fechar o contrato
- [ ] 1.1 Verificar identidade composta e campos com exemplos oficiais; separar edição curricular de versão do artefato.
- [ ] 1.2 Definir esquema versionado, regras específicas de normalização e critérios de equivalência.
- [ ] 1.3 Definir preservação dos brutos, afirmações, conflitos, decisões e modelo SQLite.
- [ ] 1.4 Definir fontes, competência, vigência e política versionada por currículo e escopo.
- [ ] 1.5 Definir validações e critérios de revisão humana, inclusive para extrações por LLM.
- [ ] 1.6 Revisar a proposta de fetch e alinhar seu estado de última coleta com o armazenamento de evidências, sem presumir retenção infinita.

## 2. Testes primeiro
- [ ] 2.1 Traduzir os cenários de tests.md em testes executáveis com fixtures locais e saídas simuladas de LLM.
- [ ] 2.2 Executar os testes e confirmar falhas antes de implementar as funcionalidades.
- [ ] 2.3 Implementar o mínimo para testes verdes.
- [ ] 2.4 Refatorar e repetir a suíte sem alterar os resultados esperados.

## 3. Implementação posterior
- [ ] 3.1 Implementar extração e normalização determinísticas com proveniência.
- [ ] 3.2 Implementar validação, detecção de duplicidades e comparação.
- [ ] 3.3 Implementar prioridade contextual, conflitos e visão canônica reconstruível.
- [ ] 3.4 Registrar decisões de revisão e integrar SQLite e fetch conforme contratos aprovados.

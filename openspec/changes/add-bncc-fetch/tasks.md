## 1. Testes primeiro (vermelho)
- [ ] 1.1 Criar `tests/test_fetch.py` com servidor HTTP local falso
- [ ] 1.2 Escrever os testes vermelhos V1 a V7 de `tests.md`
- [ ] 1.3 Escrever os testes verdes G1 a G6 de `tests.md`
- [ ] 1.4 Rodar e confirmar que todos falham

## 2. Estrutura
- [ ] 2.1 Criar `sources.toml` com a BNCC (PDF oficial do MEC) como primeira fonte
- [ ] 2.2 Criar `src/fetch.py` com entrada de linha de comando
- [ ] 2.3 Adicionar `data/raw/` e `state.json` ao `.gitignore`

## 3. Implementação (verde)
- [ ] 3.1 Baixar cada fonte com timeout e novas tentativas com espera crescente
- [ ] 3.2 Gravar em arquivo temporário e renomear só ao concluir
- [ ] 3.3 Calcular SHA-256 durante o download
- [ ] 3.4 Tratar corpo vazio como falha
- [ ] 3.5 Gravar `state.json` com origem, versão, data, hash e `falhas_consecutivas`
- [ ] 3.6 Em falha, só incrementar o contador (sem gravar o erro)
- [ ] 3.7 Comparar o hash com o `state.json` e reportar `changed` ou `unchanged`
- [ ] 3.8 Rodar os testes até todos ficarem verdes

## 4. Refatoração (azul)
- [ ] 4.1 Separar download, hash e estado em funções
- [ ] 4.2 Revisar nomes e remover duplicação
- [ ] 4.3 Rodar os testes de novo: continuam todos verdes

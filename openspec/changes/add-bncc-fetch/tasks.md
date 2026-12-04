## 1. Estrutura
- [ ] 1.1 Criar `sources.toml` com a BNCC (PDF oficial do MEC) como primeira fonte
- [ ] 1.2 Criar `src/fetch.py` com entrada de linha de comando
- [ ] 1.3 Adicionar `data/raw/` ao `.gitignore`

## 2. Download
- [ ] 2.1 Baixar cada fonte com timeout e novas tentativas com espera crescente
- [ ] 2.2 Gravar em arquivo temporário e renomear só ao concluir
- [ ] 2.3 Calcular SHA-256 durante o download

## 3. Manifesto
- [ ] 3.1 Gerar `manifest.json` por execução
- [ ] 3.2 Comparar o hash com a execução anterior e marcar `unchanged` ou `changed`

## 4. Testes
- [ ] 4.1 Teste com servidor HTTP local falso (sucesso, erro 500, timeout)
- [ ] 4.2 Teste de idempotência: duas execuções seguidas com a mesma fonte

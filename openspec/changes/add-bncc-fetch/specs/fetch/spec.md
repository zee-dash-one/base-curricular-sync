## ADDED Requirements

### Requirement: Download das fontes oficiais
O sistema SHALL baixar cada fonte listada em `sources.toml` e gravar o arquivo bruto, sem modificá-lo, em `data/raw/<AAAA-MM-DD>/`.

#### Scenario: Download bem-sucedido
- **WHEN** o fetch é executado e a fonte responde com HTTP 200
- **THEN** o arquivo é gravado byte a byte como recebido
- **AND** o manifesto registra URL, data/hora, tamanho, SHA-256 e status

#### Scenario: Falha em uma fonte
- **WHEN** uma fonte falha após as novas tentativas
- **THEN** o manifesto registra o erro para essa fonte
- **AND** as demais fontes continuam sendo baixadas
- **AND** o processo termina com código de saída diferente de zero

### Requirement: Detecção de mudança
O sistema SHALL comparar o SHA-256 de cada fonte com o da execução anterior.

#### Scenario: Fonte sem mudança
- **WHEN** o hash é igual ao da execução anterior
- **THEN** o manifesto marca a fonte como `unchanged`

#### Scenario: Fonte alterada
- **WHEN** o hash difere do da execução anterior
- **THEN** o manifesto marca a fonte como `changed`

### Requirement: Escrita atômica
O sistema SHALL gravar cada download em arquivo temporário e renomeá-lo só após a conclusão e a verificação do hash.

#### Scenario: Interrupção no meio do download
- **WHEN** o processo é interrompido durante um download
- **THEN** nenhum arquivo parcial permanece em `data/raw/`

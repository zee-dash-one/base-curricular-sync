## ADDED Requirements

### Requirement: Download das fontes oficiais
O sistema SHALL baixar cada fonte listada em `sources.toml` e gravar o arquivo bruto, sem modificá-lo, em `data/raw/<AAAA-MM-DD>/`.

#### Scenario: Download bem-sucedido
- **WHEN** o fetch é executado e a fonte responde com HTTP 200
- **THEN** o arquivo é gravado byte a byte como recebido
- **AND** o `state.json` é atualizado para essa fonte

#### Scenario: Falha em uma fonte
- **WHEN** uma fonte falha após as novas tentativas
- **THEN** nenhum detalhe do erro é gravado
- **AND** apenas o contador `falhas_consecutivas` dessa fonte é incrementado
- **AND** a última versão boa continua intacta no `state.json`
- **AND** as demais fontes continuam sendo baixadas
- **AND** o processo termina com código de saída diferente de zero

### Requirement: Estado da última versão boa
O sistema SHALL manter um `state.json` com, para cada fonte, apenas a última versão baixada com sucesso e a sua origem.

Campos por fonte:
- `origem_tipo`: `pdf_oficial` ou `repositorio`
- `origem_nome`: nome legível (ex.: "BNCC - MEC", "bncc-dev/bncc-dados")
- `url`: endereço de onde veio
- `versao`: data de publicação/modificação do PDF, ou o commit do repositório
- `baixado_em`: data/hora do download
- `sha256` e `tamanho`
- `arquivo`: caminho em `data/raw/`
- `falhas_consecutivas`: contador, zerado a cada sucesso

#### Scenario: Primeiro sucesso
- **WHEN** uma fonte é baixada com sucesso pela primeira vez
- **THEN** o `state.json` passa a ter a entrada dessa fonte com todos os campos

#### Scenario: Novo sucesso substitui o anterior
- **WHEN** uma fonte é baixada com sucesso e já havia uma entrada
- **THEN** a entrada é substituída pela nova
- **AND** `falhas_consecutivas` volta a 0

#### Scenario: Falha não apaga o estado
- **WHEN** uma fonte falha
- **THEN** os campos de versão, origem e hash anteriores permanecem inalterados

### Requirement: Detecção de mudança
O sistema SHALL comparar o SHA-256 baixado com o do `state.json`.

#### Scenario: Fonte sem mudança
- **WHEN** o hash é igual ao da última versão boa
- **THEN** a fonte é reportada como `unchanged`
- **AND** as etapas seguintes podem ser puladas

#### Scenario: Fonte alterada
- **WHEN** o hash difere do da última versão boa
- **THEN** a fonte é reportada como `changed`

### Requirement: Escrita atômica
O sistema SHALL gravar cada download e o `state.json` em arquivo temporário e renomeá-los só após a conclusão e a verificação do hash.

#### Scenario: Interrupção no meio do download
- **WHEN** o processo é interrompido durante um download
- **THEN** nenhum arquivo parcial permanece em `data/raw/`
- **AND** o `state.json` anterior permanece válido

# Testes do fetch (escritos antes do código)

Ciclo: **vermelho** (o teste é escrito e falha) → **verde** (o código mínimo faz passar) → **azul** (refatorar sem quebrar nenhum teste).

Todos usam um servidor HTTP local falso e uma pasta temporária. Nenhum teste acessa o MEC de verdade.

## Vermelhos: caminhos que dão errado (escrever primeiro)
| ID | Cenário | Esperado |
|---|---|---|
| V1 | Fonte responde 500 em todas as tentativas | `falhas_consecutivas` sobe 1; resto do `state.json` igual; saída diferente de zero |
| V2 | Fonte dá timeout | o mesmo de V1 |
| V3 | Uma fonte falha e outra funciona | a que funciona é gravada; a que falhou só ganha o contador |
| V4 | Download interrompido no meio | nenhum arquivo parcial em `data/raw/`; `state.json` anterior válido |
| V5 | `state.json` ausente ou corrompido | tratado como primeira execução, sem travar |
| V6 | Resposta 200 com corpo vazio | tratada como falha |
| V7 | Falha não grava mensagem de erro em lugar nenhum | `state.json` não tem campo de erro |

## Verdes: caminhos que dão certo
| ID | Cenário | Esperado |
|---|---|---|
| G1 | Primeiro download com sucesso | arquivo idêntico byte a byte; entrada completa no `state.json` |
| G2 | Segunda execução, conteúdo igual | reportada `unchanged` |
| G3 | Segunda execução, conteúdo diferente | reportada `changed`; entrada substituída |
| G4 | Sucesso depois de falhas | `falhas_consecutivas` volta a 0 |
| G5 | Origem registrada | `origem_tipo`, `origem_nome`, `url` e `versao` corretos para PDF e para repositório |
| G6 | Duas execuções seguidas sem mudança | `state.json` igual, exceto `baixado_em` |

## Azuis: refatoração
Depois que tudo estiver verde, melhorar o código (separar download, hash e estado em funções; nomes claros) sem alterar nenhum teste. Se um teste precisar mudar, a mudança vem primeiro como proposta em `openspec/changes/`.

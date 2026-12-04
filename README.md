# base-curricular-sync

Pipeline que busca currículos oficiais (BNCC/MEC), limpa, valida e mantém uma base SQLite atualizada.

## Etapas
1. **Buscar** dados nas fontes oficiais
2. **Limpar** o que não interessa
3. **Validar** e comparar com o que já existe na base
4. **Atualizar** o SQLite apenas com o que for novo ou alterado

## Fontes
- [BNCC - MEC](https://www.gov.br/mec/pt-br/cne/base-nacional-comum-curricular-bncc)

## Desenvolvimento
Projeto orientado a especificações com [OpenSpec](https://github.com/Fission-AI/OpenSpec). Veja `openspec/`.

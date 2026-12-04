# Project Context

## Purpose
Pipeline que busca currículos oficiais (BNCC/MEC), limpa, valida e mantém uma base SQLite atualizada com as habilidades e aprendizagens.

## Tech Stack
- Python 3
- SQLite

## Project Conventions

### Code Style
- Scripts idempotentes: rodar duas vezes não muda o resultado
- Cada registro guarda a proveniência (fonte, URL, data)

### Architecture Patterns
fetch → clean → validate → diff → upsert no SQLite

### Testing Strategy
- Testes com amostras fixas das fontes
- Validação de códigos (ex. EI03EO01) e contagens

### Git Workflow
- Mudanças via proposta em `openspec/changes/` antes do código

## Domain Context
BNCC: Educação Infantil, Fundamental e Médio. Habilidades têm códigos alfanuméricos oficiais.

## Important Constraints
- Dados oficiais são a fonte da verdade; não inventar ou alterar textos

## External Dependencies
- gov.br/mec (PDF da BNCC)

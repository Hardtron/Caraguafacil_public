# Handoff — migração Windows + GitHub

**Data:** 2026-08-26  
**Repositório:** `Hardtron/Caraguafacil_public`

## Decisão

Este repositório não participa do desenvolvimento diário após a migração.
`Hardtron/caraguafacil` é a fonte canônica do produto.

## Ação do agente

Nenhuma sincronização de código para o notebook é necessária por padrão.

Se surgir uma tarefa futura de publicação pública:

1. partir do estado aprovado no repositório canônico privado;
2. definir explicitamente o conteúdo que pode ser exposto;
3. sanitizar secrets, dados, URLs administrativas e documentação interna;
4. abrir PR específica neste repositório;
5. nunca usar este espelho para deploy de produção.

## Critério para desligamento do NODE-01

Nenhum: este repositório não deve depender do servidor nem precisa de clone local
para continuidade operacional.

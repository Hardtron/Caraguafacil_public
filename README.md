# Caraguá Fácil — repositório público legado

> **Status operacional (26/08/2026):** este repositório **não é a baseline canônica de desenvolvimento**. O projeto ativo e autoritativo é `Hardtron/caraguafacil`. Não implemente features, correções, deploys ou migrações a partir deste espelho sem uma decisão explícita de promoção/sincronização.

Este repositório público permanece disponível como referência histórica/externa. A nova workstation Windows 11 Pro **não precisa cloná-lo por padrão**.

## Fonte canônica

```text
Hardtron/caraguafacil
```

O fluxo atual de desenvolvimento, CI, segurança e promoção deve ser lido no
`AGENTS.md` e na documentação canônica do repositório privado ativo.

## Regra para agentes

- não tratar este repositório como origem de código de produção;
- não executar deploy de Firebase/Cloud Run a partir daqui;
- não usar documentação antiga deste espelho para sobrepor contratos atuais;
- se for necessário atualizar o conteúdo público, partir de uma tarefa explícita
  de publicação/sanitização derivada do repositório canônico.

Consulte `MIGRATION_HANDOFF_WINDOWS_GITHUB.md` para a decisão de migração.

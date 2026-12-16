# AGENTS.md — perfil do GitHub (Ewerton-cg)

Instruções para qualquer pessoa ou agente (de qualquer modelo) que trabalhe neste repositório. A documentação do projeto está em português, assim como as Issues, os commits e os Pull Requests.

## Fluxo de trabalho: Issues e Pull Requests

- Toda tarefa (correção, melhoria, nova função, ajuste de configuração ou de infraestrutura) começa com uma Issue. Nada de commit direto na `main`.
- Se a demanda tem frentes independentes, abra uma Issue por frente.
- Na Issue: título curto e imperativo; no corpo, contexto, comportamento atual, comportamento esperado e critérios de aceite.
- Label da Issue pelo tipo: `bug` (correção), `enhancement` (melhoria), `feature` (nova função) ou `documentation` (só documentação).
- Branch a partir da Issue, no formato `<tipo>/<numero>-<slug>`. Exemplos: `fix/42-corrige-timeout-login`, `feat/58-exporta-relatorio-csv`, `docs/1-atualiza-status-do-projeto`.
- Commits pequenos e descritivos, em português, no formato Conventional Commits (`fix:`, `feat:`, `chore:`, `refactor:`, `test:`, `docs:`).
- Todo Pull Request menciona a Issue com palavra-chave de fechamento (`Closes #42`) e segue o modelo abaixo.
- Deploy só acontece pelo merge de um Pull Request, com a verificação do GitHub Actions verde. Nada de deploy manual fora desse caminho.
- Depois do merge, confira se a Issue fechou sozinha; se não fechou, feche citando o PR.

### Modelo de descrição do Pull Request

```markdown
Closes #<numero>

## O que mudou
- ...

## Por quê
...

## Como testar
1. ...

## Riscos e rollback
...
```

## Conteúdo do README

- O README é o perfil público. Mantenha o texto o mais técnico possível: arquitetura, decisões, segurança, testes e stack de cada projeto.
- Não exponha informações de outras pessoas nem de empresas (nomes de clientes, empregadores, lojas, operações ou dados internos).
- Repositórios privados aparecem sem link e marcados como privados.

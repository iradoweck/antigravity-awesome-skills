# Arquitetura de Repositórios: Upstream → Curation Hub → Downstream

Este documento descreve a arquitetura Git de três repositórios independentes onde este repositório (**Repo Y**) atua como camada central de integração, curadoria, testes e distribuição controlada.

## Diagrama de Fluxo

```text
                   COMUNIDADE
                       |
                       v
              REPO X (UPSTREAM)
         sickn33/agentic-awesome-skills
                       |
                 Fetch / Sync
                       |
                       v
             REPO Y (CURATION HUB)
        iradoweck/antigravity-awesome-skills
         (Fork + Integração + Curadoria)
                       |
                +------+------+
                |             |
                v             v
          REPO X (PR)     REPO Z (PR)
          Contribuição    iradoweck/agent-skill-collective
          Comunitária     Distribuição Controlada
```

> **Regra fundamental:** O **Repo Z** nunca recebe alterações diretamente do **Repo X**. Todas as alterações destinadas ao Repo Z passam obrigatoriamente pelo **Repo Y**.

## Papéis e Remotes

| Papel | Repositório | Remote no Repo Y | Responsabilidade |
| :--- | :--- | :--- | :--- |
| **Repo X (Upstream)** | `sickn33/agentic-awesome-skills` | `upstream` | Projeto comunitário original. Recebe PRs de contribuição vindos de `contribution/*`. |
| **Repo Y (Curation Hub)** | `iradoweck/antigravity-awesome-skills` | `origin` | Centro operacional: sincroniza X, desenvolve melhorias, valida qualidade e distribui para Z. |
| **Repo Z (Downstream)** | `iradoweck/agent-skill-collective` | `downstream` | Projeto independente. Recebe apenas alterações aprovadas, testadas e compatíveis via Y. |

## Estrutura de Branches no Repo Y

- `main`: Versão estável e aprovada.
- `develop`: Integração e desenvolvimento contínuo.
- `sync/upstream`: Preparação e validação de sincronizações provenientes de `upstream` (Repo X).
- `feature/*`: Desenvolvimento de novas funcionalidades.
- `fix/*`: Correções de bugs.
- `contribution/*`: Melhorias isoladas preparadas para Pull Request ao Repo X.
- `release/*`: Versões preparadas e auditadas para distribuição ao Repo Z.

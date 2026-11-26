# Política de Distribuição Controlada (Repo Y → Repo Z)

Este documento define as regras de distribuição seletiva de código do **Repo Y (Curation Hub)** para o **Repo Z (Downstream: `iradoweck/agent-skill-collective`)**.

## Princípios

- O Repo Z **nunca** sincroniza diretamente com o Repo X (`sickn33/agentic-awesome-skills`).
- Apenas alterações aprovadas, testadas e compatíveis com a arquitetura do Repo Z são distribuídas.
- Não há transferência automática de todos os commits de X ou Y.

## Estratégia de Distribuição

| Cenário | Estratégia Recomendada | Motivo |
| :--- | :--- | :--- |
| Correções pontuais ou funcionalidades isoladas | `git cherry-pick -x <commit>` | Preserva referência ao commit de origem e evita trazer histórico não aprovado. |
| Transferência auditável entre repositórios sem remote direto | `git format-patch` + `git am` | Gera patches explícitos e revisáveis antes da aplicação em Z. |
| Versões estáveis completas | Branch `release/*` + Tag semântica (`vX.Y.Z`) | Garante rastreabilidade por versão. |

## Registo Obrigatório de Rastreabilidade

Cada distribuição para o Repo Z deve ser registada no `CHANGELOG.md` (ou no corpo do PR de release) contendo:

- **Commit de origem** (SHA no Repo Y)
- **Repositório de origem** (`Repo Y` ou `Repo X via Repo Y`)
- **Data da integração**
- **Alterações incluídas**
- **Testes executados**
- **Estado de aprovação**
- **Commit correspondente em Z** (após merge)

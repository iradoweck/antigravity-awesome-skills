# Política de Sincronização (Repo X → Repo Y e Repo Y → Repo X)

## 1. Fluxo de Sincronização Upstream (X → Y)

Todas as atualizações do projeto original (**Repo X**) seguem um procedimento controlado e não destrutivo:

1. **Buscar atualizações:**
   ```bash
   git fetch upstream
   ```
2. **Comparar commits e alterações:**
   ```bash
   git log main..upstream/main --oneline
   ```
3. **Preparar integração numa branch dedicada:**
   ```bash
   git checkout sync/upstream
   git merge --no-ff upstream/main
   ```
4. **Identificar e resolver conflitos** localmente em `sync/upstream` (nunca usar `push --force` nem reescrever histórico).
5. **Executar testes e validações** (`npm test` / workflows de CI).
6. **Aprovação e integração:** Após validação, abrir Pull Request de `sync/upstream` para `develop` / `main` e aguardar aprovação.

## 2. Fluxo de Contribuição Comunitária (Y → X)

Melhorias desenvolvidas no Repo Y podem ser submetidas ao Repo X:

1. **Isolar alterações próprias** (separadas de commits específicos do Repo Z).
2. **Criar branch de contribuição** a partir de `upstream/main`:
   ```bash
   git checkout -b contribution/<nome-da-melhoria> upstream/main
   git cherry-pick <commit-id>
   ```
3. **Validar compatibilidade** com as convenções, licença e testes do Repo X.
4. **Submeter Pull Request** de `iradoweck/antigravity-awesome-skills:contribution/<nome>` para `sickn33/agentic-awesome-skills:main` apenas após autorização explícita.

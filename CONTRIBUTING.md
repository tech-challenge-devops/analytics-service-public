# Contribuindo: Git Flow

| Branch | Para que serve | Sai de | Volta para |
| --- | --- | --- | --- |
| `main` | produção; só recebe `release/*` e `hotfix/*` | | |
| `develop` | integração; é o que roda no ambiente dev | `main` | |
| `feature/<assunto>` | mudança nova | `develop` | PR para `develop` |
| `release/x.y.z` | congela uma versão e corrige detalhes finais | `develop` | PR para `main` (merge commit) |
| `hotfix/x.y.z` | correção urgente em produção | `main` | PR para `main` e depois para `develop` |

## Fluxo

1. **Feature**: `git checkout develop && git pull && git checkout -b feature/<assunto>`. Abra o PR para `develop`.
2. **Release**: `git checkout -b release/x.y.z develop`. Abra o PR para `main` com **merge commit** (não squash),
   crie a tag `vx.y.z` e depois abra um PR de `main` para `develop` para sincronizar.
3. **Hotfix**: `git checkout -b hotfix/x.y.z main`. PR para `main`, tag e PR de `main` para `develop`.

Regras: não envie nada direto para `main` nem para `develop`; todo PR passa pela CI; use mensagens de commit
em português, no imperativo, com prefixo (`feat:`, `fix:`, `docs:`, `chore:`).

## Imagem e deploy

- Push em `develop`: a CI compila e publica a imagem no ECR com as tags `<sha>` e `develop`.
- Push em `main` (release ou hotfix): publica `<sha>` e `latest`.
- O deploy é manual: Actions → *Kubernetes (deploy / destroy)*, escolhendo ambiente (`dev`, `hml`, `prd`) e a tag da imagem.
  Por padrão `dev` usa a tag que você informar; em `prd` use a tag de uma release (o `<sha>` do commit em `main`).

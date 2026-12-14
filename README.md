# workflows disponíveis

- Wordpress Coding Standards
- Build & Deploy

# WordPress Coding Standards

✅ PHP (via 10up/wpcs-action)

Não precisa de Composer! 🎉
Verifica WordPress Coding Standards
Anotações automáticas nos PRs
Verifica apenas linhas alteradas (super rápido!)
Standard configurável (WordPress, VIP-Go, 10up-Default)

✅ CSS/SCSS (via Stylelint)

@wordpress/stylelint-config
Regras WordPress oficiais
Ignora minified files

✅ JavaScript (via ESLint)

@wordpress/eslint-plugin
Configurado para jQuery e wp globals
Ignora minified files

# Build & Deploy

`build-and-deploy.yml` constrói o plugin, publica-o e cria a release no GitHub.

| Como arranca | O que faz |
|---|---|
| Push de uma tag (`1.2.3` ou `v1.2.3`) | Publica no WordPress.org (se `wporg: true`) e cria a release no GitHub com o zip |
| Manual (**Actions → Run workflow**) | Ensaio: só constrói e verifica; os zips ficam nos artifacts |

Em cada plugin, cria `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    tags: ['*']
  workflow_dispatch:

permissions:
  contents: write

jobs:
  deploy:
    uses: carmopereira/wordpress-actions/.github/workflows/build-and-deploy.yml@main
    with:
      wporg: true
    secrets: inherit
```

## Opções

- `wporg` (por omissão `false`): publica no WordPress.org. O Plugin Check tem de passar sem erros.
- `assets-dir` (por omissão `.wordpress-org`): pasta com banner, ícone e screenshots.
- `wporg-slug` (por omissão o nome do repositório): slug no WordPress.org, quando é diferente.

## Requisitos

- O repositório, a pasta e o ficheiro principal têm o nome do slug (`<slug>/<slug>.php`).
- `Version`, `Stable tag`, entrada de topo do changelog e tag têm o mesmo número.
- Para o WordPress.org, os secrets `WORDPRESS_SVN_USERNAME` e `WORDPRESS_SVN_PASSWORD` em cada repositório.

## O que vai no zip

- Com `package-lock.json`: corre o `build` (sem o `prebuild`, que sobe a versão) e o `wp-scripts plugin-zip`.
- Sem `package-lock.json`: todos os ficheiros, menos os começados por ponto e a pasta `assets-dir`.
- O que estiver no `.distignore` fica de fora só no WordPress.org. Serve para o updater do GitHub.

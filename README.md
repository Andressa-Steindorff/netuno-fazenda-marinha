# Netuno Fazenda Marinha — Landing Page

Landing page estática (HTML + CSS puro, sem build) focada em conversão via WhatsApp.

## Estrutura

```
index.html        página completa (estilos e animações incluídos)
assets/           logo e fotos (WebP/PNG)
vercel.json       configuração de deploy e cache
```

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
npx serve .
```

## Versionar no GitHub

```bash
git init
git add .
git commit -m "feat: landing page Netuno Fazenda Marinha"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/netuno-fazenda-marinha.git
git push -u origin main
```

## Publicar na Vercel

1. Em vercel.com, clique em **Add New → Project** e importe o repositório do GitHub.
2. Framework Preset: **Other**. Deixe Build Command e Output Directory em branco.
3. Clique em **Deploy**. Cada `git push` na `main` publica uma nova versão automaticamente.

Pela CLI: `npm i -g vercel && vercel --prod`.

## Edições comuns

- **Número do WhatsApp:** procure por `wa.me/5548984501341` no `index.html` (formato: 55 + DDD + número).
- **Fotos:** substitua os arquivos em `assets/` mantendo os nomes, ou atualize os caminhos no HTML.
- **Cores:** azuis principais `#0A3D6B`, `#1673C8`, `#2B9BE8`.

## Dados da empresa

Rodovia Baldicero Filomeno, 8550 — Ribeirão da Ilha, Florianópolis/SC. Atendimento de segunda a sexta, das 8h às 17h.

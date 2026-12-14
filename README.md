# Projeto pronto para Cloudflare Workers (site estático)

A página HTML original foi colocada em `public/index.html` e configurada como asset estático do Worker.

## Publicar pelo GitHub / Cloudflare Workers Builds

- Build command: deixe vazio (não há etapa de build).
- Deploy command: `npx wrangler deploy`
- Root directory: `/` (raiz do repositório)

O `wrangler.jsonc` aponta para `./public`, que contém o `index.html`.

## Publicar localmente

Requer Node.js instalado e autenticação na Cloudflare:

```bash
npm install
npx wrangler login
npm run deploy
```

Para testar localmente:

```bash
npm install
npm run dev
```

Este projeto publica a página HTML como site estático. Ele não cria nem configura o binding Workers AI `env.AI`; isso só é necessário se o código do Worker chamar um modelo de IA.

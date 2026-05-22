# TechBuy Codex

Loja virtual da TechBuy com vitrine, montagem de PC, área admin protegida por senha e armazenamento persistente para publicação na Vercel.

## Variáveis no Vercel

Configure estas variáveis no projeto:

- `ADMIN_PASSWORD`: senha usada para abrir e salvar alterações no Admin.
- `KV_REST_API_URL`: URL REST do banco Vercel KV/Redis.
- `KV_REST_API_TOKEN`: token REST do banco Vercel KV/Redis.

Depois de alterar variáveis no Vercel, faça um novo deploy para elas entrarem em vigor.

## Rotas

- `/`: site da loja.
- `/api/data`: carrega e salva produtos/peças.
- `/api/auth`: valida a senha do administrador.

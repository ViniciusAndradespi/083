# 083 Burger — página de links

Página de links no estilo Linktree, feita com HTML e CSS puros, sem dependências nem etapa de build.

## Arquivos

- `index.html`: perfil, links, playlist do Spotify e redes
- `style.css`: cores e layout (as cores da marca ficam em `:root`, no topo)
- `img/`: logo e ícones do site

## Como editar

1. **Links:** em `index.html`, cada seção (Pede teu burger, Fala com a gente, Aqui toca forró, redes) tem os seus `<a href="…">`.
   Para adicionar um link, copie um bloco `<a class="link">…</a>`.
2. **WhatsApp:** use `https://wa.me/55DDDNUMERO` (só dígitos).
3. **Logo:** substitua `img/logo.jpg` (quadrada, 480×480 ou maior).
4. **Cores:** edite as variáveis em `style.css`.

## Publicar (grátis) com GitHub Pages

1. No GitHub: **Settings → Pages → Source: Deploy from a branch**, escolha a branch e a pasta `/ (root)`.
2. O site fica em `https://<usuario>.github.io/083/`.

## Usar domínio próprio (depois)

1. Crie um arquivo `CNAME` na raiz contendo só o domínio, ex.: `links.083burger.com`.
   Atenção: `083burger.com` já é usado pelo site de pedidos (`083burger.com/083_burger`). Use um subdomínio (`links.`) ou confira com quem cuida do site antes de mudar o domínio principal.
2. No painel do domínio (Registro.br etc.):
   - domínio raiz: registros **A** para `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` ou subdomínio (ex.: `links`): registro **CNAME** para `<usuario>.github.io`
3. Em **Settings → Pages**, informe o domínio e ative **Enforce HTTPS**.

Netlify, Vercel ou Cloudflare Pages também servem: basta apontar para esta pasta.

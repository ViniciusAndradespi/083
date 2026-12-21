# 083 Burger — página de links

Página de links no estilo Linktree, feita com HTML e CSS puros, sem dependências nem etapa de build.

## Arquivos

- `index.html`: perfil, links, horário
- `style.css`: cores e layout (as cores ficam em `:root`, no topo)

## Como editar

1. **Links:** em `index.html`, no bloco `LINKS`, troque o `href` e o texto de cada `<a class="link">`.
   Para adicionar um link, copie um bloco `<a>…</a>`. A classe `link--highlight` destaca o botão principal.
2. **WhatsApp:** use `https://wa.me/55DDDNUMERO` (só dígitos, ex.: `https://wa.me/5583999999999`).
3. **Logo:** salve a imagem como `logo.png` e siga o comentário no `index.html`.
4. **Cores:** edite as variáveis em `style.css`.

## Publicar (grátis) com GitHub Pages

1. No GitHub: **Settings → Pages → Source: Deploy from a branch**, escolha a branch e a pasta `/ (root)`.
2. O site fica em `https://<usuario>.github.io/083/`.

## Usar domínio próprio (depois)

1. Crie um arquivo `CNAME` na raiz contendo só o domínio, ex.: `083burger.com.br`.
2. No painel do domínio (Registro.br etc.):
   - domínio raiz: registros **A** para `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: registro **CNAME** para `<usuario>.github.io`
3. Em **Settings → Pages**, informe o domínio e ative **Enforce HTTPS**.

Netlify, Vercel ou Cloudflare Pages também servem: basta apontar para esta pasta.

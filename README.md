# Motion Studio — PWA publicado

Versão web instalável (PWA) do **Motion Studio**: motion graphics, vídeos de letra (lyrics) e vídeos animados, feitos no próprio aparelho. Sem IA, sem servidor de renderização, e funciona offline depois do primeiro acesso.

- **GitHub Pages:** https://alisonjose.github.io/motion-studio/
- **Cloudflare Pages:** https://motion-studio-ewl.pages.dev/

Este repositório guarda só os **arquivos já compilados** (`npm run package:pwa`). O código-fonte, os testes e a documentação ficam no repositório de desenvolvimento.

## Atualizar
1. No repositório de desenvolvimento, rode `npm run package:pwa`.
2. Substitua o conteúdo daqui pelo conteúdo do ZIP gerado, mantendo `README.md`, `CLAUDE.md`, `_headers` e `.nojekyll`.
3. Faça commit e push em `main`. O GitHub Pages atualiza sozinho.
4. Cloudflare Pages (projeto `motion-studio`, envio direto): publique de novo a pasta com `npx wrangler pages deploy . --project-name motion-studio --branch main`, ou peça ao Claude para reenviar.

Quem já usa o app vê "Nova versão disponível" e atualiza quando quiser.

`_headers` define o cache no Cloudflare Pages: `index.html`, `sw.js` e o manifesto sem cache, e `assets/` com cache longo. `.nojekyll` faz o GitHub Pages servir os arquivos sem processá-los.

Licenças de terceiros: `licencas-terceiros.txt`, também em "Sobre este dispositivo › Licenças de terceiros", dentro do app.

# Rede Dona Cida — Site (versão de melhorias)

Protótipo local do novo site da **Rede Dona Cida** (postos Ipiranga em Boituva, Iperó e Cerquilho), construído como página estática moderna aplicando as correções do diagnóstico em [`PROJETO-MELHORIAS.md`](./PROJETO-MELHORIAS.md).

## Como visualizar
Abra `index.html` no navegador, ou rode um servidor local:

```powershell
# na pasta do projeto
python -m http.server 8000
# acesse http://localhost:8000
```

## Estrutura
- `index.html` — site completo (single page, seções: hero, sobre, serviços, app, promoções, unidades, anuncie/painel LED, contato).
- `robots.txt` / `sitemap.xml` — SEO técnico.
- `PROJETO-MELHORIAS.md` — diagnóstico e plano de melhorias.

## O que já foi aplicado (vs. site atual em WordPress)
- ✅ `<title>` + `meta description` + Open Graph otimizados.
- ✅ **Schema.org** `GasStation` para as 4 unidades (SEO local) com NAP + geo + mapa.
- ✅ H1 único e hierarquia de headings correta.
- ✅ HTML semântico, skip-link e labels (acessibilidade WCAG).
- ✅ Formulário de lead para o painel LED (envio via WhatsApp, sem backend, com aviso LGPD).
- ✅ Mobile-first responsivo, botão flutuante de WhatsApp.
- ✅ `robots.txt` + `sitemap.xml`.

## Pendências antes de produção
- [ ] **Compilar o Tailwind** (hoje via CDN) para reduzir o JS/CSS e melhorar Core Web Vitals.
- [ ] Adicionar imagens reais otimizadas em WebP (logo, fotos das unidades, `og-image.jpg`, favicons).
- [ ] Confirmar e-mail oficial (no site atual aparece truncado: `postodonacida@uol`).
- [ ] Confirmar telefones por unidade (diretórios mostram números próprios — padronizar NAP).
- [ ] Reaproveitar `privacidade.html` / `termos.html` / `exclusao-de-dados.html` do projeto irmão (exigidos pelo app).
- [ ] Configurar Google Search Console + GA4 e enviar o sitemap.

## Stack
HTML + Tailwind CSS (CDN) + Alpine.js + AOS. Pronto para deploy estático (ex.: Vercel).

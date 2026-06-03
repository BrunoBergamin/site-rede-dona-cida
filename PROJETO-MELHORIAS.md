# Projeto de Melhorias — Site Rede Dona Cida

**Site analisado:** https://rededonacida.com.br/
**Data da análise:** 03/06/2026
**Plataforma atual:** WordPress (desenvolvido por Felix Designer)

---

## 1. Sobre o negócio

A **Rede Dona Cida** é uma rede de postos de combustível fundada em **1986**, com **4 unidades** (2 em Boituva, 1 em Iperó e 1 em Cerquilho — SP), revendedora **Ipiranga**.

**Serviços / linhas de receita identificadas:**
- Abastecimento (combustíveis Ipiranga / Ipimax / Ipimax Pro)
- Troca de óleo (parcelamento em até 10x sem juros)
- Lava-rápido
- Calibragem self-service
- **App de fidelidade** (Google Play + App Store)
- **Locação de painel LED** para anunciantes (mídia OOH)

**Objetivos de negócio do site (inferidos):**
1. Reforçar a marca e a confiança regional.
2. Gerar **downloads do app de fidelidade**.
3. Divulgar **promoções** (ex.: sorteio de cruzeiro).
4. Captar **leads de anunciantes** para o painel LED.
5. **SEO local** — ser encontrado por "posto em Boituva/Iperó/Cerquilho".

---

## 2. Diagnóstico — problemas identificados

### 2.1 SEO (Crítico 🔴)
| Problema | Impacto |
|---|---|
| Sem `<title>` e `meta description` claros | Perda de cliques no Google; títulos genéricos nos resultados |
| Sem H1 definido na home | Google não entende o tema principal da página |
| **Sem Schema.org / dados estruturados** (`LocalBusiness`, `GasStation`) | Não aparece com destaque no mapa/rich results — fatal para posto |
| Sem (ou frágil) robots.txt e sitemap.xml | Indexação incompleta |
| Página única / pouco conteúdo textual por unidade | Concorrentes locais rankeiam melhor |
| Sem Google Business Profile vinculado e padronizado | Maior fonte de tráfego de um posto é o "perto de mim" |

### 2.2 Acessibilidade (Crítico 🔴)
- **Imagens sem `alt`** (logo, promoções, painel LED) → fere WCAG e prejudica SEO de imagem.
- Imagens promocionais como `PROMO1-683x1024.png` carregam texto importante como imagem (não indexável, não acessível).
- Falta de contraste/labels a verificar em botões.

### 2.3 Conversão / UX (Alto 🟠)
- **Sem formulários** — todo contato depende de WhatsApp/e-mail. Anunciante do painel LED não tem formulário de captação de lead.
- CTAs do app pouco destacados; sem prova de valor ("o que ganho ao baixar?").
- Promoção (cruzeiro) sem regulamento claro nem prazo/contagem visível.
- Falta seção de **preços/horários** por unidade de forma estruturada.

### 2.4 Performance (Alto 🟠)
- Imagens grandes não otimizadas (PNG promocional 683x1024 sem `webp`/lazy-load).
- WordPress + temas/plugins tendem a carregar JS/CSS excessivos.
- Faltam métricas Core Web Vitals (a medir: LCP, CLS, INP).

### 2.5 Conteúdo (Médio 🟡)
- E-mail exibido como `postodonacida@uol` (parece truncado/desatualizado).
- Telefone único para 4 unidades, mas as fichas externas mostram telefones próprios (3363-1934, 3363-3350...) → **inconsistência de NAP** (Name/Address/Phone), que derruba SEO local.
- Sem blog/notícias (oportunidade de conteúdo: dicas, novidades Ipimax).

### 2.6 Técnico / Segurança (Médio 🟡)
- Verificar HTTPS, cabeçalhos de segurança, versão do WP e plugins atualizados.
- Verificar política de privacidade/LGPD (o app coleta dados → exige página de privacidade e exclusão de dados — modelo que já existe no projeto vizinho).

---

## 3. Plano de melhorias priorizado

### 🟢 Fase 1 — Quick wins (1–2 semanas, alto impacto / baixo esforço)
1. **Title + meta description** por página, com cidade e palavra-chave ("Posto Ipiranga em Boituva — Rede Dona Cida").
2. **Adicionar `alt`** em todas as imagens.
3. **Schema `LocalBusiness`/`GasStation`** para cada uma das 4 unidades (NAP correto + horário + geo).
4. **robots.txt + sitemap.xml** corretos e enviados ao Google Search Console.
5. **Padronizar NAP** (nome, endereço, telefone) entre site, Google Business Profile e diretórios.
6. **Otimizar imagens** (converter para WebP, comprimir, `loading="lazy"`).
7. Corrigir e-mail de contato.

### 🟠 Fase 2 — Conversão e conteúdo (3–5 semanas)
8. **Formulário de lead para o painel LED** (com envio por e-mail/WhatsApp + LGPD).
9. **Página por unidade** com endereço, mapa, horário, telefone próprio, serviços e fotos.
10. **Seção do app** com benefícios claros, prints e badges oficiais das lojas.
11. **Promoções** com regulamento, prazo e contagem regressiva.
12. Bloco de **avaliações/depoimentos** (puxar do Google).

### 🔵 Fase 3 — Performance e estrutura (4–6 semanas)
13. Auditoria **Core Web Vitals** (PageSpeed Insights) e correção de LCP/CLS/INP.
14. Cache + CDN + minificação (ou migração para stack estática moderna — ver seção 5).
15. Página de **privacidade/LGPD e exclusão de dados** (o app exige).
16. **Blog/novidades** para SEO contínuo.

### 🟣 Fase 4 — Crescimento (contínuo)
17. Google Search Console + GA4 + acompanhamento de conversões (downloads, leads).
18. Campanhas locais (Google Maps, redes sociais integradas ao site).
19. Integração de preços/promoções atualizáveis facilmente.

---

## 4. Métricas de sucesso (KPIs)

| Métrica | Meta |
|---|---|
| Posição no Google para "posto Boituva/Iperó/Cerquilho" | Top 3 local |
| Core Web Vitals | Todos "Good" (verde) |
| Leads de anunciantes (painel LED) /mês | Baseline → +X |
| Cliques em "baixar app" | Medir e crescer |
| Acessibilidade (Lighthouse) | ≥ 90 |
| SEO (Lighthouse) | ≥ 95 |

---

## 5. Decisão de arquitetura — manter WordPress ou reconstruir?

**Opção A — Otimizar o WordPress atual** (mais rápido, menor custo, mantém quem já administra).
**Opção B — Reconstruir como site estático moderno** (HTML/CSS/JS ou Astro/Next, hospedado na Vercel — mesma stack do projeto `site-omini-fox` vizinho). Ganhos: performance máxima, segurança, controle total de SEO e custo de hospedagem baixo.

> Recomendação: dado que já existe um projeto irmão na Vercel com páginas de privacidade/termos/exclusão de dados, a **Opção B** é viável e entrega o melhor resultado de performance/SEO a longo prazo. Para urgência, começar pela Opção A (Fase 1) e migrar depois.

---

## 6. Próximos passos sugeridos

1. Definir Opção A (otimizar) ou Opção B (reconstruir).
2. Coletar dados oficiais: endereços, telefones e horários corretos das 4 unidades, e-mail real, links de app e redes.
3. Iniciar Fase 1 (quick wins).

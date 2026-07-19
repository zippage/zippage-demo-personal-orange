# Diego Amaral — Personal Trainer (Landing Page)

Projeto conceito desenvolvido pela **ZipPage** como peça de portfólio para prospecção de clientes personal trainers. Persona, fotos e depoimentos são fictícios/ilustrativos.

## Conceito do projeto

- **Posicionamento:** treino híbrido (presencial + online) com foco em progressão real de intensidade — "a intensidade certa pra cada fase", não intensidade genérica de motivação.
- **Paleta:** carvão quente (`#14110d`) + escala âmbar (`#c9542c → #ff8a3d → #ffb347`). A cor não é decorativa: reforça o conceito de "ignição" usado no elemento assinatura (o termômetro de intensidade da Hero e a escala Avaliação → Ativação → Progressão → Ignição da seção Método).
- **Tipografia:** Bebas Neue (display, condensada, uso restrito a headlines) + Work Sans (corpo) + JetBrains Mono (eyebrows/labels técnicos).
- **Prova social:** em vez de depoimentos fabricados, a seção "Como acompanhamos o progresso" usa métricas de processo (frequência de reavaliação, tempo de resposta) — mais honesto para uma peça de portfólio e alinhado ao princípio da ZipPage de não fabricar credenciais.

## Estrutura de arquivos

```
diego-amaral-personal/
├── index.html
├── css/
│   ├── reset.css        → reset moderno
│   ├── variables.css    → design tokens (cor, tipografia, espaçamento)
│   ├── style.css        → layout e componentes
│   └── responsive.css   → breakpoints (960px / 680px)
├── js/
│   └── script.js        → header on scroll, menu mobile, reveal on scroll
├── assets/
│   └── favicon.svg
├── seo/
│   ├── robots.txt
│   └── sitemap.xml
└── README.md
```

## ⚠️ Antes de publicar

1. **Imagens:** `assets/diego-treino.jpg` e `assets/diego-retrato.jpg` já são fotos reais de banco de imagens usadas como placeholder visual — troque pelas fotos reais do personal em ação ao adaptar para um cliente de verdade.
2. **robots.txt e sitemap.xml precisam ir na raiz do domínio** (ex: `diegoamaral.com.br/robots.txt`), não dentro de `/seo/`. Ao fazer deploy na Vercel/Netlify, mova os dois arquivos para a raiz do projeto antes do build.
3. **Números de WhatsApp e telefone** são fictícios (`5551991000000` / `5555991818723`) — trocar em todos os links (`href="https://wa.me/..."`) e no JSON-LD.
4. **JSON-LD:** atualizar `telephone`, `address` e `priceRange` com dados reais do cliente ao adaptar este template para um projeto real.
5. **CREF:** o número usado é placeholder (`000000-G/RS`) — nunca publicar um CREF genérico/inventado para um cliente real; sempre usar o número verdadeiro do profissional.

## Changelog — Responsividade (última atualização)

A página foi auditada e corrigida para ficar 100% responsiva, com testes automatizados de overflow horizontal em 14 larguras de tela (320px a 1440px). Problemas reais encontrados e corrigidos:

1. **Overflow horizontal por bug de CSS Grid** — todo `grid-template-columns: 1fr` (e `repeat(n, 1fr)`) foi trocado por `minmax(0, 1fr)`. Sem isso, um grid item com texto longo (ex: o eyebrow do Hero) força a coluna a crescer além da tela, estourando o layout em qualquer celular — um dos bugs de responsividade mais comuns e menos visíveis em CSS Grid.
2. **CTA do header cortado em telas pequenas (<375px)** — o botão "Agendar avaliação" ficava fora da área visível porque o header não colapsava tudo para o menu hambúrguer. Agora o CTA some do header no mobile e reaparece dentro do próprio menu, mantendo a conversão acessível sem quebrar o layout.
3. **Breakpoint do menu recalibrado** — o menu completo (marca + 5 links + 2 botões) só cabia a partir de ~1050px, mas o hambúrguer só ativava em 680px, deixando tablets e notebooks pequenos com o header cortado. Criado breakpoint dedicado em 1100px para a navegação.
4. **Alvo de toque do menu hambúrguer** — aumentado de 26×16px para 44×44px (mínimo recomendado para toque em dispositivos móveis), com animação hambúrguer → X para indicar o estado aberto.
5. **Tipografia em telas muito pequenas (≤400px)** — adicionado ajuste fino de `--fs-hero` e `--fs-h2` para telas tipo iPhone SE/Galaxy S8, evitando headlines desproporcionais.
6. **Imagens otimizadas para mobile** — `diego-treino.jpg` (1,5MB → 120KB) e `og-cover.jpg` (1,6MB → 121KB) recomprimidas sem perda visual perceptível, reduzindo o tempo de carregamento em redes móveis (Core Web Vitals / LCP).
7. **Corte incorreto nas fotos do personal em telas de celular** — o CSS mobile forçava `aspect-ratio: 16/10` (paisagem) tanto na foto do Hero quanto na da seção Sobre. Como as duas fotos são de retrato (proporção real ≈ 3:4), esse recorte paisagem cortava o corpo e dava zoom excessivo no rosto — visível ao comparar desktop (foto inteira) com mobile (foto cortada). Corrigido para manter a mesma proporção do desktop (4/5 no Hero, 3/4 no Sobre) em todas as larguras de tela, com um `max-width` para controlar o tamanho em tablets sem recorrer a um aspect-ratio incompatível com a foto original.



## Deploy

Projeto é HTML/CSS/JS puro — sem build step. Basta:

```bash
# Netlify ou Vercel: apontar para a raiz do projeto
# (lembrar de mover robots.txt e sitemap.xml pra raiz antes)
```

## Decisões de UX/CRO (por que cada seção existe)

| Seção | Função |
|---|---|
| Hero | Comunica em 3s o posicionamento (híbrido + intensidade certa) e já expõe o CTA primário |
| Sobre | Constrói autoridade via formação/método, não apenas "anos de experiência" |
| Benefícios | Fala de transformação (o que o aluno ganha), não de feature de app |
| Método | Reduz a objeção "treino online não funciona" mostrando processo tangível |
| Planos | 3 opções, 1 destacada (Híbrido) — reduz paralisia de decisão |
| Transparência | Substitui depoimento fabricado por métrica de processo verificável |
| Diferenciais | Reforça objeções residuais antes do FAQ |
| FAQ | Trata objeções finais antes da decisão |
| CTA final | Único, sem distração, WhatsApp como canal principal |

CTA hierarchy: em toda a página há **um único CTA dominante** (Agendar avaliação / WhatsApp) — ações secundárias (ex: "Como funciona") aparecem como link/ghost button, nunca competindo visualmente com o CTA primário.

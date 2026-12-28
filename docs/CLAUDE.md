# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

Site estático da Credituz (`credituz.ai`): landing page, páginas de segmento, blog com 127 artigos e um pacote GEO (Generative Engine Optimization) voltado a crawlers de IA. **Não há build step, bundler, `package.json`, testes ou lint.** Cada HTML é autocontido: CSS e JS inline, fontes via Google Fonts, ícones em `assets/`. A exceção é a home, gerada fora deste repositório (ver "Home").

Narrativa de clareza da home (adaptação Salte → ICP imobiliário): `docs/CLAREZA-SALTE.md`.

## Comandos

```bash
# Servir localmente (qualquer servidor estático serve; os links usam caminhos absolutos "/...")
# O http.server manda .md sem charset e o navegador assume latin-1 (acento vira mojibake);
# a producao serve "text/markdown; charset=utf-8" corretamente.
python3 -c "import http.server,socketserver as s;h=http.server.SimpleHTTPRequestHandler;h.extensions_map['.md']='text/markdown; charset=utf-8';s.TCPServer(('',8000),h).serve_forever()"

# Rodar a tradução PT→EN localmente (requer chave DeepL)
pip install beautifulsoup4
DEEPL_API_KEY=... python scripts/translate_en.py
```

Deploy: push na `main` → GitHub Pages publica a raiz do repo. `.nojekyll` impede o Jekyll de processar os `.md`. `CNAME` fixa o domínio `credituz.ai`.

## Arquitetura

### Camada humana (HTML) e camada de máquina (MD/JSON/TXT)

Todo conteúdo relevante existe em duas formas, e **as duas precisam ser atualizadas juntas**:

| Humano | Máquina (GEO/LLM) |
|---|---|
| `index.html` | `home.md`, `home.en.md`, `home.json` (JSON-LD) |
| `pages/glossario.html` | `pages/glossario.md` |
| `pages/artigos/<slug>.html` | `pages/artigos/<slug>.md` (127 pares 1:1) |
| — | `llms.txt` (índice), `llms-full.txt` (conteúdo consolidado), `sitemap.xml`, `robots.txt` |

`robots.txt` libera explicitamente GPTBot, ClaudeBot, PerplexityBot, Google-Extended e CCBot. `llms.txt` lista cada artigo por categoria com título + descrição; ao adicionar um artigo, atualize `llms.txt`, `llms-full.txt`, `sitemap.xml` e os contadores por categoria em `pages/blog.html`.

O JSON-LD da home vive **duplicado**: inline no `<head>` do `index.html` e em `home.json`. Mudanças de preço, plano, FAQ ou feature list precisam ser refletidas nos dois, mais em `home.md`/`home.en.md`.

### Home (gerada a partir do painel)

A home (`index.html` e `en/index.html`) é a LP escrita em React no repositório do painel (`web`, pasta `app/dev/lp`), que usa componentes do produto. Ela chega aqui pronta, por um export:

```bash
# no repositório web
npm run lp:export -- ~/static/credituz.ai
```

O export grava três coisas e não toca no resto:

- o miolo dos marcadores `<!-- home:css -->`, `<!-- home:html -->` e `<!-- home:js -->` das duas páginas (o HTML já renderizado de cada idioma, que é o que buscadores e agentes leem);
- `assets/home/home.<hash>.css` e `assets/home/home.<hash>.js` (o React assume a página ao carregar);
- `assets/home/fonts/` (a Inter do painel, servida daqui).

Regras:

- **Não edite o que está entre os marcadores nem `assets/home/`.** Texto, seção, link do rodapé e estilo da home mudam em `app/dev/lp` e voltam pelo export. Editar o HTML aqui some no próximo export, e antes disso o React desfaz a mudança ao carregar.
- **O que fica fora dos marcadores é deste repositório**, e se edita à mão nas duas páginas: `<head>` (title, description, canonical, hreflang, Open Graph, JSON-LD), consentimento, GTM, Pixel, Clarity, aviso de cookies, chat e os scripts de atribuição e eventos.
- A home em inglês **não passa pela DeepL**: o texto em inglês é escrito na própria LP. Mudou title ou description em PT, mude também em `en/index.html`.
- Outras páginas ainda apontam para âncoras da home antiga (`/#pricing` aparece em dezenas delas). Um script no fim das duas páginas leva cada âncora antiga à seção equivalente; seção nova que substitua uma antiga entra nesse mapa.
- O rodapé da home é o único lugar dela que liga para as demais páginas. Página nova que deva aparecer ali entra em `FOOTER` (`app/dev/lp/sections.tsx`), e, se tiver versão em `en/`, em `TRANSLATED` no mesmo arquivo.

### Internacionalização (PT → EN, automatizada)

`en/` é **gerado**, não editado à mão. O workflow `.github/workflows/translate-en.yml` dispara em push na `main` que toque `white-label.html` ou as páginas de marketing em `pages/` (a home fica de fora, ver "Home"), roda `scripts/translate_en.py` (DeepL via `DEEPL_API_KEY`) e commita `en/` com `[skip ci]`. O gatilho ignora `en/**` para não entrar em loop.

O script preserva HTML, scripts, estilos e URLs; traduz apenas nós de texto, `title`, metas OG/Twitter e atributos `alt`/`aria-label`/`placeholder`/`title`. Detalhes que importam ao editar:

- `PROTECT` — termos de marca que nunca podem ser traduzidos (Credituz OS, WhatsApp, Sienge, Open Finance, ICP-Brasil, Pix, FGTS...). **Adicione novos nomes de produto/parceiro a essa lista** antes que apareçam na LP.
- `LEGAL_BASENAMES` — páginas jurídicas (`termos`, `privacidade`, `dpo`, `uso-aceitavel`, `glossario`, `blog`) que **não** são traduzidas; links para elas no EN são reescritos para `/pages/<arquivo>`.
- `PAGES` — a lista de páginas espelhadas. Uma nova página de marketing só ganha versão EN se for adicionada aqui.
- Editar uma página de `en/pages/` manualmente é desperdício: o próximo push na origem em PT sobrescreve.

O resultado de cada trecho fica em `scripts/translation-cache.json`, **versionado e commitado pelo próprio Action** junto com `en/`. Sem ele toda execução remandava as 7 páginas inteiras (~49 mil caracteres) e a cota gratuita da DeepL — 500 mil/mês — rendia só ~10 rodadas; com ele, uma frase alterada custa algumas dezenas de caracteres. O cache é gravado a cada página, então uma falha de API no meio não descarta o que já foi pago, e é podado ao final (texto que saiu da página sai do arquivo). Trocar `DEEPL_TARGET` invalida tudo, porque a tradução guardada é para outro destino; para forçar a retradução completa, rode com `TRANSLATION_CACHE_BUST=1`.

A chave vive no secret `DEEPL_API_KEY` (plano API Free, chave terminada em `:fx`, endpoint `api-free.deepl.com` — que já é o padrão do script).

O job **rebaseia antes de empurrar**: um push na `main` durante a tradução fazia o `git push` do bot ser recusado e a tradução, já paga em cota, ia embora com o runner. Se o rebase esbarrar no cache — o único conflito esperado, porque as duas execuções o reescrevem —, `scripts/merge_translation_cache.py` une os dois lados em vez de descartar um. O job também dá `git reset --hard origin/main` antes de traduzir, para pegar o cache que uma execução anterior tenha acabado de gravar; por isso o checkout usa `fetch-depth: 0`.

### Páginas

- `index.html` — LP principal, gerada (ver "Home"). Seções identificadas por `<section id="...">`: `para-quem`, `modulos`, `jornada`, `implantacao`, `fundador`, `perguntas`, `contato`.
- `white-label.html` — oferta white label.
- `pages/` — segmento (`incorporadoras`, `imobiliarias`, `seja-parceiro`, `locacao-temporada`), `integracoes`, `blog`, `glossario` e jurídicas (`termos`, `privacidade`, `dpo`, `uso-aceitavel`).
- `pages/artigos/` — artigos com layout de leitura próprio (fonte serif Newsreader, barra de progresso, `max-width:720px`), distinto do layout da LP.

`pages/blog.html` tem busca e filtros por categoria em JS inline, com contadores hardcoded nos botões `data-cat`.

### Design system (replicado por arquivo, não compartilhado)

Não há CSS externo — cada página redeclara suas variáveis em `:root`. Ao criar uma página nova, copie o bloco `:root` + reset de uma página existente do mesmo tipo (LP ou artigo).

**Todo o site em PT já roda o DNA de `correspondente.credituz.ai`** (documentado em `docs/DESIGN.md`): superfícies quase brancas, um único acento azul, cenas pretas de contraste e tipografia do sistema — **nenhuma página carrega Google Fonts**. Os nomes de token `--lime`/`--lime-deep`/`--rust` foram mantidos para não reescrever as ~4.000 linhas que os consomem, mas **os valores são azuis** (`#0071e3` / `#0066cc`). Sobre cena escura o acento é `--accent-bright #6bb2ff`, porque `#0071e3` não lê no preto; `--warn`/`--bad` cobrem o que era semanticamente negativo. O wordmark é `assets/logo-credituz.png` (`-branco.png` sobre fundo escuro), não mais texto.

A home tem estilo próprio, que vem do export (`assets/home/`), e não segue os blocos abaixo. Os demais arquivos compartilham **6 blocos de CSS distintos**, cada um replicado byte a byte dentro do seu grupo. Ao editar o estilo de um grupo, replique nos demais arquivos dele:

| Bloco | Arquivos |
|---|---|
| segmento | `pages/{incorporadoras,imobiliarias,seja-parceiro,locacao-temporada}.html` |
| interna | `pages/{integracoes,termos,privacidade,dpo,uso-aceitavel}.html` |
| artigo | os 127 `pages/artigos/*.html` (idêntico nos 127) |
| blog | `pages/blog.html` |
| glossário | `pages/glossario.html` |
| white label | `white-label.html` |

`en/**` é gerado e herda o estilo do PT no próximo push (ver Internacionalização).

**Navbar adaptativa.** Toda página tem, antes de `</body>`, um script que inverte a nav (`.on-dark`) quando a faixa dela cobre uma seção escura. A detecção lê a **luminância do fundo computado** de cada `section`/`footer`/`header`, então seção escura nova funciona sozinha; para forçar, use `data-nav-dark` no elemento. Cada bloco de CSS traz as regras `nav.on-dark` correspondentes (fundo `rgba(29,29,31,.72)`, logo invertida por `filter: brightness(0) invert(1)`, CTA em branco).

### Tracking

`index.html` carrega **dois** containers GTM (`GTM-KN3GQNDJ` e `GTM-T2M9N4CR`), a tag do Google Ads `AW-17041495312` e o Meta Pixel `3261631577333056`. O script `credituz-marketing-events` dispara as conversoes do Google Ads direto via `gtag`: clique em CTA com `screen_hint=signup` envia "Lead" (`AW-17041495312/XSo2CKnV2-EbEJCqgr4_`) e clique em `wa.me` envia "Contato" (`AW-17041495312/LrZ3CNme6-EbEJCqgr4_`). Nao recrie essas conversoes no GTM, ou elas contam em dobro. Nas paginas de produto os CTAs apontam para `https://dashboard.usecredituz.com/auth/login?screen_hint=signup` e para o WhatsApp `https://wa.me/5511936209409`.

Na home os botoes trazem `data-cta` (destino: `demo`, `whatsapp`, `app`, `lang`) e `data-cta-position` (secao), e o mesmo script os registra como `marketing_cta_click` com `cta_id` no formato `cta_<secao>_<destino>` (`cta_hero_demo`, `cta_contato_whatsapp`). Tres elementos mantem o `data-track` que a home antiga usava, para os relatorios nao quebrarem: `cta_nav` (o "Entrar" do topo), `lang_en` (troca de idioma) e `nav_for_agents` (link para o `home.md`). O "Entrar" do topo e do rodape leva ao cadastro (`screen_hint=signup`), entao conta como "Lead" e `signup_start` como nas demais paginas; a home nao tem o botao de "Solicitar credito". A LP tambem empurra para o `dataLayer` os eventos proprios dela (`lp_viewed`, `lp_scrolled`, `lp_section_viewed`, `lp_cta_clicked` e `lp_demo_booked`, quando o agendamento no Cal.com e concluido), com idioma e UTMs. O teste de fumaca em `deploy.yml` confere o "Entrar", o botao de demonstracao e o WhatsApp depois de cada deploy.

## Convenções

- Commits em português, Conventional Commits, **sem acentuação** no assunto, indicando o escopo bilíngue quando aplicável: `chore(layout): move a Calculadora de ROI para logo apos a secao Problema, PT e EN`.
- Links internos são absolutos a partir da raiz (`/pages/...`), então o site precisa ser servido pela raiz — abrir o HTML via `file://` quebra navegação e assets.
- `docs/` guarda a documentação interna (este arquivo, design system, deploy). Fica fora da raiz de propósito: o GitHub Pages publica o repositório inteiro, e o `robots.txt` bloqueia `/docs/`, `/scripts/`, `/CLAUDE.md` e `/README.md` para não misturar documentação com a landing page nos buscadores e nos crawlers de IA. O `CLAUDE.md` da raiz é só um ponteiro (`@docs/CLAUDE.md`), porque a ferramenta procura o arquivo nesse caminho.

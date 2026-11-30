# Clareza Salte → Credituz

Engenharia reversa de [salte.app](https://salte.app/) (gestão para clínicas) para trazer a **clareza de narrativa** à Credituz, sem copiar visual, vertical nem ICP.

Referência visual capturada em `/opt/cursor/artifacts/salte/` (screenshots + scroll). DNA visual da Credituz continua em `docs/DESIGN.md` — este documento trata de **informação, copy e arco**, não de tipografia/cor.

---

## 1. O que a Salte faz bem (mecanismos de clareza)

| Mecanismo | Como aparece na Salte | Efeito |
|---|---|---|
| **Uma ideia por seção** | Cada bloco tem um H2 e um job | A página se lê como filme, não como catálogo |
| **Hero de desfecho** | “A gestão da sua clínica no piloto automático.” | Outcome primeiro; features depois |
| **Recorte de tempo** | “antes, durante e depois da consulta” | Escopo da IA em uma frase |
| **Um verbo de CTA** | Só “Agendar demonstração” / “Agendar” | Zero ambiguidade de próximo passo |
| **Quem decide** | “Salte AI executa, sua equipe decide, sempre.” | Resolve medo de IA sem FAQ |
| **Divisão de trabalho** | “Você cuida do paciente. A Salte cuida da clínica.” | ICP + promessa em duas frases |
| **Verbos concretos** | “Atende, transcreve, cobra e lembra.” | Feature vira trabalho feito |
| **Prova no mockup** | UI com “Clínica Aurora”, 92%, R$ reais | Produto parece operação, não deck |
| **Objeção como título** | “Já usa outro sistema? Nosso time faz a migração.” | Remove o maior freio de compra |
| **Números operacionais** | “4 módulos”, “R$ 0 por colaborador”, “100% implantado” | Não é vanity metric |
| **Honestidade** | Disclaimer de migração; preço na conversa de 30 min | Clareza > hype |
| **FAQ que fecha venda** | “IA é obrigatória?”, “Quanto custa?”, “Como eu vejo…” | Objeções reais, respostas concretas |

O que **não** copiar:

- Visual de clínica / foto full-bleed com toggle no H1
- Halftone azul, Plus Jakarta, bento “aprovado” com faces stock
- Demo-only (a Credituz tem self-serve + preço público — isso é vantagem)
- Vertical saúde / prontuário / CFM

---

## 2. ICP e foco Credituz (o que não pode diluir)

**Comprador:** dono/gestor de operação imobiliária — incorporadora, loteadora, construtora, imobiliária, correspondente.

**Job:** decidir melhor para quem vender e automatizar o relacionamento financeiro depois da venda.

**Produto âncora da home:** Credituz OS (análise + política + CRM de crédito + cobrança). Embedded credit, Score e Service entram como extensão, não como heróis concorrentes.

**Não é ICP da home B2B:** pessoa física pedindo financiamento (“Solicitar crédito”). Esse funil compete com a narrativa de software e confunde o primeiro viewport.

---

## 3. Diagnóstico da home Credituz vs Salte

| Dimensão | Credituz hoje | Gap |
|---|---|---|
| Hero | Kicker + H1 + swap + sub + link secundário + **3 CTAs** + 7 agentes + mockup | Densidade alta; CTAs misturam SaaS e crédito PF |
| Arco | Problema → produto → agentes → ecossistema → score → cobrança → service → segmentos → case → preço → FAQ | Muitos “produtos” competindo; score/service/ecossistema pedem atenção cedo demais |
| Confiança na IA | Explicada nos agentes e no FAQ | Falta o manifesto de uma linha (“quem decide”) |
| Objeção de troca | “Não substitui ERP” no FAQ | Falta seção “já analisa com birô / planilha / cobrança manual?” |
| CTA | Começar / Solicitar crédito / Falar / Explorar / Diagnóstico | Verbos demais |
| Tagline de divisão | “O time de crédito e cobrança…” | Boa, mas menos nítida que “você faz X / nós fazemos Y” |

---

## 4. Narrativa proposta (Credituz, não Salte)

### Mantra de divisão

> **Você vende o imóvel. A Credituz cuida do crédito e da cobrança.**

### Mantra de controle (IA)

> **A Credituz executa. Sua política decide. Sempre.**

### Recorte de tempo

> **Do antes da reserva ao depois do vencimento.**

### Verbos do OS

> **Analisa. Decide. Cobra. Repassa.**

### CTA primário (um verbo)

- Self-serve: **Começar com Credituz OS**
- Secundário único: **Falar com um especialista** (WhatsApp)
- “Solicitar crédito” fora do hero B2B (nav secundária / página própria / correspondente)

### Arco sugerido da home (ordem)

1. **Hero** — desfecho + tempo + 1 CTA + prova do OS  
2. **Problema** — 4 dores (já existe; manter enxuto)  
3. **Produto OS** — um sistema (já existe)  
4. **Agentes** — esteira (já existe)  
5. **Quem decide** — manifesto tipográfico (novo)  
6. **Cobrança + split** — resultado de caixa  
7. **Prova / case**  
8. **Segmentos** — ICP imobiliário  
9. **Preço** — um plano público  
10. **Objeção** *(fase 2)* — “Já analisa com birô ou planilha?”  
11. **FAQ** — objeções de compra  
12. **CTA final** — diagnóstico ou começo  

Score, Embedded e Service: presentes, mas **depois** do OS estar claro — ou como links/pills, não como seções que reabrem a pergunta “o que vocês vendem?”.

---

## 5. Copy hero (opções)

**Manter H1 atual (SEO/GEO estável):**  
`Análise de crédito, cobrança e financiamento com IA.`

**Sub proposto:**  
`Do antes da reserva ao depois do vencimento. Analise, aplique sua política, cobre e receba no Credituz OS — com a sua equipe no controle.`

**H1 alternativo (mais Salte-outcome, testar depois):**  
`Crédito e cobrança da sua operação imobiliária, no automático.`

Não misturar as duas linhas no mesmo viewport.

---

## 6. Fase 1 (implementada)

- Hero com **2 CTAs** (Começar + Especialista); “Solicitar crédito” sai do hero  
- Sub com recorte de tempo + controle da equipe  
- Seção **`#quem-decide`** após agentes  
- CTA final e footer reforçando a divisão de trabalho  
- FAQ “A IA decide sozinha?”  
- `home.md` alinhado ao posicionamento  
- Este brief em `docs/`

## 7. Fase 2 (implementada neste PR)

- Seção **`#objecao`**: “Já analisa com birô ou planilha?”
- Seção **`#numeros`**: 1 plano · Política sua · 2 canais  
- Arco reordenado: Score / Ecossistema / Service **depois** do preço  
- Verbo **Começar** na nav e CTAs principais do OS  
- Ordem atual: problema → produto → agentes → quem-decide → numeros → cobrança → objecao → segmentos → impacto → pricing → score → ecossistema → enterprise → faq

## 8. Fase visual + Corban AI

- Hero full-bleed, brand-first (wordmark + H1 + sub curto + 2 CTAs + MacBook edge-to-edge)
- Seção **`#jornada-visual`**: Analisa → Decide → Cobra → Financia (motion CSS)
- Seção **`#corban-ai`**: correspondente bancário, financiamento imobiliário e Home Equity
- Texto do problema/produto enxuto; card 06 aponta para `#corban-ai`
- Ordem atual: hero → prova → jornada-visual → problema → produto → corban-ai → agentes → …

## 9. Fase 3 (opcional)

- Testar H1 outcome vs H1 SEO atual  
- Tirar “Solicitar crédito” da nav (deixar só em correspondente / footer)  
- Colapsar Score em card dentro de pricing (sem seção própria)
- Rótulo público confirmado: **Corban AI**; home cita financiamento imobiliário + Home Equity e nomes + logos das instituições em `/assets/banks/`

---

## 10. Checklist de clareza (revisão)

- [x] Tirando a nav, o primeiro viewport ainda é Credituz + operação imobiliária?  
- [x] Só um H1 e um job por seção?  
- [x] O comprador B2B sabe o próximo passo em &lt;3 segundos?  
- [x] “Solicitar crédito” não disputa atenção com o OS no hero?  
- [x] A frase “quem decide” aparece antes do FAQ?  
- [x] Preço público do OS continua óbvio (vantagem vs Salte)?  

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Ahmed Wafaey: I take frontier AI from demo to production in messy, multi-market businesses." src="assets/header-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/path-dark.svg">
  <img alt="Career in four chapters, 2006 to now. Executive MBA, Durham University Business School." src="assets/path-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://awafaey0.github.io"><img alt="Website" src="https://img.shields.io/badge/CV-awafaey0.github.io-3b5bdb?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/awafaey"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-awafaey-0a66c2?style=flat-square"></a>
  <a href="https://www.productvoyagers.com"><img alt="Product Voyagers" src="https://img.shields.io/badge/writing-Product_Voyagers-ff6719?style=flat-square"></a>
  <a href="https://fustat.ai"><img alt="fustat.ai" src="https://img.shields.io/badge/building-fustat.ai-7048e8?style=flat-square"></a>
  <a href="https://ebs.edu.sa"><img alt="EBS Dx" src="https://img.shields.io/badge/AI_advisor-EBS_Dx-0b8a5b?style=flat-square"></a>
  <a href="https://maven.com/rituals/eval-lab-hands-on-evals-for-your-ai-idea-step-by-step"><img alt="Eval Lab on Maven" src="https://img.shields.io/badge/teaching-Eval_Lab_on_Maven-d9480f?style=flat-square"></a>
  <a href="https://korba.ai"><img alt="korba.ai" src="https://img.shields.io/badge/building-korba.ai-1f2328?style=flat-square"></a>
</p>

<p align="center">
  <code>LLM-as-judge</code> · <code>evals &amp; graders</code> · <code>golden sets</code> · <code>human-label agreement</code> · <code>adversarial testing</code> · <code>code-based graders</code> · <code>model routing</code> · <code>ensembling</code> · <code>self-consistency</code> · <code>agents</code> · <code>MCP</code> · <code>Claude Code</code>
</p>


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/evals-dark.svg">
  <img alt="Impact: 4% to 19% GMV share at Delivery Hero, $1.6B revenue protected at Wayfair, 48M Careem users, 20 fustat customers in month one, 150+ Boeing operators, 75 countries." src="assets/evals-light.svg" width="100%">
</picture>

## Evals: I build them, teach them and open-source them

| | |
|---|---|
| **Build** | [fustat.ai](https://fustat.ai): a separate LLM-as-judge scores every critique, validated at **82% agreement with human labels** |
| **Teach** | [Eval Lab on Maven](https://maven.com/rituals/eval-lab-hands-on-evals-for-your-ai-idea-step-by-step): hands-on evals for your AI idea, step by step. Live cohorts from Jan 2027 |
| **Open-source** | [product-builders](https://github.com/awafaey0/product-builders): your first eval in 30 minutes, with templates, a worksheet and real model outputs |

**My eval method:** write the rule → freeze a golden set → grade with code first, then an LLM judge checked against humans → attack it with broken bots → swap the model and see if the bar holds.

## Shipping now

| | What | Proof |
|---|---|---|
| **[fustat.ai](https://fustat.ai)** | **Design-Goal Fit.** A critic reviews every screen against the business goal it should move. A separate LLM-as-judge scores the critique on a six-dimension rubric, validated at 82% agreement with human labels; a persona ensemble reaches the verdict, and human overrides teach it the team's bar. | 20 customers in month one |
| **[EBS Dx](https://ebs.edu.sa)** | **Agentic AI executive education for Saudi leaders.** Role-based learning paths, a Challenge Lab with feedback on every decision, and Saria, an AI learning companion, in Arabic and English. I advise on AI. | Licensed by TVTC & NELC · backed by the Ministry of Investment |
| **[product-builders](https://github.com/awafaey0/product-builders)** | **Open kits for people who build AI products.** First topic: Eval Lab, your first eval in 30 minutes. Templates, a worksheet and practice data with real model outputs. | Open source · MIT + CC BY |
| **[korba.ai](https://korba.ai)** | **Build AI workflows visually.** Drag skills, agents and MCP connectors onto a canvas, wire them into flows, and let them run. | 600 users · free for Mac |
| **[telos](https://github.com/ProductVoyagers/telos)** | The open-source Claude Code plugin behind fustat: critique flows against Key Results, not taste. | Open source |
| **[pm-os](https://github.com/ritualspm/pm-os)** | The AI-native PM team OS: four agent roles on shared skills and files, installable in Claude Cowork. | Capstone of AI PM Builders |
| **[claude-101](https://github.com/ritualspm/claude-101)** | Learn Claude by using Claude: a 25-lesson interactive course that runs inside Claude. | Open course by rituals.pm |


## [fustat.ai](https://fustat.ai): every screen, on trial

Finds what kills the sale and fixes it. Each screen is judged against the business goal it has to move, not against taste.

**Every opinion ships with proof.** A critic writes the critique; a separate, read-only judge scores it on a six-dimension rubric (/30, pass at 24). The judge is validated, not assumed: **82% agreement with human labels** (9/11, labelled blind to the judge's score; an early baseline, re-run at n ≥ 30), and a threshold sweep confirmed 24/30 as the optimal cut.

`LLM-as-a-judge` · `rubric scoring` · `ground-truth anchoring` · `confidence calibration` · `golden-set regression` · `offline + online evals` · `preference / RLHF-ready corpus` · `prompt caching` · `model routing`

<a href="https://fustat.ai"><img alt="fustat.ai: find what kills the sale, fix it. A/B test: added to bag 18% to 31%. Weak (goal fit 2/5) to Strong (4/5)." src="assets/fustat-product.png" width="100%"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fustat-dark.svg">
  <img alt="fustat.ai under the hood: input, critic, LLM-as-judge, persona ensemble, verdict; human override loop; what I tested, am building and learned." src="assets/fustat-light.svg" width="100%">
</picture>


## [korba.ai](https://korba.ai): the AI browser you work in, with your agents

Build AI workflows visually. Drag skills, agents and MCP connectors onto a canvas, wire them into flows, and let them run. 600 users and counting.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/korba-dark.svg">
  <img alt="korba.ai under the hood: surface, plays, skills, MCP and models; built by one founder with an agent team; share-to-install growth loop." src="assets/korba-light.svg" width="100%">
</picture>


<details>
<summary><b>The full path</b>: every role, chapter by chapter</summary>

### Applied AI at scale · 2022 → now

- **Delivery Hero** · Sr. Director of Product, Growth & AI, Quick Commerce<br>
  7 brands · 17 squads · 75 countries. Grew quick commerce from 4% to 19% of GMV contribution. Led the largest programme in the company: moving the experience from store-first to item-first. Built the product operating model for all of Quick Commerce, and founded the AI practice applying LLMs to content enrichment and discovery.
- **[EBS Dx](https://ebs.edu.sa)** · AI Advisor (2026 → now)<br>
  Advise on AI for an agentic executive-education platform for Saudi public-sector and enterprise leaders; licensed by TVTC and the National eLearning Center, backed by the Ministry of Investment.
- **ProductVoyagers Labs** · Founder<br>
  My AI studio: [fustat](https://fustat.ai), [korba](https://korba.ai) and [telos](https://github.com/ProductVoyagers/telos).
- **[rituals.pm](https://rituals.pm)** · Co-founder<br>
  A product network for EMEA: 2,000+ PMs and 55+ founders from 10 countries. I lead AI PM Builders, where PMs ship a real AI product to production in four weeks, spec'd, built, evaluated and priced; now in cohort 3, in Arabic and English. Open-sourced [pm-os](https://github.com/ritualspm/pm-os) and [claude-101](https://github.com/ritualspm/claude-101).
- **Maven & Zomra** · Instructor<br>
  Teaching LLMs, agents and Claude to product builders.

### Consumer platforms at scale · 2020 → 2022

- **Wayfair** · Product Lead, Internationalization<br>
  ML localization protecting $1.6B annual revenue: +24% accuracy, −48% time-to-market.
- **Careem (Uber)** · Lead PM, Super App<br>
  Launched MENA's first Super App: 48M users, +31% discovery.

### Data products · 2018 → 2020

- **Boeing Data Analytics Labs** · Sr. Strategic Product Manager<br>
  Aviation data marketplace serving 150+ operators; cloud costs −45%. Star Performer 2018. Co-invented an ML landing technique that combines weather forecasts with simulation, filed as a Boeing patent.

### Enterprise systems · 2006 → 2018

- **Ericsson** · Strategic Product Manager, Solutions Architect, Integrator
- **Nokia** · Senior Consultant
- **Etisalat** · CRM / Billing & Provisioning Lead
- **ITWorx** · Senior Lead Software Engineer

Started as a software engineer and spent 12 years integrating billing, CRM and content systems into large telecom operators across Europe, the Middle East and Asia. That's where I learned how enterprises actually adopt software, which is now the hard part of AI.

### Education

- **Durham University Business School** · Executive MBA

</details>

## What I believe
Models are no longer the bottleneck. **Evaluation, integration and adoption are.** Everything above is one of those three.

## Writing & talks
- **[Product Voyagers](https://www.productvoyagers.com)**: essays on product and AI
- **Conference speaker for 3+ years** on product and AI across Europe, the Middle East and Africa, including Product School's ProductCon
- Recent: AI Product Summit Berlin 2026, roundtable host and panelist
- [Product School](https://productschool.com/product-leaders/ahmed-wafaey): instructor and featured speaker

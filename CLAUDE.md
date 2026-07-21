# CLAUDE.md — ConsolidaMed

Contexto permanente do projeto. Leia antes de qualquer tarefa. Decisões estratégicas são tomadas no projeto "ConsolidaMed" no Claude.ai; este arquivo é o espelho técnico delas. Especificação completa em `docs/escopo_produto1_financas_medicos.md`.

## O produto

**ConsolidaMed · by Kortex** — SaaS onde médicos autônomos (1–3 profissionais) importam faturas de cartão e extratos bancários (PF e PJ) e recebem um dashboard consolidado: entradas por fonte de renda, saídas por categoria, assinaturas, parcelas futuras e relatório mensal pronto para o contador. Promessa: zero digitação.

- Preço: R$ 47/mês ou R$ 470/ano. Trial de 14 dias.
- Domínio: consolidamed.com.br
- Dono do produto: revisa todo código antes de merge; Claude Code implementa.
- Protótipo de referência da UX/lógica: `docs/consolidamed_prototipo.html` (portar a lógica, não copiar o código).

## Stack (decidida — não trocar sem aprovação)

Arquitetura de dois serviços (não monolito):

- **Frontend:** Next.js (App Router, TypeScript) — interface; chama a API do backend via REST
- **Backend: Python + FastAPI** — API, pipeline de importação e categorização. Escolhido em vez de NestJS por causa do ecossistema de parsing/dados financeiros (`pdfplumber`, `camelot`, `ofxparse`, `pandas`), que resolve o problema mais difícil do produto com muito menos código
- **PostgreSQL** (relacional — dado financeiro exige integridade e relações claras usuário→conta→transação→categoria) **+ SQLAlchemy/Alembic** (ORM/migrations no lado Python) — tabelas: users, accounts, transactions, rules (individuais e base coletiva anônima), imports
- **Redis + Celery** — fila de background em Python (equivalente ao BullMQ) para a importação de arquivos rodar fora do request/response
- **API Anthropic** somente no backend FastAPI (extração fallback de PDF + categorização camada 2)
- **Deploy:** Docker + Coolify em VPS Hostinger, um container por serviço (frontend, backend, worker, Postgres, Redis). SSL automático. Backup diário do Postgres para fora do VPS.
- **Pagamento:** Asaas (assinatura recorrente, Pix + cartão). **E-mail:** Resend.

## Regras de produto inegociáveis

1. **Resiliência de importação — nenhum arquivo "falha no escuro".** Cascata: leitura estruturada (OFX/CSV/PDF) → PDF com senha pede a senha (não armazenar) → layout desconhecido cai para extração via IA → falha final gera mensagem clara com causa e solução (ex.: PDF escaneado → "baixe a versão original no app do banco"). Detectar duplicidade de arquivo/período e ignorar avisando.
2. **Categorização em cascata de 4 camadas:** (1) base de regras BR de descritores (`Ifd*`, `Dl*Google`, gateways etc.) → (2) IA para o restante → (3) regra individual aprendida a cada correção do usuário → (4) base coletiva anônima. Confiança < 0.7 vira "A confirmar" — o sistema nunca finge certeza.
3. **Privacidade/LGPD:** processar e descartar o arquivo original; guardar só transações extraídas. Senha de PDF nunca persiste nem loga. Exclusão total de conta e dados a pedido.
4. **Categorias do universo médico** (entradas por plantão/convênio/particular; saídas incluem CRM/anuidades, congressos, impostos DAS/IR/INSS). Separação PF × PJ em tudo.

## Identidade visual (Kortex)

Fundo grafite `#0D1117`, superfícies `#161B22`, gradiente azul `#155EEF→#4F8CFF` (ações/destaques), verde `#34E39B` apenas para status ok/online, âmbar para "a confirmar". Fontes: Sora (títulos) + Inter (texto). Assinatura visual: pipeline por arquivo "Leitura → Extração → Categorização" com estados visíveis.

## Plano de sprints do MVP

- **Sprint 0:** repo (monorepo com `/frontend` e `/backend`), docker-compose (Postgres+Redis), Next.js (frontend) + FastAPI/SQLAlchemy (backend) com o schema (users, accounts, transactions, rules, imports), auth (e-mail/senha + Google)
- **Sprint 1:** pipeline de importação no backend com fila (OFX/CSV/PDF, senha, dedupe, fallback IA)
- **Sprint 2:** dashboard + recategorização com aprendizado (camadas 3 e 4)
- **Sprint 3:** relatório do contador (PDF/Excel), alertas, Asaas
- **Sprint 4:** deploy Hostinger via Coolify, backups, monitoramento

## Convenções de trabalho

- Trabalhar em branches por sprint/feature; commits pequenos e descritivos em pt-BR; nunca commitar direto na main.
- Ao final de cada tarefa, resumir o que mudou e listar pontos que merecem atenção na revisão humana.
- Testes para parsers (OFX/CSV/PDF) e para a cascata de categorização são obrigatórios — são o coração do produto.
- Segredos só em `.env` (nunca no código). `ANTHROPIC_API_KEY`, `DATABASE_URL`, `ASAAS_KEY`, `RESEND_KEY`.
- Se uma decisão de produto não estiver coberta aqui ou no escopo, PERGUNTAR ao dono do produto em vez de assumir.

## Registro de decisões (atualizar sempre)

- jul/2026 — Escopo v1 fechado; nome ConsolidaMed; preço R$ 47/mês; identidade sob guarda-chuva Kortex; arquitetura de categorização validada com fatura Nubank real (~95% acerto); requisito de PDF com senha identificado em teste real (Itaú).
- jul/2026 — Stack revisada: backend trocado de Next.js full-stack para **Python + FastAPI** separado do frontend Next.js, pela força do ecossistema Python em parsing de PDF/OFX/CSV e dados financeiros. Fila trocada de BullMQ para **Celery** (equivalente em Python). Confirmado PostgreSQL como banco relacional.
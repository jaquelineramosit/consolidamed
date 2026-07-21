# Escopo — Produto 1: Consolidador Financeiro para Médicos

**Versão:** 1.0 (rascunho para revisão) · **Data:** jul/2026

---

## 1. Visão do produto

Ferramenta web onde o médico autônomo (ou de clínica pequena) importa suas faturas de cartão e extratos bancários (PF e PJ) e recebe, em minutos, um dashboard consolidado com tudo que entrou, tudo que saiu e quanto sobrou — sem digitar nada em planilha.

**Promessa central:** "Importe suas faturas e extratos e veja em minutos quanto você realmente ganhou no mês — por fonte de renda, já separado pro seu contador."

## 2. Público-alvo

- Médicos autônomos e de clínicas pequenas (1–3 profissionais)
- Perfil típico: recebe de múltiplas fontes (plantões, convênios, particular, aulas), tem PJ médica + contas PF, usa 2+ cartões de crédito
- Dor: perde horas em planilhas ou simplesmente não sabe quanto ganha/gasta de verdade; sofre no fechamento mensal com o contador
- Extensível depois para dentistas e outros profissionais de saúde (mesma mecânica)

## 3. Funcionalidades do MVP

### 3.1 Importação de arquivos
- Formatos aceitos: **OFX** e **CSV** (extratos de conta) e **PDF** (faturas de cartão)
- Compatível com bancões (Itaú, BB, Bradesco, Santander, Caixa) e digitais (Nubank, Inter, C6)
- Upload por arrastar-e-soltar, múltiplos arquivos de uma vez
- **Suporte a PDF protegido por senha** (padrão em bancões como Itaú/Bradesco, que usam dígitos do CPF): o sistema pede a senha no upload, desbloqueia e processa — a senha não é armazenada
- Detecção automática de banco/formato e de duplicidades (mesmo arquivo ou período importado 2×)
- **Reconhecimento automático da conta/cartão a partir do próprio arquivo:** o OFX traz banco + agência + conta; a fatura em PDF traz bandeira + final do cartão. Se for nova, o sistema cria na hora (pedindo só uma confirmação: PF ou PJ?); se já existir, vincula direto — sem cadastro manual

### 3.2 Contas e cartões
- Contas e cartões são **criados automaticamente na primeira importação** (ver 3.1); o usuário apenas confirma titularidade (PF/PJ) e pode renomear (ex.: "Cartão Nubank pessoal")
- Cada importação fica vinculada à conta/cartão correspondente
- Cadastro manual continua disponível como opção secundária

### 3.3 Categorização automática (IA)
- **Arquitetura em cascata de 4 camadas** (validada em teste com fatura real — ~95% de acerto):
  1. **Base de padrões conhecidos** (~60%): regras para descritores padronizados do mercado BR (`Ifd*` = iFood, `Dl*Google`, `Dm*Spotify`, gateways PayU/Vindi etc.) — instantâneo e sem custo de IA
  2. **IA para o restante** (~25%): modelo de linguagem classifica pelo nome + valor + padrão da transação
  3. **Aprendizado individual**: cada correção do usuário vira regra permanente; taxa pessoal passa de 95% em 2–3 meses de uso
  4. **Aprendizado coletivo**: categorizações recorrentes entre usuários viram base global anônima (ex.: "HOSP SANTA CRUZ" → plantão) — barreira competitiva que cresce com a escala
- **Confiança declarada**: o que o sistema não tem certeza fica marcado "a confirmar" e é exibido em lista curta para revisão em segundos (nunca finge certeza)
- Caso limite conhecido: transferências para pessoa física — resolvido apenas pela camada 3
- Classificação nas categorias do universo médico:
  - **Entradas:** plantão (por hospital), convênio (por operadora), consultório particular, aulas/palestras, rendimentos de investimento, salário/pró-labore, distribuição de lucros, outras
  - **Saídas:** moradia, alimentação, transporte, assinaturas, educação (congressos, cursos, CRM/anuidades), impostos (DAS, IR, INSS), consultório (quando pago no cartão pessoal), lazer, saúde, outras
- Correção manual com aprendizado: se o usuário recategorizar "HOSP SANTA CRUZ" como plantão, o sistema lembra nas próximas importações
- Regras personalizadas (ex.: tudo de "iFood" → alimentação)

### 3.4 Dashboard mensal
- Visão consolidada do mês: total de entradas, total de saídas, saldo (quanto sobrou)
- Entradas por fonte de renda (gráfico + tabela)
- Saídas por categoria (gráfico + tabela)
- Evolução dos últimos 12 meses (linha)
- Filtros: PF / PJ / consolidado; por conta/cartão; por período
- Destaques automáticos: maiores gastos do mês, assinaturas recorrentes somadas, variação vs. mês anterior

### 3.5 Relatório para o contador
- Exportação mensal em **PDF e Excel** com transações categorizadas, separadas PF × PJ
- Um clique, pronto pra mandar no WhatsApp/e-mail do contador
- *(Diferencial de venda: sozinho já justifica a assinatura)*

### 3.6 Alertas e lembretes
- Lembrete de importar os arquivos no início do mês
- Alerta de provisão de impostos (valor estimado de DAS/IR com base nas entradas PJ)
- Alerta de gasto atípico (categoria muito acima da média)

### 3.7 Conta e segurança
- Login com e-mail/senha e Google
- Dados criptografados; arquivos originais podem ser excluídos após processamento
- LGPD: política de privacidade clara, exclusão de conta e dados a pedido

## 4. Fora do MVP (fica pra depois)

- Conexão automática via **Open Finance** (Pluggy/Klavi) → vira plano premium na v2
- Financeiro do consultório: contas a receber de convênio, glosas, repasses → **Produto 2**
- App mobile nativo (MVP é web responsivo, funciona bem no celular)
- Multiusuário / compartilhamento com cônjuge ou sócio
- Planejamento/orçamento por categoria (metas de gasto)
- Conciliação de investimentos detalhada (corretoras) — MVP só registra os rendimentos que aparecem no extrato

## 5. Telas do MVP

1. **Onboarding** (2 passos): criar login → importar primeiros arquivos (contas e cartões são detectados e criados automaticamente, só confirmando PF/PJ)
2. **Importação**: área de upload + histórico de arquivos processados
3. **Dashboard**: a tela principal descrita em 3.4
4. **Transações**: lista completa com busca, filtros e recategorização
5. **Relatórios**: geração e histórico dos relatórios do contador
6. **Configurações**: contas, cartões, regras de categorização, perfil, plano

## 6. Identidade e nome

**Decisão:** marca-mãe **Consolide**; Produto 1 = **ConsolidaMed**.
- Domínio principal: **consolidamed.com.br** (disponível — registrar) → .com.br transmite confiança ao público brasileiro e o "med" comunica o nicho de imediato
- Domínio de proteção: **consolide.online** (disponível — registrar para guardar a marca)
- Escada futura na mesma família: ConsolidaClin (Produto 2 — financeiro do consultório)
- Verificar disponibilidade da marca no INPI antes do lançamento

**Identidade visual (decidido):** dentro do guarda-chuva **Kortex** — mesma estética dos vídeos e materiais atuais (fundo grafite #0D1117, gradiente azul #155EEF→#4F8CFF, verde #34E39B para indicadores, tipografia Sora/Inter). Assinatura sugerida: "ConsolidaMed · by Kortex". Benefícios: design system pronto (acelera logo, landing e anúncios) e credibilidade cruzada com os clientes atuais.

## 7. Modelo de negócio

**Decidido:**
- **Assinatura mensal: R$ 47/mês**
- **Plano anual: R$ 470/ano** (equivale a 2 meses grátis)
- **Trial:** 14 dias grátis ou "primeiro mês consolidado de graça" (testar as duas abordagens no beta)
- **v2 (Open Finance):** plano premium R$ 79–99/mês com sincronização automática
- **Produto 2 (ConsolidaClin):** upsell futuro para a base

## 8. Aquisição (aproveitando a Kortex)

- Mesmos canais e formato dos anúncios atuais (TikTok/Instagram, vídeos 30s verticais)
- Gancho sugerido no padrão dos vídeos de IA: aversão à perda — "Você sabe quanto ganhou mês passado? De cabeça?" / "Quanto do seu plantão sobrou depois dos cartões?"
- Clientes atuais de site/agente IA da Kortex = primeiros beta testers e depoimentos

## 9. Validação (fase cobaia)

Critérios de sucesso do teste com você:
- [ ] Importar 2–3 meses de faturas + extratos reais em menos de 10 min
- [ ] Categorização automática acertar ≥ 80% das transações
- [ ] Dashboard responder "quanto entrou, quanto saiu, quanto sobrou" sem esforço
- [ ] Relatório do contador sair pronto em 1 clique
- Depois: beta com 3–5 médicos reais (clientes Kortex)

## 10. Roadmap resumido

| Fase | Entrega |
|---|---|
| 1 | Protótipo funcional: importação (OFX/CSV/PDF) + categorização + dashboard |
| 2 | Teste cobaia com seus dados reais + ajustes |
| 3 | Relatório do contador, alertas, onboarding, branding |
| 4 | Beta com médicos (3–5 usuários) |
| 5 | Lançamento pago + anúncios |
| 6 (v2) | Open Finance, app, e início do Produto 2 (consultório) |

---

**Status: escopo fechado e aprovado.** Próxima etapa: protótipo funcional (Fase 1 do roadmap).

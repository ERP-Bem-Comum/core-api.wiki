# 📖 Glossário — o negócio em PT-BR, o código em EN

Este repositório é bilíngue **por regra**: código, identificadores e rotas em **EN**; conversa, documentação e mensagem ao humano em **PT-BR**. A ponte entre os dois nunca esteve registrada em lugar nenhum — e o custo apareceu.

> [!WARNING]
> Em 03/09/2026 uma auditoria encontrou **83 ocorrências** de `src/modules/contratos/` e `src/modules/financeiro/` espalhadas pelas *skills* e *agents*. Esses caminhos **nunca existiram** em nenhuma versão do repositório: os módulos sempre se chamaram `contracts` e `financial`.
>
> Ninguém errou por descuido. Erraram porque a conversa é em português, o código é em inglês, e não havia onde consultar a tradução. Esta página é esse lugar.

O gate `tests/cleanup/harness-cites-live-paths.test.ts` agora recusa caminho de módulo inexistente citado por *skill* ou *agent*. Este glossário é a outra metade: o gate diz **que** está errado; aqui está **o que** é o certo.

---

## 🧭 Regra geral

| | |
| :--- | :--- |
| **O conceito** tem nome em português | Contrato, Aditivo, Título a pagar |
| **O módulo, o tipo e a pasta** têm nome em inglês | `contracts`, `Amendment`, `payable/` |
| **A tabela** leva prefixo do módulo | `ctr_contracts`, `fin_payables` |

Escrever "o módulo de Contratos" é correto — é prosa. Escrever `modules/contratos/` é um caminho que não existe.

---

## 📦 Os módulos

Oito, todos com a mesma anatomia (`domain` → `application` → `adapters` → `public-api`, e `worker` onde há processamento assíncrono).

| Como se fala | Módulo | Prefixo de tabela | O que guarda |
| :--- | :--- | :--- | :--- |
| Autenticação e permissões | `auth` | `auth_` | identidade, credencial, sessão, papéis e permissões |
| Planos orçamentários | `budget-plans` | `bgp_` | plano, resultado, estrutura de custo |
| Contratos | `contracts` | `ctr_` | contrato, aditivo, documento, linha do tempo |
| Financeiro | `financial` | `fin_` | título, pagamento, conciliação, retorno bancário, CNAB |
| Notificações | `notifications` | — | envio de e-mail |
| Parceiros | `partners` | `par_` | ato, colaborador, financiador, fornecedor, geografia |
| Programas | `programs` | `prg_` | programa |
| Relatórios | `reports` | — | leitura agregada; **não tem `domain/`** — é consulta, não modelo |

> [!NOTE]
> `reports` não ter `domain/` é decisão, não lacuna: relatório lê o que os outros módulos escreveram, e não tem regra de negócio própria a proteger.

---

## 🏛️ Contratos (`ctr_`)

| Conversa | Código | Onde vive |
| :--- | :--- | :--- |
| Contrato | `Contract` | `contracts/domain/contract/` |
| Aditivo | `Amendment` | `contracts/domain/amendment/` |
| Documento (do contrato) | `Document` | `contracts/domain/document/` |
| Linha do tempo | `TimelineEntry` | `contracts/domain/timeline/` |

⚠️ **Existem dois `timeline/`** — um em `contracts`, outro em `financial`, e eles **não compartilham tipo**: o de contratos exporta `TimelineEntry`; o financeiro, `FinancialTimelineEntry`. São conceitos distintos e não se importam entre si — a linha do tempo de um contrato registra a vida contratual; a do financeiro, a do título. Ao citar, diga de qual módulo.

⚠️ Não existe um tipo chamado `Timeline`. A unidade é a **entrada** (`TimelineEntry`), não a linha inteira.

---

## 💰 Financeiro (`fin_`)

O módulo com mais vocabulário próprio, e onde a tradução mais engana.

| Conversa | Código | Onde vive |
| :--- | :--- | :--- |
| Título a pagar | `Payable` | `financial/domain/payable/` |
| Documento fiscal (nota, boleto) | `Document` | `financial/domain/document/` |
| Candidato a pagamento | `PayoutCandidate` | `financial/domain/payout/` |
| Conciliação | `Reconciliation` | `financial/domain/reconciliation/` |
| Resultado do retorno bancário | `ReturnOutcome` | `financial/domain/bank-return/` |
| Contrapartida esperada | `ExpectedCounterpart` | `financial/domain/expected-counterpart/` |
| Centro de custo | `CostCenter` | `financial/domain/cost-center/` |
| Categoria | `Category` | `financial/domain/category/` |

### Os termos que ficaram em português

Alguns conceitos bancários **não têm tradução honesta** e permaneceram em português no código. Não é inconsistência — é o oposto: traduzir "cedente" para *assignor* criaria um termo que ninguém do negócio reconhece e que não aparece em nenhum manual do banco.

| Termo | No código | Por quê |
| :--- | :--- | :--- |
| **Cedente** | `cedente` | é o titular da conta que emite a remessa; o nome vem do layout bancário |
| **Convênio** | `convenio` | número que o banco atribui ao contrato de cobrança/pagamento |

⚠️ **Convênio é dado real de cadastro.** Nunca escrever um número de convênio verdadeiro em *fixture*, *commit*, *issue* ou PR — os repositórios são públicos. O `tests/cleanup/bank-fixture-masking.test.ts` reserva `000000` e `999999` para teste e barra o resto.

---

## 🤝 Parceiros (`par_`)

| Conversa | Código | Onde vive |
| :--- | :--- | :--- |
| Ato | `Act` | `partners/domain/act/` |
| Colaborador | `Collaborator` | `partners/domain/collaborator/` |
| Financiador | `Financier` | `partners/domain/financier/` |
| Fornecedor | `Supplier` | `partners/domain/supplier/` |
| Município | `Municipality` | `partners/domain/geography/` |
| UF | `BrazilianState` | `partners/domain/geography/` |
| Código IBGE | `IbgeCode` | `partners/domain/geography/` |
| Perfil de usuário | `UserProfile` | `partners/domain/user-profile/` |

---

## 📊 Planos orçamentários (`bgp_`)

| Conversa | Código | Onde vive |
| :--- | :--- | :--- |
| Plano orçamentário | `BudgetPlan` | `budget-plans/domain/budget-plan/` |
| Resultado (realizado) | `BudgetResult` | `budget-plans/domain/budget-result/` |
| Estrutura de custo | `CostStructure` | `budget-plans/domain/cost-structure/` |

---

## 🧱 O vocabulário compartilhado

Vive em `src/shared/kernel/` e não pertence a módulo nenhum — é o que todos falam.

| Conversa | Código | Nota |
| :--- | :--- | :--- |
| Dinheiro | `Money` | inteiro em **centavos**, nunca ponto flutuante |
| Dinheiro não-zero | `NonZeroMoney` | tipo próprio: há operações em que zero é inválido por construção |
| Período | `Period` | decomposto em duas datas, não guardado como intervalo |
| Data (sem hora) | `PlainDate` | data de calendário, sem fuso |
| CPF / CNPJ | `Cpf` / `Cnpj` | **CNPJ aceita letras** desde 07/2026 — nunca assumir 14 dígitos |
| Referência a usuário | `UserRef` | ponteiro para identidade, sem carregar o usuário inteiro |

---

## ❌ Erros comuns de tradução

| Errado | Certo | Por quê |
| :--- | :--- | :--- |
| `modules/contratos/` | `modules/contracts/` | o módulo nunca teve nome em português |
| `modules/financeiro/` | `modules/financial/` | idem |
| `modules/<X>/contracts/` como fronteira | `modules/<X>/public-api/` | a fronteira de módulo é `public-api/`; `contracts` é o **nome de um módulo**, não o nome de uma camada |
| `modules/contracts/http/` | `modules/contracts/adapters/http/` | HTTP é um *adapter*, não uma camada de topo |
| `modules/<X>/cli/` | — | não existe: a CLI embutida foi retirada pelo ADR-0037 |

> [!IMPORTANT]
> A confusão entre `contracts` (módulo) e `contracts` (camada de fronteira) é real e já custou caro: a *skill* canônica de fronteira de módulo ensinou `modules/<X>/contracts/` por meses, contra o próprio `CLAUDE.md`, que manda `public-api/`. Quando a tradução `contratos → contracts` foi aplicada, o absurdo apareceu escrito: `modules/contracts/contracts/`.

---

## ➕ Como acrescentar um termo aqui

1. **Confirme no código antes de escrever — o nome da pasta não é o nome do tipo.** Esta página foi redigida assumindo que `payout/` exportava `Payout`, `bank-return/` exportava `BankReturn` e `timeline/` exportava `Timeline`. Nenhum existe: os nomes reais são `PayoutCandidate`, `ReturnOutcome` e `TimelineEntry`. `geography/` também não exporta `Geography` — exporta `Municipality`, `BrazilianState` e `IbgeCode`. **Quatro nomes deduzidos, quatro errados**, todos achados na conferência antes de publicar. Abra o arquivo e leia o `export type`.
2. **Registre as três colunas:** como se fala, como se escreve no código, onde vive.
3. **Se o termo ficou em português no código, diga por quê.** Sem a justificativa, o próximo leitor "corrige" e quebra.
4. **Não escreva contagem.** "Oito módulos" está aqui porque é estrutura estável; evite números que mudam sozinhos.
5. Depois de editar pela web, rode `pnpm run wiki:sync`.

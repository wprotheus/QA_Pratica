# DIO - PcD Tech Bradesco - Java & QA Developer

## Autor
🔸[wprotheus](https://github.com/wprotheus)

---

### O Dia a Dia de um QA: A Prática de Testes Manuais Funcionais

Atividade executada seguindo as orientações contidas no vídeo através do link pulicado na [Descrição do Desafio](https://web.dio.me/project/o-dia-a-dia-de-um-qa-a-pratica-de-testes-manuais-funcionais/learning/1c5d51f4-2853-49ea-bf4c-77ecd4cf5f5b).
<small><sup>Obs.: O link acima somente é acessado através de uma conta na plataforma DIO.</sup></small>

---

### Descrição do Desafio

> * Foi disponibilizado apenas os slides utilizados no vídeo, para o acompanhamento e desenvolvimento da atividade proposta.

> Bons estudos 😉

> ### Descrição em Informações

> Revisar conceitos úteis para testes manuais no mundo ágil, bem como compreender e praticar atividades relativas ao dia a dia de um QA, com foco em testes manuais funcionais.

> ***Jira | Confluence | Testes | QA***

> ---

## Projeto QA: Dia a Dia de um QA - Testes Manuais Funcionais

### Descrição da Atividade

Projeto com o objetivo de revisar conceitos de testes manuais em processos ágeis, assim como, compreender e praticar atividades relativas ao dia a dia de um QA, com o foco em testes manuais funcionais.

### Tecnologias Utilizadas
- **JIRA**
- **CONFLUENCE**
- **PLANNING POKER**
- **MERMAID**
- **HTML**

> ---

#### Fluxo de Trabalho

**Fluxo Geral:**
- Create → To Do → In Progress → Code Review → Ready for QA → In QA → Done
- Blocked: Dependências
- Reopened: Falha em QA

**Ciclo de Vida do Bug:**
- New → Assigned → Open → Fixed → Verified → Closed
- Reopened: Persiste
- Duplicate/Not a Bug: Fechar

### US1: Como cliente desejo adicionar itens ao carrinho para comprar facilmente

#### Mind-Map (Representação Textual)

                          ┌─────────────────────────────────────┐
                          │  ADICIONAR ITEM AO CARRINHO         │
                          │  (Épico: Carrinho de Compras)       │
                          └─────────────┬───────────────────────┘
                                        │
                                        │ Valor: Facilita compras rápidas
                                        │
                    ┌───────────────────▼───────────────────┐
                    │             NARRATIVA                 │
                    │ Como cliente, desejo adicionar        │
                    │ produtos ao carrinho para comprar     │
                    │ facilmente.                           │
                    └─────────────┬─────────────────────────┘
                                  │
                                  │ INVEST: Independente, Negociável,
                                  │ Valiosa, Estimável, Pequena, Testável
                                  │
                    ┌─────────────▼─────────────┐   ┌───────────────┐
                    │      CRITÉRIOS DE ACEITE  │   │   RISCOS      │
                    │ Given: Usuário logado     │   │ ┌──────────┐  │
                    │ When: Clica "Add to cart" │   │ │Estoque   │  │
                    │ Then: Item no carrinho,   │   │ │insuf.    │  │
                    │ total atualiza            │   │ │→ Erro    │  │
                    └─────────────┬─────────────┘   │ │amigável  │  │
                                  │                 │ └──────────┘  │
                                  │                 └───────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │       PRÉ-CONDICOES       │
                    │ - Usuário logado na loja  │
                    │ - Produto visível na tela │
                    └─────────────┬─────────────┘
                                  │
                                  │
                    ┌─────────────▼─────────────┐   ┌───────────────┐
                    │          PASSOS           │   │     DADOS     │
                    │ 1. Selecionar produto     │   │ - ID produto  │
                    │ 2. Clicar "Add to cart"   │   │ - Quantidade  │
                    │ 3. Verificar badge        │   │ - Preço unit. │
                    └─────────────┬─────────────┘   └───────────────┘
                                  │
                                  │
                                  ▼
                    ┌─────────────▼─────────────┐
                    │      PÓS-CONDICOES        │
                    │ - Carrinho atualizado     │
                    │ - Contador itens +1       │
                    │ - Subtotal recalculado    │
                    └───────────────────────────┘


##### Fluxo de Testes (Integração com Mind-Map)

- Entrada: Pré-condições + Dados
- Processo: Passos (Step-by-Step)
- Saída: Pós-condições + Validação (BDD)
- Exceções: Riscos → Reopened no JIRA

#### Mind-Map

```mermaid
  mindmap
  root((Add to Cart - SauceDemo))
    Valor
      Facilita compras
    Narrativa
      Como cliente
      Desejo adicionar itens
      Para comprar facilmente
    INVEST
      Independente
      Negociável
      Valiosa
      Estimável
      Pequena
      Testável
    Critérios Aceite
      Given: Logado em /inventory.html
      When: Clica "Add to cart"
      Then: Badge "1", botão "Remove"
    Pré-condições
      Logado
      Produto visível
    Passos
      Selecionar item
      Clicar botão
      Verificar badge
    Dados
      Item ID
      Preço
      Quantidade
    Pós-condições
      Carrinho +1
      Subtotal atualizado
    Riscos
      Estoque zero
      Erro exibido
```

#### Diagramme Gherkin BDD

```mermaid
sequenceDiagram
  participant U as Usuário
  participant S as Sistema (SauceDemo)
  participant C as Carrinho

  Note over U,S: Feature: Adicionar Item ao Carrinho
  Note over U,S: Scenario: Adição Bem-Sucedida

  U->>S: Given: Logado em /inventory.html
  S->>S: Produto "Sauce Labs Backpack" visível
  U->>S: When: Clica "Add to cart"
  S->>C: Adiciona item
  C-->>S: Item adicionado
  S->>U: Then: Badge carrinho "1"
  S->>U: Botão muda para "Remove from cart"
```

> ---

### US2: Como cliente desejo finalizar compra via checkout para pagamento rápido

#### Mind-Map (Representação Textual)

                    ┌─────────────────────────────────────┐
                    │  FINALIZAR COMPRA VIA CHECKOUT      │
                    │  (Épico: Processo de Pagamento)     │
                    └─────────────┬───────────────────────┘
                                  │
                                  │ Valor: Pagamento rápido/seguro
                                  │
                    ┌───────────────────▼───────────────────┐
                    │             NARRATIVA                 │
                    │ Como cliente, desejo finalizar        │
                    │ compra via checkout para pagamento    │
                    │ rápido.                               │
                    └─────────────┬─────────────────────────┘
                                  │
                                  │ INVEST: Independente, Negociável,
                                  │ Valiosa, Estimável, Pequena, Testável
                                  │
                    ┌─────────────▼──────────────┐   ┌───────────────┐
                    │      CRITÉRIOS DE ACEITE   │   │   RISCOS      │
                    │ Given: Itens no carrinho   │   │ ┌──────────┐  │
                    │ When: Preenche/ZIP,Finish  │   │ │Dados     │  │
                    │ Then: "Thank you!", esvazia│   │ │inválidos │  │
                    └─────────────┬──────────────┘   │ │→Validação│  │
                                  │                  │ │erro      │  │
                                  │                  │ └──────────┘  │
                                  │                  └───────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │       PRÉ-CONDICOES       │
                    │ - Usuário logado          │
                    │ - Carrinho com ≥1 item    │
                    └─────────────┬─────────────┘
                                  │
                                  │
                    ┌─────────────▼─────────────┐   ┌───────────────┐
                    │          PASSOS           │   │     DADOS     │
                    │ 1. Clicar "Checkout"      │   │ - First Name  │
                    │ 2. Preencher step-one     │   │ - Last Name   │
                    │ 3. Continue/Finish        │   │ - ZIP Code    │
                    └─────────────┬─────────────┘   └───────────────┘
                                  │
                                  │
                                  ▼
                    ┌─────────────▼─────────────┐
                    │      PÓS-CONDICOES        │
                    │ - Pedido confirmado       │
                    │ - Carrinho esvaziado      │
                    │ - Redireciona complete    │
                    └───────────────────────────┘


##### Fluxo de Testes (Integração com Mind-Map)

- Entrada: Pré-condições + Dados
- Processo: Passos (Step-by-Step)
- Saída: Pós-condições + Validação (BDD)
- Exceções: Riscos → Reopened no JIRA

#### Mind-Map

```mermaid
mindmap
  root((Finalizar Compra - Checkout - SauceDemo))
    Valor
      Pagamento rápido
    Narrativa
      Como cliente
      Desejo finalizar compra
      Via checkout para pagamento rápido
    INVEST
      Independente
      Negociável
      Valiosa
      Estimável
      Pequena
      Testável
    Critérios Aceite
      Given: Itens no carrinho em /cart.html
      When: Clica "Checkout", preenche nome/ZIP, "Finish"
      Then: "Thank you!" exibido
    Pré-condições
      Logado
      Carrinho não vazio
    Passos
      1. Clicar "Checkout"
      2. Preencher step-one
      3. Clicar "Continue"
      4. Clicar "Finish"
    Dados
      First Name
      Last Name
      ZIP Code
    Pós-condições
      Pedido confirmado
      Carrinho esvazia
    Riscos
      Dados inválidos
      Erro de validação
```

#### Diagramme Gherkin BDD

```mermaid
sequenceDiagram
  participant U as Usuário
  participant S as Sistema (SauceDemo)
  participant C as Carrinho

  Note over U,S: Feature: Checkout Sucesso
  Note over U,S: Scenario: Finalização Válida

  U->>S: Given: Itens no carrinho em /cart.html
  S->>C: Verificar itens
  C-->>S: Itens confirmados

  U->>S: When: Clica "Checkout"
  S->>S: Abre step-one
  U->>S: Preenche First/Last/ZIP, "Continue"
  S->>S: Mostra overview

  U->>S: When: Clica "Finish"
  S->>C: Processa pedido
  C-->>S: Pedido aprovado

  S->>U: Then: "Thank you for your order!"
  S->>U: Carrinho esvazia
  Note over U,S: Sucesso
```
> ---

*Observação:*

- ***Trabalho realizado com o intuito de praticar e estudar os conceitos de testes manuais funcionais vistos no módulo do referido curso. Portanto, tem a possibilidade de não estar totalmente correto em relação às boas práticas e padrões QA devido à minha experiência ainda estar em desenvolvimento na área de Quality Assurance.***


Perfeito! 🚀
Abaixo está um **projeto prático detalhado de Salesforce**, ideal para **iniciantes**, simulando um **cenário real de empresa**, exatamente no nível esperado para **Admin Júnior**.

---

# 🧩 Projeto Prático Salesforce

## **Empresa Fictícia: TechNova Solutions**

### 📌 Objetivo do Projeto

Configurar um ambiente Salesforce para:

* Gerenciar **vendas**
* Controlar **clientes**
* Atender **chamados de suporte**
* Automatizar processos
* Criar **relatórios e dashboards**

---

## 🔹 Cenário da Empresa

A **TechNova Solutions** vende **softwares B2B** e oferece **suporte técnico** aos clientes após a venda.

Ela precisa:

* Controlar leads e oportunidades
* Registrar clientes
* Acompanhar chamados
* Ter relatórios de desempenho

---

## 🔹 ETAPA 1 – Estrutura de Dados

### ✅ Objetos Padrão Utilizados

* **Account** (Empresa cliente)
* **Contact** (Pessoa de contato)
* **Lead** (Potenciais clientes)
* **Opportunity** (Vendas)
* **Case** (Suporte)

---

### ✅ Objeto Personalizado

**Objeto:** `Projeto__c`
Usado para acompanhar projetos pós-venda.

#### Campos do objeto Projeto:

* `Nome do Projeto` (Text)
* `Conta` (Lookup → Account)
* `Responsável` (Lookup → User)
* `Status` (Picklist):

  * Planejamento
  * Em andamento
  * Concluído
  * Cancelado
* `Data de Início` (Date)
* `Data de Término` (Date)
* `Valor do Projeto` (Currency)

---

## 🔹 ETAPA 2 – Relacionamentos

* Account → Contacts (padrão)
* Account → Opportunities (padrão)
* Account → Cases (padrão)
* Account → Projeto__c (Lookup)
* Contact → Case (padrão)

---

## 🔹 ETAPA 3 – Personalização da Interface

### 🎨 Page Layouts

* Layout de **Account** mostrando:

  * Oportunidades
  * Projetos
  * Cases
* Layout de **Projeto** com campos organizados por seções

---

### 🧭 App Personalizado

**Nome do App:** `TechNova CRM`

Inclua no app:

* Accounts
* Contacts
* Leads
* Opportunities
* Cases
* Projetos
* Relatórios
* Dashboards

---

## 🔹 ETAPA 4 – Segurança

### 👥 Perfis (usar perfis padrão)

* Sales User
* Support User

---

### 🔐 Permission Sets

1. **Sales_Access**

   * Acesso total a:

     * Leads
     * Opportunities
     * Accounts
     * Projetos

2. **Support_Access**

   * Acesso total a:

     * Cases
     * Contatos

---

### 🧩 Sharing Rule

* Projetos compartilhados com o time de vendas

---

## 🔹 ETAPA 5 – Automação

### ⚙️ Flow 1 – Automação de Projeto

**Tipo:** Record-Triggered Flow
**Quando:** Ao criar Projeto

**Regra:**

* Se `Valor do Projeto > 50.000`

  * Enviar email ao gerente
  * Status = Planejamento

---

### ⚙️ Flow 2 – Atendimento

**Tipo:** Record-Triggered Flow
**Objeto:** Case

**Regra:**

* Quando Case for criado:

  * Prioridade = Alta se Tipo = “Crítico”
  * Enviar email automático ao cliente

---

### 🚫 Validation Rule

No objeto **Projeto**:

* Data de Término **não pode ser menor** que Data de Início

---

## 🔹 ETAPA 6 – Relatórios

Crie os seguintes relatórios:

1. 📊 Oportunidades por Status
2. 📊 Projetos por Responsável
3. 📊 Cases por Prioridade
4. 📊 Receita Total por Conta

---

## 🔹 ETAPA 7 – Dashboard

### 📈 Dashboard: **Visão Geral TechNova**

Componentes:

* Gráfico de funil de vendas
* Casos por prioridade
* Receita mensal
* Projetos por status

---

## 🔹 ETAPA 8 – Dados de Teste

Crie:

* 5 Accounts
* 10 Contacts
* 8 Leads
* 6 Opportunities
* 5 Cases
* 4 Projetos

Use dados fictícios.

---

## 🔹 ETAPA 9 – Documentação (muito importante)

Crie um documento explicando:

* Objetivo do projeto
* Estrutura dos objetos
* Automação criada
* Relatórios
* Prints das telas principais

Isso pode virar **portfólio** 💼

---

## 🔹 ETAPA 10 – Entrega Final

Você deve ter:
✅ Org configurado
✅ Automação funcionando
✅ Relatórios e dashboard
✅ Documento explicativo

---

## ⭐ Diferencial (opcional)

* Criar **Record Types**
* Criar **Quick Actions**
* Criar **Email Templates**
* Criar **Flow com atualização em massa**

---

## 🎯 Resultado Esperado

Ao concluir este projeto, você será capaz de:

* Explicar Salesforce na prática
* Configurar um CRM completo
* Se candidatar a vagas **Admin Júnior**

---

Se quiser, posso:

* Criar **checklist de entrega**
* Montar **documento modelo de portfólio**
* Guiar **![passo a passo dentro do Salesforce](steps.md)**

É só dizer 👍

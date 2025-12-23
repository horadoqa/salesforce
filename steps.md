Perfeito 👍
A seguir está um **PASSO A PASSO COMPLETO dentro do Salesforce**, para você montar **todo o projeto TechNova Solutions**, **clicando exatamente onde precisa**.
(Guia nível **iniciante / Admin Júnior**)

---

# 🧭 PASSO A PASSO NO SALESFORCE

## Projeto TechNova Solutions

> **Pré-requisito:**
> Ter uma **Developer Edition** criada e estar no **Lightning Experience**

---

## 🔹 ETAPA 1 – Criar o App Personalizado

1. Clique na ⚙️ **Setup**
2. Vá em **App Manager**
3. Clique em **New Lightning App**
4. Nome do App:
   **TechNova CRM**
5. Avance mantendo padrão
6. Em **Navigation Items**, adicione:

   * Accounts
   * Contacts
   * Leads
   * Opportunities
   * Cases
   * Projetos
   * Reports
   * Dashboards
7. Salve e ative o app

---

## 🔹 ETAPA 2 – Criar Objeto Personalizado (Projeto)

1. Setup → **Object Manager**
2. Clique em **Create → Custom Object**
3. Preencha:

   * Label: **Projeto**
   * Plural Label: **Projetos**
   * Object Name: **Projeto**
4. Marque:

   * Allow Reports
   * Allow Activities
5. Salve

---

### ➕ Criar Campos do Objeto Projeto

Dentro do objeto **Projeto**:

#### 1️⃣ Campo Conta

* **Field Type:** Lookup Relationship
* Relacionado a: **Account**
* Label: Conta

#### 2️⃣ Campo Responsável

* **Field Type:** Lookup Relationship
* Relacionado a: **User**
* Label: Responsável

#### 3️⃣ Campo Status

* **Field Type:** Picklist
  Valores:
* Planejamento
* Em andamento
* Concluído
* Cancelado

#### 4️⃣ Campo Data de Início

* **Field Type:** Date

#### 5️⃣ Campo Data de Término

* **Field Type:** Date

#### 6️⃣ Campo Valor do Projeto

* **Field Type:** Currency

Adicione todos ao **Page Layout**.

---

## 🔹 ETAPA 3 – Page Layouts

### Projeto

1. Object Manager → Projeto → **Page Layouts**
2. Edite o layout padrão
3. Organize os campos em seções:

   * Informações Gerais
   * Datas
   * Financeiro
4. Salve

---

### Account

1. Object Manager → Account → **Page Layouts**
2. Edite o layout
3. Garanta que apareçam:

   * Opportunities
   * Cases
   * Projetos
4. Salve

---

## 🔹 ETAPA 4 – Segurança

### 🔐 Permission Sets

#### 1️⃣ Sales_Access

1. Setup → **Permission Sets**
2. New
3. Nome: **Sales_Access**
4. Object Settings → Projeto:

   * Read / Create / Edit
5. Faça o mesmo para:

   * Leads
   * Opportunities
   * Accounts

---

#### 2️⃣ Support_Access

* Acesso total a:

  * Cases
  * Contacts

---

## 🔹 ETAPA 5 – Validation Rule

1. Object Manager → Projeto
2. **Validation Rules → New**
3. Nome: **Validar_Datas**
4. Fórmula:

```
Data_de_Término__c < Data_de_Início__c
```

5. Mensagem de erro:

> A data de término não pode ser anterior à data de início.

6. Salve

---

## 🔹 ETAPA 6 – Automação com Flow

### ⚙️ Flow 1 – Projeto de Alto Valor

1. Setup → **Flows**
2. New Flow
3. **Record-Triggered Flow**
4. Objeto: **Projeto**
5. Trigger: **When record is created**
6. Condição:

   * Valor do Projeto > 50000
7. Ações:

   * Update Record → Status = Planejamento
   * Send Email (para gerente)
8. Salve e **Ative**

---

### ⚙️ Flow 2 – Atendimento (Cases)

1. New Flow → Record-Triggered
2. Objeto: **Case**
3. Quando criado
4. Se Tipo = Crítico:

   * Atualizar Prioridade para Alta
   * Enviar email ao cliente
5. Ative

---

## 🔹 ETAPA 7 – Relatórios

### Criar Relatórios

1. App Launcher → **Reports**
2. New Report

Crie:

* Opportunities by Stage
* Projetos por Responsável
* Cases por Priority
* Revenue by Account

Salve todos.

---

## 🔹 ETAPA 8 – Dashboard

1. App Launcher → **Dashboards**
2. New Dashboard
3. Nome: **Visão Geral TechNova**
4. Adicione:

   * Funil de vendas
   * Casos por prioridade
   * Projetos por status
   * Receita total

---

## 🔹 ETAPA 9 – Dados de Teste

Crie manualmente:

* 5 Accounts
* 10 Contacts
* 8 Leads
* 6 Opportunities
* 5 Cases
* 4 Projetos

Use nomes fictícios.

---

## 🔹 ETAPA 10 – Validação Final

✔️ Flows ativos
✔️ Relatórios funcionando
✔️ Dashboard atualizado
✔️ App navegável

---

## 🏁 Resultado Final

Você terá um **CRM funcional**, com:

* Vendas
* Suporte
* Automação
* Relatórios

Isso já é **nível Admin Júnior** 💼

---

Próximo passo posso:

* Fazer **![checklist de avaliação](./avaliacao.md)**
* Simular **perguntas de entrevista**
* Criar **documento de portfólio pronto**

É só dizer 😊
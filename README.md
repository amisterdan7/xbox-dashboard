
# 🎮 Painel de Vendas do Xbox Game Pass

Este projeto consiste em um **Dashboard interativo em Excel** para análise de vendas e assinaturas do serviço **Xbox Game Pass**. O objetivo é monitorar o desempenho, entender o comportamento dos assinantes e calcular receitas de diferentes planos e serviços adicionais.

---

## 📋 Sobre o Projeto
O dashboard consolida dados de assinantes para responder a perguntas estratégicas, oferecendo uma visão clara sobre:

- **Faturamento total e por tipo de plano** (Ultimate, Standard, Core).
- **Preferências de periodicidade** (Mensal, Trimestral, Anual).
- **Taxas de renovação automática**.
- **Adesão a serviços adicionais** (Season Passes do EA Play e Minecraft).

---

## 🗂️ Estrutura dos Dados
Os dados estão organizados em quatro abas no arquivo **xbox-dashboard.xlsx**:

### 1. 📂 Bases (Dados Brutos)
Contém o registro de cada venda/assinatura com as colunas:
- **Subscriber ID**: Identificador único.
- **Nome**: Nome do cliente.
- **Plano**: Ultimate, Standard ou Core.
- **Data de início**: Início da assinatura.
- **Renovação Automática**: Sim/Não.
- **Tipo de Assinatura**: Mensal, Trimestral, Anual.
- **Add-ons**: EA Play e Minecraft Season Pass + preços.
- **Financeiro**: Cupom aplicado e valor total.

### 2. 🧮 Cálculos (Análise)
Aba dedicada a tabelas dinâmicas e métricas:
- **Faturamento de Planos Anuais** (total agregado).
- **Comparativo por Renovação Automática**.
- **Desempenho por Tipo de Assinatura** (com foco em trimestral).
- **Receita de Add-ons** (EA Play e Minecraft).

### 3. 🎨 Ativos (Identidade Visual)
Paleta de cores e elementos visuais:
- **Xbox Color**: `#9BC848` / `#22C55E`
- **Menus**: `#2AE6B1` / `#5BF6A8`
- **Fundo/Neutros**: `#E8E6E9`

### 4. 📊 Dashboard (Visualização)
Interface final com KPIs e gráficos resumidos.
- **Status**: Dados atualizados até **23/12/2025**.

---

## 🚀 Instruções para Uso
1. **Abra o Arquivo**: Certifique-se de ter Microsoft Excel.
2. **Atualizar Dados**: Insira novas vendas na aba **Bases** mantendo a formatação.
3. **Atualizar Análises**: Clique em **Atualizar Tudo** no menu **Dados** para refletir mudanças.
4. **Navegação**: Use abas ou botões para alternar entre **Dashboard** e análises.

---

## 📝 Perguntas de Negócio Respondidas
- Qual o faturamento total da venda de planos anuais?
- Qual a quebra de faturamento entre assinaturas **com vs. sem renovação automática**?
- Qual o volume de receita gerado pelos **Season Passes (Minecraft e EA Play)**?

---

✅ **Projeto desenvolvido para fins de análise de dados e Business Intelligence.**

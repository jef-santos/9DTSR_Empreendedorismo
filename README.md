# 📢 Sistema de Recomendação de Comunicações

Este projeto é um **protótipo de intraempreendedorismo** que simula um sistema de recomendação para campanhas de CRM.  
O objetivo é sugerir **quais parceiros devem receber quais comunicações**, equilibrando personalização, frequência e custo.

---

## 🎯 Objetivos

- **Personalização**: garantir que cada parceiro receba campanhas mais relevantes.  
- **Controle de frequência**: limitar comunicações a **5 por semana** e **máx. 2 por dia**.  
- **Eficiência**: reduzir custos ao evitar disparos redundantes ou pouco engajadores.  

---

## 📂 Estrutura do Projeto

- **`notebook.ipynb`** → Notebook principal com a lógica do sistema.  
- **`bases/`** → Contém os arquivos CSV simulados:  
  - `campanhas.csv` → informações das campanhas planejadas.  
  - `engajamento.csv` → histórico de interação dos parceiros.  
  - `publico.csv` → base relacionando campanhas e parceiros elegíveis.  
- **`requirements.txt`** → Dependências do projeto.  
- **`README.md`** → Documentação do protótipo.  

---

## ⚙️ Lógica do Protótipo

O sistema utiliza 5 critérios principais, todos normalizados de **0 a 1**:

1. **Prioridade da frente de negócio**  
2. **Engajamento médio do parceiro**  
3. **Recência do último engajamento**  
4. **Tipo da campanha** (Cross-sell/Crise > Informacional/Melhoria)  
5. **Aleatoriedade** (para diversidade de seleção)  

O **score final** é calculado como a soma ponderada dos critérios.  
As regras de negócio são aplicadas em seguida:

- Máx. **5 campanhas por parceiro na semana**  
- Máx. **2 campanhas por parceiro no mesmo dia**

---

## 🛠️ Tecnologias

- [Python 3.12+](https://www.python.org/)  
- [pandas](https://pandas.pydata.org/)  
- [numpy](https://numpy.org/)  

---

## ▶️ Como Executar

1. Clone este repositório  
   ```bash
   git clone https://github.com/seu-repositorio.git
   cd seu-repositorio
   ```

2. Crie um ambiente virtual e instale as dependências
    ```
    python -m venv .venv
    source .venv/bin/activate  # Linux/Mac
    .venv\Scripts\activate     # Windows
    
    pip install -r requirements.txt
    ```

3. Abra o notebook
    ```
    jupyter notebook notebook.ipynb

    ```

## 📊 Resultados Esperados
- Tabela de comunicações selecionadas (até 5 por parceiro).
- Tabela de comunicações descartadas com motivo (ex.: limite semanal excedido).
- Resumos de distribuição por parceiro e por motivo de descarte.


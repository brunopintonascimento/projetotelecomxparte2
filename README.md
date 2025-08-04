# 🔮 Previsão de Evasão de Clientes (Churn) - Telecom X

Projeto desenvolvido como parte do Desafio **Telecom X - Parte 2**, utilizando técnicas de Machine Learning para prever clientes com risco de cancelamento (churn) em uma empresa de telecomunicações.

---

## 🎯 Objetivo

Construir modelos de classificação capazes de prever quais clientes estão propensos a deixar o serviço (churn), a partir de uma base de dados tratada previamente.

O projeto aplica os principais conceitos de:
- Pré-processamento de dados
- Feature engineering
- Encoding e normalização
- Treinamento de modelos supervisionados
- Avaliação de desempenho com métricas apropriadas

---

## 📊 Base de Dados

A base de dados foi fornecida pela plataforma da Alura e está no formato `.json`, contendo dados previamente tratados sobre os clientes da Telecom X.

📁 Fonte: [`TelecomX_Data.json`](https://raw.githubusercontent.com/alura-cursos/challenge2-data-science/main/TelecomX_Data.json)

---

## ⚙️ Tecnologias e Bibliotecas

- Python 3.10+
- Pandas
- NumPy
- Scikit-learn
- Google Colab (ambiente de desenvolvimento)

---

## 🧠 Modelos Utilizados

- `DummyClassifier` (baseline)
- `DecisionTreeClassifier`
- `RandomForestClassifier`

Cada modelo foi avaliado com as seguintes métricas:

- ✅ Acurácia
- ✅ Precisão
- ✅ Recall
- ✅ F1-Score

---

## 📈 Resultados

Os modelos foram comparados com base em suas métricas de desempenho nos dados de teste. O `RandomForestClassifier` apresentou os melhores resultados, com equilíbrio entre precisão e recall.
               Acurácia  Precisão  Recall  F1-Score
Dummy             0.734     0.000   0.000     0.000
Decision Tree     0.727     0.487   0.510     0.498
Random Forest     0.789     0.633   0.488     0.551

---

## 📌 Como executar

1. Acesse o [Google Colab](https://colab.research.google.com)
2. Cole ou importe o notebook com o código do projeto
3. Execute as células em ordem
4. Verifique os resultados e gráficos gerados

---

## ✍️ Contribuído por

**Bruno Nascimento**  
Projeto realizado durante o curso de Data Science da Alura.

---

## 🏁 Conclusão

Este projeto demonstra na prática como utilizar dados históricos e algoritmos de machine learning para prever comportamentos futuros e auxiliar em decisões estratégicas de negócio — como a retenção de clientes com maior risco de evasão.

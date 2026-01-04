\# YouTube Analytics com PySpark — Otimização e Consultas Avançadas



\## 📌 Visão Geral

Este projeto tem como objetivo aplicar técnicas avançadas de \*\*PySpark\*\* para análise, agregação, otimização de consultas e engenharia de dados em um cenário real de Big Data, utilizando dados públicos do YouTube.



O foco principal está em \*\*performance, boas práticas e otimização de consultas SQL no Spark\*\*, simulando situações comuns do mercado de dados.



---



\## 🧠 Objetivos do Projeto

\- Trabalhar com grandes volumes de dados em formato \*\*Parquet (Snappy)\*\*

\- Criar e consultar \*\*tabelas temporárias\*\* com Spark SQL

\- Otimizar \*\*joins\*\*, partições e planos de execução

\- Comparar abordagens com e sem otimização

\- Aplicar boas práticas de engenharia de dados em PySpark



---



\## 🛠️ Tecnologias Utilizadas

\- Python  

\- Apache Spark (PySpark)  

\- Spark SQL  

\- Google Colab  

\- Parquet / Snappy  

\- Git \& GitHub  



---



\## 📂 Estrutura do Projeto





---



\## ⚙️ Principais Etapas Desenvolvidas



\### 1️⃣ Leitura de Dados

\- Leitura de arquivos `.snappy.parquet`

\- Validação de esquemas e tipos de dados



\### 2️⃣ Spark SQL e Tabelas Temporárias

\- Criação de tabelas temporárias com `createOrReplaceTempView`

\- Consultas SQL utilizando `spark.sql()`



\### 3️⃣ Joins Otimizados

\- Join entre vídeos e comentários

\- Uso de `broadcast`, `repartition` e `coalesce`



\### 4️⃣ Análise de Performance

\- Uso do método `explain()` para análise do plano de execução

\- Redução de shuffle e melhoria de performance



\### 5️⃣ Persistência Otimizada

\- Escrita final no formato \*\*Parquet\*\*

\- Dados prontos para consumo analítico



---



\## 👤 Autor

\*\*Edivaldo Cavalcante\*\*  

Projeto desenvolvido como parte da formação \*\*Profissão: Analista de Dados\*\*, com foco em \*\*Big Data e PySpark\*\*.




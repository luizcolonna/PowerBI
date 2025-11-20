# 🌟 Desafio de Projeto Power BI: Modelagem Star Schema

---

Este projeto tem como objetivo principal demonstrar a criação de um **modelo Star Schema** no Power BI, utilizando uma única tabela `Financial Sample` como base. O processo envolve a transformação e a estruturação dos dados em tabelas de dimensão e tabelas de fato, otimizando-as para análise e relatórios.

## 🚀 O Desafio

O desafio consiste em pegar a tabela `Financial Sample` e reorganizá-la em um modelo Star Schema, criando as seguintes tabelas:

* **`Financials_origem` (Modo Oculto - Backup):** Uma cópia da tabela original para fins de backup e referência.
* **`D_Produtos`:** Contém informações detalhadas sobre os produtos, incluindo `ID_produto`, `Produto`, `Média de Unidades Vendidas`, `Médias do valor de vendas`, `Mediana do valor de vendas`, `Valor máximo de Venda` e `Valor mínimo de Venda`.
* **`D_Produtos_Detalhes`:** Detalhes adicionais dos produtos, como `ID_produtos`, `Discount Band`, `Sale Price`, `Units Sold` e `Manufactoring Price`.
* **`D_Descontos`:** Informações sobre descontos, incluindo `ID_produto`, `Discount` e `Discount Band`.
* **`D_Detalhes`:** Tabela de dimensão para informações que não foram contempladas nas demais tabelas de dimensão, fornecendo detalhes adicionais sobre as vendas (campos a serem verificados e incluídos).
* **`D_Calendário`:** Criada usando a função DAX `CALENDAR()`, fornecendo uma estrutura de datas para análise temporal.
* **`F_Vendas`:** A tabela de fatos, contendo métricas de vendas como `SK_ID`, `ID_Produto`, `Produto`, `Units Sold`, `Sales Price`, `Discount Band`, `Segment`, `Country`, `Salers`, `Profit` e `Date`.

## 🛠️ Processo de Construção

### 1. Carregamento e Preparação dos Dados

A tabela `Financial Sample` é carregada no Power BI. Uma cópia (`Financials_origem`) é criada e ocultada para servir como backup.

### 2. Criação das Tabelas de Dimensão e Fato

As tabelas de dimensão (`D_Produtos`, `D_Produtos_Detalhes`, `D_Descontos`, `D_Detalhes` e `D_Calendário`) e a tabela de fato (`F_Vendas`) são criadas a partir da tabela `Financial Sample`. Este processo envolve:

* **Seleção de Colunas:** Escolha das colunas relevantes para cada nova tabela.
* **Agrupamento de Informações:** Para a `D_Produtos`, as informações de médias, medianas e valores máximos/mínimos são construídas através de agrupamentos e agregações.
* **Criação de Colunas Condicionais:** Um "Índice de Produtos" pode ser construído usando lógica condicional para categorizar produtos.
* **Reorganização de Colunas:** As colunas em cada tabela são reorganizadas para melhor legibilidade e usabilidade.

### 3. Funções e Funcionalidades DAX

* **`CALENDAR()`:** Utilizada para criar a tabela de dimensão `D_Calendário`, permitindo análises baseadas em tempo.
* **Medidas e Colunas Calculadas:** Poderão ser criadas medidas e colunas calculadas adicionais para enriquecer a análise de vendas, como:
    * **Média de Unidades Vendidas:** `AVERAGEX(D_Produtos_Detalhes, D_Produtos_Detalhes[Units Sold])`
    * **Mediana do Valor de Vendas:** `MEDIANX(F_Vendas, F_Vendas[Sales Price])`
    * **Valor Máximo de Venda:** `MAXX(F_Vendas, F_Vendas[Sales Price])`
    * **Valor Mínimo de Venda:** `MINX(F_Vendas, F_Vendas[Sales Price])`
    * **Índice de Produtos:** Exemplo de coluna condicional:
        ```DAX
        Indice de Produtos = 
        IF(F_Vendas[Profit] > 0, "Lucrativo", "Não Lucrativo")
        ```

### 4. Construção do Diagrama Star Schema

Após a criação das tabelas, as relações são estabelecidas no modo de modelo do Power BI, formando o **diagrama Star Schema**. As tabelas de dimensão se conectam à tabela de fato, otimizando as consultas e o desempenho dos relatórios.

* **Relações:** As chaves primárias das tabelas de dimensão são relacionadas às chaves estrangeiras na tabela de fato (`F_Vendas`).

## 📊 Estrutura do Projeto

* `projeto_powerbi.pbix`: O arquivo principal do Power BI Desktop contendo o modelo de dados e os relatórios.
* `star_schema_diagram.png`: Uma imagem do diagrama Star Schema do projeto, mostrando as relações entre as tabelas.

## 🎯 Objetivos de Aprendizagem

Este projeto serve como um excelente exemplo de como:

* Transformar dados brutos em um modelo de dados estruturado e eficiente.
* Aplicar os princípios do Star Schema para otimização de desempenho.
* Utilizar funcionalidades do Power Query para modelagem e limpeza de dados.
* Empregar funções DAX para criar colunas calculadas e medidas que enriquecem a análise.

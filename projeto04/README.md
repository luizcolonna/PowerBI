# 📊 Modelagem Dimensional: Análise de Dados de Professores 👨‍🏫

## Objetivo

Este projeto tem como objetivo criar e apresentar um diagrama dimensional (Star Schema) para análise de dados de professores, com base em um diagrama relacional fornecido anteriormente. O foco principal é a análise de informações relacionadas aos professores, incluindo os cursos que ministram e os departamentos aos quais pertencem. 

## Foco da Análise: Professor 🎯

A tabela fato central do nosso modelo dimensional é a **`Fato_Professor`**. Ela agregará diversas métricas e dados que permitirão uma análise aprofundada sobre a atuação docente. As tabelas dimensão complementarão a tabela fato, fornecendo detalhes sobre os atributos relacionados aos professores, cursos, departamentos e tempo. 

**Observação:** Não foram incluídos dados sobre alunos nesta modelagem, conforme diretrizes anteriores. 🚫🧑‍🎓

## Tabelas do Modelo Dimensional 🗄️

Com base na imagem fornecida, o modelo dimensional é composto pelas seguintes tabelas:

### 1. Tabela Fato

* **`Fato_Professor`**: Esta é a tabela central do Star Schema. Ela contém as chaves estrangeiras para as tabelas dimensão e as métricas relevantes para a análise da atuação dos professores. 

    **Possíveis Métricas para a Tabela Fato (Exemplos):**
    * `QuantidadeDisciplinasMinistradas`: Número de disciplinas que um professor ministra. 
    * `QuantidadeCursosAssociados`: Contagem de cursos associados ao departamento do professor. 
    * `CargaHorariaTotal`: Carga horária total das disciplinas ministradas por um professor (se os dados permitirem). 
    * `ContagemProfessoresDepartamento`: Número de professores em um departamento em um dado período. 

### 2. Tabelas Dimensão

As tabelas dimensão fornecem os atributos descritivos que permitem fatiar e analisar os dados na tabela fato. 🧩

* **`Dim_Professor`**: Conterá os atributos detalhados sobre cada professor. 🧑‍🏫
    * **Possíveis Atributos:** `IdProfessor` (Chave Primária) , `NomeProfessor`, `SobrenomeProfessor`, `CpfProfessor` (se relevante e permitido), `StatusProfessor`.

* **`Dim_Departamento`**: Conterá os atributos detalhados sobre cada departamento. 🏢
    * **Possíveis Atributos:** `IdDepartamento` (Chave Primária) , `NomeDepartamento`, `Campus`.

* **`Dim_Curso`**: Conterá os atributos detalhados sobre cada curso. 📜
    * **Possíveis Atributos:** `IdCurso` (Chave Primária), `NomeCurso`.

* **`Dim_Disciplina`**: Conterá os atributos detalhados sobre cada disciplina. 📖
    * **Possíveis Atributos:** `IdDisciplina` (Chave Primária) , `NomeDisciplina`, `CargaHorariaDisciplina`.

* **`Dim_Tempo`**: Esta dimensão de tempo é crucial para análises temporais, compensando a ausência de datas diretas no modelo relacional original. ⏳
    * **Possíveis Atributos:**
        * `DataID` (Chave Primária) 
        * `DataCompleta` (AAAA-MM-DD) 
        * `Dia`
        * `Mes`
        * `Ano`
        * `Trimestre`
        * `SemanaDoAno`
        * `DiaDaSemana`
        * `NomeMes`
        * `AnoMes`
        * `Semestre`
        * `AnoFiscal`

    * **Exemplos de como `Dim_Tempo` pode ser associada à `Fato_Professor`:**
        * `DataOfertaDisciplinaID`: Referência à data em que uma disciplina foi oferecida. 
        * `DataInicioAtividadeID`: Data de início de alguma atividade do professor. 

## Diagrama Dimensional (Star Schema) 

Embora o diagrama visual do Star Schema não esteja diretamente presente, a estrutura indicada pelas tabelas `Fato_Professor` e as dimensões `Dim_Curso`, `Dim_Departamento`, `Dim_Disciplina`, `Dim_Professor` e `Dim_Tempo` confirma a implementação de um modelo em estrela. A `Fato_Professor` atuará como a tabela fato central, conectada diretamente a todas as tabelas dimensão através de chaves estrangeiras. 🔗

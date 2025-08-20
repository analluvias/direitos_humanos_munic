# 🇧🇷 Direitos Humanos nos Municípios Brasileiros: Uma Análise do Perfil dos Gestores e da Abrangência de suas Ações

---

## 🎯 Objetivo do Projeto

Este projeto realiza uma análise exploratória de dados da **Pesquisa de Informações Básicas Municipais (MUNIC)** do IBGE, com foco no suplemento de Direitos Humanos. O objetivo é traçar o perfil demográfico (etário, racial e de escolaridade) dos gestores responsáveis por estas políticas e quantificar as ações realizadas, comparando os achados entre municípios brasileiros de diferentes portes populacionais.

---

## 🛠️ Metodologia

A análise foi conduzida utilizando **Python** com o apoio das bibliotecas **`pandas`** para manipulação e tratamento dos dados e **`numpy`** para operações numéricas.

### 2.1. Fonte e Seleção dos Dados

* **Fonte:** Pesquisa de Informações Básicas Municipais (MUNIC - IBGE), suplemento de Direitos Humanos.
* **Recorte Geográfico:** A análise abrange todo o território nacional, com os municípios segmentados por porte populacional para permitir comparações estruturais.
* **Variáveis Selecionadas:**
    * `uf`, `região`
    * `faixa_populacional`
    * `sexo`, `idade`, `cor`
    * `escolaridade`
    * `caracterizacao_orgao_gestor`
    * Variáveis relacionadas aos tipos de ações (agregadas posteriormente).

### 2.2. Tratamento e Transformação dos Dados

Para viabilizar a análise, as seguintes transformações foram aplicadas:

1.  **Reclassificação da `faixa_populacional`:** As 7 faixas populacionais originais da MUNIC foram consolidadas em 4 categorias para otimizar a comparação:

    * **Classe 1:** Até 50.000 habitantes
    * **Classe 2:** 50.001 a 100.000 habitantes
    * **Classe 3:** 100.001 a 500.000 habitantes
    * **Classe 4:** Acima de 500.000 habitantes

2.  **Criação da Variável Ordinal `escolaridade_numerica`:** A variável categórica `escolaridade` foi convertida em uma variável numérica ordinal para possibilitar cálculos de média e outras métricas quantitativas.

    * `0`: Ensino fundamental incompleto
    * `1`: Ensino fundamental completo
    * `2`: Ensino médio incompleto
    * `3`: Ensino médio completo
    * `4`: Ensino superior incompleto
    * `5`: Ensino superior completo
    * `6`: Especialização
    * `7`: Mestrado
    * `8`: Doutorado

    *Observação: Registros com os valores `"Não informou"` e `"(**) Sem gestor"` foram removidos da análise para garantir a integridade dos dados.*

3.  **Agregação de Ações em `contabiliza_tipo_acao`:** Foi criada a variável `contabiliza_tipo_acao`, que representa a soma dos diferentes tipos de ações de direitos humanos realizadas pelo órgão gestor em cada município. O valor desta variável varia de **1** (mínimo) a **12** (máximo).

---

## 📊 Principais Resultados Encontrados

A análise dos dados revelou padrões importantes sobre a gestão de políticas de direitos humanos no Brasil:

1.  **Distribuição Geográfica de Gestores Indígenas:** A presença de gestores que se autodeclaram indígenas está geograficamente concentrada, sendo encontrados apenas em municípios localizados nas regiões **Norte e Nordeste**.

2.  **Escolaridade por Raça/Cor:** Gestores autodeclarados **indígenas apresentam a maior média de escolaridade** entre todos os grupos raciais, com exemplos de scores numéricos como **5,66** e **6,0** (equivalente a um perfil entre Superior Completo e Especialização).

3.  **Engajamento por Raça/Cor:** Em **todas as faixas populacionais**, a média de tipos de ações realizadas (`contabiliza_tipo_acao`) foi consistentemente **maior sob a gestão de profissionais que se autodeclaram negros**.

4.  **Idade dos Gestores e Porte Municipal:** Observa-se uma tendência de **gestores mais jovens atuando em municípios de pequeno porte** (até 50 mil habitantes), com uma exceção notável para órgãos que funcionam como secretarias conjuntas.

5.  **Relação entre Porte do Município e Volume de Ações:** Independentemente da estrutura do órgão gestor, os **municípios de grande porte (> 500 mil habitantes) concentram, em média, a maior quantidade de tipos de ações** em direitos humanos.

### ⭐ Destaque Principal

> Este foi o achado mais significativo do estudo. Ele sugere uma forte correlação entre a densidade populacional, a complexidade dos desafios sociais urbanos (como maior população em situação de rua, uso de substâncias e diversidade de conflitos) e a consequente necessidade de uma estrutura de políticas de direitos humanos mais abrangente e multifacetada. Cidades maiores não apenas demandam mais, mas parecem estruturar respostas mais diversificadas por parte do poder público.
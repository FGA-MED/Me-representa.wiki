## Sumário

[1. Introdução](#1-introdução)

[1.1. Contexto da Organização](#11-contexto-da-organização)

[1.2. Formulação do Problema](#12-formulação-do-problema)

[1.3. Objetivos do Projeto](#13-objetivos-do-projeto)

[1.4. Justificativas](#14-justificativas)

[2. Objetivos Estratégicos da Organização](#2-objetivos-estratégicos-da-organização)

[3. Fundamentação Teórica](#3-fundamentação-teórica)

[4. Processo de Medição](#4-processo-de-medição)

[4.1. Modelo de Processo](#41-modelo-de-processo)

[4.2. Descrição das atividades do processo](#42-descrição-das-atividades-do-processo)

[5. Cronograma](#5-cronograma)

[6. Plano de Medição](#6-plano-de-mediçao)

[7. Ferramentas](#7-ferramentas)

[8. Resultados esperados](#8-resultados-esperados)

[9. Referências Bibliográficas](#9-referências-bibliográficas)


## 1. Introdução

### 1.1. Contexto da Organização

A equipe de desenvolvimento do projeto Me Representa é constituída por alunos da FGA da disciplina de Gestão de Portfólios e Projetos (GPP) e Métodos de Desenvolvimento de Software (MDS). Para a entrega do produto de software ao usuário e para a apresentação do resultado para as disciplinas, a equipe possui quatro meses para desenvolver o projeto.

### 1.2. Formulação do Problema

Com a intenção de aplicar o conhecimento adquirido na disciplina de Medição e Análise de Software do curso de Engenharia de Software da Universidade de Brasília, em um contexto real de um projeto de desenvolvimento de software, foi selecionado o projeto das disciplinas de GPP e MDS “Me Representa”.  
Como as disciplinas exigem que o software possua algum critério de qualidade, a equipe de Medição deve construir um plano de medição para garantir o sucesso do projeto que esteja alinhado com as necessidades estratégicas do projeto de acordo com a equipe de GPP.  
Para isso, foram feitas reuniões entre a equipe de Medição com a equipe de GPP para a identificação do contexto do projeto e objetivos estratégicos, com intuito de desenvolver um plano de métricas apropriado utilizando a metodologia GQM.  


### 1.3. Objetivos do Projeto

#### 1.3.1 Objetivos Gerais

* Aplicar o processo de medição e análise em um projeto real da disciplina de GPP/MDS, visando fazer coleta e acompanhamento de métricas para servir como base de melhorias em seus processos de desenvolvimento assim como da qualidade do software.

#### 1.3.2 Objetivos Específicos

* Definir o que será medido e como serão realizadas as medições;    
* Realizar as medições;  
* Analisar os resultados;  
* Propor melhorias para a equipe de desenvolvimento a partir dos dados obtidos.  

### 1.4. Justificativas

A equipe do projeto de GPP e MDS está construindo um produto de software para uma cliente real, sob as demandas de práticas de engenharia de software exigidas pelas disciplinas. Para que seja entregue um produto de qualidade, é necessário que sejam colhidas e analisadas métricas relacionadas ao projeto em áreas vistas como relevantes ou problemáticas pela equipe.

## 2. Objetivos estratégicos da organização

O projeto desenvolvido pela equipe de GPP de MDS pretende ser continuado após o término da disciplina, por isso, é preciso que seja de fácil manutenção. Para o sucesso do projeto, é exigido pela disciplina uma cobertura de testes unitários de 90%, além da correta utilização dos rituais ágeis de metodologia de desenvolvimento de software.   
Também para que o projeto tenha sucesso, é necessário que a produtividade dos membros seja satisfatória, visto que o prazo para a entrega do produto é ao final da disciplina.

## 3. Fundamentação Teórica

A finalidade desse tópico é inserir um embasamento teórico e uma contextualização com relação a alguns pontos levantados e à importância das medições em um projeto de software. Ocorrerá com base nas seguintes questões:  
* O que é medição e análise?  
* Quais os principais objetivos da medição e análise?  
* Como se dá o processo de medição e análise?  
* O que é GQM?  
O papel da medição de software é quantificar alguns atributos de um produto ou de um processo de software. Comparando essas informações é possível tirar conclusões sobre a qualidade do software. Possibilitando mensurar se mudanças organizacionais – adoção de novas ferramentas, metodologias dentre outros – estão sendo positivas ou não para os processos de desenvolvimento da mesma.[4]  
Segundo Feitosa, o processo de Medição e Análise foi criada com a finalidade de desenvolver a manter a capacidade de medição das organizações com o objetivo de prover suporte à gerência, através do fornecimento de informações desde os estágios iniciais da melhoria de processos.   
Por muitas vezes a medição e análise de software faz parte do processo de controle de qualidade, onde os componentes de um sistema que são medidos e analisados separadamente e depois há uma comparação de métricas de acordo com os dados do projeto.  
Segundo Sommerville (2008) os principais estágios desse processo são:  
* Escolha das medições a serem feitas – Onde devem ser formuladas questões as quais as medições se destinam a responder e definir as medições importante para responder essas questões.
* Seleção dos componentes a serem avaliados – Onde nem todos os componentes precisam ser necessariamente avaliados.
* Medição de características dos componentes – Onde os componentes selecionados sao medidos e os valores e métricas sao computados.
* Identificação de medições anômalas – deve-se então procurar por valores incomuns para cada métrica pois eles sugerem a existência de problemas com o componentes que apresenta esses valores.
* Análise de componentes anômalos – Os componentes com valores anômalos devem ser examinados para constatar se a qualidade do componente está ou não comprometidos.  
O paradigma Goal Question Metric (GQM) foi desenvolvido por Basili e Weiss. O GQM levanta como necessidade o estabelecimento de um objetivo de medição explícita, é fundamentado no requisito de que a mensuração precisaria ser orientada a metas. Essa técnica que visa identificar métricas significativas para qualquer parte do processo de software tem a vantagem de identificar as métricas úteis e relevantes tanto quanto suporta análise e interpretação dos dados coletados.  
O GQM consiste em uma abordagem sistemática orientada a metas, atribuída em contextos de desenvolvimento de software para gerar um processo adequado e aplicável de medições e análises. É uma abordagem top-down (de cima para baixo), onde inicialmente é definido metas organizacionais de medições (Nível Conceitual), seguido de questões relevantes para a busca da solução das metas (Nível Operacional), e por fim pela definição das métricas que irão satisfazer as questões levantadas (Nível Quantitativo).  

## 4. Processo de Medição

### 4.1. Modelo de Processo

![Modelo de Processo](http://i64.tinypic.com/w858bs.png)

### 4.2. Descrição das atividades do processo

#### 4.2.1. Descrição das Atividades da Fase de Planejamento do Processo

| **Atividades** | **Descrição** | **Entradas** | **Saídas** | **Responsáveis** |
| :------: | :------------: | :--------: | :--------: | :--------: |
| Definir contexto da organização| Define o contexto e os limites do projeto |   | Documentação do contexto | Equipe |
| Identificar os objetivos estratégicos  | Identificar quais estratégias serão utilizadas durante o processo | Documento do contexto |  | Equipe  |
| Identificar e entender as necessidades | Identificar e entender as principais necessidades da organização | Informações repassadas pelo cliente | Necessidade do cliente | Equipe e GPP |
|Selecionar área de melhoria | Selecionar qual a área que precisa de melhoria  |  | Área a ser melhorada | Equipe e GPP |
| Criar projeto de medição | Cria um projeto de medição baseado em todas as atividades até aqui. | | Projeto de Medição | Equipe |--

#### 4.2.2. Descrição das Atividades da Fase de Definição do Processo

| **Atividades** | **Descrição** | **Entradas** | **Saídas** | **Responsáveis** |
| :------: | :------------: | :--------: | :--------: | :--------: |
|  Definir os objetivos de medição. |   Definir os objetivos (goals) de medição do gqm. | Projeto de medição | Plano de medição| Equipe |
|  Definir as questões de medição. | Definir as questões de medição do gqm a partir dos objetivos. | Projeto de medição | Plano de medição | Equipe  |
|  Definir as métricas de medição. | Definir as métricas de medição do gqm a partir das questões.| Projeto de medição| Plano de medição| Equipe |
|Definir plano de coleta e de análise | Definir qual será o plano usado para a coleta e análise desses dados. | |Plano de análise de dados e Plano de coleta de dados | Equipe |
| Identificar ferramentas para a coleta de dados | Identificar quais serão as ferramentas usadas para coletar os resultados e métricas | | Lista de ferramentas | Equipe |
|   Entrevista com os membros do projeto | Entrevistar os membros do projeto de gpp | | Entrevistas | Equipe e GPP |

#### 4.2.3. Descrição das Atividades da Fase de Coleta de Dados do Processo

| **Atividades** | **Descrição** | **Entradas** | **Saídas** | **Responsáveis** |
| :------: | :------------: | :--------: | :--------: | :--------: |
|  Realizar as medições. | Com o plano de coleta de dados e o plano de medição, as medições são feitas. | Plano de coleta de dados e plano de medição.| Relatório de medições | Equipe |

#### 4.2.4. Descrição das Atividades da Fase de Interpretação de Dados do Processo

| **Atividades** | **Descrição** | **Entradas** | **Saídas** | **Responsáveis** |
| :------: | :------------: | :--------: | :--------: | :--------: |
| Analisar dados coletados | Após coletar os dados, eles são analisados. | Relatório de medições e plano de análise de dados. | Relatório de resultados das medições. | Equipe |
| Associar os resultados à cada objeto de medição. | Os resultados obtidos pela análise de dados são associados ao objetos de medição.|  |  | Equipe  |
| Analisar efetividade do processo de medição. | Com os resultados e a análise é feita uma segunda análise sobre a efetividade do processo. | | | Equipe |
| Identificar as melhorias | É verificado se existem melhorias. | | | Equipe |
| Propor melhorias a organização. | Após a identificação das melhorias, elas são propostas para a equipe de GPP. | Melhorias Identificadas | | Equipe e GPP |

## 5. Cronograma

Nosso cronograma tem por objetivo orientar todo o processo de implantação e execução do plano de medição. As atividades aqui presentes estão pautadas no tempo de execução e no prazo em que deverão ser entregues. Este cronograma pode vir a sofrer alterações durante o processo, sendo que, as partes envolvidas deverão ser comunicadas e participar da validação das alterações.  
É de suma importância para o processo de medição que o cronograma seja seguido por ambas as partes. Este artefato deve ser usado como mecanismo de gerenciamento do processo como um todo.  

| **Atividade** | **Duração** | **Início** | **Fim** | **Recursos** |
| :------: | :------------: | :--------: | :--------: | :--------: |
| **Planejamento** |
| Definir contexto da organização  | 1d | 05/09 | 05/09 | Equipe |
| Identificar os objetivos estratégicos da organização  | 1d | 05/09 | 05/09 | Equipe |
| Identificar e entender as necessidades | 1d | 07/09 | 07/09 | Equipe |
| Selecionar área de melhoria | 1d | 07/09 | 07/09 | Equipe |
| Criar projeto de medição | 4d | 07/09 | 11/09 | Equipe |
| **Definição** |
| Entrevista com os membros do projeto | 1d | 18~22/09 | 18~22/09 | Equipe |
| Definir os objetivos de medição | 2d | 12/09 | 14/09 | Equipe |
| Definir as questões de medição. | 3d | 14/09 | 17/09 | Diego e Lucas |
| Definir as métricas de medição. | 3d | 14/09 | 17/09 | Diego e Lucas |
| Definir plano de coleta e de análise | 2d | 17/09 | 19/09 | Equipe |
| Identificar ferramentas para a coleta de dados | 1d | 17/09 | 17/09 | Equipe |
| **Coleta dos dados** |
| Realizar medições  | 30d | 02/10 | 02/11 | Equipe |
| **Interpretação dos dados** |
| Analisar dados coletados  | 7d | 02/11 | 09/11 | Equipe |
| Associar resultados a cada objeto de medição | 3d | 10/11 | 12/11 | Equipe |
| Analisar a efetividade do processo de medição | 3d | 13/11 | 15/11 | Equipe |
| Identificar melhorias | 1d | 16/11 | 16/11 | Equipe |
| Propor melhorias | 1d | 17/11 | 17/11 | Equipe |

## 6. Plano de Medição

O plano de medição será definido em um artefato a parte deste. Ele pode ser acessado [aqui](https://github.com/FGA-MED/Me-representa/wiki/Plano-de-medição)

## 7. Ferramentas

As métricas de código possui duas categorias, a análise estática e a análise dinâmica.  A análise estática é feita sem realizar a execução do código, como por exemplo teste. A análise dinâmica, no entanto, requer a execução do código que está sendo medido.  
Conservar um ambiente de testes e integração contínua, é indispensável para todo e qualquer projeto de software. Garantir a qualidade e manter a produtividade com o foco em um entregável que agregue valor para o produto e livre de possíveis erros é de suma importância para o cliente.   

### 7.1 Travis

O Travis possui integração com o Github, uma vez configurado, a cada commit um build é lançado pelo Travis de forma automática. Também conhecido como integração contínua, o processo de executar o build e testes a cada commit.  
Planejamos usar o Travis para a realização de testes unitários no projeto Me Representa.  

### 7.2 Code Climate 

O Code Climate foi criado por Bryan Helmkamp, bastante conhecido por contribuições em vários projetos open source, incluindo o próprio Rails.  
O Code Climate funciona de maneira muito simples, após o cadastro do projeto público ou privado do Github na plataforma ele vai iniciar a verificá-lo até gerar um nota que vai de zero a quatro.  
Planejamos usar o Code Climate para analisar estaticamente a qualidade do código, onde será visto a complexidade ciclomática e a duplicidade de código.   

## 8. Resultados esperados

Espera-se que as informações obtidas através da aplicação deste plano de medição sejam úteis para que a equipe do projeto Me Representa. Um maior entendimento desta equipe com relação ao seu processo de desenvolvimento e ao software sendo criado poderá ser obtido.  
Além disso, os dados gerados também poderão servir para auxiliar em futuras melhorias com o objetivo de melhorar a qualidade de processos e produtos tanto do time do projeto quanto do de Medição.  

## 9. Referências bibliográficas

[[1] Cyclomatic complexity](https://docs.codeclimate.com/v1.0/docs/cyclomatic-complexity)  
[[2] Duplication](https://docs.codeclimate.com/docs/duplication)  
[[3] Como medir qualidade de código?](http://agiletesters.com.br/topic/320/devqa-como-medir-qualidade-de-c%C3%B3digo)  
[4] SOMMERVILLE, Ian. *Engenharia de Software*: 8 ed. Rio de janeiro: Prentice-Hall, 2008.  
[[5] FEITOSA, Cibele Maria de Ataíde Cavalcante. *Definição de Um Processo de Medição e Análise com Base nos Requisitos do CMMI*. Recife, 2004](http://repositorio.ufpe.br/bitstream/handle/123456789/2480/arquivo4662_1.pdf?sequence=1&isAllowed=y). Acesso em: 17 de setembro de 2017 às 23:45.  
[[6] VON WANGANHEIM, Christiane Gresse. *Utilização do GQM no Desenvolvimento de Software*. Porto Alegre, 2000.] (http://www.casi.xpg.com.br/IDSI/Gqm.PDF). Acesso em: 17 de setembro de 2017 às 23:40.  
[[7] Configurando Travis CI para um projeto com GhostDriver e Gradle](http://stefanteixeira.com.br/2014/09/01/configurando-travis-ci-para-um-projeto-com-ghostdriver-e-gradle/)  
[[8] Integração Contínua com Travis-CI](https://www.mrprompt.com.br/2016/03/26/integracao-continua-travis-ci/)  
[[9] Deciphering Ruby Code Metrics] (http://blog.codeclimate.com/blog/2013/08/07/deciphering-ruby-code-metrics/)  
[[10] CodeClimate, Qualidade de Código e os Rubistas Sádicos] (http://www.akitaonrails.com/2014/01/30/codeclimate-qualidade-de-codigo-e-os-rubistas-sadicos)  

# Plano de Medição

# Sumário

[1. Objetivos de Medição](#1-objetivos-de-medição)

[1.1. Objetivo 1](#11-objetivo-1)

[1.2. Objetivo 2](#12-objetivo-2)

[1.3. Objetivo 3](#13-objetivo-3)

[2. Modelo de Processos Medidos](#2-modelo-de-processos-medidos)

[2.1. Processo 1 - Processo de Desenvolvimento Ágil do Projeto](#21-objetivo-1)

[2.2. Processo 2 - Subprocesso Desenvolvimento em Pares](#22-objetivo-2)

[3. Abstraction Sheet](#3-abstraction-sheet)

[3.1. Objetivo 1](#31-objetivo-1)

[3.2. Objetivo 2](#32-objetivo-2)

[3.3. Objetivo 3](#33-objetivo-3)

[4. Questões de Medição](#4-questões-de-medição)

[4.1. Objetivo 1](#41-objetivo-1)

[4.2. Objetivo 2](#42-objetivo-2)

[4.3. Objetivo 3](#43-objetivo-3)

[5. Métricas](#5-métricas)

[5.1. Métricas do objetivo 1](#51-métricas-do-objetivo-1)

[5.2. Métricas do objetivo 2](#52-métricas-do-objetivo-2)

[5.3. Métricas do objetivo 3](#53-métricas-do-objetivo-3)


## 1. Objetivos de Medição

### 1.1. Objetivo 1

<table>
<tr>
  <th>Analisar</th>
  <td>O código de software</td>
</tr>
<tr>
  <th>Para o propósito de </th>
  <td>Controlar e melhorar</td>
</tr>
<tr>
  <th>Com respeito </th>
  <td> À manutenibilidade e confiabilidade</td>
</tr>
<tr>
  <th>Sob o ponto de vista de</th>
  <td>Da equipe do projeto</td>
</tr>
<tr>
  <th>No contexto</th>
  <td>Do projeto Me Representa</td>
</tr>
</table>

### 1.2. Objetivo 2

<table>
<tr>
  <th>Analisar</th>
  <td>A equipe de desenvolvimento</td>
</tr>
<tr>
  <th>Para o propósito de </th>
  <td>Entender, controlar, monitorar e prever</td>
</tr>
<tr>
  <th>Com respeito </th>
  <td> À produtividade</td>
</tr>
<tr>
  <th>Sob o ponto de vista de</th>
  <td>Do gerente da equipe</td>
</tr>
<tr>
  <th>No contexto</th>
  <td>Do projeto Me Representa</td>
</tr>
</table>

### 1.3. Objetivo 3

<table>
<tr>
  <th>Analisar</th>
  <td>O processo de desenvolvimento</td>
</tr>
<tr>
  <th>Para o propósito de </th>
  <td>Entender e controlar</td>
</tr>
<tr>
  <th>Com respeito </th>
  <td> À realização dos rituais ágeis</td>
</tr>
<tr>
  <th>Sob o ponto de vista de</th>
  <td>Do gerente da equipe</td>
</tr>
<tr>
  <th>No contexto</th>
  <td>Do projeto Me Representa</td>
</tr>
</table>

## 2. Modelo de Processos Medidos

Nesta seção estão descritos os modelos de processos do projeto que têm relação com os objetivos de medição que foram descritos acima.

### 2.1. Processo 1 - Processo de Desenvolvimento Ágil do Projeto

![Processo 1](http://i63.tinypic.com/6qfz0l.png)

Esse processo representa o desenvolvimento do projeto, identificando os rituais ágeis a serem seguidos.

### 2.2. Processo 2 - Subprocesso Desenvolvimento em Pares

![Processo 2](http://i64.tinypic.com/2ela2a8.png)

Esse processo representa o desenvolvimento em pares e a submissão do código para a ferramenta de Integração Contínua.

## 3. Abstraction Sheet

### 3.1. Objetivo 1

<table>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.** O código é de fácil manutenção?</li>
<li>**Q2.** Como o código está em relação a complexidade ciclomática e duplicação de código?</li>
<li>**Q3.** Qual a taxa de cobertura de testes unitários?</li>

<ol>
</td>
  <td colspan="3">
<ol>
<li>**Tempo:** O tempo restante para a entrega do produto.</li>
<li>**Boas práticas:** O uso de boas práticas no desenvolvimento do software.</li>

</ol>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.** Espera-se que o código seja manutenível a ponto de outros desenvolvedores poderem dar continuidade ao projeto.</li>
<li>**Q2.** Espera-se que a complexidade ciclomática esteja entre 1 e 2 e que não ocorra muita duplicação de código.</li>
<li>**Q3.** Espera-se que a taxa de cobertura de testes unitário seja de 90%.</li>

</ol>
</td>
  <td colspan="3">
<ol>
<li>**Tempo:** A qualidade do produto pode ser deixada de lado pela falta de tempo para entrega final.
</li>
<li>**Boas práticas:** A falta de uso de boas práticas pode levar ao desenvolvimento de um software de difícil manutenção.
</li>

</ol>
</td>
</tr>
</table>

### 3.2. Objetivo 2

<table>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.** A equipe de desenvolvimento está sendo produtiva?</li>
<li>**Q2.** Quanto tempo cada membro da equipe disponibiliza para desenvolvimento?</li>
<li>**Q3.** Existe discrepância entre a quantidade de pontos de sprint realizada entre os membros?</li>

<ol>
</td>
  <td colspan="3">
<ol>
<li>**Conhecimento técnico:**  A diferença de conhecimento técnico entre os membros de desenvolvimento.</li>
<li>**Motivação:** A falta de motivação de algum membro.</li>

</ol>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.** Espera-se que a equipe seja produtiva o suficiente para entregar o produto no final do projeto.</li>
<li>**Q2.** Espera-se que cada membro dedique 10 horas semanais ao projeto.</li>
<li>**Q3.** Espera-se que não haja discrepância de conhecimento, produtividade e pontos realizados por sprint entre os membro.</li>

</ol>
</td>
  <td colspan="3">
<ol>
<li>**Conhecimento técnico:**  Se a equipe não possuir conhecimento técnico alinhado: `Aumento do tempo de desenvolvimento.`
`Redução do número de pontos de sprint entregues.`

</li>
<li>**Motivação:**  Se a equipe ou algum membro não estiver motivado:
`Não cumprimento das horas semanais.`
`Falta de produtividade durante o desenvolvimento.`</li>

</ol>
</td>
</tr>
</table>

### 3.3. Objetivo 3

<table>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.**  O processo de desenvolvimento ágil está sendo realizado corretamente?</li>
<li>**Q2.** É feito o planejamento, a retrospectiva e a revisão da sprint?</li>
<li>**Q3.** Ocorre daily meeting com todos os membros?</li>

<ol>
</td>
  <td colspan="3">
<ol>
<li>**Equipe do projeto:**  A equipe do projeto deve estar motivada e disponível para a realização das práticas ágeis.</li>

</ol>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>**Q1.** Espera-se que o processo ágil esteja sendo seguido à risca.</li>
<li>**Q2.** Espera-se que em toda sprint seja feito planejamento, retrospectiva e revisão da sprint.</li>
<li>**Q3.** Espera-se que seja realizado daily meeting cinco vezes na semana com a presença de todos os membros.</li>

</ol>
</td>
  <td colspan="3">
<ol>
<li>**Equipe do projeto:**  Se a equipe do projeto não estiver motivada e disponível:
`Não comparecimento de algum membro à alguma reunião.`
`Não realização de algum dos rituais ágeis.`

</li>

</ol>
</td>
</tr>
</table>

## 4. Questões de Medição

A partir da definição dos objetivos e das informações levantadas pelas planilhas de abstração (abstraction sheets), foi possível abstrair as questões a serem respondidas pelas medições que serão realizadas.
Abaixo estão os objetivos por extenso junto comas respectivas questões.


### 4.1. Objetivo 1

**O1:** Analisar o produto de software com o propósito de controlar a manutenibilidade e confiabilidade sob o ponto de vista da equipe do projeto no contexto do projeto Me Representa.

`O1Q1: Existe duplicidade de código?`

`O1Q2: Como está a complexidade ciclomática do código?`

`O1Q3: O quanto do código segue a folha de estilo?`		

`O1Q4: Qual a taxa de cobertura de testes unitários?`



### 4.2. Objetivo 2

**O2:** Analisar a equipe de desenvolvimento com o propósito de entender, controlar e monitorar a produtividade sob o ponto de vista do gerente da equipe no contexto do projeto Me Representa.

`O2Q1: Quantas horas por semana a equipe dedica ao desenvolvimento do software?`

`O2Q2: Qual a produtividade da equipe por sprint?`

`O2Q3: Qual a discrepância entre as pontuações dos pares da equipe por sprint?`

### 4.3. Objetivo 3

**O3:** Analisar o processo de desenvolvimento com o propósito de entender e controlar a realização dos rituais ágeis sob o ponto de vista do gerente da equipe no contexto do projeto Me Representa.

`O3Q1: A cada semana é feito o planejamento, a retrospectiva e a revisão da sprint?`

`O3Q2: Quantas vezes por semana é feita a daily meeting e qual a média de presentes por reunião?`

## 5. Métricas

### 5.1. Métricas do objetivo 1

#### O1Q1M1 - Indicador de código duplicado:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Identificar se foram encontrados códigos duplicados com massa de duplicidade similar ou idêntica.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`X = Y`
      onde
      Y = Massa de duplicidade de código
</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Racional.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td>**Procedimento:** A contagem é realizada de forma automática pela ferramenta Code Climate.</td>
</tr>
<tr>
  <th>Análise</th>
  <td>**Procedimento:** Coletar o valor fornecido pela ferramenta e comparar com a meta.
A massa de duplicidade entre trechos do código deve ser menor que a meta. Acima disso, é necessário que o time revise o trecho para analisar a necessidade de refatoração.
</td>
</tr>
<tr>
  <th>Meta</th>
  <td>**Aceitável:**
A massa de duplicidade entre trechos do código deve ser menor que 40 para JavaScript e menor que 32 para Python.
</td>
</tr>
</table>

#### O1Q2M1 - Indicador de complexidade ciclomática do código:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Realizar a contagem da complexidade ciclomática do código avaliando a quantidade de decisões em trechos de código.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`X = Y`
      onde
      Y = Número de caminhos independentes possíveis que percorrem  um algoritmo.
</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Ordinal.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td>**Procedimento:**  A contagem é realizada de forma automática pela ferramenta Code Climate.</td>
</tr>
<tr>
  <th>Análise</th>
  <td>**Procedimento:** Coletar o valor fornecido pela ferramenta e verificar se está de acordo com a meta:
<li>`Medida a ser tomada se o valor for até o aceitável:
Manter as práticas de desenvolvimento a fim de evitar que a complexidade dos métodos cresça.`
<li>`Medida a ser tomada se o valor for maior que a meta: Direcionar atenção da equipe para a complexidade do código e criar pendências e tarefas de refatoração.`

</td>
</tr>
<tr>
  <th>Meta</th>
  <td>**Aceitável:**
  <li>`Valor aceitável: Abaixo de 25`
  <li>`Valor alarmante: Maior ou igual a 25`
</td>
</tr>
</table>

#### O1Q3M1 - Indicador de conformidade do código a folha de estilo:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Identificar a porcentagem do código que está em conformidade com a folha de estilo definida pelo grupo.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`P = (C / T) * 100`

onde
P = porcentagem,
C = porcentagem de linhas que estão em conformidade e
T  = número total de linhas que deveriam estar em conformidade.
</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Ordinal.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td>**Procedimento:**  A contagem será feita pela ferramenta codeclimate, que vai analisar o código em python baseado na folha de estilo pep8.</td>
</tr>
<tr>
  <th>Análise</th>
  <td>**Procedimento:** Coletar o valor fornecido pela ferramenta e compará-lo com a meta definida.
<li>Medida a ser tomada caso o valor obtido seja maior ou igual a meta (caso positivo):
`Continuar construindo o código baseado na folha de estilo.`
<li>Medida a ser tomada caso o valor obtido seja menor do que a meta (caso negativo):
`Procurar pelas partes do código que não se adequam a folha de estilo e corrigi-las, a fim de se obter o valor estipulado como meta.`
</td>
</tr>
<tr>
  <th>Meta</th>
  <td>**Aceitável:**
  <li>`Valor ótimo: Entre 81% e 100%`
  <li>`Valor aceitável: Entre de 51% e 80%`
  <li>`Valor alarmante: Menor ou igual a 50%`
</td>
</tr>
</table>


#### O1Q4M1 - Indicador da taxa de cobertura de teste unitários:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Identificar a porcentagem do código a qual foram realizados testes unitários.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`P = (M/T) * 100`,
sendo
P a porcentagem,
M o número de métodos feitos e
T o número de métodos testados.

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Ordinal.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td>**Procedimento:** A contagem será feita pela ferramenta Travis CI. </td>
</tr>
<tr>
  <th>Análise</th>
  <td>**Procedimento:** Coletar o valor fornecido pela ferramenta e compará-lo com a meta definida.
<li>Medida a ser tomada caso o valor obtido seja maior ou igual a meta (caso positivo):
`Continuar desenvolvendo testes para os blocos de códigos desenvolvidos, a fim de manter a cobertura igual ou maior do que a estipulada.`
<li>Medida a ser tomada caso o valor obtido seja menor do que a meta (caso negativo):
`Procurar pelas partes do código que não possuem testes unitários e desenvolvê-los, a fim de obter a cobertura de testes unitários previamente estipulada.`

</td>
</tr>
<tr>
  <th>Meta</th>
  <td>**Aceitável:**
  <li>`Valor ótimo: Acima de 90%`
  <li>`Valor aceitável: Entre de 70% e 90%`
  <li>`Valor alarmante: Menor 70%`
</td>
</tr>
</table>


### 5.2. Métricas do objetivo 2

#### O2Q1M1 - Horas por semana  dedicadas pela equipe para o projeto:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Verificar quantas horas por semana a equipe dedica ao desenvolvimento do software.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`M = (T1 + T2 + … + TN)  /  N`

onde:
M = Média de horas trabalhadas pela equipe na semana,
TN = Quantidade de horas dedicadas por um determinado membro da equipe ao projeto naquela semana e
N = Total de membros da equipe

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Racional.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo
<li>Quando: Ao final de cada sprint.
<li>Procedimento: Cada membro da equipe de desenvolvimento deverá colocar, semanalmente, quantas horas trabalhou no projeto na semana. </td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Equipe de Medição de Análise.
<li>Procedimento: Coletar as informações fornecidas e verificar qual foi a média de horas dedicadas pelos membros da equipe ao projeto.
</table>

#### O2Q2M1 - Velocity da equipe por sprint:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Determinar quantos pontos de histórias de usuário a equipe de desenvolvimento consegue entregar por sprint.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`PE = (P1 + P2 + … + PN)`

onde:
PE = Pontos entregues na sprint e
PN = Pontos que cada história de usuário entregue vale

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Ordinal.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo
<li>Quando: Ao final de cada sprint
<li>Procedimento: Anotar em uma planilha quantos pontos de histórias de usuário foram entregues na sprint.</td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Equipe de Medição de Análise.
<li>Procedimento: Coletar as informações obtidas e então analisar se houve avanço ou retrocesso na quantidade de pontos entregues quando comparado às sprints anteriores.</td>
</table>

#### O2Q3M1 - Média e desvio-padrão da pontuação entregue pelos pares na sprint:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Verificar qual está sendo a média de pontos entregues pelos pares de pair programming a cada sprint e qual a diferença entre as pontuações deles.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td><li>`M = (P1 + P2 + … + PN) / N`;
<li>`DP = ((P1 - M) + (P2 - M) + … + (PN - M)) / N`

onde:
M = Média de pontos entregues pelos pares na sprint,
PN = Quantidade de pontos entregue por um determinado par durante a sprint,
N = Total de pares na sprint e
DP = Desvio padrão da pontuação entregue pelos pares na sprint

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Absoluta.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo.
<li>Quando: Ao final de cada sprint.
<li>Procedimento: Será anotado em uma planilha quais foram os pares e quantos pontos eles entregaram durante a sprint.</td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Equipe de Medição de Análise.
<li>Procedimento: Coletar as informações fornecidas. Com os dados em mãos, calcular a média das pontuações dos pares utilizando a primeira fórmula e em seguida o desvio padrão para a sprint utilizando a segunda.</td>
</table>


### 5.3. Métricas do objetivo 3

#### O3Q1M1 - Controle dos rituais ágeis da sprint:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Verificar se estão sendo feitos o planejamento, a retrospectiva e a revisão em cada sprint.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td><li>`P = sim/não`
<li>`T = sim/não`
<li>`R = sim/não`</li>

onde
P = se o planejamento foi feito em uma determinada sprint,
T = se a retrospectiva foi feita em uma determinada sprint e
R = se a revisão foi feita em uma determinada sprint


</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Absoluta.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo.
<li>Quando: Ao final de cada sprint.
<li>Procedimento: Será anotado em um checklist quais foram os rituais realizados.</td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Equipe de Medição de Análise.
<li>Procedimento: Coletar as informações fornecidas e verificar se todos os rituais foram realizados.</td>
</table>

#### O3Q2M1 - Frequência de daily meeting:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Medir quantas daily meetings foram feitas no período de uma semana.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`F = N`

onde
N = o número de vezes que as Daily meeting são feitas no período de uma semana

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Absoluta.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo.
<li>Quando: Ao final de cada daily meeting.
<li>Procedimento: Anotar em qual dias da semana foram feitas as daily meetings.</td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Equipe de Medição de Análise
<li>Procedimento: Será somado a quantidade total de daily meetings ocorridas. Depois será somado o número total de semanas decorridas. Dividindo o número total de daily meetings pelo número total de semanas teremos a média de daily meetings por semana.</td>
</table>

#### O3Q2M2 - Quantidade de presentes nas reuniões:

<table>
<tr>
  <th>Objetivo da Medição</th>
  <td>Verificar quantos membros da equipe participam em cada daily meeting.</td>
</tr>
<tr>
  <th>Fórmula</th>
  <td>`M = Q/N`

onde
Q = é a soma da quantidade de integrantes presentes em todas as reuniões e
N = é o número de reuniões ocorridas

</td>
</tr>
<tr>
  <th>Escala de Medição</th>
  <td>Absoluta.</td>
</tr>
<tr>
  <th>Coleta</th>
  <td><li>Responsável: Ricardo
<li>Procedimento: Ao final de cada daily meeting será coletado o número de pessoas que participaram</td>
</tr>
<tr>
  <th>Análise</th>
  <td><li>Responsável: Será somado a quantidade total de membros presentes em cada daily meeting. Depois será somado o número total de daily meetings. Dividindo o número total de membros presentes pelo número total de daily meetings teremos a média do número de membros por daily meeting</td>
</table>

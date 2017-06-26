# Sumário
1. <a href="#Introdução">Introdução</a>
2. <a href="#ICS">ICS</a>
3. <a href="#Checklist">Checklist</a>
4. <a href="#Conformidade dos artefatos">Conformidade dos artefatos</a>
5. <a href="#Revisões de código em pares">Revisões de código em pares</a>
6. <a href="#Resultados do GQM">Resultados do GQM</a>


# 1. Introdução

Este relatório tem como objetivo apresentar o projeto para a realização de revisões estáticas na perspectiva da disciplina de Verificação e Validação de Software. Para isso, serão apresentados as considerações iniciais acerca do contexto geral do problema e o que a equipe planeja executar para a resolução do mesmo. Todo o processo de planejamento e elaboração será apresentado neste documento.

### Contexto

Para a aplicação das técnicas de verificação e validação aprendidas em sala de aula, vamos utilizar um projeto de software em desenvolvimento na disciplina de Desenho de Software, da Universidade de Brasília, que tem como objetivo desenvolver um Software cujo maior valor está contido no seu código.

Na disciplina de Desenho de Software o principal objetivo é aplicar os padrões de Softwares na aplicação em desenvolvimento. Sendo assim, é de imensa importância acompanhar a aplicação dos padrões no projeto, o que envolve vários níveis da organização: desde os documentos gerados até ao próprio código desenvolvido.

### Problema

E, para que os padrões de software sejam integralmente aplicadas é necessária bastante organização, pois deve ser pensado uma maneira razoável para encaixar um padrão ao contexto em que está sendo utilizado no software. Sendo assim, aplicar os padrões de software acaba ficando um pouco mais complicado, exigindo uma melhor sistematização.

# 2. ICS - Inspeção Colaborativa de Software

A ferramenta ICS, conforme definido no T1, foi utilizada como uma metodologia a se seguir no que diz respeito à revisão técnica, devido ao fato de se tratar de uma ferramenta dos anos 90’ e não possuir uma implementação atual. As revisões possuem dois revisores designados e um responsável pela revisão, está, sendo feita no Github em forma de Pull Request.

![](http://imgur.com/4LE7mRo.jpg)

![](http://imgur.com/ZEGvxMf.jpg)

# 3. Checklist

# 4. Conformidade dos artefatos

Segundo Pressman, a qualidade de software é definida como “conformidade com requisitos funcionais e de desempenho explicitamente declarados, normas de desenvolvimento explicitamente documentadas e características implícitas, que são esperadas em todo software desenvolvido profissionalmente”. Dessa forma, tendo como referência o backlog de histórias de usuário e o sistema em funcionamento, realizou-se uma análise de conformidade entre as duas partes supracitadas. 

Abaixo consta uma tabela com as histórias de usuário, suas respectivas descrições, critérios de aceitação e se o critério de aceitação é cumprido na implementação, isto é, no código-fonte da aplicação.

![](http://imgur.com/K6NJk3G.jpg)

![](http://imgur.com/zxM5SRj.jpg)

![](http://imgur.com/GK2tznZ.jpg)

![](http://imgur.com/oJFeNH4.jpg)

# 5. Revisões de código em pares

# 6. Resultado do GQM

Conforme descrito no T1, feito anteriormente, foi utilizado a abordagem Goal-Question-Metric (GQM) para verificar alguns aspectos do projeto que está sendo analisado. Abaixo, estão descritos os itens da abordagem GQM, de forma simplificada, que foram utilizados na avaliação.

#### Objetivos de Produto
O1: Acompanhar a aplicação dos padrões de desenho de software no produto desenvolvido pela equipe da disciplina de Desenho de Software.
O2: Verificar a documentação desenvolvida pela equipe da disciplina de Desenho de Software.
 
#### Questões
* Para o objetivo O1:
Q01: Os padrões apresentados em sala de aula estão sendo aplicados no projeto?
Q02: Os padrões estão sendo aplicados de maneira correta?
* Para o objetivo O2:
Q01: Os documentos pré determinados já foram ou estão sendo desenvolvidos?
Q02: Os documentos estão de acordo com o produto em desenvolvimento?
 
#### Métricas
* M01 -  Proporção de padrões usados corretamente

Questões respondidas:
O1Q01
O1Q02

Objetivo:
Verificar o uso dos padrões de desenho de software apresentados em sala.

Indicador:
PTT = Padrões usados corretamente / Padrões adotados.
Resultado - Medição 1:
Padrões adotados: 5
Padrões adotados corretamente: 4
Proporção de padrões usados corretamente: 4/5 = 0,8 = 80%
 
* M02 - 
Questões respondidas:
O2Q01
Objetivo:
Verificar se os documentos estão sendo ou foram elaborados.
Indicador:
DC = Número de documentos esperados não desenvolvidos. Onde DC é um número inteiro.
Resultado - Medição 1:
 
 
M03 - 
Questões respondidas:
O2Q02
Objetivo:
Verificar se os documentos desenvolvidos estão de acordo com o código que está sendo gerado.
Indicador:
DC = Número de documentos desatualizados. Onde DC é um número inteiro.
Resultado - Medição 1:

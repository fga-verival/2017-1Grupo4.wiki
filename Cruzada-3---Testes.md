# Sumário
1. <a href="#Objetivo">Objetivo</a>
1. <a href="#Descricao">Descrição</a>
1. <a href="#EspecificacaoUC">Especificação de Caso de Uso</a>
1. <a href="#NaoFuncionais">Requisitos Não-Funcionais</a>
1. <a href="#Mensagens">Mensagens</a>
1. <a href="#Estrategia">Estratégia de Testes</a>
1. <a href="#Roteiro">Roteiro de Testes</a>

<a name="Objetivo"></a>
## 1. Objetivo
O objetivo desse trabalho é testar a funcionalidade de 'Manter lista de questões' do trabalho que está sendo desenvolvido na matéria de Técnicas de Programação. O aplicativo de chama TeamBasedLearningApp.

Esse teste deverá descrever:
* O requisito da funcionalidade a ser testada
* Quais os focos de qualidade que são importantes de serem testados na
funcionalidade
* A estratégia de testes adotada pelo grupo com os níveis, objetivos, técnicas e
ambientes de testes a serem usados, além de como será feito o acompanhamento
dos testes a serem executados.
* O roteiro dos testes a serem feitos contendo a lista dos casos de testes identificados

<a name="Descricao"></a>
## 2. Descrição do Software escolhido

A aprendizagem baseada em equipe é uma estratégia de ensino de aprendizagem colaborativa que se concentra em um ciclo de três passos: preparação; Garantia de preparação da turma e exercício centrado na aplicação.

No primeiro passo, os alunos devem completar os materiais preparatórios antes de uma aula, que podem ser artigos, textos, imagens e muitos outros. No segundo passo, os alunos devem fazer duas provas, teste de garantia de prontidão individual (IRAT) e teste de segurança Readiness. Finalmente, o último passo é tudo sobre grupo de alunos usando os conhecimentos adquiridos para resolver um problema ou desafio e chegar a um consenso para escolher a melhor solução das opções disponíveis.

O Administrador(Professor) deste projeto está aplicando esta metodologia em suas aulas, "Medição e análise" e "Requisitos de Software". Para alcançar o sucesso ou ajudar a aplicação da metodologia, o administrador precisa de uma solução de software que simplifique o passo dois do TBL.

#### 2.1 Conteúdo do Software

A solução de software que será desenvolvida concentra-se no segundo passo do TBL. Isso significa que está focado em simplificar IRAT e RAT e fornecer maneiras para o administrador(Professor) medir o desempenho das turmas e gerenciá-las também.

#### 2.2 Funcionalidade escolhida

O administrador criará novas listas de exercícios, adicionará novas perguntas para cada lista, irá fazer gerência de disponibilidade das listas e verificará as estatísticas de cada lista. A maior grupo de usuários, os alunos, poderá responder as listas disponíveis em dois modos diferentes: individual e colaborativo (em grupo).

<a name="EspecificacaoUC"></a>
## 3. Especificação de Caso de Uso

### 3.1 Manter nova lista 
###### 1. Descrição
Este Caso de uso tem como objetivo criar, deletar, editar de uma nova lista de exercícios .

###### 2. Atores
- Administrador

###### 3. Pré-condição
O administrador deverá estar logado no sistema.

###### 4. Fluxo de Eventos 

- **Fluxo Principal**

1 -  O administrador clica no campo de banco de listas de exercícios.

2 -  O sistema irá mostrar as listas já criadas

3 - O administrador será redirecionado para o banco de listas, onde serão apresentadas as seguintes opções:

        3.1 - Criar uma nova lista de exercícios [FA01]
        3.2 - Atualizar/Editar dados de uma lista de exercícios [FA02]
        3.2 - Excluir uma lista de exercícios [FA03]

- **Fluxo Alternativo**

###### [FA01] - Criar uma nova lista de exercícios

###### [FA02] - Atualizar/Editar dados de uma lista de exercícios

###### [FA03] - Excluir uma lista de exercícios


### 3.2 Gerenciar disponibilidade de uma lista
###### 1. Descrição
Este caso de uso tem como objetivo alterar a disponibilidade de uma lista para que os alunos possam respondê-la.
###### 2. Atores
- Administrador
###### 3. Pré-condição
- O administrador deverá estar logado no sistema.
- A lista deverá estar criada.
###### 4. Fluxo de Eventos 

- **Fluxo Principal**

1 -  O administrador clica no campo de banco de listas de exercícios.

2 -  O sistema irá mostrar as listas já criadas

3 - O administrador clica em Atualizar/Editar dados de uma lista de exercícios

4 - O administrador é redirecionado para a pagina de edição da lista

5 - O administrador altera a lista para "disponível", e então ele pode:

        5.1 - Salvar a alteração da lista de exercícios [FA01]
        5.2 - Cancelar a alteração da lista de exercícios [FA02]

- **Fluxo Alternativo**

###### [FA01] - Salvar a alteração da lista de exercícios

###### [FA02] - Cancelar a alteração da lista de exercícios

- **Fluxo de Exceção**

### 3.3 Verificar as estatísticas de uma lista de exercícios
###### 1. Descrição
Este caso de uso tem como objetivo disponibilizar os dados estatísticos das listas de exercícios já respondidas pelos alunos, a fim de que os mesmos sejam avaliados.
###### 2. Atores
- Administrador
###### 3. Pré-condição
- O administrador deverá estar logado no sistema.
- A lista deverá estar criada e respondida pelos alunos.

###### 4. Fluxo de Eventos 

- **Fluxo Principal**

1 -  O administrador, já logado, clica no campo de banco de listas de exercícios.

2 -  O sistema irá mostrar as listas já criadas e respondidas

3 - O administrador clica em estatísticas de uma lista de exercícios

4 - O administrador é redirecionado para a página de visualização de estatísticas da lista

- **Fluxo Alternativo**

Não há fluxos alternativos

<a name="NaoFuncionais"></a>
## 4. Requisitos Não-Funcionais
#### RNF 01 - Usabilidade
* A aplicação deverá possuir um design responsivo;
* A administrador deverá ser capaz de manipular lista de questões após não mais que 30 minutos de orientação.

#### RNF 02 - Compatibilidade
* A aplicação deverá ser compatível com todos os sistemas operacionais mobile (iOS, Android, Windows Phone), e também com browser's Google Chrome, Mozilla e Explorer.

#### RNF 03 - Integridade/Segurança
* Apenas usuários classificados como "Professor" possuirão acesso como administrador para manipular listas de questões, tais como: adicionar, remover, corrigir pontuação;

#### RNF 04 - Disponibilidade
* A aplicação deverá estar disponível 99.8% do tempo no período de segundas-feiras às sextas-feiras entre 06h a 00h; e durante finais de semana, a porcentagem de disponibilidade deverá ser de 98%, independente do horário.

#### RNF 05 - Volume de Utilização
* A aplicação deverá suportar, no máximo, 150 usuários simultâneos com degradação de de desempenho de 7% em qualquer operação.

<a name="Mensagens"></a>
## 5. Mensagens
#### Exclusão: 
* Assim que o administrador selecionar a opção de excluir uma lista de exercício, deverá aparecer a mensagem "Você realmente deseja apagar essa lista?"

#### Edição:
* Quando o administrador editar alguma lista de exercícios, deverá aparecer a mensagem "Você deseja salvar as modificações feitas?"

<a name="Estrategia"></a>
## 6. Estratégia de Testes

### 6.1 Níveis de Testes

- Teste de Unidade: têm	como objetivo verificar	o menor	elemento testável de um	software.	

- Teste de Aceitação: consiste	em elaborar os	casos	de testes não somente para demonstrar que os requisitos foram satisfeitos, mas também para avaliar	o quão satisfeitos eles	foram.

### 6.2 Tipos de Testes

- Testes funcionais: testes destinados	a validar as funções do	produto	ou componente de software conforme as especificações de requisitos funcionais.	

- Teste unitário: testa um componente isolado ou classe do sistema.

- Teste de volume: testa o comportamento do sistema operando com o volume “normal”  de dados  e transações envolvendo o banco de dados durante um longo período de tempo

### 6.3 Técnicas usadas

- Caixa branca: avalia todo o conteúdo do programa sendo testado

- Caixa preta: valida se o software atende aos requisitos externos sem levar em conta os caminhos de execução tomados para atender cada requisito

### 6.4 Ferramentas

### 6.5 Ambiente de Testes

### 6.6 Produtos gerados

- Roteiro de Testes: documento que será gerado com base nas especificações de caso de uso.

- Resultado de Teste: documento que será gerado com os resultados da execução de cada roteiro de teste.

<a name="Roteiro"></a>
## 7. Roteiro de testes

ID|x|
-----|------|
Descrição|x|
Objetivo|x|
Requisito|x|
Foco de Qualidade|x|
Nível|x|
Técnica|x|
Ambiente|x|
Papéis Responsáveis|x|
Pré-Condições|x|
Procedimento|x|
Resultado Esperado|x|
Status|x|
Descrição do Defeito ou Falha|x|
Ponto no Ciclo de Vida que deve ser executado|x|

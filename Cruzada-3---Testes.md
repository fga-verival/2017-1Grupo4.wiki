# Sumário
1. <a href="#Objetivo">Objetivo</a>
1. <a href="#Descricao">Descrição</a>
1. <a href="#EspecificacaoUC">Especificação de Caso de Uso</a>
1. <a href="#NaoFuncionais">Requisitos Não-Funcionais</a>
1. <a href="#Mensagens">Mensagens</a>
1. <a href="#Estrategia">Estratégia de Testes</a>
1. <a href="#Regras">Regras de negócio</a>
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

### 2.1 Conteúdo do Software

A solução de software que será desenvolvida concentra-se no segundo passo do TBL. Isso significa que está focado em simplificar IRAT e RAT e fornecer maneiras para o administrador(Professor) medir o desempenho das turmas e gerenciá-las também.

### 2.2 Funcionalidade escolhida

O administrador criará novas listas de exercícios, adicionará novas perguntas para cada lista, irá fazer gerência de disponibilidade das listas e verificará as estatísticas de cada lista. A maior grupo de usuários, os alunos, poderá responder as listas disponíveis em dois modos diferentes: individual e colaborativo (em grupo).

<a name="EspecificacaoUC"></a>
## 3. Especificação de Caso de Uso

### 3.1 Manter nova lista 
#### 1. Descrição
Este Caso de uso tem como objetivo criar, deletar, editar de uma nova lista de exercícios.

#### 2. Atores
- Administrador

#### 3. Pré-condição
O administrador deverá estar logado no sistema.

#### 4. Fluxo de Eventos 

- **Fluxo Principal**

1. O administrador clica no campo de listas de exercícios.

1. O sistema irá mostrar as listas já criadas

1. O administrador será redirecionado para o banco de listas, onde serão apresentadas as seguintes opções:

    1. Criar uma nova lista de exercícios [FA01]
    1. Atualizar/Editar dados de uma lista de exercícios [FA02]
    1. Excluir uma lista de exercícios [FA03]

1. O caso de uso é finalizado.


- **Fluxo Alternativo**

#### [FA01] - Criar uma nova lista de exercícios
A partir do passo 3:
FA01.1 - O sistema irá apresentar um formulário com as informações: Título da Lista, Descrição da lista, Matéria associada, Disponibilidade da lista, Questões da Lista.

FA01.2 - O ator irá preencher os campos necessários para a criação da lista.

FA01.3 - O ator irá concluir a criação da lista ao clicar em "Criar Lista". Pode entrar no fluxo de exceção FE01.1.

FA01.4 - O sistema salva as informações preenchidas e retorna ao passo 3 do fluxo básico.


#### [FA02] - Atualizar/Editar dados de uma lista de exercícios

A partir do passo 3:

FA02.1 - O sistema irá apresentar um formulário com as informações: Título da Lista, Descrição da lista, Matéria associada, Disponibilidade da lista, Questões da Lista. Essas informações já estarão preenchidas, onde será capaz editá-las.

FA02.2 - O ator irá editar as informações que deseja.

FA02.3 - O ator irá confirmar as alterações ao clicar em "Salvar Lista". Fluxo de exceção E1.

FA02.4 - O sistema salva as informações preenchidas e retorna ao passo 3 do fluxo básico.


#### [FA03] - Excluir uma lista de exercícios

A partir do passo 3:

FA03.1 - O ator irá escolher uma das listas apresentadas e excluí-la ao clicar no ícone de "Excluir".

FA03.2 - O sistema irá apresentar a mensagem de confirmação M01. Fluxo de exceção FE02.

FA03.3 - O ator confirma a mensagem.

FA03.4 - O sistema irá excluir a lista do banco de dados.

FA03.5 - O caso de uso retorna para o passo 3 do fluxo básico.


- **Fluxo de Exceção**

**(FE01) Campos obrigatórios:**

Nos passos F01.4, F02.3:

FE01.1 - O sistema verifica que existem campos obrigatórios para a criação da lista que ainda não foram preenchidos.

FE01.2 - O sistema retorna uma mensagem de aviso ao ator do caso de uso.

FE01.3 - O caso de uso retorna ao passo F01.2, F02.2 (Erro) ou F01.4,F02.4 (Sucesso).

**(FE02) Cancelar exclusão:**

No passo FA03.2:

FE02.1 - O ator rejeita a mensagem de confirmação de exclusão M01.

FE02.2 - O caso de uso retorna para o passo 3 do fluxo básico.


### 3.2 Gerenciar disponibilidade de uma lista
#### 1. Descrição
Este caso de uso tem como objetivo alterar a disponibilidade de uma lista para que os alunos possam respondê-la.
#### 2. Atores
- Administrador
#### 3. Pré-condição
- O administrador deverá estar logado no sistema.
- A lista deverá estar criada.
#### 4. Fluxo de Eventos 

- **Fluxo Principal**
1 -  O administrador clica no campo de banco de listas de exercícios.

2 -  O sistema irá mostrar as listas já criadas e, no rodapé, conterá um botão do tipo 

3 - O administrador clica no botão para mudar a lista de indisponível para disponível ou vice-versa.

4 - O administrador altera a lista para "disponível", e então ele pode:

5 - A lista é salva automaticamente após o clique do administrador.

- **Fluxo Alternativo**

Não há fluxos alternativos

- **Fluxo de Exceção**

Não há fluxos de exceção

### 3.3 Verificar as estatísticas de uma lista de exercícios
### 1. Descrição
Este caso de uso tem como objetivo disponibilizar os dados estatísticos das listas de exercícios já respondidas pelos alunos, a fim de que os mesmos sejam avaliados.
#### 2. Atores
- Administrador
#### 3. Pré-condição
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
### RNF 01 - Usabilidade
* A aplicação deverá possuir um design responsivo;
* A administrador deverá ser capaz de manipular lista de questões após não mais que 30 minutos de orientação.

### RNF 02 - Compatibilidade
* A aplicação deverá ser compatível com todos os sistemas operacionais mobile (iOS, Android, Windows Phone), e também com browser's Google Chrome, Mozilla e Explorer. A base dos navegadores é a mesma não importando o sistema operacional, portanto os testes em navegadores serão mais focados nos mesmos.

### RNF 03 - Integridade/Segurança
* Apenas usuários classificados como "Professor" possuirão acesso como administrador para manipular listas de questões, tais como: adicionar, remover, corrigir pontuação;

### RNF 04 - Disponibilidade
* A aplicação deverá estar disponível 99.8% do tempo no período de segundas-feiras às sextas-feiras entre 06h a 00h; e durante finais de semana, a porcentagem de disponibilidade deverá ser de 98%, independente do horário.

### RNF 05 - Volume de Utilização
* A aplicação deverá suportar, no máximo, 150 usuários simultâneos com degradação de de desempenho de 7% em qualquer operação. Para esta proporção utilizaremos um indicador com várias métricas de desempenho de ferramentas utilizadas na aplicação, as métricas envolvidas serão: Diferença do consumo da CPU causada pelos processos da aplicação, tempo médio de inserção e consulta no banco de dados, latência do servidor e média dos tempos das transações: tempos de requisição e resposta, esses valores são calculados em estado ótimo: menos de 10 usuários simultâneos e em estado de stress: 150 usuários simultâneos. A partir deste valor será calculado a razão entre a métrica calculada em estado de stress e a métrica anterior subtraindo um e multiplicando por 100 para obter a porcentagem:

![Indicador de desempenho](http://i63.tinypic.com/1y1wrr.gif)

*MS* = Métricas no estado de stress
*MN* = Métricas em estado normal

Este valor é tolerável até -7%, é importante ressaltar que *MS* e *MN* é a soma de todas as métricas anteriormente citadas.

<a name="Mensagens"></a>
## 5. Mensagens
### Exclusão: 
M01 - Assim que o administrador selecionar a opção de excluir uma lista de exercício, deverá aparecer a mensagem "Você realmente deseja apagar essa lista?"

### Edição:
M02 -  Quando o administrador editar alguma lista de exercícios, deverá aparecer a mensagem "Você deseja salvar as modificações feitas?"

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
As ferramentas que deverão ser escolhidas, devem possuir suporte à tecnologia de base do sistema, Javascript. Além disso, as ferramentas devem possuir suporte aos frameworks que estão sendo utilizados no sistema: React, Redux, Meteor.

Assim, as ferramentas aqui descritas estão de acordo com o framework base do sistema, Meteor. Logo, são ferramentas já utilizadas e com suporte claramente documentado.

Ferramenta|Descrição|
----------|---------|
Mocha|Roda os testes Javascript|
Chai|Biblioteca de verificação dos _asserts_, que funciona juntamente com o Mocha|
Xolvio Cleaner|Faz a limpeza dos dados do banco, quando necessário|
DBurles Factory|Cria dados falsos para serem testados, como uma _factory_|
Faker|Cria dados falsos que são comuns em diversos aplicativos, como email ou textos|
Hwillson Stub-Collections|Faz o _mock_ dos dados presentes no banco de dados do Meteor|
Enzyme|Ferramenta de testes Javascript com o foco no framework React|
Travis|Ferramente de auxílio a Integração Contínua
Vagrant|Gerenciador de máquinas virtuais (VMs) que serão utilizadas como ambientes de teste|

### 6.5 Ambiente de Testes
Para um maior controle do ambiente de testes, é adequado utilizar alguma forma de padronização de ambientes, onde todos os ambientes que serão utilizados são iguais para cada responsável pelos testes.

Dessa forma, utilizar máquinas virtuais pré-configuradas é viável. Porém, ainda é necessário utilizar alguma ferramenta para gerenciar o uso e compartilhamento dessas VMs. Para isso, foi escolhida a ferramenta Vagrant, citada na seção anterior.

Em relação aos ambientes, o sistema do lado do cliente, possui mais dependências com o navegador do que com o sistema operacional em si. Já do lado do servidor, possui mais dependência com o sistema operacional que irá fornecer base para o servidor ser executado.

Os testes serão automatizados por ambientes, utilizando o Vagrant para mudar cada ambiente, para facilitar tanto a automação dos testes como o controle de versão utilizaremos a integração contínua, sendo chamados os mesmos testes porém separando por *jobs*, no caso cada job representará o cenário de um ambiente.

Software|Versão|ID|
--------|------|----|
Ubuntu|14.04 LTS|AT01|
Windows|7 SP1|AT02|

Foram escolhidos sistemas operacionais que ainda estão sendo utilizados em grande escala e ainda possuem algum suporte por parte da desenvolvedora do sistema. No caso do AT01, o suporte irá se estender até abril de 2019. No caso do AT02, o suporte irá se estender até 14 de janeiro de 2020.

### 6.6 Produtos gerados

- Roteiro de Testes: documento que será gerado com base nas especificações de caso de uso.

- Resultado de Teste: documento que será gerado com os resultados da execução de cada roteiro de teste.

<a name="Regras"></a>
## 7. Regras de negócio

**7.1 - Alternativa**

Item|Descrição|Tipo|Obrigatório|
-----|-------|------|-----------|
Descrição|Descrição da alternativa|String|Sim|
Pontuação|Definida por ser a correta ou não|Inteiro|Sim|

**7.2 - Questão**

Item|Descrição|Tipo|Obrigatório|
-----|-------|------|-----------|
Descrição|Descrição da questão|String|Sim|
Alternativas|Lista de alternativas da questão|Array<Alternativas>|Sim|

**7.3 - Lista**

Item|Descrição|Tipo|Obrigatório|
-----|-------|------|-----------|
Descrição|Descrição da lista|String|Sim|
Título|Título da lista|String|Sim|
Disciplina|Disciplina específica da lista|ENUM|Sim|
Disponível|Disponibilidade da lista para usuários alunos|Boolean|Sim|
Questões|Lista de questões da lista|Array<Questões>|Sim|
Criado em|Data de criação da lista|Date|Sim

<a name="Roteiro"></a>
## 8. Roteiro de testes

ID|TC01|
-----|------|
Descrição|Testar apresentação das listas|
Objetivo|Verificar se as listas estão sendo exibidas ao usuário|
Requisitos|UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta de testes|
Pré-Condições|Existência de lista(s) disponível(eis) e indisponível(eis)|
||Usuário do tipo aluno ou administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Verificar se a lista de listas está sendo exibida|
Resultado Esperado|Espera-se a exibição das listas|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC02|
-----|------|
Descrição|Testar disponibilidade das listas|
Objetivo|Testar se apenas as listas disponíveis aparecem aos usuários alunos|
Requisitos|UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s) disponível(eis) e indisponível(eis)|
||Usuário do tipo aluno logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. A partir da lista apresentada, verificar se todas estão disponíveis ao usuário|
Resultado Esperado|Espera-se que todas as listas com o status "disponível" estejam visíveis aos alunos|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC03|
-----|------|
Descrição|Testar apresentação das listas ao administrador|
Objetivo|Verificar se as listas, disponíveis ou não estão sendo exibidas ao usuário administrador|
Requisitos|UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa|
Ambiente|AT01 ou AT02|
Pré-Condições|Existência de lista(s) disponível(eis) e indisponível(eis)|
||Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Verificar se as listas estão sendo exibidas|
Resultado Esperado|Espera-se a exibição de todas as listas cadastradas no banco, disponíveis ou não|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC04|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com todos os campos preenchidos corretamente|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher todos os dados corretamente,com os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Isso é uma lista de teste|
||Matéria associada: Medição e Análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá confirmar a criação da lista|
||3. O sistema irá criar a lista no banco de dados|
||4. A lista estará disponível na listagem de listas do banco de dados|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC05|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Título" vazio|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: |
||Descrição da lista: Isso é uma lista de teste|
||Matéria associada: Medição e Análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC06|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Descrição" vazio|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: |
||Matéria associada: Medição e Análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC07|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Matéria associada" não especificado|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: -- Selecione --|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC08|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Disponibilidade" especificado em "Disponível"|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Requisitos de Software|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá confirmar a criação da lista|
||3. O sistema irá criar a lista no banco de dados|
||4. A lista estará disponível na listagem de listas do banco de dados|
||5. A lista recém-criada será apresentada na listagem de listas como "disponível"|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC09|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Disponibilidade" especificado em "Indisponível"|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Requisitos de Software|
||Disponibilidade da lista: Indisponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá confirmar a criação da lista|
||3. O sistema irá criar a lista no banco de dados|
||4. A lista estará disponível na listagem de listas do banco de dados|
||5. A lista recém-criada será apresentada na listagem de listas como "indisponível"|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC10|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com questões vazias|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e Análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: , Alternativas: [], Correta: )|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de questão vazia|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC11|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" sem questões|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Requisitos de Software|
||Disponibilidade da lista: Disponível|
||Questões da Lista: |
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de não existem questões para a lista|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC12|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com uma questão sem o campo "Descrição"|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: , Alternativas: [A, B, C, D], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de que uma das questões está com dados inválidos|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC13|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com uma questão com a quantidade de alternativas inválidas|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de que uma das questões está com dados inválidos|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC14|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com uma questão sem alternativas|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [], Correta: A)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de que uma das questões está com dados inválidos|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC15|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com uma questão sem uma alternativa correta|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: )|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de que uma das questões está sem alternativa correta|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC16|
-----|------|
Descrição|Testar criação de listas|
Objetivo|Testar a criação de lista com o campo "Questões da lista" com uma questão com uma alternativa correta inválida|
Requisitos|3.1 - FA01 - UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Pré-Condições|Usuário do tipo administrador logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar em "Criar nova lista"|
||3. Preencher os campos om os seguintes dados:| 
||Título da Lista: Lista 01|
||Descrição da lista: Essa é uma lista de testes|
||Matéria associada: Medição e análise|
||Disponibilidade da lista: Disponível|
||Questões da Lista: Questão 1 (Descrição: Questão 1, Alternativas: [A, B, C, D], Correta: G)|
Resultado Esperado|1. O sistema irá mostrar a página de criação de listas|
||2. O sistema irá apresentar uma mensagem de erro específico de que uma das questões está com uma alternativa correta que é inválida|
||3. O sistema não irá criar a lista descrita pelo formulário|
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC17|
-----|------|
Descrição|Testar a edição de um dado da lista|
Objetivo|Testar se cada campo da lista está sendo editado de maneira correta|
Requisitos|UC01|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s)|
||Usuário do tipo administrador/professor logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar no ícone de edição da lista|
||3. Editar um campo dos campos de edição|
||4. Salvar edições realizadas|
Resultado Esperado|Espera-se que o dado alterado seja salvo no banco de dados|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC18|
-----|------|
Descrição|Testar dados estatísticos referentes ao número de listas respondidas|
Objetivo|Testar se o número de listas respondidas é coerente|
Requisitos|UC03|
Foco de Qualidade|Funcionalidade|
Nível|Unidade|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s) respondida(s)|
||Existência de lista(s) finalizada(s)|
||Usuário do tipo administrador/professor logado|
Procedimento|1. Clicar em "Estatísticas"|
||2. Verificar os dados gerados em relatório.|
Resultado Esperado|Espera-se que número de listas respondidas esteja de acordo com a quantidade real.|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC19|
-----|------|
Descrição|Testar dados estatísticos referentes à quantidade de erros e acertosde questões em listas respondidas|
Objetivo|Testar se o número de erros e acertos apresentado é coerente|
Requisitos|UC03|
Foco de Qualidade|Funcionalidade|
Nível|Unidade|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s) respondida(s)|
||Existência de lista(s) finalizada(s)|
||Usuário do tipo administrador/professor logado|
Procedimento|1. Clicar em "Estatísticas"|
||2. Verificar os dados gerados em relatório.|
Resultado Esperado|Espera-se que número de erros e acertos apresentados no relatório estejam de acordo com a real situação das listas respondidas.|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC20|
-----|------|
Descrição|Habilitar/Desabilitar lista disponível para administrador|
Objetivo|Testar se o botão habilitar/desabilitar lista esteja disponível para usuários do tipo professor|
Requisitos|UC02|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s)|
||Usuário do tipo administrador/professor logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Verificar o rodapé das listas|
Resultados Esperados|Espera-se que o rodapé de edição esteja disponível|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC21|
-----|------|
Descrição|Habilitar/Desabilitar lista indisponível para usuário comum|
Objetivo|Testar se o botão habilitar/desabilitar lista esteja indisponível para usuários do tipo aluno|
Requisitos|UC02|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Preta|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s)|
||Usuário do tipo aluno logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Verificar o rodapé das listas|
Resultados Esperados|Espera-se que o rodapé de edição esteja indisponível|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC22|
-----|------|
Descrição|Testar a mudança de disponibilidade de uma lista|
Objetivo|Testar se a lista troca seu status de disponibilidade quando o botão é acionado|
Requisitos|UC02|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Branca|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s)|
||Usuário do tipo administrador/professor logado|
Procedimento|1. Clicar em "Banco de listas"|
||2. Clicar no ícone de disponibilidade da lista|
Resultados Esperados|Mudança de disponível para indisponível ou vice-versa
||Que o dado alterado seja salvo no banco de dados|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

ID|TC23|
-----|------|
Descrição|Testar interavalos de notas|
Objetivo|Testar se as notas das questões estão sendo calculadas e armazenadas corretamente|
Foco de Qualidade|Funcionalidade|
Nível|Funcional|
Técnica|Caixa Branca|
Ambiente|AT01 ou AT02|
Papéis Responsáveis|Desenvolvedor de testes|
Pré-Condições|Existência de lista(s)|
||Usuário do tipo aluno logado|
Procedimento|1. Clicar em "Banco de lista"|
||2. Selecionar alguma lista|
||3. Responder questão|
Resultados Esperados|Que a nota da questão seja calculada de acordo com a quantidade distribuída pelo usuário na questão correta
||Que a nota esteja entre o intrvalo de 1 a 4
||Que a nota seja adicionada ao desempenho do usuário|
Status||
Descrição do Defeito ou Falha||
Ponto no Ciclo de Vida que deve ser executado|Testes e Integração|

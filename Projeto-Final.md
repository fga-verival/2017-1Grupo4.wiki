# Sumário
1. <a href="#Introdução">Introdução</a>
2. <a href="#ICS">ICS</a>
3. <a href="#Checklist">Checklist</a>
4. <a href="#Conformidade dos artefatos">Conformidade dos artefatos</a>
5. <a href="#GQM">GQM</a>
6. <a href="#Conclusão">Conclusão</a>

<a name="Introdução"></a>
# 1. Introdução

Este relatório tem como objetivo apresentar o projeto para a realização de revisões estáticas na perspectiva da disciplina de Verificação e Validação de Software. Para isso, serão apresentados as considerações iniciais acerca do contexto geral do problema e o que a equipe planeja executar para a resolução do mesmo. Todo o processo de planejamento e elaboração será apresentado neste documento.

### Contexto

Para a aplicação das técnicas de verificação e validação aprendidas em sala de aula, vamos utilizar um projeto de software em desenvolvimento na disciplina de Desenho de Software, da Universidade de Brasília, que tem como objetivo desenvolver um Software cujo maior valor está contido no seu código.

Na disciplina de Desenho de Software o principal objetivo é aplicar os padrões de Softwares na aplicação em desenvolvimento. Sendo assim, é de imensa importância acompanhar a aplicação dos padrões no projeto, o que envolve vários níveis da organização: desde os documentos gerados até ao próprio código desenvolvido.

### Problema

E, para que os padrões de software sejam integralmente aplicadas é necessária bastante organização, pois deve ser pensado uma maneira razoável para encaixar um padrão ao contexto em que está sendo utilizado no software. Sendo assim, aplicar os padrões de software acaba ficando um pouco mais complicado, exigindo uma melhor sistematização.

<a name="ICS"></a>
# 2. ICS - Inspeção Colaborativa de Software

A ferramenta ICS, conforme definido no T1, foi utilizada como uma metodologia a se seguir no que diz respeito à revisão técnica, devido ao fato de se tratar de uma ferramenta dos anos 90’ e não possuir uma implementação atual. As revisões possuem dois revisores designados e um responsável pela revisão, está, sendo feita no Github em forma de Pull Request.

![](http://imgur.com/4LE7mRo.jpg)

![](http://imgur.com/ZEGvxMf.jpg)

<a name="Checklist"></a>
# 3. Checklist

Foi escolhido o modelo proposto por Cherchak (1996) que envolve uma abordagem estatística em relação aos itens de inspeção. O modelo divide os itens de inspeção em dois categorias: “Onde olhar?” que representa uma funcionalidade particular de um projeto e a segunda categoria é: “Como detectar?” serve como uma questão que deve ajudar o inspetor a encontrar o defeito, de acordo com o proposto foi inspecionado alguns artefatos como o diagrama de sequência e o documento de arquitetura.

Seguindo o modelo proposto e preocupado com os objetivos de cada artefato que foi inspecionado, o checklist proposto para o diagrama de sequência envolveu os as atividades e sua conformidade com todos os módulos do sistema, atores, entradas e saídas e entidades envolvidas. De acordo com todas as atividades do diagrama, o checklist a seguir segue o modelo proposto levando em conta qualquer atividade do diagrama.

Item|Onde olhar|Como detectar|
-----|-----|---------
1|x|É representado de acordo com as entradas da entrada no sistema neste estágio?|
2|x|É representado de acordo com as saídas do sistema neste estágio?|
3|x|É representado o ator correto nesta atividade?|
4|x|Existiu alguma atividade que foi despercebida?|

O outro artefato escolhido para inspeção é o documento de arquitetura, este artefato por ser mais completo e abrangente cada categoria pertencente ao “Onde olhar?” vai envolver itens diferente na categoria “Como detectar”, os checklists a seguir foram propostos para inspecionar o documento de arquitetura.

Item|Onde olhar|Como detectar|
-----|-----|---------
1|x|A finalidade está de acordo com os requisitos do cliente?|
2|x|A finalidade está de acordo com a noção geral dos stakeholders do projeto?|
3|x|A finalidade está clara para a compreensão de um possível novo integrante da equipe?|
4|x|x|

<a name="Conformidade dos artefatos "></a>
# 4. Conformidade dos artefatos

Segundo Pressman, a qualidade de software é definida como “conformidade com requisitos funcionais e de desempenho explicitamente declarados, normas de desenvolvimento explicitamente documentadas e características implícitas, que são esperadas em todo software desenvolvido profissionalmente”. Dessa forma, tendo como referência o backlog de histórias de usuário e o sistema em funcionamento, realizou-se uma análise de conformidade entre as duas partes supracitadas. 

Abaixo consta uma tabela com as histórias de usuário, suas respectivas descrições, critérios de aceitação e se o critério de aceitação é cumprido na implementação, isto é, no código-fonte da aplicação.

Para que fosse possível chegar a porcentagem de conformidade, levou-se em consideração o número de critérios de aceitação. A quantidade de histórias de usuário não foi considerada como referência, pois algumas estão parcialmente implementadas, outras completas e algumas nem sequer foram iniciadas. Por essa razão, a análise com critérios de aceitação é feita de maneira mais minuciosa, detalhada e precisa.

Dentre os 36 critérios de aceitação estabelecidos na documentação de requisitos, foi constatado que apenas 14 estão de fato implementados no código-fonte da aplicação. Portanto, o percentual de requisitos em conformidade com o sistema em funcionamento é de 39%.


![](http://imgur.com/K6NJk3G.jpg)

![](http://imgur.com/zxM5SRj.jpg)

![](http://imgur.com/GK2tznZ.jpg)

![](http://imgur.com/oJFeNH4.jpg)

<a name="GQM"></a>
# 5. GQM

Conforme descrito no T1, feito anteriormente, foi utilizado a abordagem Goal-Question-Metric (GQM) para verificar alguns aspectos do projeto que está sendo analisado. Abaixo, estão descritos os itens da abordagem GQM, de forma simplificada, que foram utilizados na avaliação.

#### 6.1 Objetivos de Produto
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
 
 
* M03 - 
Questões respondidas:
O2Q02
Objetivo:
Verificar se os documentos desenvolvidos estão de acordo com o código que está sendo gerado.
Indicador:
DC = Número de documentos desatualizados. Onde DC é um número inteiro.
Resultado - Medição 1:

#### 6.2 Resultados do GQM

* Objetivo 1

Percebe-se que alguns dos padrões que foram apresentados em aulas da disciplina de Desenho de Software foram aplicados no projeto. Porém, nem todos esses padrões apresentados foram necessários para resolver a problemática do projeto, e a implementação destes acabaram sendo descartadas.

As medições foram feitas de forma manual, observando o código disponível na plataforma GitHub e buscando por padrões que se encaixem com os apresentados em aula.
	No tocante ao assunto, a maior parte dos padrões evidenciados para a solução do problema foram aplicados de maneira correta, exceto um. Logo abaixo irá ser detalhado os padrões utilizados, o que eles solucionaram.
 
1. Singleton - Este padrão foi utilizado para resolver a problemática de instanciação do usuário no sistema, já que este permitia apenas um usuário local e não necessitava da funcionalidade de login para executar suas principais funcionalidades.

```java
/* This method can be used to get an instance of a user from the database. It also validates
     *  if the student can be found in a DAO.
     *
     * @return Student object found
     */
    public Student getUserInstance(){
        Student foundStudent = null;
        final StudentDAO studentDAO= this.getUserDB();

        final Boolean isStudentDAOAvailable = studentDAO != null;

        // If the DAO is ready, the condition will try to get the student available in the DB.
        if(isStudentDAOAvailable){
            foundStudent = this.getUserDB().getDefaultStudent();
        } else
        {
            Log.e("UserData: ", "NULLPOINTER found! Could not access StudentDAO in getUserInstance.");
        }

        return foundStudent;
    } 
```

Ainda cabem melhorias na utilização do padrão, como deixar o método “privado” e a utilização de métodos e variáveis static.

O padrão foi utilizado implicitamente pelo framework utilizado para gerenciar o banco de dados.


2. Facade - Como a manipulação dos dados no banco de dados ficou um pouco complexa, mesmo ao utilizar os padrões DAO, foi criado um padrão Facade para simplificar algumas funcionalidades que se relacionam com o banco de dados.

```java public class UserDataHelper {

    public ArrayList<StudentPresence> getPresenceList(){
        final Student user = this.getUserInstance();
        final ArrayList<ArrayList<SchoolClass>> studentClasses = user.getStudentSchoolClasses();
        ArrayList<StudentPresence> presenceList = new ArrayList<>();

        // Get array sizes
        final int classesSize = studentClasses.size();

        // Interate over all student classes
        for(int counter = 0; counter < classesSize; counter++){
            final ArrayList<SchoolClass> classEventsList = studentClasses.get(counter);
            String disciplineName = "";
            Integer missedClassesCount = 0;

            // Get list size and interate over each event of classes
            final int eventsSize = classEventsList.size();
```

3. Adapter - O padrão Adapter foi utilizado para resolver a problemática de criação de listas com o conteúdo personalizado. De forma mais específica, era necessário um adaptador para traduzir os dados retirados do banco de dados em um item apresentável na lista.

```java public class TaskListAdapter extends ArrayAdapter<Task> {

    private ArrayList<Task> tasks;

    public TaskListAdapter(Context context, ArrayList<Task> tasks) {
        super(context, 0, tasks);
        this.tasks = tasks;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {

        // Check if an existing view is being reused, otherwise inflate the view
        if (convertView == null) {
            convertView = LayoutInflater.from(getContext()).inflate(R.layout.task_list, parent, false);
        }

        TextView tvTask = (TextView) convertView.findViewById(R.id.tl_task_name);
        TextView tvDate = (TextView) convertView.findViewById(R.id.tl_task_date);

        tvTask.setText(tasks.get(position).getTaskDescription());
        tvDate.setText(tasks.get(position).getDateEvent().toString());

        return convertView;
    }
}
```

4. Template Method - Este padrão não foi uma boa escolha por que ele não atendia de forma correta a problemática, a melhor escolha seria o Strategy. O usuário poderia escolher se a forma que ele escolheria ver as datas das provas por matéria, ou por proximidade. O Template method não permite isso, por ele tem uma sequência pré definida que deve ser seguida, logo o Strategy melhor se encaixa pois seria uma mudança de estratégia de se ver os dados.

``` java
 return allExams;
}

  abstract List <Exams> filterExams (List<Exam> allExams, String param, Context context);
```

5. Builder - O padrão builder foi utilizado para padronizar a criação de objetos complexos dentro do sistema, como por exemplo receber os dados do banco e montar uma “prova”. Nesse caso, a prova deveria ser montada em um passo-a-passo e então entregue a outra parte do sistema.

```java

        while(cursor.moveToNext()){
            Exam.Builder builder = new Exam.Builder();
            Exam exam = builder.setEventId(cursor.getInt(0))
                    .setDateEvent(new Date(cursor.getLong(2)))
                    .setStartTime(new Date(cursor.getLong(3)))
                    .setEndTime(new Date(cursor.getLong(4)))
                    .setLocalEvent(cursor.getString(5))
                    .setDisciplineClassId(cursor.getInt(1))
                    .setGrade(cursor.getFloat(6))
                    .setContentExam(cursor.getString(7))
                    .createExam();
            exams.add(exam);
        }

        cursor.close();
        return exams;
    }

```

### Análise dos resultados

Logo, é possível perceber que foram aplicados cinco padrões, mas apenas quatro foram aplicados com sucesso, corretamente. A proporção calculada então é de 80%, assim, um valor preocupante, como de acordo com a descrição da métrica presente no T1.

A solução imediata a ser feita é revisar os padrões aplicados e corrigir o padrão Template Method para o padrão Strategy.

* Objetivo 2

A documentação do projeto em questão foi disponibilizado publicamente através da wiki do repositório do GitHub da equipe. Os documentos gerados estão divididos em cinco categorias: Processo, Requisitos, Análise e Design, Padrão de Projeto e Gerenciamento do Projeto.

1. Processo

A parte do Processo é encontrado a Modelagem do Processo de Desenvolvimento de Software. A equipe modelou o processo que seria seguido para a disciplina de Desenho de Software, dividida em duas principais níveis: de desenvolvimento e de gerência.

Foi acompanhado o processo durante duas sprints e, no que foi possível averiguar, os eventos eram seguidos a rigor, sem nenhuma discordância com a modelagem.

2. Requisitos

Para a documentação relacionada a parte de Requisitos de Software foram desenvolvidos seis documentos para que fossem atendidos todos os pontos de requisitos: dos funcionais aos não funcionais. São eles: Glossário, Elicitação de Requisitos, Documento de Visão, Documento de Casos de Uso, Users Stories e Requisitos Não Funcionais (NFR).

- Glossário: documento com a finalidade de apresentar aos interessados os principais termos provavelmente desconhecidos por eles. O glossário está apresentando os termos essenciais ao programa e que possam gerar dúvidas ao público alvo do documento, porém existem 6 termos que seria de bastante valia que fossem incluídos no glossário.

- Elicitação de Requisitos: é apresentado uma pequena introdução do que é a elicitação de requisitos. Em seguida, mostrado que foram utilizadas três técnicas para a elicitação dos requisitos do projeto, onde todos foram especificados no documento, sendo mostrado o objetivo de cada um e o resultado obtido através desta técnica. Todo o documento segue de acordo com o que foi realizado pelo grupo.

- Documento de visão: é nele que são explicados os problemas e soluções do software que será desenvolvido, dando um overview do produto, envolvidos e funcionalidades.

<a name="Conclusão"></a>
# 7. Conclusão

O trabalho desenvolvido teve um impacto importante no desenvolvimento do trabalho relacionado a disciplina de Desenho de Software, principalmente de verificar se os documentos inspecionados estão de acordo com o exigido pela disciplina referente ao projeto e validar se os documentos estão atendendo o propósito para que foram destinados, assim como verificar se o que foi implementado está de acordo com o que foi proposto através das histórias de usuários e validado se está funcionando corretamente de acordo com os critérios de aceitação.

As técnicas de inspeção e de revisão em pares utilizadas, jutamente com os modelos baseados, ferramentas e a pesquisa-ação como metodologia de pesquisa, possibilitou a equipe de desenvolvimento do projeto a realizar as atividades planejadas de maneira sistemática e eficiente a fim de atingir o objetivo proposto por este trabalho.
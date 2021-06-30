**Documentação do Projeto de Extensão**

# **Agendamento de Consulta**

Professores Coordenadores:

Adiel Seffrin

Claudinei Dias

Estudantes:

Alexandre CAETANO

Carlos Eduardo Chierighini deSIQUEIRA

Vinícius Nestor FEITEN

Fabio teidi ozaki JUNIOR

Gabriel Helko MEYER

Jéssica Yohana Otto

João Guilherme Alegre VOGELSANGER

Luan Marcos VALÉRIO

**Índice**

[Introdução 3](# __RefHeading___ Toc109_1220190143)

[O Projeto 4](# __RefHeading___ Toc111_1220190143)

[Decidido nas primeiras semanas 4](# __RefHeading___ Toc1263_1645122794)

[Informatização da clínica escola 4](# __RefHeading___ Toc1265_1645122794)

[Papéis: 5](# __RefHeading___ Toc1267_1645122794)

[Variáveis e tabelas 5](# __RefHeading___ Toc1269_1645122794)

[Restrições 5](# __RefHeading___ Toc1271_1645122794)

[Entrevista com Caio Sestilie 7](# __RefHeading___ Toc1273_1645122794)

[PHP 8](# __RefHeading___ Toc519_3560000345)

[JavaScript 9](# __RefHeading___ Toc521_3560000345)

[Configuração 10](# __RefHeading___ Toc113_1220190143)

[Instalação 10](# __RefHeading___ Toc115_1220190143)

[Iniciando uma Consulta 12](# __RefHeading___ Toc1471_2667092190)

[Visão do Usuário do Sistema 15](# __RefHeading___ Toc1473_2667092190)

[Códigos do Projeto 19](# __RefHeading___ Toc117_1220190143)

[config.php 19](# __RefHeading___ Toc119_1220190143)

[application\config\config.php 19](# __RefHeading___ Toc834_33748244)

[application\config\constants.php 19](# __RefHeading___ Toc836_33748244)

[application\config\databese.php 20](# __RefHeading___ Toc838_33748244)

[application\config\routes.php 20](# __RefHeading___ Toc840_33748244)

[application\controller\Appointments.php 20](# __RefHeading___ Toc842_33748244)

[application\controller\Backend\_api.php 20](# __RefHeading___ Toc844_33748244)

[application\controller\Backend.php 20](# __RefHeading___ Toc846_33748244)

[application\controller\Consents.php 20](# __RefHeading___ Toc1259_33748244)

[application\controller\Console.php 20](# __RefHeading___ Toc1261_33748244)

[Implementações futuras 21](# __RefHeading___ Toc1263_33748244)

1.
#

1.
# Introdução

O Projeto de Extensão: Estúdio de Desenvolvimento de Softwares e Jogos é sobre como podemos facilitar e padronizar o agendamento de consultas de uma Clínica Escola usando um software web com extensão mobile. O projeto ajuda a cadastrar consultas, pacientes, médicos, consultórios, onde pode ter mais de uma sala de atendimento, auxilia no cadastro de triagens, o software também auxilia na consulta a hora marcada, enviando e-mail ou WhatsApp ao paciente, ao prontuário do paciente, ao relatório de cada consulta, administrar as salas de atendimento, quais estão livres e em quais horários estão livres, os médicos disponíveis em cada horário, alterar o horário da consulta do paciente, assim como cancelar a consulta.

1.
# O Projeto

Para atingir os objetivos do projeto, realizou-se estudos dos melhores caminhos para a realização do projeto proposto. O primeiro foi a realização de quadros no Trello e GitHub para a organização do grupo ao longo do projeto.

O segundo foi qual programação escolher, tínhamos inúmeras opções, a escolhida foi o PHP para o Front-End, para o Back-End o JavaScript, para executar o JavaScript no servidor será usado o NodeJs, um programa aberto que possibilita a utilização de JavaScript sem um navegador Web.

O terceiro foi fazer uma pesquisa de mercado e sobre como funcionam outras agendas de consultas para trazer um diferencial software proposto, como fazer para deixar a agenda mais fluida, organizada e com as funcionalidades necessárias esperadas pelos usuários.

Foi decidido utilizar o software de consulta em desenvolvimento Easy!Appoitments criado pelo Alex Tselegidis, engenheiro da Grécia, por permitir fazer e customizar as consultas. Foi criado um novo Backend para tratar os dados e fazer a comunicação com o banco de dados.

Endereço do Easy!Appointments: [https://easyappointments.org/](https://easyappointments.org/)

Endereço do Git do Easy!Appointments: [https://github.com/alextselegidis/easyappointments](https://github.com/alextselegidis/easyappointments)

Endereço trello: [https://trello.com/b/g8IRUH3D/agendamento-de-consulta](https://trello.com/b/g8IRUH3D/agendamento-de-consulta)

Endereço GitHub: [https://github.com/unisociesc/agendamento-de-consulta/projects/1](https://github.com/unisociesc/agendamento-de-consulta/projects/1)

  1.
## Decidido nas primeiras semanas

    1.
### Informatização da clínica escola

- Diversos cursos atendendo no mesmo espaço

- Cadastrar e liberar espaços e horários pelo admin (coordenadores)

- Agendamento dos espaços por ala (consulta):

\* Veterinária, Odonto, Nutrição, Psicologia, Fisioterapia, Estética;

- Cadastro do paciente;

- Triagem no cadastro do paciente;

- Agendamento de consulta; (lançamento de emergência)

- Triagem antes da consulta do paciente (pressão e tudo mais);

- Prontuário por paciente (caixa de texto com data e horário);

\* Diagnóstico, tratamento e descrição

- Prescrição

- Histórico de pacientes (relatório)

- Privacidade:

\* O aluno não pode ter acesso ao histórico total do paciente, somente no curso dele.

    1.
### Papéis:

\* Coordenador (admin) pode tudo

\* Preceptor: professor de estágio

\* Aluno: atendimentos

\* Secretária: faz os agendamentos dos pacientes

\* Paciente: cadastro e agendamento. Histórico de prescrições.

    1.
### Variáveis e tabelas

Cursos: idCurso, Nome

Admin: idAdmin, Nome, Data\_Nasc, Curso\_id

Consulta: idConsulta, Horario, ala, AlunoMedico\_id, Paciente\_id, Diagnostico, Tratamento, Descricao, Emergencia, Arquivos, Triagem\_id, Ala\_id

Ala\_Medica: idAla, Nome, Espaco

Aluno\_Medico: idAlunoMedico, Nome, Data\_Nasc, Especialidade, Historico\_Consulta

Paciente: idPaciente, Nome, Data\_Nasc, Historico\_Consulta, Sintomas

Triagem: idTriagem, AlunoMedico\_id, Paciente\_id, Horario, Diagnostico

Portuario: idPortuario, Paciente\_id, Relatorio, Arquivos, Especialidade

    1.
### Restrições

Acesso a informação dos pacientes apenas local.

Não pode haver mais de um agendamento com o mesmo Aluno/Médico no mesmo horário

Deve ser respeitado o limite de consulta por ala

O Aluno/Médico deve ter informações do paciente apenas da especialidade dele.

Um Relatório deve ser criado a partir da consulta, reunindo as informações do horário, o Aluno/Médico que atendeu, triagem, diagnóstico, tratamento e descrição, além de imagens de raio-x e afins, esse relatório deve ser montado automaticamente pelo sistema.

Protótipo das classes do projeto antes de serem modificados.

![](RackMultipart20210630-4-11du3mw_html_b8da8eeed123586.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_83e1f390ada0fd58.png) 1: Classes e métodos sem ligações._

Representação de um usuário usando o sistema.

![](RackMultipart20210630-4-11du3mw_html_5c395f9fec79bb94.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_348398790b1b6e97.png) 2: Usuário Karen fictício usando o sistema._

1.
# Entrevista com Caio Sestilie

Entrevista ocorrida dia 19 de maio, ás 19:30, sobre o que era esperado do projeto e restrições e funcionalidades que ele teria que possuir.

1. Para cada tipo de atendimento, há mais de uma sala para atender.
2. Para cada curso, pode haver mais de uma pessoa para atender, podendo ter mais de um para o mesmo horário.
3. Ter uma tabela para consultórios, além do tipo de consulta.
4. Nutrição, quatro cunsultórios, de 1 a 4 profisionais atendendo em certos horários.
5. Cadastrar estágiário, ter seu supervisor no momento, sendo que o estágiario pode ter seus horarios de atendimento e seu supervisor pode ver sua agenda, podendo gerar um relatório do supervisor sobre o tempo que ele monitorou o estágiario.
6. Criar uma assinatura eletrônica para o supervisor.
7. Gostou do cartão de agendamento.
8. Confirmação do agendamento por email ou telefone, cópia do agendamento para email.
9. Gera comfirmação para secretária quando um usuário confirma a consulta.
10. Estudar utilizar recurso de push.
11. Fazer caminho para a recepcionista fazer o agendamento.
12. Fazer campo perioxidade(periodos, 1 dia, semanas, mês).

1.
# PHP

É um acrônimo recursivo para Hipertext Preprocessor (Pré-processador de Hipertexto), é uma linguagem de desenvolvimento de uso geral, principalmente utilizada no desenvolvimento Web embutida em um HTML.

Suas vantagens são código aberto, suporte avançado, portabilidade do software web convencional para mobile, segurança em relação ao acesso indevido a aplicação, desenvolvimento eficiente de código, estruturas eficazes e funções integradas poderosas.

![](RackMultipart20210630-4-11du3mw_html_5b9035f11db45b25.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_a6027a4de2f8986f.png) 3: Exemplo de código PHP retirado e editado do site [https://www.php.net/manual/pt\_BR/intro-whatis.php](https://www.php.net/manual/pt_BR/intro-whatis.php)_

Para mais infirmação acessar o [Manual do PHP](https://www.php.net/manual/pt_BR/index.php).

Para Download, [https://www.php.net/downloads](https://www.php.net/downloads)

1.
# JavaScript

É uma Linguagem Orientada a Objeto Multiplataforma com Tipagem Dinâmica e Fraca, a parte de Orientada a Objeto significa que toda classe da aplicação é um objeto, com seus métodos, funções e variáveis, que possui o objetivo de transformar a aplicação antes uma estrutura sólida e grande em pequenos módulos conectados por instâncias, isso torna o código mais legível e permite mais fácil manutenção.

Na parte de Multiplataforma, o JavaScript executa dentro de navegadores quando no lado do cliente, isso permite executar da mesma forma seja em Windows, Linux ou MacOS, podendo ter uma versão que é carregada caso a página que está identificando o acesso por um dispositivo mobile, como celular ou tablets.

Sua Tipagem Dinâmica e Fraca permite utilizar variáveis sem definir o seu tipo(String, int, double,….) e alterar entre um tipo ou outro sem precisar de ação do programador, como uma variável que recebia um inteiro pode passar a receber um texto e concatenar(juntar) esse texto com outro texto apenas usando o operador &quot;+&quot;(adição em números ou concatenação em textos).

Suas vantagens é diminuir a codificação para o programador, é muito utilizado no lado do cliente para tratamento de entradas no lado do Cliente, para diminuir o trabalho no servidor, já no servidor, permite uma comunicação fluída entre os objetos da aplicação com o Banco de Dados.

![](RackMultipart20210630-4-11du3mw_html_5baa240a24e9fb4.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_8b9f94e0041dff7e.png) 4: Exemplo de Código de dois Objetos utilizando a mesma variável no mesmo código mas guardando valores diferentes, retirado e editado do site [https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/Objects/Basics](https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/Objects/Basics)_

Para mais informações, acessar o [Site Oficial](https://www.javascript.com/).

1.
# Configuração

Para clonar a aplicação e executar ela na sua máquina, será necessário o [GIT](https://git-scm.com/), [Node.js](https://nodejs.org/en/download/) (ao qual já vem com [npm](https://www.npmjs.com/)) e [Composer](https://getcomposer.org/), após a instalação de todos, no GIT, insira:

![](RackMultipart20210630-4-11du3mw_html_a8905e59f8d9070c.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_4a66fc50d39c6056.png) 5: Comandos a ser digitados na tela do Git_

No primeiro comando, clona o repositório, no segundo coloca o prompt no repositório, no terceiro instala npm e composer nele, no quarto comando, inicia o npm.

Obs.: Caso esteja usando um terminal de comando Linux no Windows, de uma olhada [nesse tutorial](https://www.howtogeek.com/261575/how-to-run-graphical-linux-desktop-applications-from-windows-10s-bash-shell/) para utilizar a aplicação gráfica do Linux no Windows, você também pode usar o Node para executar os comandos.

1.
# Instalação

Você vai precisar seguir alguns passos para a instalação da aplicação no seu servidor.

- Tenha certeza de o servidor a ser usado tenha Apache/Nginx, PHP e MySQL instalados, uma sugestão é o [Vertrigo](https://www.vswamp.com/).
- Crie um novo banco de dados ou utilize um existente.
- Copie o código fonte do &quot;easyappointments&quot; para o servidor.
- Tenha certeza que é possível escrever/alterar no servidor.
- Renomeie o &quot;config-sample.php&quot; que está na aplicação para &quot;config.php&quot;, depois atualize o conteúdo em relação ao seu banco de dados.

![](RackMultipart20210630-4-11du3mw_html_385c5e88ab4cbd02.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_24d61d80cc3b3744.png) 6: No Microsoft Visual Studio, no Explorer de arquivos, o config que deve ser alterado_

- ![](RackMultipart20210630-4-11du3mw_html_e05d52108da47e7b.gif)
_Figura ![](RackMultipart20210630-4-11du3mw_html_cd804cb95557173d.png) 7: Partes que devem ser alteradas para a conexão com o Banco de Dados._Abra o seu navegar na URL do Easy!Appointments e siga as instruções de instalação.

Com isso, você já pode executar a aplicação. Você pode baixar a última versão do Easy!Appointments [aqui](https://easyappointments.org/), caso tenha dificuldade na instalação ou utilização, acesse o grupo [Oficial de Supote](https://groups.google.com/forum/#!forum/easy-appointments), caso encontre um erro e queira relatar, acesse a [página de problemas](https://github.com/alextselegidis/easyappointments/issues).

1.
# Iniciando uma Consulta

Aqui será demonstrado o passo a passo para marcar uma consulta.

1 – Entre no site [Agendamento de Consulta](https://agendamento-de-consulta.herokuapp.com/).

![](RackMultipart20210630-4-11du3mw_html_33172796e3ced050.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_52a2c4002d5a6397.png) 8: Site do Agendamento de Consulta, por tempo limitado._

2 – Na tela de início, selecione o serviço que deseja e o atendente que atenderá você. Depois clique em Seguinte.

![](RackMultipart20210630-4-11du3mw_html_f016d45a1faf53e5.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_b6444f10fdb36e96.png) 9: Seleção de serviços e atendentes na tela inicial._

3 – Selecione a data que deseja marcar a consulta no calendário, depois, selecione o fuso horário do seu estado, um menu aparecerá com horas embaixo do fuso horário, selecione um horário disponível para ser marcado sua consulta. Depois aperte em Seguinte.

![](RackMultipart20210630-4-11du3mw_html_b97749e7ce0357c5.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_4c4718783a667187.png) 10: Seleção de data e horário._

4 – Preencha suas informações pessoais para registrar a consulta.

![](RackMultipart20210630-4-11du3mw_html_bcf97ee6acefe915.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_7bd7b9646ca1e861.png) 11: Ficha simples de dados dos clientes._

5 – Confirme suas informações e aperte em Confirmar para marcar sua consulta.

![](RackMultipart20210630-4-11du3mw_html_50c4d662fca4eabd.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_c5494f4f8c551514.png) 12: Tela para confirmar informações digitadas anteriormente._

6 – Você receberá a confirmação da consulta marcada e um aviso de e-mail enviado, contendo detalhes da sua consulta. Ao clicar em ir para página de reserva, você irá para a página inicial novamente.

![](RackMultipart20210630-4-11du3mw_html_b4bc26fe612de1eb.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_27a22ec7d825d925.png) 13: Mensagem de consulta marcada com sucesso._

1.
# Visão do Usuário do Sistema

Para entrar no sistema, clique no botão Login, na parte inferior a direita da página, um pouco abaixo do botão seguinte.

![](RackMultipart20210630-4-11du3mw_html_a3a8914fd7a3fd6d.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_81b85780ed3a7b57.png) 14: Botão Login na página inicial._

Na seção de login, digite o nome do usuário(aqui estamos usando o e-mail) e sua senha para entrar. Caso tenha esquecido sua senha, clique em Esqueci minha senha e siga as instruções.

![](RackMultipart20210630-4-11du3mw_html_a92be243ff475aaa.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_8b26228e900ac910.png) 15: Menu de Login._

Após o login, você estará nessa tela principal do sistema, onde é possível visualizar o calendário de cada aluno/profissional cadastrado, ao clicar em cima de uma consulta marcada, um pequeno menu abrirá mostrando informações mais detalhadas da consulta, também terá a opção de fechar, excluir ou editar a consulta, você poderá alterar o horário da consulta apenas arrastando ela e colocando em outro horário vago.

No campo de seleção à esquerda abaixo do logo da UniSociesc você pode escolher o aluno ou serviço que deseja visualizar o calendário. Há direita, no campo de seleção é possível adicionar um horário onde o aluno/profissional não poderá atender na opção Exceção do plano de trabalho, ou poderá marcar um ou mais dias onde estará indisponível, na opção Indisponível. O botão ao lado da caixa de seleção Agenda é um botão para atualizar os agendamentos do calendário, carregando os novos agendamentos se existirem e o próximo botão, o botão mais à direita, é o botão para alterar a visualização do calendário, alterando entre o calendário de só um aluno/profissional para a visão de todos, permitindo alterar aparência do calendário para a de uma lista, listando seus compromissos por horário, ele também permite listar até três dias à frente dessa maneira.

No menu acima, você pode selecionar o Calendário, que inicia por padrão, Clientes, onde poderá consultar, cadastrar, alterar e deletar as informações privadas de cada cliente, Serviços, onde poderá consultar, cadastrar, alterar e deletar serviços, Usuários, onde as pessoas que vão trabalhar são cadastradas, alteradas ou deletadas, também a opção Definições, onde a regra de negócio do site é alterada, essa opção é só para desenvolvedores, por último, Sair, que encerra a sessão do usuário no sistema.

![](RackMultipart20210630-4-11du3mw_html_ddb523fbe3b6aacd.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_45af20cd1a84d817.png) 16: Página inicial após o login._

O menu de clientes e suas funções.

![](RackMultipart20210630-4-11du3mw_html_e859180e48f08af.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_b58f344dbd9bfc58.png) 17: Menu de Clientes._

O menu de serviços e suas funções.

![](RackMultipart20210630-4-11du3mw_html_33e9b9a566f2b977.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_9649f87cd8e8a347.png) 18: Menu de Serviços._

O menu de usuários e suas funções.

![](RackMultipart20210630-4-11du3mw_html_a76b20a415e138a7.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_eb74c9384bd08644.png) 19: Menu de Usuários._

Menu de definições, onde administradores poderão alterar opções do programa, alterar regra de negócio, como horários ativos. Em Conteúdos Legais você pode definir a utilização de cookies ou politicas de privacidades. Já em Usuário Atual, você poderá ter acesso às suas informações, que são especiais por você ser um administrador. Por último, está um guia de informações do Easy!Appointment.

![](RackMultipart20210630-4-11du3mw_html_faaf5a04eb238e51.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_d63bb012a44e9dd6.png) 20: Menu de Definições._

1.
# Códigos do Projeto

Aqui será demonstrado alguns códigos do projetos e suas funcionalidades

  1.
## config.php

![](RackMultipart20210630-4-11du3mw_html_d49454542764d100.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_9b72420a178ecdbe.png) 21: Configurações Gerais no Config.php_

Defini as configurações gerais da aplicação, na BASE\_URL o endereço e porta da aplicação, na LANGUAGE define o idioma da aplicação e em DEBUG\_MODE, permite obter maiores resultados da aplicação, principalmente retornos de CRUD.

![](RackMultipart20210630-4-11du3mw_html_530ca2cff83831dd.gif)

_Figura ![](RackMultipart20210630-4-11du3mw_html_8314535231fbe872.png) 22: Configurações de Bando de Dados no Config.php_

Configurações do banco de dados, DB\_HOST indica o software de banco utilizado, o DB\_NAME indica o banco de dados onde está às tabelas utilizadas, DB\_USERNAME é o login do usuário do banco de dados e DB\_PASSWORD sua senha, essa configuração permite o software acessar o banco de dados para fazer os CRUD.

  1.
## application\config\config.php

Arquivo onde é feita a configuração do software, linguagens a utilizar, tipo de caracteres aceito na url, diretório de erros, formato da data, etc.

  1.
## application\config\constants.php

Começando na linha 48, define constantes que serão utilizadas ao usar dados.

  1.
## application\config\databese.php

Configura a conexão com o banco de dados(hostnamo, username, password, database), qual o tipo de banco que será utilizado(dbdriver), o tipos de caracteres utilizados pelo banco(dbcollat), entre outros. Os &quot;Config::&quot; que aparecem na imagem acima estão pegando a informação do config.php que está na pasta principal do projeto.

  1.
## application\config\routes.php

Definição das rotas que serão usadas ao acessar recursos no aplicativo.

  1.
## application\controller\Appointments.php

Onde é feito o controle, utilizando rotas para outros módulos, verificações de erros, carregamento de variáveis com valores que serão utilizados para consultar, marcar consultas ou deletar consultas.

  1.
## application\controller\Backend\_api.php

Nessa classe, o calendário é montado e tratado, com métodos para fazer ou chamar as consultas e mostrá-las em tela, inserção de filtros de pesquisa, tratamento de e-mail´s, tratamento de usuários, consultas, médicos, etc.

  1.
## application\controller\Backend.php

Inicia as variáveis que serão usadas na aplicação e define seus valores de acordo com valores pré-definidos, permite alteração de acesso do usuário pelo administrador, quais variáveis serão acessadas e mostradas em cada tipo de acesso na aplicação e configurações adicionais para administradores.

  1.
## application\controller\Consents.php

Salva o consentimento do usuário usando seu IP e id em um arquivo JSON.

  1.
## application\controller\Console.php

Configura comando para utilizar o PHP console, possui a instalação, os primeiros dados a serem colocados no banco, backups e ativação ou desativação de sincronização do Google.

1.
# Implementações futuras

Aqui estão algumas sugestões de implementações que podem contribuir para o desenvolvimento e polimento do projeto.

1. Colocar relatórios necessários para os médicos(diagnóstico do paciente, lista de laudos médicos do paciente, entre outros).
2. Atualizar cronogramas no GitHub de tarefas feitas e à fazer.
3. Montar conexão com o banco de dados para salvar dados.
4. Montar um banco mais consistente em relação às informações mostradas ao usuário.
5. Limpar o código de comentários desnecessários e códigos já não mais utilizados.
6. Corrigir o nome de variáveis no código para variáveis mais condizentes com a proposta.
7. Verificar a opção de remover o nome Easy!Appointments das telas de acesso sem ferir os direitos da licença.
8. Reunião semanal da equipe para conversar sobre o projeto, com dia e horário onde todos os membros possam estar presentes(uma sugestão da nossa equipe).
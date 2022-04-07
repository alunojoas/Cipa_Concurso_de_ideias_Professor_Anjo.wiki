#  CIPA - Concurso de ideias Professor anjo.(WIKI)

### ## Cipa
## Desenvolvedores:
Andrielly Firmino;
Joás José;
Jadielson Martinho;
Lavínia wiliane.

## Github 
https://github.com/alunojoas/Cipa_Concurso_de_ideias_Professor_Anjo.git

## User Stories

**US1 - Cadastro de Usuários**
**Como : um estudante;**
**Eu quero: me cadastrar no sistema (CIPA).**
**Para : inscrever ideias e também poder votar nas ideias dos demais.**

Cenário 01 : E-mail válido.
            Dado que : inserido um e-mail no campo "E-mail";
            Quanto : preenchido o campo "e-mail";
            Então : o sistema valida o e-mail.

Cenário 02 : e-mail inválido.
             Dado que : o usuário click no campo "e-mail";
             Quando : não preenchido o campo "e-mail";
             Então : ele deve receber um alert, "E-mail inválido.

Cenário 03 : e-mail em branco.
             Dado que : o usuário click no campo "e-mail";
             Quando : não preenchido o campo email;
             Então: o usuário deverá receber um alert, "obrigatório".

Cenário 04 : senha inválida.
             Dado que : o usuário clica no campo " senha";
             Quando : inserido a  senha incorreta;
              Então : o usuário deverá receber um alerta na tela.

Cenário 05 : senha em branco.
 Dado que : o usuário não clicar no campo "senha";
 Quando : não inserido uma senha no campo "senha";
 Então : o usuário deverá receber um alert "obrigatório".

Cenário 06 : nome inválido.
              Dado que : o usuário clica no campo "nome";
              Quando : inserido um nome já cadastrado, números ou caracteres;
              Então : o usuário deverá receber a mensagem "inválido".

Cenário 07 : nome em branco.
  Dado que : o usuário não clicar no campo "nome";
  Quando : não inserido o nome no campo "nome";
  Então : deverá mostrar a mensagem "obrigatório".


**US2 - Login.**
**Como : um usuário;**
**Eu quero : poder logar no sistema cipa;**
**Para : acessar a página Home.**

Cenário 01 : e-mail inválido.
Dado que : o usuário click no campo "e-mail";
            Quando : não preenchido o campo "e-mail";
Então :  ele deve receber um alert, "E-mail inválido.

Cenário 02 : e-mail em branco.
             Dado que : o usuário click no campo "e-mail";
             Quando : não preenchido o campo email;
             Então: o usuário deverá receber um alert, "obrigatório".

Cenário 03 : senha inválida.
             Dado que : o usuário clica no campo " senha";

             Quando : inserido a  senha incorreta;
             Então : o usuário deverá receber um alerta na tela.

Cenário 04 : senha em branco.
 Dado que : o usuário não clicar no campo "senha";
 Quando : não inserido uma senha no campo "senha";
 Então : o usuário deverá receber um alert "obrigatório".

 Cenário 05 : login  pelas plataformas (Facebook e Google).        
 Dado que : o usuário clica em um dos ícones (Facebook e Google);
 Quando : direcionado a plataforma desejada;
 Então : o usuário irá entrar na página Home.


**US3 - inscrição de ideias/projetos.**
**Como : usuário já cadastrado no sistema e estudante;**
**Eu quero : cadastrar minha ideia/Projeto;**
**Para : Poder apresentar no concurso de ideias.**

Cenário 01 : Nome do líder inválido.
 Dado que : o usuário já cadastrado, entre na página "inscrições";
 Quando : inserido no campo "nome do líder" um nome já cadastrado   ou com número e caracteres;
  Então : o usuário receberá a mensagem "usuário já cadastrado".

Cenário 02 : nome do líder em branco.
 Dado que: o usuário já cadastrado, entre na página "inscrições";
 Quando : não inserido no campo, "nome do líder" o nome;
 Então : Ele receberá uma mensagem "obrigatório".

Cenário 03 : Título do projeto em inválido.
Dado que : o usuário já cadastrado, entre na página "inscrições ";
 Quando  : inserido um título já cadastrado;
Então: o usuário receberá a mensagem "projeto já cadastrado".

Cenário 04 : título do projeto em branco.
 Dado que : o usuário já cadastrado, entre na página "inscrições";
 Quando : não inserido um título ao projeto/idea;
 Então  : o usuário deverá receber a mensagem "obrigatório".

Cenário 05 : Descrever o projeto/ ideia.
 Dado que : o usuário já cadastrado, entre na página "inscrições";
 Quando : inserido mais de 700 caracteres no campo "descreva seu projeto";
 Então: o usuário não poderá inserir mais nada no campo.

Cenário 06 : campo "descreva o projeto" em branco.
 Dado que : o usuário já cadastrado, entre na página "inscrições";
 Quando: não preenchido o campo "descreva o projeto";
 Então :o usuário deverá receber a mensagem "obrigatório".




### Link do Figma : https://www.figma.com/file/glpGTcFY5w7Yz4fVh4Zjmr/CIPA?node-id=0%3A1


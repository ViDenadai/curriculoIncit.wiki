# Classe UserController.php
É uma classe do Controller responsável por tratar do cadastro de um novo usuário, login, recuperação de senha, adição/remoção de currículo do usuário comum, atualização do arquivo do currículo do usuário comum, adição/remoção de interesses da empresa. Está diretamente ligada às classes model Access.php e System.php 

## Função newAccount 
**_/newAccount_**

**_Description:_**
Criação de uma nova conta

**_Method:_** POST

**_Params:_** 

         {
             name: < string >,
             email: < string >,
             identity: < integer >,
             user_type: < boolean(0|1) >,
             password: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função login 
**_/login_**

**_Description:_**
Acesso à plataforma

**_Method:_** POST

**_Params:_** 

         {
            email: < string >,
            password: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

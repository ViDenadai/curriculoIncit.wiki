# Classe UserController.php
É uma classe do Controller responsável por verificar se já existe um usuário com um certo e-mail, tratar do cadastro de um novo usuário, login, recuperação de senha. Está diretamente ligada às classes model Access.php e Account.php 

## Função isEmailUnique
**_/isEmailUnique_**

**_Description:_**
Verifica se o e-mail já está atrelado à um usuário

**_Method:_** POST

**_Params:_** 

         {
             email: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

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
**_/login2_**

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
            data: [ 
               token: < string >
               user_type: < boolean(0|1) >
            ]
         }

## Função forgotMyPass
**_/forgotMyPass_**

**_Description:_**
1ª Parte da Recuperação de senha - Responsável por tratar a inserção na tabela request_password e enviar o e-mail ao usuário

**_Method:_** POST

**_Params:_** 

         {
            email: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ] 
         }

## Função verifyHashChangePass
**_/verifyHashChangePass_**

**_Description:_**
2ª Parte da Recuperação de senha - Comparação da hash e do id(key => hash e id do usuário criptografados) provenientes do email com as entradas da tabela request_password

**_Method:_** GET

**_Params:_** 

         {
            key: < Token(string) >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função changeMyPass
**_/changeMyPass_**

**_Description:_**
3ª Parte da Recuperação de senha - Alteração da senha

**_Method:_** POST

**_Params:_** 

         {
            key: < Token(string) >,
            newPass: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

# Classe CurriculumController.php
É uma classe do Controller responsável pela adição/remoção/recuperação de currículo do usuário comum, atualização do arquivo do currículo do usuário comum, adição/remoção de interesses da empresa, busca de currículos por interesse. Está diretamente ligada às classes model Account.php, FileHandler.php e System.php. 


## Função addCurriculum
**_/addCurriculum_**

**_Description:_**
Adição de um novo currículo do usuário comum

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Method:_** POST

**_Params:_** 

         {
            area: < string >,
            course: < string >,
            file: < file >,
            institute: < string >,
            graduate_year: < integer >,
            habilities: [ string ]
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função addInterests
**_/addInterests_**

**_Description:_**
Adição de novos interesses da empresa

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Method:_** POST

**_Params:_** 

         {
            interests: [ string ]
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função deleteInterest
**_/deleteInterest_**

**_Description:_**
Remoção de um interesse da empresa

**_Method:_** DELETE

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Params:_** 

         {
            interest: < string >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função updateCurriculum
**_/updateCurriculum_**

**_Description:_**
Atualização do arquivo de currículo do usuário comum

**_Method:_** POST

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Params:_** 

         {
            file: < file >
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função removeCurriculum
**_/removeCurriculum_**

**_Description:_**
Remoção do currículo do usuário comum

**_Method:_** DELETE

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ ]
         }

## Função searchCurByInt
**_/searchCurByInt_**

**_Description:_**
Busca dos currículos ligados à uma lista de interesses fornecidos pela empresa

**_Method:_** GET

**_Params:_** 

         {
            interests: [ string ]
         }

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [ 
               curricula: [
                  {
                     name: < string >,    
                     area: < string >,
                     course: < string >,
                     graduate_year: < integer >,
                     hash_file: < string >,
                     institute: < string >,
                     reg_up: < dateTime >,
                     habilities: [ string ]
                  }
               ]
            ]
         }

## Função searchCurByAllInt
**_/searchCurByAllInt_**

**_Description:_**
Busca dos currículos ligados à todos os interesses de uma empresa

**_Method:_** GET

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [
               curricula: [
                  {
                     name: < string >,    
                     area: < string >,
                     course: < string >,
                     graduate_year: < integer >,
                     hash_file: < string >,
                     institute: < string >,
                     reg_up: < dateTime >,
                     habilities: [ string ]
                  }
               ]
            ]
         }

## Função searchInt
**_/searchInt_**

**_Description:_**
Busca os interesses de uma empresa

**_Method:_** GET

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [
               interests: [ string ]
            ]
         }

## Função getCurriculum
**_/getCurriculum_**

**_Description:_**
Busca o currículo do usuário e as habilidades ligadas à ele

**_Method:_** GET

**_Header:_** 

         {
            Authorization: < Token(string) >
         {

**_Response:_** JSON

         {
            code: < integer(200|400) >,
            message: < string >
            data: [
               curricula: [
                  {
                     name: < string >,    
                     area: < string >,
                     course: < string >,
                     graduate_year: < integer >,
                     hash_file: < string >,
                     institute: < string >,
                     reg_up: < dateTime >,
                     habilities: [ string ]
                  }
               ]
            ]
         }
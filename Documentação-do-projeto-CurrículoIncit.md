# Classe UserController.php
É uma classe do Controller responsável por tratar do cadastro de um novo usuário, login, recuperação de senha, adição/remoção de currículo do usuário comum, atualização do arquivo do currículo do usuário comum, adição/remoção de interesses da empresa. Está diretamente ligada às classes model Access.php e System.php 

## Função newAccount 
/IntecPhp/Controller/UserController

Description:
Criação de uma nova conta

method: POST
Params: 
{
   name: <string>,
   email: <string>,
   identity: <integer>,
   user_type: <boolean(0|1)>,
   password: <string>
}
Response: JSON
{
    code: <integer(200|400)>,
    message: <string>
    data: []
}

## Função login 
/IntecPhp/Controller/UserController

Description:
Acesso à plataforma

method: POST
Params: 
{
   email: <string>,
   password: <string>
}
Response: JSON
{
    code: <integer(200|400)>,
    message: <string>
    data: []
}

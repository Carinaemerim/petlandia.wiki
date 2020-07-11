## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
07/07/2020| 2.0    | Criação de casos de teste| Carina Leal
08/07/2020| 2.1    | Correção nos títulos dos casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a remoção de um cadastro de usuário da plataforma. Não será permitido criar uma nova conta de usuário com nome de usuário e cpf que foram removidos anteriormente.

## Caso de Uso
- [cdU010 - Banir Usuário](https://github.com/Carinaemerim/petlandia/wiki/Banir-usu%C3%A1rio)


### Caso 1 - Verificar se é possível banir um usuário. 

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E possuo permissão de administrador
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu Clicar em Visualizar um usuário
    E clicar em Bloquear usuário
    E na modal de confirmação clicar em confirmar
    Então a modal será fechada 
    E o usuário será removido da lista de usuários da plataforma.
```   

### Caso 2 - Verificar se é possível cancelar o processo de banir usuário.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E possuo permissão de administrador
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu Clicar em Visualizar um usuário
    E clicar em Bloquear usuário
    E na modal de confirmação clicar em cancelar
    Então a modal será fechada 
    E serei retornado ao cadastro do usuário.
```   

### Caso 3 - Verificar que não deve ser possível um Administrador banir seu próprio usuário.

```gherkin
    Dado que estou cadastrado na plataforma
    E possuo permissão de administrador
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu Clicar em Visualizar sobre meu próprio usuário
    E clicar em Bloquear usuário
    E na modal de confirmação clicar em confirmar
    Então uma mensagem de erro será exibida
    E a modal será fechada 
    E serei retornado ao cadastro do usuário.
```  

### Caso 4 - Verificar se é possível criar usuário utilizando um cpf  banido anteriormente.

```gherkin
    Dado que meu cadastro foi banido anteriormente da plataforma
    E eu desejo criar meu cadastro novamente
    Quando eu Clicar em Criar cadastro
    E preencher todas as informações requeridas
    E no campo cpf, inserir meu cpf
    Então uma mensagem de erro será exibida
    E o cadastro não será criado. 
```

### Caso 5 - Verificar se é possível criar usuário utilizando nome de usuário banido anteriormente.

```gherkin
    Dado que meu cadastro foi banido anteriormente da plataforma
    E eu desejo criar meu cadastro novamente
    Quando eu Clicar em Criar cadastro
    E preencher todas as informações requeridas
    E no campo nome de usuário, inserir meu nome de usuário igual ao nome de usuário banido anteriormente
    Então uma mensagem de erro será exibida
    E o cadastro não será criado. 
```
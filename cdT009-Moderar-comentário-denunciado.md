## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
07/07/2020| 2.0    | Criação de casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a funcionalidade de moderação de comentários que foram denunciados por usuários da plataforma. O usuário moderador ou administrador poderá verificar o conteúdo denunciado e definir se o comentário poderá retornar para a plataforma ou será definitivamente removido.

## Caso de Uso
- [cdU009 - Moderar comentário denunciado](https://github.com/Carinaemerim/petlandia/wiki/Moderar-coment%C3%A1rio-denunciado)


### Caso 1 - Banir Usuário

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu Clicar em Visualizar um usuário
    E clicar em Bloquear usuário
    E na modal de confirmação clicar em confirmar
    Então a modal será fechada 
    E o usuário será removido da lista de usuários da plataforma.
```   

### Caso 2 - Cancelar processo Banir Usuário

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu Clicar em Visualizar um usuário
    E clicar em Bloquear usuário
    E na modal de confirmação clicar em cancelar
    Então a modal será fechada 
    E serei retornado ao cadastro do usuário.
```   

### Caso 3 - Administrador banir seu próprio usuário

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
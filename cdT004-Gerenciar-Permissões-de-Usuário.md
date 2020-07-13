## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal
13/07/2020| 2.0    | Adição casos de teste e passos | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção, bem como as opções de filtro por cidade ou tipo e animal.

## Caso de Uso
- [cdU004 - Gerenciar Permissões de Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Permiss%C3%B5es-de-Usu%C3%A1rio)

### Caso 1 - Verificar se é possível adicionar permissão de moderador a um usuário logado.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Usuário"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Moderador na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão sera "Moderador".
```   

### Caso 2 - Verificar se é possível adicionar permissão de Administrador a um usuário logado.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Usuário"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Administrador na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão sera "Administrador".
``` 
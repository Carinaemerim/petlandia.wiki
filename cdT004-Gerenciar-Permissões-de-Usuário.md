## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal
13/07/2020| 2.0    | Adição casos de teste e passos | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger o gerenciamento de permissões de usuário.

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
    E no cadastro do usuário sua permissão será "Moderador".
```   

### Caso 2 - Verificar se é possível adicionar permissão de Administrador a um usuário.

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
    E no cadastro do usuário sua permissão será "Administrador".
``` 

### Caso 3 - Verificar se é possível adicionar permissão de administrador a um moderador.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Moderador"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Administrador na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão será "Administrador".
``` 

### Caso 5 - Verificar se é possível adicionar permissão de usuário a um moderador.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Moderador"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Usuário na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão será "Usuário".
``` 

### Caso 5 - Verificar se é possível adicionar permissão de usuário a um administrador.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Administrador"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Usuário na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão será "Usuário".
``` 

### Caso 6 - Verificar se é possível adicionar permissão de moderador a um administrador.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista com permissão "Administrador"
    Quando eu clicar em Editar Permissão
    E selecionar a opção Moderador na modal de Editar permissão
    E clicar em confirmar
    Então a modal será fechada
    E no cadastro do usuário sua permissão será "Moderador".
``` 

### Caso 7 - Verificar se quando um administrador acessa seu próprio usuário, a opção de Editar Permissão é bloqueada.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu clicar em visualizar sobre meu próprio usuário na lista de usuários    
    Então a opção de Editar permissão é apresentada inativa.
``` 

### Caso 8 - Verificar se é possível cancelar a alteração de permissão na modal de Editar Permissão.

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu sou um usuário administrador
    E eu clico em Gerenciar
    E clico em Usuários
    E clico em visualizar sobre um dos usuário da lista
    Quando eu clicar em Editar Permissão
    E selecionar uma opção na modal de Editar permissão
    E clicar em Cancelar
    Então a modal será fechada
    E no cadastro do usuário sua permissão permanecerá a mesma que constava inicialmente.
``` 
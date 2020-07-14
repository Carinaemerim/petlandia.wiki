## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal
13/07/2020| 2.0    | Versão inicial documento | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger o gerenciamento de comentários, sua criação e exclusão.

## Caso de Uso
- [cdU003 - Gerenciar Comentários](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Coment%C3%A1rios)

### Caso 1 - Verificar se um usuário logado consegue adicionar um comentário em um anúncio.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu clicar no campo de texto na seção comentários
    E digitar o texto desejado
    E clicar em Enviar
    Então o comentário será apresentado no anúncio.
```   

### Caso 2 - Verificar que uma mensagem de erro é apresentada ao tentar adicionar um comentário com menos de 5 caracteres.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu clicar no campo de texto na seção comentários
    E digitar um texto com menos de 5 caracteres
    E clicar em Enviar
    Então uma mensagem de erro será apresentada
    E o comentário não é apresentado no anúncio.
``` 

### Caso 3 - Verificar que uma mensagem de erro é apresentada ao tentar adicionar um comentário com mais de 250 caracteres.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu clicar no campo de texto na seção comentários
    E digitar um texto com mais de 250 caracteres
    E clicar em Enviar
    Então uma mensagem de erro será apresentada
    E o comentário não é apresentado no anúncio.
```

### Caso 4 - Verificar que uma mensagem de erro é apresentada ao tentar adicionar um comentário em branco.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu clicar no campo de texto na seção comentários
    E não digitar nenhum texto
    E clicar em Enviar
    Então uma mensagem de erro será apresentada.
``` 

### Caso 5 - Verificar se quando um usuário não logado tenta adicionar um comentário, ele é redirecionado para a tela de login.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu não estou logado
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu clicar no campo de texto na seção comentários
    E digitar o texto desejado
    E clicar em Enviar
    Então serei redirecionado para a tela de login.
``` 

### Caso 6 - Verificar se um usuário logado consegue excluir seu comentário de um anúncio.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial, onde deixei um comentário anteriormente, para verificar seus detalhes
    Quando eu clicar no link Remover Comentário na seção comentários em um comentário que eu adicionei
    E clicar em Confirmar na modal de Remover Comentário
    Então uma mensagem de sucesso será apresentada
    E o comentário será removido do anúncio.
```   

### Caso 7 - Verificar se quando usuário logado visualiza um comentário que não foi deixado por ele, a opção de excluir não é apresentada.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu visualizar comentários deixados por outro usuário
    Então a opção Excluir comentário não é apresentada.
    E a opção reportar comentário é apresentada.
``` 

### Caso 8 - Verificar se quando um moderador visualiza um comentário que não foi deixado por ele, a opção de excluir não é apresentada.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E sou um usuário moderador
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu visualizar comentários deixados por outro usuário
    Então a opção Excluir comentário não é apresentada
    E a opção reportar comentário é apresentada.
``` 

### Caso 9 - Verificar se quando um administrador visualiza um comentário que não foi deixado por ele, a opção de excluir é apresentada.

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E eu estou logado no sistema
    E sou um usuário administrador
    E clico sobre um anúncio na página inicial para verificar seus detalhes
    Quando eu visualizar comentários deixados por outro usuário
    Então a opção Excluir comentário é apresentada.
``` 
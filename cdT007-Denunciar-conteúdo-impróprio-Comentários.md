## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
11/07/2020| 1.0    | Versão inicial documento | Carina Leal
11/07/2020| 2.0    | Adição dos casos de teste | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a denúncia de comentários por usuários da plataforma. O usuário logado poderá denunciar comentários que julgue impróprio. Um usuário não poderá denunciar seu próprio comentário.

## Caso de Uso
- [cdU007 - Denunciar conteúdo impróprio Comentários](https://github.com/Carinaemerim/petlandia/wiki/Denunciar-Conte%C3%BAdo-Impr%C3%B3prio---Coment%C3%A1rios)


### Caso 1 - Verificar se é possível denunciar um comentário.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    E eu clico em Denunciar Comentário
    Quando eu Clicar em Denunciar comentário
    E inserir um motivo na modal de Reportar comentário
    E clicar em Confirmar
    Então a modal será fechada 
    E o comentário será removido do anúncio
    E o comentário será adicionado a lista de comentários denunciados.
```   

### Caso 2 - Verificar se ao não inserir motivo da denúncia, uma mensagem de erro é exibida.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    E eu clico em Denunciar Comentário
    Quando eu Clicar em Denunciar comentário
    E deixar o campo motivo na modal de Reportar comentário em branco.
    E clicar em Confirmar
    Então uma mensagem de erro deverá ser apresentada.
```  

### Caso 3 - Verificar se a opção de denunciar comentário não é apresentada para um usuário não logado.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    E eu não estou logado na aplicação
    Quando eu acesso o comentário
    Então a opção Denunciar comentário não é apresentada.
```  

### Caso 4 - Verificar se é possível cancelar o processo de denuncia de comentário.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    E eu clico em Denunciar Comentário
    Quando eu Clicar em Denunciar comentário
    E clicar em Cancelar na modal de confirmação de denuncia
    Então a modal é fechada
    E o comentário é apresentado no anúncio.
```  

### Caso 5 - Verificar se a opção Denunciar comentário não é apresentada quando o comentário é de autoria do usuário logado.

```gherkin
    Dado que existe um comentário inserido por mim em um anúncio na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu acesso o comentário feito por mim
    Então a opção Denunciar comentário não é apresentada.
```  

### Caso 6 - Verificar se uma mensagem de erro é apresentada quando o usuário insere menos de dez caracteres no campo Motivo na modal de reportar anúncio.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista que possui um comentário
    Quando eu Clicar em Denunciar comentário
    E inserir um motivo na modal de Reportar comentário com menos de dez caracteres
    E clicar em Confirmar
    Então uma mensagem de erro é exibida
    E a modal não é fechada.
```  

### Caso 7 - Verificar se é possível reportar comentário inserindo campo motivo na modal de reportar comentário que contenha dez caracteres.

```gherkin
    Dado que existe um comentário em um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista que possui um comentário
    Quando eu Clicar em Denunciar comentário
    E inserir um motivo na modal de Reportar comentário com menos de dez caracteres
    E clicar em Confirmar
    Então a modal é fechada
    E o comentário não será mais exibido na plataforma
    E o comentário será adicionado a lista de comentários denunciados.
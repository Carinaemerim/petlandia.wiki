## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
11/07/2020| 1.0    | Versão inicial documento | Carina Leal
11/07/2020| 2.0    | Adição dos casos de teste | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a denúncia de anúncios por usuários da plataforma. O usuário logado poderá denunciar anúncios que julgue possuírem conteúdo impróprio.

## Caso de Uso
- [cdU006 - Denunciar conteúdo impróprio Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Denunciar-Conte%C3%BAdo-Impr%C3%B3prio---An%C3%BAncios)


### Caso 1 - Verificar se é possível denunciar um anúncio.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu clicar no ícone Reportar Anúncio
    E inserir um motivo na modal de Reportar anúncio
    E clicar em Confirmar
    Então a modal será fechada 
    E o anúncio não será mais exibido na plataforma
    E o anúncio será adicionado a lista de anúncios denunciados.
```   

### Caso 2 - Verificar se ao não inserir motivo da denúncia, uma mensagem de erro é exibida.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu clicar no ícone Reportar Anúncio
    E deixar o campo motivo na modal de Reportar anúncio em branco.
    E clicar em Confirmar
    Então uma mensagem de erro deverá ser apresentada.
```  

### Caso 3 - Verificar se a opção de denunciar anúncio não é apresentada para um usuário não logado.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E eu não estou logado na aplicação
    Quando eu clicar sobre o anúncio
    Então a opção Denunciar anúncio não é apresentada.
```  

### Caso 4 - Verificar se é possível cancelar o processo de denuncia de anúncio.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu clicar no ícone Reportar Anúncio
    E clicar em Cancelar na modal de reportar anúncio
    Então a modal será fechada 
    E o anúncio é apresentado na plataforma.
```  

### Caso 5 - Verificar se a opção Denunciar anúncio não é apresentada quando o anúncio é de autoria do usuário logado.

```gherkin
    Dado que existe um anúncio criado por mim na plataforma
    Quando eu clico em Ver anúncios
    E clico sobre o anúncio que eu criei na lista
    Então a opção Reportar anúncio não é apresentada.
```  
### Caso 6 - Verificar se uma mensagem de erro é apresentada quando o usuário insere menos de dez caracteres no campo Motivo na modal de reportar anúncio.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu clicar no ícone Reportar Anúncio
    E inserir um motivo na modal de Reportar anúncio com menos de dez caracteres
    E clicar em Confirmar
    Então uma mensagem de erro é exibida
    E a modal não é fechada.
```  

### Caso 7 - Verificar se é possível reportar anúncio inserindo campo motivo na modal de reportar anúncio que contenha dez caracteres.

```gherkin
    Dado que existe um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E clico sobre um anúncio da lista
    Quando eu clicar no ícone Reportar Anúncio
    E inserir um motivo na modal de Reportar anúncio com dez caracteres
    E clicar em Confirmar
    Então a modal será fechada 
    E o anúncio não será mais exibido na plataforma
    E o anúncio será adicionado a lista de anúncios denunciados.
``` 
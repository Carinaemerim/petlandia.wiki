## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
07/07/2020| 2.0    | Criação de casos de teste| Carina Leal
08/07/2020| 2.1    | Alteração no título  de casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a moderação de anúncios que foram denunciados por usuários da plataforma. O usuário moderador ou administrador poderá verificar o conteúdo denunciado e definir se o anúncio poderá retornar para a plataforma ou será definitivamente removido.

## Caso de Uso
- [cdU008 - Moderar anúncio denunciado](https://github.com/Carinaemerim/petlandia/wiki/Moderar-An%C3%BAncio-Denunciado)


### Caso 1 - Verificar se é possível  aceitar denúncia de anúncio. 

```gherkin
    Dado que existem anúncios denunciados na plataforma
    E eu clico em Gerenciar
    E clico em anúncios
    Quando eu Clicar em Aceitar em um anúncio denunciado
    E clicar em Confirmar na modal de confirmação
    Então a modal será fechada 
    E o anúncio será removido da lista de anúncios denunciados da plataforma.
```   

### Caso 2 - Verificar se ao clicar em link do anúncio em um anúncio da lista de anúncios denunciados, o usuário é direcionado para o anúncio corretamente.

```gherkin
    Dado que existem anúncios denunciados na plataforma
    E eu clico em Gerenciar
    E clico em Anúncios
    Quando eu Clicar em Link do anúncio
    Então sou direcionado para o Anúncio que foi denunciado. 
```   

### Caso 3 - Verificar se é possível Rejeitar denúncia de anúncio.

```gherkin
    Dado que existem anúncios denunciados na plataforma
    E eu clico em Gerenciar
    E clico em Anúncios
    Quando eu Clicar em Rejeitar em um anúncio denunciado
    E clicar em Confirmar na modal de confirmação
    Então a modal será fechada 
    E o anúncio será removido da lista de anúncios denunciados da plataforma
    E o anúncio será apresentado novamente na plataforma.
```   

### Caso 4 - Verificar se é possível cancelar processo de moderação de denúncia de anúncio. 

```gherkin
    Dado que existem anúncio denunciados na plataforma
    E eu clico em Gerenciar
    E clico em Anúncios
    Quando eu Clicar em Aceitar em um anúncio denunciado
    E clicar em Cancelar na modal de confirmação
    Então a modal será fechada 
    E serei direcionado a lista de anúncios denunciados.
```  
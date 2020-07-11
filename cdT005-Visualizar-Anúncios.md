## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
11/07/2020| 2.0    | Adição de casos de teste | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção e as opções de filtros.

## Caso de Uso
- [cdU005 - Visualizar Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Visualizar-An%C3%BAncios)

### Caso 1 - Verificar se é possível visualizar anúncios na página Ver anúncios.

```gherkin
    Dado que existe ao menos um anúncio cadastrado na plataforma
    Quando eu clico em Ver anúncios
    Então a lista de todos os anúncios é exibida.
```   

### Caso 2 - Verificar se é possível visualizar lista de cinco anúncios na página principal.

```gherkin
    Dado que existem ao menos cinco anúncios cadastrados na plataforma
    Quando eu acesso a Página inicial da plataforma
    Então uma lista de cinco anúncios é exibida.
```  

### Caso 3 - Verificar se é possível visualizar mais anúncios ao clicar em Ver mais na lista de cinco anúncios na página principal.

```gherkin
    Dado que existem ao menos cinco anúncios cadastrados na plataforma
    E eu acesso a Página inicial da plataforma
    E uma lista de cinco anúncios é exibida
    Quando eu clico em Ver mais
    Então a lista de todos os anúncios é exibida.
```  

### Caso 4 - Verificar se é possível visualizar a lista de anúncios sugeridos na página inicial quando usuário está logado.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu estou logado
    Quando eu acesso a Página inicial da plataforma
    Então um carrossel de anúncios sugeridos é exibido.
``` 

### Caso 5 - Verificar se é possível visualizar mais anúncios ao clicar em Ver mais no carrossel de anúncios sugeridos na página principal quando o usuário está logado.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu estou logado
    E eu acesso a Página inicial da plataforma
    E um carrossel de anúncios sugeridos é exibido
    Quando eu clico em Ver Mais
    Então uma lista com todos os anúncios sugeridos é exibida.
``` 

### Caso 6 - Verificar se quando o usuário seleciona filtros e clica em Buscar, uma lista de anúncios é retornada quando existem resultados.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu acesso a Página inicial da plataforma
    E eu seleciono os filtros que desejo buscar
    Quando eu clico em Buscar
    E existem resultados para o conjunto de filtros
    Então uma lista com os anúncios é exibida.
``` 

### Caso 7 - Verificar se quando o usuário seleciona filtros e clica em Buscar, uma mensagem é retornada quando não existem resultados.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu acesso a Página inicial da plataforma
    E eu seleciono os filtros que desejo buscar
    Quando eu clico em Buscar
    E não existem resultados para o conjunto de filtros
    Então uma mensagem informando que a busca não retornou resultados é exibida.
``` 

### Caso 8 - Verificar se quando o usuário seleciona filtros e clica em Buscar, os resultados retornados são coerentes com os filtros selecionados.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu acesso a Página inicial da plataforma
    E eu seleciono os filtros que desejo buscar
    Quando eu clico em Buscar
    E existem resultados para o conjunto de filtros
    Então uma lista de anúncios é exibida de acordo com os filtros selecionados.

### Caso 9 - Verificar se é possível alterar filtros após realizar uma busca.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu realizei uma busca
    E eu altero os filtros que selecionei anteriormente
    Quando eu clico em Buscar
    E existem resultados para o conjunto de filtros
    Então uma lista de anúncios é exibida de acordo com os novos filtros selecionados.
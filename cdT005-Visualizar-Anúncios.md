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
```

### Caso 9 - Verificar se é possível alterar filtros após realizar uma busca.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu realizei uma busca
    E eu altero os filtros que selecionei anteriormente
    Quando eu clico em Buscar
    E existem resultados para o conjunto de filtros
    Então uma lista de anúncios é exibida de acordo com os novos filtros selecionados.
```

### Caso 10 - Verificar se a lista de anúncios sugeridos não é exibida para usuários que não estão logados.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu não estou logado
    Quando eu acesso a Página inicial da plataforma
    Então uma mensagem solicitando que eu me registre ou me autentique na plataforma é apresentada na seção de anúncios sugeridos
    E os anúncios sugeridos não são apresentados.
``` 

### Caso 11 - Verificar se quando o usuário não está logado e clica em Ver mais na seção de anúncios sugeridos, ele é redirecionado para login.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu não estou logado
    Quando eu acesso a Página inicial da plataforma
    E uma mensagem solicitando que eu me registre ou me autentique na plataforma é apresentada na sessão de anúncios sugeridos
    E eu clico no botão Ver mais
    Então sou redirecionado para tela de login.
``` 

### Caso 12 - Verificar se quando o usuário não está logado e clica no link Faça Login na seção de anúncios sugeridos, ele é redirecionado para login.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu não estou logado
    Quando eu acesso a Página inicial da plataforma
    E uma mensagem solicitando que eu me registre ou me autentique na plataforma é apresentada na sessão de anúncios sugeridos
    E eu clico no link para realizar login
    Então sou redirecionado para tela de login.
``` 

### Caso 13 - Verificar se quando o usuário não está logado e clica no link Registre-se na seção de anúncios sugeridos, ele é redirecionado para a paǵina Criar cadastro.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu não estou logado
    Quando eu acesso a Página inicial da plataforma
    E uma mensagem solicitando que eu me registre ou me autentique na plataforma é apresentada na sessão de anúncios sugeridos
    E eu clico no link para me registrar
    Então sou redirecionado para tela de Criar cadastro.
``` 

### Caso 14 - Verificar se é possível visualizar os detalhes de um anúncio ao clicar sobre um anúncio na página Ver anúncios.

```gherkin
    Dado que existe ao menos um anúncio cadastrado na plataforma
    E eu clico em Ver anúncios
    E a lista de todos os anúncios é exibida
    Quando eu clicar sobre um anúncio da lista
    Então a página de detalhes do anúncio deve ser exibida
    E os dados apresentados devem ser coerentes com o anúncio clicado.
```  

### Caso 15 - Verificar se é possível visualizar os detalhes de um anúncio ao clicar sobre um anúncio na lista de cinco anúncios na página inicial.

```gherkin
    Dado que existem ao menos cinco anúncios cadastrados na plataforma
    E eu acesso a página inicial
    E a lista de cinco anúncios é exibida
    Quando eu clicar sobre um anúncio da lista de cinco anúncios
    Então a página de detalhes do anúncio deve ser exibida
    E os dados apresentados devem ser coerentes com o anúncio clicado.
```  

### Caso 16 - Verificar se é possível visualizar os detalhes de um anúncio ao clicar sobre um anúncio no carrossel de anúncios sugeridos na página inicial.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu estou logado
    E eu acesso a página inicial
    E o carrossel de anúncios sugeridos é exibido
    Quando eu clicar sobre um anúncio da lista de sugeridos
    Então a página de detalhes do anúncio deve ser exibida
    E os dados apresentados devem ser coerentes com o anúncio clicado.
```  

### Caso 17 - Verificar se é possível navegar entre os anúncio do carrossel de anúncios sugeridos na página inicial.

```gherkin
    Dado que existem anúncios cadastrados na plataforma
    E eu estou logado
    E eu acesso a página inicial
    E o carrossel de anúncios sugeridos é exibido
    Quando eu clicar sobre a seta de próximo
    Então o carrossel deve apresentar o próximo anúncio.
``` 
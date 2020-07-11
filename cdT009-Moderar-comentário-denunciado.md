## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
07/07/2020| 2.0    | Criação de casos de teste| Carina Leal
08/07/2020| 2.1    | Alteração no título de casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a moderação de comentários que foram denunciados por usuários da plataforma. O usuário moderador ou administrador poderá verificar o conteúdo denunciado e definir se o comentário poderá retornar para a plataforma ou será definitivamente removido.

## Caso de Uso
- [cdU009 - Moderar comentário denunciado](https://github.com/Carinaemerim/petlandia/wiki/Moderar-coment%C3%A1rio-denunciado)


### Caso 1 - Verificar se é possível aceitar denúncia de comentário.

```gherkin
    Dado que existem comentários denunciados na plataforma
    E possuo permissão de moderador
    E eu clico em Gerenciar
    E clico em Comentários
    Quando eu Clicar em Aceitar em um comentário denunciado
    E clicar em Confirmar na modal de confirmação
    Então a modal será fechada 
    E o comentário será removido da lista de comentários denunciados da plataforma.
```   

### Caso 2 - Verificar Se ao clicar em link do anúncio em um comentário da lista de comentários denunciados, redireciona o usuário para anúncio corretamente. 

```gherkin
    Dado que existem comentários denunciados na plataforma
    E possuo permissão de moderador
    E eu clico em Gerenciar
    E clico em Comentários
    Quando eu Clicar em Link do anúncio
    Então sou direcionado para o anúncio onde foi inserido o comentário. 
```   

### Caso 3 - Verificar se é possível rejeitar uma denúncia de comentário.

```gherkin
    Dado que existem comentários denunciados na plataforma
    E possuo permissão de moderador
    E eu clico em Gerenciar
    E clico em Comentários
    Quando eu Clicar em Rejeitar em um comentário denunciado
    E clicar em Confirmar na modal de confirmação
    Então a modal será fechada 
    E o comentário será removido da lista de comentários denunciados da plataforma
    E o comentário será apresentado novamente no anúncio onde foi inserido.
```   

### Caso 4 - Verificar se é possível  Cancelar processo de moderação de denúncia de comentário.

```gherkin
    Dado que existem comentários denunciados na plataforma
    E possuo permissão de moderador
    E eu clico em Gerenciar
    E clico em Comentários
    Quando eu Clicar em Aceitar em um comentário denunciado
    E clicar em Cancelar na modal de confirmação
    Então a modal será fechada 
    E serei direcionado a lista de comentários denunciados.
```  
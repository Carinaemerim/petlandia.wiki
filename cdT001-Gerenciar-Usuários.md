## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
07/07/2020| 2.0    | Criação de casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger o gerenciamento de usuários que se trata da criação e edição deste cadastro.

## Caso de Uso
- [cdU001 - Gerenciar Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Usu%C3%A1rios)


### Cenário 1 - Criar cadastro

```gherkin
    Dado que existem usuários cadastrados na plataforma
    E eu clico em Gerenciar
    E clico em Usuários
    Quando eu 
    Então os cadastros inseridos com a cidade "Canoas" serão retornados para visualização.
```   
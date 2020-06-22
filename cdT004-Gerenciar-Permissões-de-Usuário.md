## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção, bem como as opções de filtro por cidade ou tipo e animal.

## Caso de Uso
- [cdU004 - Gerenciar Permissões de Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Permiss%C3%B5es-de-Usu%C3%A1rio)

### Cenário 1 - 

```gherkin
    Dado que existem anúncios cadastrados para a cidade de "Canoas"
    Quando eu selecionar a cidade Canoas no filtro por cidades
    Então os cadastros inseridos com a cidade "Canoas" serão retornados para visualização.
```   
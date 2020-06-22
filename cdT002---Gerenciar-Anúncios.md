## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção, bem como as opções de filtro por cidade ou tipo e animal.

## Caso de Uso
- [cdU002 - Gerenciar Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-An%C3%BAncios)

### Cenário 1 - 

```gherkin
    Dado que existem anúncios cadastrados para a cidade de "Canoas"
    Quando eu selecionar a cidade Canoas no filtro por cidades
    Então os cadastros inseridos com a cidade "Canoas" serão retornados para visualização.
```   

### Cenário 2 - 

```gherkin
    Dado que existem anúncios cadastrados com o tipo de animal "Cachorro Fêmea"
    Quando eu selecionar o tipo Cão no filtro por animais
    Então os cadastros inseridos com o tipo de animal "Cachorro Fêmea" serão retornados para visualização.
```

### Cenário 3 - 

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E existe um usuário "Voluntário" logado no sistema
    Quando for selecionado Ver Detalhes de um anúncio
    E o usuário "Voluntário" logado é o mesmo que criou o anúncio
    Então será possível editar ou excluir este anúncio.
```

### Cenário 4 - 

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E o usuário "Administrador" está logado no sistema
    Quando for selecionado Ver Detalhes de um anúncio
    Então será possível editar ou excluir este anúncio.
```

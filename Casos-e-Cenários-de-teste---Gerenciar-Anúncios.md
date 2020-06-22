## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção, bem como as opções de filtro por cidade ou tipo e animal.

## Caso de Uso
- [cdU001 - Gerenciar Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Usu%C3%A1rios)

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


- [cdU002 - Gerenciar Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-An%C3%BAncios)
- [cdU003 - Gerenciar Comentários](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Coment%C3%A1rios)
- [cdU004 - Gerenciar Permissões de Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Permiss%C3%B5es-de-Usu%C3%A1rio)
- [cdU005 - Visualizar Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Visualizar-An%C3%BAncios)
- [cdU006 - Denunciar Conteúdo Impróprio](https://github.com/Carinaemerim/petlandia/wiki/Denunciar-Conte%C3%BAdo-Impr%C3%B3prio)
- [cdU007 - Moderar Conteúdo Denunciado](https://github.com/Carinaemerim/petlandia/wiki/Moderar-Conte%C3%BAdo-Denunciado)
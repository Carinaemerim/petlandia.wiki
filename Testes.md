## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
17/03| 1.0    | Versão inicial documento | Carina Leal
18/03| 2.0    | Adicionados cenários de teste | Carina Leal
26/03| 2.1    | Cenário de Teste corrigido | Carina Leal



## Descrição da funcionalidade

Esta funcionalidade irá abranger a visualização de anúncios de animais disponíveis para adoção, bem como as opções de filtro por cidade ou tipo e animal.

## Caso de Uso
- [CdU001 Visualizar anúncios](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/cdU001---Visualizar-An%C3%BAncio)

## Regras de Negócio ou Critérios de Aceitação
- [RNG001](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng001)
- [RGN002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002)
- [RGN003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)
- [RGN004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004)
- [RGN005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005)
- [RGN006](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng006)

### Cenário 1 - [RGN001](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng001), [RGN003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)

```gherkin
    Dado que existem anúncios cadastrados para a cidade de "Canoas"
    Quando eu selecionar a cidade Canoas no filtro por cidades
    Então os cadastros inseridos com a cidade "Canoas" serão retornados para visualização.
```   

### Cenário 2 - [RGN002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002), [RGN003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)

```gherkin
    Dado que existem anúncios cadastrados com o tipo de animal "Cachorro Fêmea"
    Quando eu selecionar o tipo Cão no filtro por animais
    Então os cadastros inseridos com o tipo de animal "Cachorro Fêmea" serão retornados para visualização.
```

### Cenário 3 - [RGN004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004)

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E existe um usuário "Voluntário" logado no sistema
    Quando for selecionado Ver Detalhes de um anúncio
    E o usuário "Voluntário" logado é o mesmo que criou o anúncio
    Então será possível editar ou excluir este anúncio.
```

### Cenário 4 - [RGN005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005)

```gherkin
    Dado que existem anúncios cadastrados no sistema
    E o usuário "Administrador" está logado no sistema
    Quando for selecionado Ver Detalhes de um anúncio
    Então será possível editar ou excluir este anúncio.
```
## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06/2020| 1.0    | Versão inicial documento | Carina Leal
10/08/2020| 2.0    | Adicionados cenários e passos | Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger a criação de anúncios de animais disponíveis para adoção, bem como edição e exclusão destes anúncios.

## Caso de Uso
- [cdU002 - Gerenciar Anúncios](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-An%C3%BAncios)

### Cenário 1 - Verificar se é possível criar um novo anúncio de animal disponível para adoção.

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    Quando eu clicar em Criar Anúncio
    Então o anúncio será criado
    E serei direcionado para os detalhes do anúncio criado
    E uma mensagem de sucesso é apresentada.
```   

### Cenário 2 - Verificar se, ao clicar em Criar anúncio com usuário não logado, ele é redirecionado para login.

```gherkin
    Dado não estou logado na plataforma
    Quando eu clicar em Criar Anúncio
    Então sou redirecionado para tela de login.
```

### Cenário 3 - Verificar se não é possível criar um anúncio com campo Título do Anúncio em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Título do anúncio em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 4 - Verificar se não é possível criar um anúncio com campo Nome do pet em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Nome do pet em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 5 - Verificar se não é possível criar um anúncio com campo CEP em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo CEP em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 6 - Verificar se não é possível criar um anúncio com campo CEP em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo CEP em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 7 - Verificar se não é possível criar um anúncio com campo Estado em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Estado em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 8 - Verificar se não é possível criar um anúncio com campo Cidade em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Cidade em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 9 - Verificar se não é possível criar um anúncio com campo Bairro em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Bairro em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 10 - Verificar se não é possível criar um anúncio com campo Endereço em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Endereço em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 11 - Verificar se não é possível criar um anúncio com campo Número em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Número em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 12 - Verificar se não é possível criar um anúncio com campo Foto Principal em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Foto principal em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```


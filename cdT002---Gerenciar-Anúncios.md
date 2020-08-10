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

### Cenário 6 - Verificar se não é possível criar um anúncio com campo Estado em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Estado em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 7 - Verificar se não é possível criar um anúncio com campo Cidade em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Cidade em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 8 - Verificar se não é possível criar um anúncio com campo Bairro em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Bairro em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 9 - Verificar se não é possível criar um anúncio com campo Endereço em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Endereço em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 10 - Verificar se não é possível criar um anúncio com campo Número em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Número em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 11 - Verificar se não é possível criar um anúncio com campo Foto Principal em branco

```gherkin
    Dado que estou logado na aplicação
    E clico em Criar Anúncio
    E eu preencho todos os campos requeridos do formulário corretamente
    E deixo o campo Foto principal em branco
    Quando eu clicar em Criar Anúncio
    Então uma mensagem de erro será apresentada
    E o anúncio não será criado.
```

### Cenário 12 - Verificar se é possível editar um anúncio de animal disponível para adoção.

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E eu altero os campos necessários corretamente
    Quando eu clicar em Atualizar Dados
    Então os novos dados serão salvos
    E serei direcionado para os detalhes do anúncio
    E uma mensagem de sucesso é apresentada.
```  

### Cenário 13 - Verificar se não é possível editar um anúncio com campo Título do Anúncio em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Título do anúncio, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 14 - Verificar se não é possível editar um anúncio com campo Nome do pet em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Nome do Pet, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 15 - Verificar se não é possível editar um anúncio com campo CEP em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo CEP, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 16 - Verificar se não é possível editar um anúncio com campo Estado em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Estado, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 17 - Verificar se não é possível editar um anúncio com campo Cidade em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Cidade, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 18 - Verificar se não é possível editar um anúncio com campo Bairro em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Bairro, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 19 - Verificar se não é possível editar um anúncio com campo Endereço em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Endereço, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 20 - Verificar se não é possível editar um anúncio com campo Número em branco

```gherkin
    Dado que estou logado na aplicação
    E possuo anúncios publicados
    E clico em Gerenciar anúncios
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Número, retiro o termo existente e o deixo em branco
    Quando eu clicar em Atualizar dados
    Então uma mensagem de erro será apresentada
    E o anúncio não será atualizado.
```

### Cenário 21 - Verificar se não é possível um usuário criar anúncio inserindo menos de 4 caracteres no campo Título do anúncio.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 4 caracteres no campo Título do anúncio
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 22 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 4 caracteres no campo Título do anúncio.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Título do anúncio, retiro o termo existente e insiro um com menos de 4 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 23 - Verificar se não é possível um usuário criar anúncio inserindo menos de 2 caracteres no campo Nome do Pet.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 2 caracteres no campo Nome do Pet
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 24 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 2 caracteres no campo Nome do Pet.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Nome do Pet, retiro o termo existente e insiro um com menos de 2 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 25 - Verificar se não é possível um usuário criar anúncio inserindo menos de 9 caracteres no campo CEP.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 9 caracteres no campo CEP
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 26 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 9 caracteres no campo CEP.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo CEP, retiro o termo existente e insiro um com menos de 9 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 27 - Verificar se não é possível um usuário criar anúncio inserindo menos de 2 caracteres no campo Estado.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 2 caracteres no campo Estado
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 28 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 2 caracteres no campo Estado.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Estado, retiro o termo existente e insiro um com menos de 2 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 29 - Verificar se não é possível um usuário criar anúncio inserindo menos de 3 caracteres no campo Cidade.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 3 caracteres no campo Cidade
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 30 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 3 caracteres no campo Cidade.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Cidade, retiro o termo existente e insiro um com menos de 3 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 31 - Verificar se não é possível um usuário criar anúncio inserindo menos de 3 caracteres no campo Bairro.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 3 caracteres no campo Bairro
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 32 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 3 caracteres no campo Bairro.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Bairro, retiro o termo existente e insiro um com menos de 3 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 33 - Verificar se não é possível um usuário criar anúncio inserindo menos de 3 caracteres no campo Endereço.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 3 caracteres no campo Endereço
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 34 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 3 caracteres no campo Endereço.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Endereço, retiro o termo existente e insiro um com menos de 3 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 35 - Verificar se não é possível um usuário criar anúncio inserindo menos de 10 caracteres no campo Descrição.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    E insiro menos de 10 caracteres no campo Descrição
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Anúncio
    Então uma mensagem de erro é exibida
    E o anúncio não será criado no sistema.
``` 

### Cenário 36 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 10 caracteres no campo Descrição.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    E no campo Descrição, retiro o termo existente e insiro um com menos de 10 caracteres
    Quando eu clicar no botão Atualizar dados
    Então uma mensagem de erro é apresentada
    E os dados do anúncio não serão alterados.
``` 

### Cenário 37 - Verificar se não é possível um usuário criar anúncio inserindo mais de 120 caracteres no campo Título do anúncio.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 120 caracteres no campo Título do anúncio
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 38 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 120 caracteres no campo Título do anúncio.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 120 caracteres no campo Título do anúncio
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 39 - Verificar se não é possível um usuário criar anúncio inserindo mais de 120 caracteres no campo Nome do Pet.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 120 caracteres no campo Nome do Pet
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 40 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 120 caracteres no campo Nome do Pet.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 120 caracteres no campo Nome do Pet
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 41 - Verificar se não é possível um usuário criar anúncio inserindo mais de 9 caracteres no campo CEP.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 9 caracteres no campo CEP
    Então apenas os 9 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 42 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 9 caracteres no campo CEP.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 9 caracteres no campo CEP
    Então apenas os 9 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 43 - Verificar se não é possível um usuário criar anúncio inserindo mais de 2 caracteres no campo Estado.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 2 caracteres no campo Estado
    Então apenas os 2 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 44 - Verificar se não é possível um usuário editar seu anúncio inserindo menos de 2 caracteres no campo Estado.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 2 caracteres no campo Estado
    Então apenas os 2 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 45 - Verificar se não é possível um usuário criar anúncio inserindo mais de 120 caracteres no campo Cidade.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 120 caracteres no campo Cidade
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 46 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 120 caracteres no campo Cidade.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 120 caracteres no campo Cidade
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 47 - Verificar se não é possível um usuário criar anúncio inserindo mais de 120 caracteres no campo Bairro.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 120 caracteres no campo Bairro
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 48 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 120 caracteres no campo Bairro.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 120 caracteres no campo Bairro
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 49 - Verificar se não é possível um usuário criar anúncio inserindo mais de 120 caracteres no campo Endereço.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 120 caracteres no campo Endereço
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 50 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 120 caracteres no campo Endereço.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 120 caracteres no campo Endereço
    Então apenas os 120 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 51 - Verificar se não é possível um usuário criar anúncio inserindo mais de 10000 caracteres no campo Descrição.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Criar Anúncio
    Quando eu tento inserir mais de 10000 caracteres no campo Descrição
    Então apenas os 10000 primeiros caracteres digitados são apresentados no campo.
``` 

### Cenário 52 - Verificar se não é possível um usuário editar seu anúncio inserindo mais de 10000 caracteres no campo Descrição.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Publicados
    E clico em um anúncio da lista
    E clico em Editar
    Quando eu tento inserir mais de 10000 caracteres no campo Descrição
    Então apenas os 10000 primeiros caracteres digitados são apresentados no campo.
``` 


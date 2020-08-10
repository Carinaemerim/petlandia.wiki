## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
19/07/2020| 2.0    | Criação de casos de teste| Carina Leal
10/08/2020| 3.0    | Adição de mais casos de teste| Carina Leal

## Descrição da funcionalidade

Esta funcionalidade irá abranger o gerenciamento de usuários que se trata da criação e edição deste cadastro.

## Caso de Uso
- [cdU001 - Gerenciar Usuário](https://github.com/Carinaemerim/petlandia/wiki/Gerenciar-Usu%C3%A1rios)


### Cenário 1 - Verificar se é possível um usuário criar seu cadastro.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E preencho todos os dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então o cadastro será criado no sistema
    E o usuário será direcionado para a tela de login
    E será possível realizar o login utilizando os dados cadastrados anteriormente.
```   

### Cenário 2 - Verificar se não é possível um usuário criar cadastro com cpf já utilizado na criação de outro cadastro.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E no campo cpf insiro um cpf já cadastrado no sistema
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```   

### Cenário 3 - Verificar se não é possível um usuário criar cadastro com nome de usuário já utilizado na criação de outro cadastro.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E no campo nome de usuário insiro um termo já cadastrado no sistema
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```  

### Cenário 4 - Verificar se não é possível um usuário criar cadastro deixando o campo nome de usuário em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo nome de usuário em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```  

### Cenário 5 - Verificar se não é possível um usuário criar cadastro deixando o campo cpf em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo cpf em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 6 - Verificar se não é possível um usuário criar cadastro deixando o campo Insira sua senha em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Insira sua senha em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 7 - Verificar se não é possível um usuário criar cadastro deixando o campo Confirme sua senha em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Confirme sua senha em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 8 - Verificar se não é possível um usuário criar cadastro inserindo termos diferentes nos campos Insira sua senha e Confirme sua senha.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E preencho o campo Insira sua senha
    E preencho no campo Confirme sua senha, um termo diferente do inserido no campo Insira sua Senha
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 9 - Verificar se não é possível um usuário criar cadastro deixando o campo CEP em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo CEP em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 10 - Verificar se não é possível um usuário criar cadastro deixando o campo Estado em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Estado em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 11 - Verificar se não é possível um usuário criar cadastro deixando o campo Cidade em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Cidade em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 12 - Verificar se não é possível um usuário criar cadastro deixando o campo Bairro em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Bairro em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 13 - Verificar se não é possível um usuário criar cadastro deixando o campo Endereço em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Endereço em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 14 - Verificar se não é possível um usuário criar cadastro deixando o campo Número em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Número em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 15 - Verificar se não é possível um usuário criar cadastro deixando o campo Nome em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Nome em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 16 - Verificar se não é possível um usuário criar cadastro deixando o campo Email em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Email em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 17 - Verificar se não é possível um usuário criar cadastro deixando o campo Telefone Residencial em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Telefone Residencial em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 18 - Verificar se é possível um usuário editar seu cadastro.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Meus Dados
    E clico em Editar
    E realizo as alterações necessárias corretamente
    Quando eu clicar no botão Atualizar dados
    Então os novos dados são salvos no cadastro
    E o uma mensagem de sucesso é apresentada.
``` 

### Cenário 19 - Verificar se é possível um usuário alterar sua senha se acesso.

```gherkin
    Dado que estou logado na aplicação
    E eu clico em Gerenciar
    E clico em Alterar Senha
    E clico em Editar
    E insiro minha senha antiga
    E cadastro a nova senha corretamente
    Quando eu clicar no botão Atualizar dados
    Então a nova senha será salva no sistema
    E o uma mensagem de sucesso é apresentada
    E será possível realizar login utilizando a nova senha cadastrada.
```   

### Cenário 2 - Verificar se não é possível um usuário criar cadastro com cpf já utilizado na criação de outro cadastro.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E no campo cpf insiro um cpf já cadastrado no sistema
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```   

### Cenário 3 - Verificar se não é possível um usuário criar cadastro com nome de usuário já utilizado na criação de outro cadastro.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E no campo nome de usuário insiro um termo já cadastrado no sistema
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```  

### Cenário 4 - Verificar se não é possível um usuário criar cadastro deixando o campo nome de usuário em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo nome de usuário em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
```  

### Cenário 5 - Verificar se não é possível um usuário criar cadastro deixando o campo cpf em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo cpf em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 6 - Verificar se não é possível um usuário criar cadastro deixando o campo Insira sua senha em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Insira sua senha em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 7 - Verificar se não é possível um usuário criar cadastro deixando o campo Confirme sua senha em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Confirme sua senha em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 8 - Verificar se não é possível um usuário criar cadastro inserindo termos diferentes nos campos Insira sua senha e Confirme sua senha.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E preencho o campo Insira sua senha
    E preencho no campo Confirme sua senha, um termo diferente do inserido no campo Insira sua Senha
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 9 - Verificar se não é possível um usuário criar cadastro deixando o campo CEP em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo CEP em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 10 - Verificar se não é possível um usuário criar cadastro deixando o campo Estado em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Estado em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 11 - Verificar se não é possível um usuário criar cadastro deixando o campo Cidade em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Cidade em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 12 - Verificar se não é possível um usuário criar cadastro deixando o campo Bairro em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Bairro em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 13 - Verificar se não é possível um usuário criar cadastro deixando o campo Endereço em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Endereço em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 14 - Verificar se não é possível um usuário criar cadastro deixando o campo Número em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Número em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 15 - Verificar se não é possível um usuário criar cadastro deixando o campo Nome em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Nome em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 16 - Verificar se não é possível um usuário criar cadastro deixando o campo Email em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Email em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 

### Cenário 17 - Verificar se não é possível um usuário criar cadastro deixando o campo Telefone Residencial em branco.

```gherkin
    Dado que não estou logado na aplicação
    E eu clico em Criar Cadastro
    E deixo o campo Telefone Residencial em branco
    E preencho os demais dados requeridos do formulário de criação de cadastro
    Quando eu clicar no botão Criar Cadastro
    Então uma mensagem de erro é exibida
    E o cadastro não será criado no sistema.
``` 
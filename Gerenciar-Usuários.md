## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
23/06| 2.0    | Adição dos fluxos alternativos e exceção | Carina Leal
10/08| 3.0    | Adição de fluxos alternativos e exceção | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de gerenciamento de usuários no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Visitante, Usuário logado, Moderador, Administrador <br> 

## Fluxo Principal de Eventos: Criar Usuário
P1. Usuário acessa o sistema. <br>
P2. Usuário clica em Criar Cadastro. <br>
P3. Usuário preenche todas as informações requeridas.<br>
P4. Usuário clica em Criar Cadastro. <br>
P5. Uma mensagem de sucesso é exibida e o usuário é direcionado para a página de detalhes do cadastro criado. <br>
O caso de uso se encerra.

## Fluxos Alternativos

### A1 Editar Usuário.
A1.1 Após execução de P5, usuário precisa editar um dado previamente cadastrado.<br>
A1.2 Usuário clica em Gerenciar.<br>
A1.3 Usuário clica em Meus Dados.<br>
A1.4 Usuário clica em editar.<br>
A1.5 Usuário realiza as alterações corretamente nos campos editáveis.<br>
A1.6 Usuário clica em Atualizar Dados.<br>
A1.7 Uma mensagem de sucesso é exibida e o usuário é direcionado para os Detalhes do seu cadastro.<br>
O caso de uso se encerra.<br>

### A2 Alterar Senha.
A2.1 Após execução de P5, usuário precisa alterar sua senha previamente cadastrada.<br>
A2.2 Usuário clica em Gerenciar.<br>
A2.3 Usuário clica em Alterar Senha.<br>
A2.4 Usuário realiza as alterações nos campos solicitados.<br>
A2.5 Usuário clica em Atualizar Dados.<br>
A2.6 Uma mensagem de sucesso é exibida e a nova senha é armazenada.<br>
O caso de uso se encerra.<br>

## Fluxos de Exceção:

### E1 Salvar cadastro com dados requeridos em branco.
E1.1 Após execução de P2, usuário não preenche todos os campos requeridos. <br>
E1.2 Usuário clica em Criar cadastro.<br>
E1.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E1.4 O cadastro não deve ser criado. <br>
O caso de uso se encerra.<br>

### E2 Criar cadastro com cpf/nome de usuário já utilizado em outro cadastro.
E2.1 Após execução de P3, usuário insere no campo cpf/nome de usuário uma informação já utilizada em outro cadastro. <br>
E2.2 Usuário clica em Criar cadastro.<br>
E2.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E2.4 O cadastro não deve ser criado. <br>
O caso de uso se encerra.<br>

### E3 Editar cadastro com dados requeridos em branco.
E3.1 Após execução de A1.4, usuário altera campos requeridos para vazio. <br>
E3.2 Usuário clica em Atualizar dados.<br>
E3.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E3.4 O cadastro não deve ser atualizado. <br>
O caso de uso se encerra.<br>

### E4 Editar cadastro com cpf/nome de usuário já utilizado em outro cadastro.
E4.1 Após execução de A1.4 usuário insere no campo cpf/nome de usuário uma informação já utilizada em outro cadastro. <br>
E4.2 Usuário clica em Atualizar Dados.<br>
E4.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E4.4 O cadastro não deve ser criado. <br>
O caso de uso se encerra.<br>

### E5 Salvar cadastro com dado inválido.
E5.1 Após execução de P2, usuário preenche todos os campos requeridos porém com algum dado inválido.<br>
E5.2 Usuário clica em Criar cadastro.<br>
E5.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E5.4 O cadastro não deve ser criado. <br>
O caso de uso se encerra.<br>

### E6 Editar cadastro com dado inválido.
E6.1 Após execução de A1.4, usuário realiza as alterações porém insere um dado inválido.<br>
E6.2 Usuário clica em Atualizar cadastro.<br>
E6.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E6.4 O cadastro não deve ser atualizado. <br>
O caso de uso se encerra.<br>

### E7 Alterar senha com dado inválido.
E6.1 Após execução de A2.3, usuário realiza as alterações porém insere um dado inválido.<br>
E6.2 Usuário clica em Atualizar cadastro.<br>
E6.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E6.4 A senha não deve ser atualizada. <br>
O caso de uso se encerra.<br>

### E8 Alterar senha com dados requeridos em branco.
E3.1 Após execução de A2.3, usuário altera campos requeridos para vazio. <br>
E3.2 Usuário clica em Atualizar dados.<br>
E3.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E3.4 A senha não deve ser atualizada. <br>
O caso de uso se encerra.<br>


## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
11/03| 1.0    | Versão inicial documento | Carina Leal
18/06| 2.0    | Adicionado fluxo principal | Carina Leal
24/06| 3.0    | Adicionado fluxos alternativos e de exceção | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de criação, edição e exclusão de anúncios de animais para adoção. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Usuário Logado, Voluntário, Administrador <br> 

## Fluxo Principal de Eventos: Criar anúncio
P1. Usuário realiza login na plataforma. <br>
P2. Usuário clica em Criar anúncio. <br>
P3. Usuário preenche todas as informações requeridas.<br>
P4. Usuário clica em Criar Anúncio. <br>
P5. Uma mensagem de sucesso é exibida e o usuário é direcionado para a página de detalhes do anúncio criado. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Editar Anúncio
A1.1 Após execução de P5, usuário precisa editar um dado no anúncio previamente cadastrado.<br>
A1.2 Usuário clica em Gerenciar.<br>
A1.3 No Menu Meus Anúncios, o Usuário clica em Todos.<br>
A1.4 Usuário clica sobre o anúncio da lista que deseja editar.<br>
A1.5 Usuário clica em editar.<br>
A1.6 Usuário realiza as alterações nos campos editáveis.<br>
A1.7 Usuário clica em Atualizar Anúncio.<br>
A1.8 Uma mensagem de sucesso é exibida e o usuário é direcionado para os Detalhes do anúncio.<br>
O caso de uso se encerra.<br>

### A2 Excluir Anúncio
A1.1 Após execução de P5, usuário decide excluir um anúncio previamente cadastrado.<br>
A1.2 Usuário clica em Gerenciar.<br>
A1.3 No Menu Meus Anúncios, o Usuário clica em Todos.<br>
A1.4 Usuário clica sobre o anúncio da lista que deseja editar.<br>
A1.5 Usuário clica em Excluir.<br>
A1.6 Usuário clica em Confirmar na modal de confirmação de exclusão. <br>
A1.7 Uma mensagem de sucesso é exibida e o usuário é direcionado para a lista de anúncios.<br>
O caso de uso se encerra.<br>

### A3 cancelar Excluir Anúncio
A1.1 Após execução de P5, usuário decide excluir um anúncio previamente cadastrado.<br>
A1.2 Usuário clica em Gerenciar.<br>
A1.3 No Menu Meus Anúncios, o Usuário clica em Todos.<br>
A1.4 Usuário clica sobre o anúncio da lista que deseja editar.<br>
A1.5 Usuário clica em Excluir.<br>
A1.6 Usuário clica em Cancelar na modal de confirmação de exclusão. <br>
A1.7 A modal de confirmação é fechada e o usuário é direcionado para o detalhe do anúncios.<br>
O caso de uso se encerra.<br>

### A4 Administrador excluir anúncio de outro usuário.
A4.1 Administrador realiza login na plataforma. <br>
A4.2 Administrador clica em Ver anúncios. <br>
A4.3 Administrador clica sobre um anúncio criado por outro usuário. <br>
A4.4 O administrador decide excluir o anúncio.<br>
A4.5 O administrador clica em Excluir.<br>
A4.6 Uma modal solicitando a confirmação da exclusão é apresentada.<br>
A4.7 O administrador clica em Confirmar.<br>
A4.8 A modal é fechada e o administrador é direcionado para a lista de anúncios. <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Salvar anúncio com dados requeridos em branco.
E1.1 Após execução de P2, usuário não preenche todos os campos requeridos.<br>
E1.2 Usuário clica em Criar anúncio.<br>
E1.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E1.4 O anúncio não deve ser criado. <br>
O caso de uso se encerra.<br>

### E2 Editar anúncio com dados requeridos em branco.
E1.1 Após execução de A1.4, usuário não preenche todos os campos requeridos.<br>
E1.2 Usuário clica em Atualizar anúncio.<br>
E1.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E1.4 O anúncio não deve ser atualizado. <br>
O caso de uso se encerra.<br>

### E3 Salvar anúncio com dado inválido.
E1.1 Após execução de P2, usuário preenche todos os campos requeridos porém com algum dado inválido.<br>
E1.2 Usuário clica em Criar anúncio.<br>
E1.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E1.4 O anúncio não deve ser criado. <br>
O caso de uso se encerra.<br>

### E4 Editar anúncio com dado inválido.
E1.1 Após execução de A1.4, usuário realiza as alterações porém insere um dado inválido.<br>
E1.2 Usuário clica em Atualizar anúncio.<br>
E1.3 Uma mensagem de erro informando o problema deve ser apresentada.<br>
E1.4 O anúncio não deve ser atualizado. <br>
O caso de uso se encerra.<br>



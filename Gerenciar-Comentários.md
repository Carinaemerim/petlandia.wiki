## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
25/06| 2.0    | Adicionados fluxo principal, alternativos e exceção | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de criação e edição de Comentários no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Usuário Logado, Moderador,Administrador<br> 

## Fluxo Principal de Eventos: Criar Comentário
P1. Usuário realiza login na plataforma. <br>
P2. Usuário clica em Ver anúncios. <br>
P3. Usuário clica sobre um anúncio para ver seus detalhes.<br>
P4. Na seção de comentários do anúncio, o usuário clica em Digite o Comentário. <br>
P5. O usuário insere o comentário desejado. <br>
P6. O usuário clica em Enviar. <br>
P7. Uma mensagem de sucesso é apresentada e o comentário é exibido na seção correspondente.<br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Criar comentário sem realizar autenticação na plataforma
A1.1 Usuário clica em ver Anúncios.<br>
A1.2 Usuário clica sobre um anúncio para ver seus detalhes.<br>
A1.3 Na seção de comentários do anúncio, o usuário clica em Digite o Comentário.<br>
A1.4. O usuário insere o comentário desejado. <br>
A1.5 O usuário clica em Enviar.<br>
A1.6 O usuário é direcionado para a página de login. <br>
A1.7 O usuário realiza o login. <br>
A1.8 O usuário é redirecionado para o anúncio e o comentário é exibido na seção correspondente. <br>
O caso de uso se encerra.

### A2 Excluir comentário
A2.1 Após execução de P6, o usuário decide excluir seu comentário.<br>
A2.2 O usuário clica em Remover Comentário.<br>
A2.3 Uma modal solicitando a confirmação da exclusão é apresentada.<br>
A2.4 O usuário clica em Confirmar.<br>
A2.5 A modal é fechada, o usuário é direcionado para a página do anúncio e o comentário é excluído. <br>
O caso de uso se encerra.

### A3 Cancelar processo de exclusão de comentário
A3.1 Após execução de P6, o usuário decide excluir seu comentário.<br>
A3.2 O usuário clica em Remover Comentário.<br>
A3.3 Uma modal solicitando a confirmação da exclusão é apresentada.<br>
A3.4 O usuário clica em Cancelar.<br>
A3.5 A modal é fechada, o usuário é direcionado para a página do anúncio e o comentário não é excluído. <br>
O caso de uso se encerra.

### A4 Administrador excluir comentário
A4.1 Administrador realiza login na plataforma. <br>
A4.2 Administrador clica em Ver anúncios. <br>
A4.3 Administrador clica sobre um anúncio que possui um comentário deixado por outro usuário. <br>
A4.4 O administrador decide excluir o comentário deixado por outro usuário.<br>
A4.5 O administrador clica em Remover Comentário.<br>
A4.6 Uma modal solicitando a confirmação da exclusão é apresentada.<br>
A4.7 O administrador clica em Confirmar.<br>
A4.8 A modal é fechada, o administrador é direcionado para a página do anúncio e o comentário é excluído. <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Criar comentário sem possui cadastro na plataforma
E1.1 Após execução de A1.5 o usuário não possui credenciais para login pois ainda não criou seu cadastro. <br>
O caso de uso se encerra.

### E2 Criar comentário com quantidade de caracteres inválida
E2.1 Após execução de P4 o usuário insere um texto com menos de 5 caracteres ou mais de 250 caracteres. <br>
E2.2 O usuário clica em Enviar. <br>
E2.3 Uma mensagem de erro é exibida e o comentário não é criado. <br>
O caso de uso se encerra. 

### E3 Criar comentário mantendo o campo vazio.
E3.1 Após execução de P4 o usuário deixa o campo vazio. <br>
E3.2 O usuário clica em Enviar. <br>
E3.3 Uma mensagem de erro é exibida. <br>
O caso de uso se encerra.

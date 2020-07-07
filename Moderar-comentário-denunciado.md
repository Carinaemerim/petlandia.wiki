## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adicionados fluxo principal, alternativos, exceção | Carina Leal
05/07| 2.1    | Adicionados passos para os fluxos | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de moderação de comentário denunciado no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Moderador, Administrador<br> 

## Fluxo Principal de Eventos: Aceitar denúncia de comentário
P1. Usuário moderador/administrador realiza login na plataforma. <br>
P2. Usuário clica em Gerenciar. <br>
P3. Em denúncias, usuário clica em Comentários. <br>
P4. Na lista de comentários denunciados, o usuário clica em Aceitar em um comentário. <br>
P5. Na modal de confirmação, o usuário clica em Confirmar. <br>
P6. O comentário não é mais apresentado na plataforma e é retirado da lista de comentários denunciados. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Rejeitar denúncia de comentário
A1.1 Após execução de P3, na lista de comentários denunciados o usuário clica em Rejeitar em um comentário.<br>
A1.2 Na modal de confirmação, o usuário clica em Confirmar.<br>
A1.3 O comentário volta a ser apresentado na plataforma e é retirado da lista de comentários denunciados.<br>
O caso de uso se encerra.

### A2 Cancelar processo de moderação de denúncia de comentário
A2.1 Após execução de P5, na modal de Aceitar comentário, o usuário clica em Cancelar.<br>
A2.2 A modal é fechada e o comentário permanece na lista de comentários denunciados. <br>
O caso de uso se encerra.

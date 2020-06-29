## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adição título fluxo principal, alternativo e exceção | Carina Leal
29/06| 2.1    | Criação dos passos do fluxo | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de denunciar conteúdos impróprios de comentários na plataforma. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Usuário logado, moderador, administrador<br> 

## Fluxo Principal de Eventos: Reportar comentário
P1. Usuário realiza login na plataforma. <br>
P2. O usuário clica em Ver anúncios. <br>
P3. O usuário clica sobre o anúncio.<br>
P4. O usuário visualiza algum comentário com conteúdo impróprio e clica no link Denunciar Comentário para enviá-lo para moderação.<br>
P5. Na modal de Reportar Comentário, o usuário insere texto com os motivos de estar reportando-o. <br>
P6. O usuário clica em Confirmar. <br>
P7. O comentário não é mais exibido. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Cancelar processo de reporte de comentário
A1.1 Após execução de P4, o usuário decide não reportar mais o comentário.<br>
A1.2 Usuário clica em Cancelar.<br>
A1.3 A modal de Reportar Comentário é fechada e o usuário retorna aos detalhes do anúncio.<br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Confirmar reporte sem adicionar motivo
E1.1 Após execução de P4, usuário não insere texto no campo Motivo.<br>
E1.2 Usuário clica em Confirmar.<br>
E1.3 Uma mensagem de erro informando o problema é apresentada e o reporte não é realizado.<br>
O caso de uso se encerra.

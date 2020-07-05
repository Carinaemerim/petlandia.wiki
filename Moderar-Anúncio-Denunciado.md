## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adicionados fluxos principal, alternativo | Carina Leal
05/07| 2.1    | Adicionados passos dos fluxos | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de moderação de anúncio denunciado no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Moderador, Administrador<br> 

## Fluxo Principal de Eventos: Aceitar denúncia de anúncio
P1. Usuário com permissão realiza login na plataforma. <br>
P2. Usuário clica em Gerenciar. <br>
P3. Usuário clica em Anúncios. <br>
P4. Na lista de anúncios reportados, o usuário clica em Aceitar. <br>
P5. Na modal de Aceitar denúncia, o usuário clica em Confirma. <br>
P6. O anúncio é retirado da lista de denúncias e não é mais apresentado para outros usuários da plataforma. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Rejeitar denúncia de anúncio
A1.1 Após execução de P3, na lista de anúncios reportados o usuário clica em Rejeitar em um anúncio.<br>
A1.2 Na modal de confirmação, o usuário clica em Confirmar.<br>
A1.3 O anúncio volta a ser apresentado na plataforma e é retirado da lista de anúncios denunciados.<br>
O caso de uso se encerra.<br>

### A2 Cancelar processo de denúncia de anúncio
A2.1 Após execução de P5, na modal de Aceitar denúncia, o usuário clica em Cancelar.<br>
A2.2 A modal é fechada e o anúncio permanece na lista de anúncios denunciados. <br>
O caso de uso se encerra.

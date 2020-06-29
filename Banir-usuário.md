## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adicionados fluxo principal, alternativos, exceção | Carina Leal
29/06|2.1     |Criados passos para os fluxos | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de banir usuários do sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Administrador<br> 

## Fluxo Principal de Eventos: Banir usuário
P1. Usuário Administrador realiza login na plataforma. <br>
P2. Usuário administrador clica em Gerenciar. <br>
P3. Usuário administrador clica em usuários. <br>
P4. Usuário administrador clica em Visualizar em um dos usuários da lista. <br>
P5. Usuário administrador clica em Bloquear Usuário. <br>
P6. Na modal de Bloquear usuário, usuário administrador clica em Confirmar. <br>
P7. A modal é fechada e o usuário é inativado. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Cancelar processo de banir usuário
A1.1 Após execução de P5, usuário administrador decide cancelar o processo de banir usuário.<br>
A1.2 O usuário administrador clica em Cancelar na modal Banir usuário. <br>
A1.3 A modal é fechada e o usuário permanece ativo. <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Administrador tenta banir seu próprio usuário

E1.1 Após execução de P3, usuário administrador clica em Visualizar seu próprio perfil. <br>
E1.2 Usuário administrador clica em Bloquear Usuário. <br>
E1.3 Na modal de Bloquear usuário, usuário administrador clica em Confirmar.<br>
E1.4 Uma mensagem de erro é apresentada e o usuário não é inativado. <br>
O caso de uso se encerra.


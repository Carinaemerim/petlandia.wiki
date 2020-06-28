## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adição dos títulos do fluxo principal, alternativos e de exceção | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de gerenciamento de permissões de usuário moderador no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Usuário logado, moderador, administrador<br> 

## Fluxo Principal de Eventos: Conceder permissão moderador
P1. Usuário realiza login na plataforma. <br>
P2. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Retirar permissão Moderador
A1.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade". <br>
A1.2  <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Conceder permissão para usuário que já possui a permissão
E1.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E1.2 <br>
O caso de uso se encerra.

### E2 Retirar permissão de usuário que não possui a permissão
E2.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E2.2 <br>
O caso de uso se encerra.

### E3 Administrador alterar sua própria permissão
E2.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E2.2 <br>
O caso de uso se encerra.
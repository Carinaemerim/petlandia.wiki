## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adição títulos dos fluxos | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de criação de usuários no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Visitante, usuário logado, moderador, administrador<br> 

## Fluxo Principal de Eventos: Visualizar lista de anúncios
P1. Usuário realiza login na plataforma. <br>
P2. Usuário clica em Criar anúncio. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Filtrar lista de anúncios
A1.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade".<br>
A1.2 Usuário clica em Buscar.<br>
O caso de uso se encerra.

### A2 Visualizar anúncios sugeridos
A2.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade". <br>
A2.2 Usuário clica em Buscar. <br>
A2.3 Sistema ordena os anúncios por data mais recente. <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Filtrar anúncios sem resultados
E1.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E1.2 digita no campo de busca o nome de uma cidade onde não existe anúncio cadastrado no select "Filtrar por Cidade. <br>
O caso de uso se encerra.


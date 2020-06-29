## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adição títulos dos fluxos | Carina Leal
29/06| 2.1    | Criados passos dos fluxos | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de visualização de anúncios no sistema. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Visitante, usuário logado, moderador, administrador<br> 

## Fluxo Principal de Eventos: Visualizar lista de anúncios
P1. Usuário acessa a plataforma. <br>
P2. Usuário clica em Ver anúncios. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

### A1 Filtrar lista de anúncios
A1.1 Após execução de P2, em Filtros, usuário seleciona as opções que deseja filtrar.<br>
A1.2 Usuário clica em Buscar.<br>
A1.3 São apresentados, na lista de anúncios, os resultados da busca conforme filtros selecionados.<br>
O caso de uso se encerra.

### A2 Visualizar anúncios sugeridos
A2.1 Após execução de P1, usuário realiza login na plataforma. <br>
A2.2 Na Home, o usuário visualiza os anúncios Sugeridos. <br>
A2.3 Usuário clica em Ver mais. <br>
A2.4 É apresentada uma lista com os anúncios sugeridos ordenados do mais relevante para o menos relevante. <br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Filtrar anúncios sem resultados
E1.1 Após execução de A1.1, usuário clica em Buscar selecionando um conjunto de filtros que não trás resultados. <br>
E1.2 Uma mensagem informando que não existem resultados é apresentada. <br>
O caso de uso se encerra.


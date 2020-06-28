## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
21/06| 1.0    | Versão inicial documento | Carina Leal
28/06| 2.0    | Adição título fluxo principal, alternativo e exceção | Carina Leal

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de denunciar conteúdos impróprios de comentários na plataforma. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Visitante<br> 

## Fluxo Principal de Eventos: Criar Usuário
P1. Usuário realiza login na plataforma. <br>
P2. Usuário clica em Criar anúncio. <br>
P3. Usuário preenche todas as informações requeridas.<br>
P4. Usuário clica em Criar Anúncio. <br>
P5. Uma mensagem de sucesso é exibida e o usuário é direcionado para a página de detalhes do anúncio criado. <br>
O caso de uso se encerra.

## Fluxo Alternativo:

A1.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade".<br>
A1.2 Usuário clica em Buscar.<br>
A1.3 Sistema ordena os anúncios por data mais recente.<br>
A1.4 Sistema retorna Lista de anúncios conforme filtro selecionado.<br>
A1.5 Usuário clica em "Ver Detalhes" de um anúncio. <br>
A1.6 Sistema retorna os detalhes do anúncio selecionado. <br>
O caso de uso se encerra.



A2.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade". <br>
A2.2 Usuário clica em Buscar. <br>
A2.3 Sistema ordena os anúncios por data mais recente. <br>
A2.4 Sistema retorna Lista de anúncios conforme filtro selecionado. <br>
A2.5 Usuário clica em "Ver Detalhes" de um anúncio. <br>
A2.6 Sistema retorna os detalhes do anúncio selecionado.<br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Buscar cidade onde não existe anúncio cadastrado

E1.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E1.2 digita no campo de busca o nome de uma cidade onde não existe anúncio cadastrado no select "Filtrar por Cidade".[RNG002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002), [MSG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg005), [RNG006](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng006)<br>
E1.3 Sistema não localiza resultados para a busca. <br>
E1.4 Sistema retorna mensagem ao usuário. [MSG004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg004).<br>
O caso de uso se encerra.


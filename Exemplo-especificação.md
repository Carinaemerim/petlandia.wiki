## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
11/03| 1.0    | Versão inicial documento | Carina Leal
11/03| 2.0    | Adicionados fluxo principal, exceção e alternativos | Carina Leal
11/03| 2.1    | Inseridas referências as regras de negócio e mensagens do sistema | Carina Leal
17/03| 2.2    | Pequenas correções realizadas nos links de mensagens e regras de negócio | Carina Leal 
17/03| 2.3    | Complementado um passo do fluxo de exceção e corrigido alguns problemas de layout | Carina Leal 
18/03| 2.4    | Realizadas algumas correções no Diagrama de casos de uso | Carina Leal 
18/03| 2.5    | Correções em regras de negócio e mensagens do sistema | Carina Leal 

![](https://raw.githubusercontent.com/lab-ds/lds-2019-d1-Carinaemerim/master/src/main/resources/static/UserCaseDiagram/UseCaseToImplement.png?token=AZeeCTYeClp5Cnm6V2odCdEWypJk2uutks5co2YPwA%3D%3D)

**Resumo:** 
Este Caso de Uso irá abranger a funcionalidade de visualização de anúncios cadastrados no sistema. Através dele será possível ter acesso aos anúncios, bem como realizar filtros por cidade e tipo de animal. <br>
**Tipo:** 
Concreto <br>
**Atores:** <br>
   - _Primário_: Visitante, Voluntário <br>
   - _Secundário_: Administrador 

## Fluxo Principal de Eventos:

P1. Usuário acessa a página inicial do sistema. [RNG001](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng001), <br>
P2. Sistema ordena os anúncios por data mais recente. [RNG003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)<br>
P3. Sistema retorna Lista de anúncios.<br>
P4. Usuário utiliza scroll. <br>
P5. Sistema seguirá listando os anúncios até não existirem mais registros.[MSG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg005)<br>
P6. Usuário clica em "Ver Detalhes" de um anúncio. [RNG004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004), [RNG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005)<br>
P7. Sistema retorna os detalhes do anúncio selecionado.<br>
O caso de uso se encerra.

## Fluxos Alternativos:

### A1 Filtrar por Cidade

A1.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade".[RNG002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002), [RNG006](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng006)<br>
A1.2 Usuário clica em Buscar. [MSG002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg002)<br>
A1.3 Sistema ordena os anúncios por data mais recente.[RNG003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)<br>
A1.4 Sistema retorna Lista de anúncios conforme filtro selecionado. [MSG003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg003)<br>
A1.5 Usuário clica em "Ver Detalhes" de um anúncio. [RNG004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004), [RNG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005) <br>
A1.6 Sistema retorna os detalhes do anúncio selecionado. <br>
O caso de uso se encerra.

### A2 Filtrar por Tipo de Animal

A2.1 Após execução de P3, usuário digita/seleciona o nome da cidade que deseja filtrar no select "Filtrar por Cidade". [RNG002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002), [RNG007](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng007) <br>
A2.2 Usuário clica em Buscar. [MSG001](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg001)<br>
A2.3 Sistema ordena os anúncios por data mais recente. [RNG003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003)<br>
A2.4 Sistema retorna Lista de anúncios conforme filtro selecionado. [MSG003](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg003)<br>
A2.5 Usuário clica em "Ver Detalhes" de um anúncio.[RNG004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004), [RNG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005) <br>
A2.6 Sistema retorna os detalhes do anúncio selecionado.<br>
O caso de uso se encerra.

## Fluxos de Exceção:

### E1 Buscar cidade onde não existe anúncio cadastrado

E1.1 Após execução de P3, usuário deseja filtrar anúncios por cidade. <br>
E1.2 digita no campo de busca o nome de uma cidade onde não existe anúncio cadastrado no select "Filtrar por Cidade".[RNG002](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002), [MSG005](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg005), [RNG006](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng006)<br>
E1.3 Sistema não localiza resultados para a busca. <br>
E1.4 Sistema retorna mensagem ao usuário. [MSG004](https://github.com/lab-ds/lds-2019-d1-Carinaemerim/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg004).<br>
O caso de uso se encerra.


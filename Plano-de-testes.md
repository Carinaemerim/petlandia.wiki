## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
11/03| 1.0    | Versão inicial documento | Carina Leal
11/03| 2.0    | Adaptação do documento ao template padrão | Carina Leal
17/03| 3.0    | Inseridos itens a serem testados e itens que não serão testados | Carina Leal


## 1. Objetivo

Este plano de teste suporta as atividades de teste para o desenvolvimento do presente sistema de informação e possui os seguintes objetivos:
- Definir as ferramentas que serão utilizadas ao longo do processo.
- Comunicar as partes interessadas sobre os itens a serem testados, alinhar expectativas em torno do prazo e definir as necessidades de infraestrutura.
- Definir como os testes serão conduzidos.

O produto final deve incluir:
- Um software disponível para o ambiente de produção
- Um conjunto estável de scripts de teste que podem ser usados também para o Teste de Aceitação do Usuário.

## 2. Itens a serem testados
O sistema a ser testado inclui uma ferramenta para **cadastro e visualização de animais disponíveis para adoção**. O sistema deve ser testado no **Chrome** e **FireFox**.

O sistema deve ser testado em ambientes Windows e Linux.

## 3. Funcionalidades a serem testadas

- Eu como Visitante/Voluntário gostaria de Visualizar Anúncios de animais disponíveis para adoção para que seja possível encontrar um animal e adotá-lo.

- Eu como Visitante/Voluntário gostaria de Filtrar os anúncios visualizados por tipo de animal para que seja mais fácil encontrar um anúncio que corresponda as minhas possibilidades de adoção.

- Eu como Visitante/Voluntário gostaria de Filtrar os anúncios visualizados por cidade para que seja possível ir até o local onde se encontrar o animal e assim poder adotá-lo.

## 4. Funcionalidades que não serão testadas

Manter usuário voluntário, Manter Comentário Anúncio, Manter Notificação. 

## 5. Técnicas e Níveis de teste

Testes funcionais serão conduzidos pelos casos de teste especificados na Wiki do projeto. Os testadores irão planejar os casos de teste, implementar e executar os testes. Testes estruturais serão implementados com base nos métodos implementados nas classes do projeto, obtendo uma cobertura de 100%, com pelo menos 2 casos de teste por método implementado.

### Testes Funcionais

Testes funcionais serão aplicados para verificar as funcionalidades da aplicação. Eles são conduzidos entrando dados no sistema e avaliando sua resposta.

Os testes funcionais devem ser implementados utilizando Selenium WebDriver, FluentLenium, JUnit 4.x, AssertJ. Deve-se utilizar o padrão Page Object Model para separação de responsabilidades.

### Testes Estruturais

Serão implementados testes unitários estruturais com cobertura 100%, com pelo menos dois casos de teste por métodos implementados, nas seguintes categorias:
- Repository: DataJpaTest
- Service:
- Controller: WebMvcTest e Mocks
- Utilitárias

## 6. Tarefas de teste

As seguintes tarefas devem ser completadas:
- Preparação do Plano de Teste.
- Especificações funcionais formalizadas pela equipe.
- Organização do ambiente(dados de teste, login, etc)
- Execução dos casos de teste

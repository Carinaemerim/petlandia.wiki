## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
14/06/2020| 2.0    | Atualizado o documento com as necessidades atuais do projeto | Carina Leal

## 1. Objetivo

Este plano de teste suporta as atividades de teste para o desenvolvimento do presente sistema de informação e possui os seguintes objetivos:
- Definir as ferramentas que serão utilizadas ao longo do processo.
- Comunicar as partes interessadas sobre os itens a serem testados.
- Definir como os testes serão conduzidos.

O produto final deve incluir:
- Um software disponível para acesso.
- Um conjunto de scripts de teste.

## 2. Itens a serem testados
O sistema a ser testado inclui uma ferramenta para **cadastro e visualização de animais disponíveis para adoção**, um **esquema de gerenciamento de usuários**, um **sistema de denúncias de anúncios e comentários** e um **sistema de sugestões baseado na distância euclidiana**. O sistema deve ser testado no **Chrome** e **FireFox**.
O sistema será testado em ambiente Linux Ubuntu 18.04.

## 3. Funcionalidades a serem testadas

- Eu como Visitante/Usuário logado/moderador/administrador gostaria de Visualizar Anúncios de animais disponíveis para adoção para que seja possível encontrar um animal e adotá-lo.

- Eu como Visitante/Usuário logado/moderador/administrador gostaria de Filtrar os anúncios visualizados por tipo de animal para que seja mais fácil encontrar um anúncio que corresponda as minhas possibilidades de adoção.

- Eu como Usuário logado/moderador/administrador gostaria de visualizar as sugestões de anúncios que são mais aderentes as minhas possibilidades de adoção para que possa localizar um animal para adoção mais assertivamente e rapidamente.

- Eu como ...

## 4. Funcionalidades que não serão testadas

Auto-preenchimento de endereço via API. 

## 5. Técnicas e Níveis de teste

Testes funcionais serão conduzidos pelos casos de teste especificados na Wiki do projeto. O testador irá planejar os cenários e casos de teste, implementar e executar os testes. 

### Testes Funcionais

Testes funcionais serão aplicados para verificar as funcionalidades da aplicação. Eles são conduzidos com a entrada de dados no sistema e avaliando seu retorno.

Os testes funcionais devem ser implementados utilizando Selenium WebDriver, JUnit, AssertJ. Deve-se utilizar o padrão Page Object Model para separação de responsabilidades.

### Testes Estruturais

Serão implementados testes unitários estruturais nas seguintes categorias:
- Repository.
- Service.
- Controller.
- Utilitárias.

## 6. Tarefas de teste

As seguintes tarefas devem ser completadas:
- Preparação do Plano de Teste.
- Especificação funcional.
- Organização do ambiente.
- Criação dos scripts de testes automatizados.
- Execução dos casos de teste.

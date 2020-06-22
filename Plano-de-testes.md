## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
14/06/2020| 1.0    | Versão inicial documento | Carina Leal
14/06/2020| 2.0    | Atualizado o documento com as necessidades atuais do projeto | Carina Leal
16/06/2020| 2.1    | Atualização do escopo do documento | Carina Leal
18/06/2020| 3.0    | Adição de funcionalidades a serem testadas | Carina Leal
21/06/2020| 3.1    | Atualização de funcionalidades a serem testadas | Carina Leal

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

## 3. Funcionalidades a serem testadas

- Eu como Visitante/Usuário logado/moderador/administrador gostaria de Visualizar Anúncios de animais disponíveis para adoção para que seja possível encontrar um animal e adotá-lo.

- Eu como Visitante/Usuário logado/moderador/administrador gostaria de Filtrar os anúncios visualizados por tipo de animal para que seja mais fácil encontrar um anúncio que corresponda as minhas possibilidades de adoção.

- Eu como Usuário logado/moderador/administrador gostaria de visualizar as sugestões de anúncios que são mais aderentes as minhas possibilidades de adoção para que possa localizar um animal para adoção mais assertivamente e rapidamente.

- Eu como Visitante gostaria de me cadastrar no sistema para poder ter acesso a criação de anúncios, criação de comentários e visualização dos animais sugeridos para o meu perfil.

- Eu como Usuário logado/moderador/administrador gostaria de gerenciar meu perfil para que possa editar informações desejadas.

- Eu como Usuário logado/moderador/administrador gostaria de gerenciar meus comentários para que possa interagir em anúncios publicados.

- Eu como Usuário logado/moderador/administrador gostaria de gerenciar meus anúncios para disponibilizar animais que necessitam de adoção na plataforma.

- Eu como Usuário logado/moderador/administrador gostaria de denunciar conteúdos impróprios ou inválidos para evitar informações que possam comprometer os possíveis processos de adoção realizados através da plataforma.

- Eu como Usuário logado/moderador/administrador gostaria de gerenciar meus comentários para que possa inserir novos comentários e excluir comentários enviados indevidamente.

- Eu como Usuário moderador/administrador gostaria de moderar as denuncias de comentários para que seja possível excluir o conteúdo caso seja impróprio ou retorná-lo para a plataforma.

- Eu como Usuário moderador/administrador gostaria de moderar as denuncias de anúncios para que seja possível excluir o conteúdo caso seja impróprio ou retorná-lo para a plataforma.

- Eu como Usuário administrador gostaria de moderar os usuários para que seja possível banir um usuário da plataforma.

- Eu como Usuário administrador gostaria de moderar os usuários para que seja possível tornar um usuário logado, um usuário moderador e vice-versa.

## 4. Funcionalidades que não serão testadas

Auto-preenchimento de endereço via API. 

## 5. Técnicas e Níveis de teste

Testes funcionais serão conduzidos pelos casos de teste especificados na Wiki do projeto. O testador irá planejar os cenários e casos de teste, implementar e executar os testes. 

### Testes Funcionais

Testes funcionais serão aplicados para verificar as funcionalidades da aplicação. Eles são conduzidos com a entrada de dados no sistema e avaliando seu retorno.

Os testes funcionais foram implementados utilizando Selenium WebDriver, JUnit, AssertJ. Foi utilizado o padrão Page Object Model para separação de responsabilidades.

## 6. Tarefas de teste

As seguintes tarefas devem ser completadas:
- Preparação do Plano de Teste.
- Especificação funcional.
- Organização do ambiente.
- Criação dos scripts de testes automatizados.
- Execução dos casos de teste.

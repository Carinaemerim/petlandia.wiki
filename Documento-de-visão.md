## Histórico da Revisão

Data &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Versão &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descrição &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Autor &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
:-----: | :----: | ------------------------ | :----------------:
27/04   | 1.0    | Versão inicial documento | Carina Leal
03/05   | 2.0    | Adequação para as alterações realizadas no projeto | Carina Leal
05/05   | 2.1    | Inserção de usuário não logado como parte interessada | Carina Leal
11/05   | 3.0    | Adição de restrições | Carina Leal
21/06   | 4.0    | Adição de funcionalidades | Carina Leal
2/06   | 4.1    | Pequenas correções nos textos | Carina Leal
29/06   | 4.2    | Alteração regra de negócio | Carina Leal

## 1. Objetivo

O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características 
do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos
 serão abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos
os envolvidos uma descrição compreensível deste e suas funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema.

Este software está sendo concebido com a intenção de auxiliar no processo de adoção de animais abandonados 
e é destinado tanto a utilização de ONGs de proteção a causa animal, como a pessoas sem vínculo com 
instituições que tenham o interesse em contribuir com a causa.
O principal objetivo do sistema é dar visibilidade aos animais que estão em situação de abandono e precisando
 de um lar. Retirá-los das ruas também irá impactar na redução da propagação de doenças por estes transmitidas, bem como reduzir possíveis acidentes de trânsitos causados por animais soltos nas estradas.

## 2. Descrição do Problema

O problema de &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|abandono de animais nas vias provocando acidentes de trânsito, disseminação de doenças e o sofrimento do animal com a falta de condições.
| :----: | :------: |
afeta| pessoas que convivem com animais que estão em situação de abandono sem vacinação ou controle populacional. | 
cujo impacto é | além de questões de saúde e segurança pública, também se trata de uma questão social, visto que somos emocionalmente ligados principalmente a cães e gatos.|
uma boa solução seria | a utilização de um sistema onde seja possível cadastrar os animais que estão necessitando de adoção para que possam encontrar um lar mais rapidamente, fazendo o elo de ligação entre pessoas que desejam adotar e animais disponíveis para este fim, através de anúncios que estarão disponíveis na plataforma. Também seria interessante identificar no sistema, animais que possam se adequar ao perfil de cada adotante que realizar seu cadastro. |

## 3. Definição das Partes Interessadas

### Usuários
Nome&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Descrição | Responsabilidade
---- | :----------:| :----------------:
Visitante| São todas as pessoas que acessam o sistema e que não realizam a autenticação. | Eles realizam a navegação no site, visualização dos anúncios e filtragem dos anúncios. 
Usuário logado| São os principais utilizadores do sistema. Tratam-se de pessoas que desejam contribuir para a causa animal promovendo a adoção de animais por meio da divulgação ou pessoas que procuram animais para adotar. | Eles serão responsáveis por criar anúncios de animais para adoção ou interagir nos demais anúncios com intuito de adquirir informações sobre animais disponíveis para adoção.

### Moderadores
Nome&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Descrição | Responsabilidade
---- | :----------:| :----------------: 
Moderador de anúncios e comentários| O moderador de anúncios e comentários é um usuário logado com privilégio de bloquear conteúdos de anúncios e comentários previamente reportados por outros usuários logados. | Pessoa que analisar as denúncias de anúncios e comentários realizadas por usuários logados, para assegurar que informações indevidas ou incorretas não estejam disponíveis na plataforma.

### Administradores
Nome&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descrição | Responsabilidade
---- | ----------| ---------------- 
Administrador do sistema| O Administrador do sistema possui os privilégios de um Moderador de anúncios e comentários. | Além de possuir as responsabilidades do Moderador, também é responsável por bloquear outros usuários logados e moderadores como forma de prevenir ações e conteúdos impróprios na plataforma.

### Time de Desenvolvimento
Nome &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descrição | Responsabilidade 
:----: | :---------: | :-----------:
Analista de sistemas | Terá o papel de analista do sistema | Responsável pela elaboração do Documento de Visão, criação dos diagramas de casos de uso e entidade-relacionamento e gerenciamento do projeto.
Desenvolvedor de sistemas  | Terá o papel de desenvolvedor do sistema | Responsável pelo desenvolvimento das funcionalidades e testes do projeto.

## 4. Descrição do Produto

Para &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| pessoas que desejam promover a adoção de animais abandonados e pessoas que desejam realizar a adoção de cães e gatos.  
:----: | :---------: 
Que | necessitam de meios para compartilhar fotos e informações de animais que estão aguardando adoção e poderem manter contato com pessoas que desejam adotar ou auxiliar estes animais
O | Petlandia
É | um sistema de cadastramento e promoção de anúncios de animais disponíveis para adoção.
Ao contrário | do oloboalfa.com.br
Nosso Produto | é desenvolvido e disponibilizado de maneira voluntária, baseando-se nas necessidades identificadas dentro do problema explanado e assim oferecendo uma ferramenta simples e que possa realizar o elo de ligação entre animais e seus possíveis adotantes. Além disso os próprios usuários poderão inserir anúncios de animais que necessitam de adoção, mediante cadastro na ferramenta.

## 5. Necessidades e Funcionalidades do Produto

### 1. Gerenciar Usuário
* **Benefício**: Crítico
* **Funcionalidades**: <br/> 
#### 1.1 Cadastrar Usuário<br/>
  * Atores Envolvidos: Visitante<br/>
#### 1.2 Editar Usuário<br/>
  * Atores Envolvidos: Usuário logado, Moderador, Administrador<br/>
#### 1.3 Banir usuário(s)<br/>
  * Atores Envolvidos: Administrador.<br/>

### 2. Gerenciar Anúncios
* **Benefício**: Crítico
* **Funcionalidades**: <br/>
#### 2.1 Cadastrar Anúncio(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado.<br/>
#### 2.2 Editar Anúncio(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado.<br/>
#### 2.3 Inativar Anúncio(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado.<br/>

### 3. Gerenciar Comentários
* **Benefício**: Crítico
* **Funcionalidades**: <br/>
#### 3.1 Criar Comentários(s) <br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado.<br/>
#### 3.2 Inativar comentários(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado.<br/>

### 4. Gerenciar permissões de usuário
* **Benefício**: Importante
* **Funcionalidades**: <br/>
#### 4.1 Conceder permissão moderador<br/>
  * Atores Envolvidos: Moderador, Administrador.<br/>
#### 4.2 Retirar permissão moderador<br/>
  * Atores Envolvidos: Moderador, Administrador.<br/>
#### 4.3 Conceder permissão Administrador<br/>
  * Atores Envolvidos: Administrador.<br/>
#### 4.4 Retirar permissão Administrador<br/>
  * Atores Envolvidos: Administrador.<br/>

### 5. Visualizar anúncios
* **Benefício**: Crítico
* **Funcionalidades**: <br/>
#### 5.1 Visualizar anúncio(s)<br/>
  * Atores Envolvidos: Visitante, Usuário logado, Moderador, Administrador.<br/>
#### 5.2 Filtrar anúncio(s)<br/>
  * Atores Envolvidos: Usuário, Usuário logado, Moderador, Administrador.<br/>
#### 5.3 Visualizar anúncio(s) sugeridos<br/>
  * Atores Envolvidos: Usuário logado, Moderador, Administrador.<br/>

### 6. Denunciar conteúdo impróprio
* **Benefício**: Crítico
* **Funcionalidades**: <br/>
#### 6.1 Denunciar anúncio(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado<br/>
#### 6.2 Denunciar comentário(s)<br/>
  * Atores Envolvidos: Administrador, Moderador, Usuário Logado<br/>

### 7. Moderar conteúdo denunciado
* **Benefício**: Crítico
#### 7.1 Moderar Anúncio(s)<br/>
  * Atores Envolvidos: Administrador, Moderador.<br/>
#### 7.2 Moderar comentários(s)<br/>
  * Atores Envolvidos: Administrador, Moderador<br/>

## 6. Proposta de Solução Tecnológica Escolhida

O projeto será desenvolvido em linguagem de programação [Java](https://www.java.com/pt_BR/download/faq/whatis_java.xml), utilizando o Framework Spring Boot, também serão utilizadas as linguagens [.CSS](https://www.tecmundo.com.br/programacao/2705-o-que-e-css-.htm), [JavaScript](https://www.javascript.com/) e [HTML](https://tableless.com.br/o-que-html-basico/).
Durante o processo de desenvolvimento algumas outras ferramentas foram utilizadas como [Thymeleaf](https://www.thymeleaf.org/), Editor de Diagramas, [navegador Web Firefox](https://www.mozilla.org/pt-BR/firefox/new/), [Banco de dados MySql](https://www.mysql.com/), [IntelliJ IDEA](https://www.jetbrains.com/pt-br/idea/).

## 7. Restrições

**Funcionais/Negócio:**<br>
_Administrador:_
* O administrador poderá banir usuários.<br>
* O administrador poderá conceder ou retirar permissão de administrador ou moderador de outros usuários existentes na plataforma.<br>
* O administrador não poderá retirar sua própria permissão.<br>
* O administrador não poderá banir seu próprio usuário. <br>
* O administrador poderá inativar qualquer anúncio. <br>
* O administrador poderá excluir qualquer comentário. 

_Moderador:_
* O moderador poderá aprovar ou rejeitar denúncias de anúncios e comentários.<br>
* O moderador só poderá inativar um anúncio que foi denunciado. <br>
* O moderador só poderá excluir um comentário que foi denunciado. <br>

_Usuário logado:_
* O usuário logado poderá fazer upload de no mínimo uma e no máximo três fotos por anúncio.<br>
* O usuário logado só poderá realizar alterações nos anúncios que ele próprio criou. <br>
* O usuário logado só poderá alterar um anúncio que ele criou se o mesmo estiver ativo. <br>
* O usuário logado poderá realizar denúncia de anúncios.<br>
* O usuário logado poderá realizar denúncia de comentários.

_Visitante:_
* O Visitante só poderá realizar cadastro usando um cpf que ainda não existe no sistema. <br>
* O Visitante só poderá realizar cadastro usando um nome de usuário que ainda não existe no sistema.<br>
* Este usuário poderá realizar consultas e filtros no sistema.<br>
* Este usuário poderá criar seu cadastro no sistema.<br>
* Não será possível utilizar um nome de usuário/cpf que foi banido previamente pelo administrador. <br>

**Tecnológicas:** O sistema dependerá de conexão com a internet para poder ser utilizado. Em um primeiro momento não será otimizado para uso mobile.

**Operacionais:** O sistema deverá estar disponível 24 horas por dia, 7 dias da semana.

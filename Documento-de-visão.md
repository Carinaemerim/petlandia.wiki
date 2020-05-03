## Histórico da Revisão

Data | Versão | Descrição | Autor
---- | ------ | --------- | ------
27/04| 1.0    | Versão inicial documento | Carina Leal
03/05| 2.0    | Adequação para as alterações realizadas no projeto | Carina Leal

## 1. Objetivo

O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos serão abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema.

Este software está sendo concebido com a intenção de auxiliar no processo de adoção de animais abandonados e é destinado tanto a utilização de ONGs de proteção a causa animal, como a pessoas sem vínculo com instituições que tenham o interesse em contribuir com a causa.
O principal objetivo do sistema é dar visibilidade aos animais que estão em situação de abandono e precisando de um lar. Retirá-los das ruas também irá impactar na redução da propagação de doenças por estes transmitidas, bem como reduzir possíveis acidentes de trânsitos causados por animais soltos nas estradas.

## 2. Descrição do Problema

O problema de | **abandono de animais nas vias provocando acidentes de trânsito, disseminação de doenças e o sofrimento do animal com a falta de condições** | 
---- | ------ | 
afeta| **pessoas que convivem com animais que estão em situação de abandono sem vacinação ou controle populacional** | 
cujo impacto é | **além de questões de saúde e segurança pública, também se trata de uma questão social, visto que somos emocionalmente ligados principalmente a cães e gatos** |
uma boa solução seria | **a utilização de um sistema onde seja possível cadastrar os animais que estão necessitando de adoção para que possam encontrar um lar mais rapidamente, fazendo o elo de ligação entre pessoas que desejam adotar e animais disponíveis para este fim, através de anúncios que estarão disponíveis na plataforma. Também seria interessante identificar no sistema, animais que possam se adequar ao perfil de cada adotante que realizar seu cadastro.** |

## 3. Definição das Partes Interessadas

### Usuários
Nome | Descrição | Responsabilidade
---- | ----------| ---------------- 
Usuário logado| São os principais utilizadores do sistema. Tratam-se de pessoas que desejam contribuir para a causa animal promovendo a adoção de animais por meio da divulgação ou pessoas que procuram animais para adotar. | Eles serão responsáveis por criar anúncios de animais para adoção ou interagir nos demais anúncios com intuito de adquirir informações sobre animais disponíveis para adoção.

### Moderadores
Nome | Descrição | Responsabilidade
---- | ----------| ---------------- 
Moderador de anúncios e comentários| O moderador de anúncios e comentários é um usuário logado com privilégio de bloquear conteúdos de anúncios e comentários previamente reportados por outros usuários logados. | Pessoa que analisar as denúncias de anúncios e comentários realizadas por usuários logados, para assegurar que informações indevidas ou incorretas não estejam disponíveis na plataforma.

### Administradores
Nome | Descrição | Responsabilidade
---- | ----------| ---------------- 
Administrador do sistema| O Administrador do sistema possui os privilégios de um Moderador de anúncios e comentários. | Além de possuir as responsabilidades do Moderador, também é responsável por bloquear outros usuários logados e moderadores como forma de prevenir ações e conteúdos impróprios na plataforma.

### Patrocinador

Nome | Descrição | Responsabilidade 
---- | --------- | ----------------
_Aluno_| _Pessoa que irá tornar viável a execução do projeto_ | _Será responsável por administrar a criação do projeto e a correta aderência do mesmo as necessidades dos usuários._

### Time de Desenvolvimento

Nome | Descrição | Responsabilidade 
---- | --------- | ----------------
_Analista de Sistema_ | _Representa Clientes e Usuários finais afim de recolher informações das partes interessadas para compreender o problema a ser resolvido._ | _Responsável por analisar, documentar, e levantar os requisitos do sistema._
_Desenvolvedor de Software_ | _Segue especificações para o desenvolvimento do Software em linguagem de programação._ | _Transcrever as funcionalidades do sistema para Linguagem de programação com soluções que atendam as necessidades do cliente._
_Testador_ | _Garante a qualidade do sistema que está sendo desenvolvido_ | _Responsável pelas atividades centrais do esforço de teste de software, que envolve conduzir os testes necessários e registrar os resultados desses testes_

## 4. Descrição do Produto

Para | **instituições que acolhem bichos abandonados e pessoas que possuam interesse em auxiliar na causa animal**  
---- | --------- 
Que | **necessitam de meios para compartilhar fotos e informações de animais que estão aguardando adoção e poderem manter contato com pessoas que desejam adotar ou auxiliar estes animais**
O | **Petlandia**
É | **um sistema que permite que os usuários se cadastrem e os próprios possam criar anúncios de animais que estão aguardando adoção**
Ao contrário | **do oloboalfa.com.br**
Nosso Produto | **será desenvolvido e disponibilizado de maneira voluntária, baseando-se nas necessidades identificadas dentro do problema explanado e assim oferecendo uma ferramenta simples e que possa realizar o elo de ligação entre animais e seus possíveis adotantes. Uma das preocupações é manter o sistema simples e efetivo para que as pessoas queiram usá-lo e não ocorram problemas de aderência devido a usabilidade. Além disso os próprios usuários poderão inserir anúncios mediante cadastro na ferramenta.**

## 5. Necessidades e Funcionalidades do Produto

### 1. Manter Usuário Voluntário 1
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Cadastrar Voluntário 1.1
       - Atores Envolvidos: Visitante
    2. Pesquisar/Listar Usuário 1.2
       - Atores Envolvidos: Voluntário, Visitante
    3. Editar Voluntário 1.3
       - Atores Envolvidos: Voluntário
    4. Excluir Voluntário 1.4
       - Atores Envolvidos: Voluntário, Administrador

### 2. Manter Anúncio Animal 2
 - **Benefício**: Critico
 - **Funcionalidades**: 
    1. Cadastrar Anúncio 2.1
        - Atores Envolvidos: Voluntário.
    2. Editar Anúncio 2.2
       - Atores Envolvidos: Voluntário.
    3. Excluir Anúncio 2.3
       - Atores Envolvidos: Voluntário, Administrador
    4. Listar Anúncios 2.4
        - Atores Envolvidos: Voluntário, Visitante, Administrador.
    5. Filtrar Anúncios por Cidade 2.5
       - Atores Envolvidos: Voluntário, Visitante, Administrador.
    6. Filtrar Anúncios por Tipo de Animal 2.6
       - Atores Envolvidos: Voluntário, Visitante, Administrador.

### 3. Manter Comentário Anúncio 3
 - **Benefício**: Critico
 - **Funcionalidades**: 
    1. Cadastrar Comentário 3.1
        - Atores Envolvidos: Voluntário, Administrador.
    2. Editar Comentário 3.2
       - Atores Envolvidos: Voluntário, Administrador.
    3. Excluir Comentário 3.3
       - Atores Envolvidos: Voluntário, Administrador

### 4. Manter Notificação 4
 - **Benefício**: Importante
 - **Funcionalidades**: 
    1. Emitir Notificação 4.1
        - Atores Envolvidos: Voluntário, Visitante, Administrador.

## 6. Proposta de Solução Tecnológica Escolhida

_O projeto será desenvolvido em linguagem de programação [Java](https://www.java.com/pt_BR/download/faq/whatis_java.xml), utilizando o Framework [Spring MVC](https://docs.spring.io/spring/docs/current/spring-framework-reference/web.html), também serão utilizadas as linguagens [.CSS](https://www.tecmundo.com.br/programacao/2705-o-que-e-css-.htm), [JavaScript](https://www.javascript.com/) e [HTML](https://tableless.com.br/o-que-html-basico/)._
_Durante o processo de desenvolvimento algumas outras ferramentas serão utilizadas como [Thymeleaf](https://www.thymeleaf.org/), Editor de Diagramas, [navegador Web Firefox](https://www.mozilla.org/pt-BR/firefox/new/), [Banco de dados MySql](https://www.mysql.com/), [Spring Tool Suit](https://spring.io/), [FluentLenium](https://fluentlenium.com/)._

## 7. Restrições

_**Funcionais/Negócio** - A ideia da plataforma é facilitar a ligação entre o adotante e o animal que precisa ser adotado, portanto em um primeiro momento não será necessário se cadastrar para poder interagir nas postagens, o cadastro será obrigatório apenas para inserção de anúncios. Devido a isso, para correta utilização do sistema, é importante que os usuários tenham consciência e contribuam utilizando-o para seu devido fim.<br>_
_**Tecnológicas** - O sistema dependerá de conexão com a internet para poder ser utilizado. Em um primeiro momento não será otimizado para uso mobile._
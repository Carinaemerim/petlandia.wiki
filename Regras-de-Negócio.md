# Regras de negócio

## cdU001 - Gerenciar Usuário
* RNG001 O usuário não poderá criar cadastro com um nome de usuário já utilizado em outro cadastro.
* RNG002 O usuário não poderá criar um cadastro com um cpj já utilizado em outro cadastro.
* RNG003 Os campos marcados com * são requeridos na criação do cadastro de usuário.
* RNG004 O usuário não poderá editar seu cadastro inserindo um nome de usuário já utilizado em outro cadastro.
* RNG005 O usuário não poderá editar seu cadastro inserindo um cpj já utilizado em outro cadastro.
* RNG006 O usuário não é capaz excluir seu cadastro.
* RNG007 O usuário não poderá Criar cadastro inserindo um dado inválido.
* RNG008 O usuário não poderá Editar cadastro inserindo um dado inválido.

## cdU002 - Gerenciar Anúncios
* RNG009 Os campos marcados com * são requeridos na criação do anúncio.

## cdU003 - Gerenciar Comentários
* O Comentário precisa ter entre 5 e 250 caracteres.

## cdU004 - Gerenciar Permissões de Usuário
## cdU005 - Visualizar Anúncios
## cdU006 - Denunciar Conteúdo Impróprio
## cdU007 - Moderar Conteúdo Denunciado

Administrador:

O administrador poderá banir usuários.
O administrador poderá conceder ou retirar permissão de administrador ou moderador de outros usuários existentes na plataforma.
O administrador não poderá retirar sua própria permissão.

Moderador:

O moderador poderá aprovar ou bloquear anúncios e comentários.
O moderador não poderá moderar seus próprios anúncios e comentários.
Usuário logado:

O usuário logado só poderá realizar cadastro usando um cpf que ainda não existe no sistema.
O sistema logado só poderá realizar cadastro usando um nome de usuário que ainda não existe no sistema.
O usuário logado poderá fazer upload de no mínimo uma e no máximo três fotos por anúncio.
O usuário logado só poderá realizar alterações nos anúncios que ele próprio criou.
O usuário logado só poderá alterar um anúncio que ele criou se o mesmo estiver ativo.

Visitante:

Este usuário poderá apenas realizar consultas e filtros no sistema.

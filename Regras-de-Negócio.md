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
* RNG010 O usuário não poderá editar seu anúncio se o anúncio não estiver com status ativo.
* RNG011 Usuário Visitante não poderá criar anúncios.
* RNG030 O usuário Moderador não poderá excluir um anúncio criado por outro usuário.
* RNG031 O usuário Admin poderá excluir qualquer anúncio ativo.
* RNG032 Um anúncio com status Under Review não poderá ser excluído.

## cdU003 - Gerenciar Comentários
* RNG012 O Comentário precisa ter entre 5 e 250 caracteres.
* RNG013 O usuário não poderá excluir seu comentário se o comentário não estiver com status ativo.
* RNG014 Usuário visitante não poderá criar comentários.

## cdU004 - Gerenciar Permissões
* RNG015 Apenas o usuário administrador poderá conceder e retirar permissões de usuários.
* RNG016 O usuário administrador não poderá alterar sua própria permissão.

## cdU005 - Visualizar Anúncios
* RNG017 Qualquer usuário logado ou não poderá visualizar e filtrar anúncios.
* RNG018 Apenas usuário cadastrado e logado em sua conta poderá visualizar anúncios sugeridos.

## cdU006 - Denunciar Conteúdo Impróprio - Anúncios
* RNG019 Apenas usuário cadastrado e logado em sua conta poderá denunciar anúncios.
* RNG021 Após a denúncia, o anúncio não será mais apresentado na plataforma.

## cdU007 - Denunciar Conteúdo Impróprio - Comentários
* RNG022 Apenas usuário cadastrado e logado em sua conta poderá denunciar comentários.
* RNG023 Após a denúncia, o comentário não será mais apresentado na plataforma.
* RNG030 Um usuário não consegue denunciar seu próprio comentário.

## cdU008 - Moderar Anúncio Denunciado
* RNG024 Usuário moderador ou administrador poderá moderar anúncio.
* RNG025 Um anúncio denunciado, após ser revisado, poderá retornar para a plataforma ou ser inativado.

## cdU009 - Moderar Comentário Denunciado
* RNG026 Usuário moderador ou administrador poderá moderar comentários.
* RNG027 Um comentário denunciado, após ser revisado, poderá retornar para a plataforma ou ser inativado.

## cdU0010 - Banir usuário
* RNG028 Apenas o usuário administrador poderá banir usuários da plataforma.
* RNG029 Após banir um usuário da plataforma, aquele cpf/username não poderá ser utilizado em um novo cadastro.
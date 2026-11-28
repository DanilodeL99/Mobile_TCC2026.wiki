# 9. Painel Administrativo

## 9.1. Finalidade

Área restrita aos **administradores**, onde a livraria é gerenciada. Clientes não veem nem conseguem abrir essas telas.

> <img width="422" height="554" alt="image" src="https://github.com/user-attachments/assets/83cabf43-3642-4dd8-bb24-39fce70ccb91" />

## 9.2. Papéis de usuário

| Papel | O que pode fazer |
|---|---|
| **cliente** | Ver o catálogo, pesquisar, usar o carrinho, comprar e ver os próprios pedidos |
| **admin** | Tudo o que o cliente faz, mais a administração da livraria |

Toda conta criada pelo cadastro normal nasce como **cliente**. O papel fica no documento do usuário no Firestore (`usuarios/{uid}`, campo `papel`).

## 9.3. Telas de administração

| Tela | Arquivo | Função |
|---|---|---|
| Painel | `tela_painel_admin.dart` | Ponto de entrada com os atalhos da administração |
| Gerenciar livros | `tela_gerenciar_livros.dart` | Lista os livros, com pesquisa, editar e excluir |
| Formulário de livro | `tela_formulario_livro.dart` | Cadastrar ou editar um livro |
| Gerenciar usuários | `tela_gerenciar_usuarios.dart` | Lista usuários e promove cliente a administrador |
| Novo usuário | `tela_novo_usuario.dart` | O administrador cria uma conta já com o papel desejado |

## 9.4. CRUD de livros

| Operação | Método em `LivrosServico` |
|---|---|
| Create (criar) | `salvar(livro)` com `id` vazio |
| Read (ler) | `ouvir()` |
| Update (editar) | `salvar(livro)` com `id` preenchido |
| Delete (excluir) | `excluir(id)` |

O formulário valida os campos (título, autor, preço etc.) antes de salvar e mostra a capa digitada para conferência.

## 9.5. Como o administrador cria usuários sem sair da conta

Criar uma conta pelo Firebase Authentication normalmente faz o app **logar na conta nova**, deslogando o administrador. Para evitar isso, o app usa um **segundo app do Firebase**, chamado `criador`. A conta nova é criada nele, e a sessão do administrador continua intacta.

## 9.6. Segurança

A restrição não depende só da tela: as **regras do Firestore** (`firestore.rules`) também bloqueiam a escrita. Mesmo que alguém consiga abrir uma tela de administração, o banco recusa a operação se o usuário não for admin. Mais detalhes em [[Banco de Dados]].

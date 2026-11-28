# 7. Login e Cadastro

## 7.1. Finalidade

Permite que o usuário crie uma conta, entre no app e recupere a senha. Toda a autenticação é feita pelo **Firebase Authentication**, com e-mail e senha. A aparência segue a identidade da Legítimo (vermelho).

> **Inserir aqui:** prints das telas de login, cadastro e "esqueci a senha".

## 7.2. Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| **Criar conta** | Nome, e-mail e senha. Ao terminar, o usuário já fica logado |
| **Entrar** | E-mail e senha |
| **Esqueci a senha** | O Firebase envia um **e-mail real** com um link para criar uma nova senha |
| **Sair** | Encerra a sessão pelo menu do perfil |

O e-mail de redefinição é enviado de verdade pelo Firebase (a caixa de spam também deve ser verificada).

## 7.3. Validações

Antes de chamar o Firebase, os campos são validados em `validadores.dart` e nos campos de texto do formulário:

- nome preenchido;
- e-mail em formato válido;
- senha com tamanho mínimo;
- confirmação de senha igual à senha.

O app evita o envio de dados inválidos e mostra a mensagem logo abaixo do campo.

## 7.4. Mensagens de erro

Os erros técnicos do Firebase são convertidos em frases em português por `_traduzirErro`:

| Código do Firebase | Mensagem mostrada |
|---|---|
| `email-already-in-use` | Este e-mail já está cadastrado. |
| `weak-password` | A senha é muito fraca. Escolha outra. |
| `invalid-credential` / `wrong-password` / `user-not-found` | E-mail ou senha incorretos. |
| `too-many-requests` | Muitas tentativas seguidas. Aguarde alguns minutos. |
| `network-request-failed` | Sem conexão com a internet. |

Para e-mail errado e senha errada a mensagem é **a mesma**, de propósito: assim ninguém consegue descobrir se um e-mail está cadastrado.

## 7.5. Sessão do usuário

O arquivo `sessao.dart` guarda o usuário atual em um `ValueNotifier` global chamado `usuarioLogado`. Qualquer tela que depende do login (foto do perfil, carrinho, menu) "escuta" esse notificador e se atualiza sozinha quando o usuário entra ou sai. O objeto guardado é um `Usuario` com o **papel** (`admin` ou `cliente`).

## 7.6. Funções de acesso

O arquivo `acesso.dart` reúne funções usadas pelas telas antes de uma ação protegida:

- `exigirLogin`: se não estiver logado, leva o usuário ao login;
- `exigirAdmin`: só deixa passar quem tem o papel de administrador;
- `avisar`: mostra uma mensagem rápida (SnackBar).

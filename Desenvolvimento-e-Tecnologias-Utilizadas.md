# 2. Desenvolvimento e Tecnologias Utilizadas

## 2.1. Tecnologias

| Tecnologia | Para que serve no projeto |
|---|---|
| **Flutter** (Material 3) | Criação da interface do aplicativo mobile |
| **Dart** | Linguagem de programação do app |
| **Firebase Authentication** | Cadastro, login e redefinição de senha por e-mail |
| **Cloud Firestore** | Banco de dados online (livros, usuários, carrinho e pedidos) |
| **firebase_core** | Inicialização do Firebase no app |
| **google_fonts** | Fontes da identidade visual (Rajdhani, Share Tech Mono e Oswald) |
| **video_player** | Reprodução do trailer do Skimming |
| **JSON** | Arquivo com os textos e dados das abas Empresa e Skimming |

Ferramentas de apoio: **Visual Studio Code**, **FlutterFire CLI** (`flutterfire configure`), **Console do Firebase** e **GitHub** (código e esta Wiki).

## 2.2. Organização do projeto

O código foi dividido em várias pastas e arquivos pequenos, em vez de um único `main.dart`. Isso deixa cada tela fácil de achar e de alterar.

```
lib/
├── main.dart                  → inicia o Firebase, a sessão e o tema
├── cores.dart                 → cores, fontes e tema da livraria
├── dados.dart                 → lê o JSON e guarda os dados na variável global "dados"
├── sessao.dart                → usuário logado (ValueNotifier "usuarioLogado")
├── autenticacao.dart          → cadastrar, entrar e redefinir senha
├── acesso.dart                → exigirLogin, exigirAdmin e avisar
├── livros_servico.dart        → CRUD da coleção "livros"
├── carrinho_servico.dart      → carrinho de cada usuário
├── pedidos_servico.dart       → criação e consulta de pedidos
├── usuarios_servico.dart      → usuários, papéis e promoção a administrador
├── validadores.dart           → validação de e-mail, senha e nome
├── validadores_pagamento.dart → validação do cartão e CPF/Pix (simulado)
├── modelos/                   → Livro, Perfil, ItemCarrinho, Pedido
├── telas/                     → uma tela por arquivo
└── widgets/                   → peças reutilizáveis (menus, capa do livro, QR do Pix...)

assets/
└── dados/dados.json           → textos, equipe, personagens, fases e features
```

## 2.3. Como o código foi pensado

O código segue uma linguagem simples, como a de um aluno que está aprendendo: nomes em português, comentários explicando cada bloco e poucas "mágicas".

- **Telas** ficam em `lib/telas`, cada uma em seu arquivo.
- **Widgets reutilizáveis** ficam em `lib/widgets`.
- **Modelos** (classes que representam os dados) ficam em `lib/modelos`.
- **Serviços** (`*_servico.dart`) conversam com o Firebase. As telas nunca falam direto com o banco: elas chamam o serviço e recebem de volta `null` (deu certo) ou o texto do erro.

### Exemplo: padrão "devolve null ou o erro"

```dart
// Devolve null se deu certo, ou o texto do erro.
Future<String?> entrar(String email, String senha) async {
  try {
    final credencial = await FirebaseAuth.instance
        .signInWithEmailAndPassword(email: email, password: senha)
        .timeout(_limite);

    atualizarSessao(credencial.user);
    return null;
  } catch (erro) {
    return _traduzirErro(erro);
  }
}
```

Esse padrão evita que o app trave: qualquer falha (internet, senha errada, banco fora do ar) vira uma frase em português que aparece para o usuário. Há também um limite de 15 segundos (`timeout`) para que o app não fique carregando para sempre.

## 2.4. Dados em JSON

Os textos das abas **Empresa** e **Skimming** não ficam dentro do código. Eles estão em `assets/dados/dados.json` e são lidos na abertura do app por `dados.dart`. Assim, para trocar um texto, o nome de um personagem ou uma imagem, basta editar o JSON, sem mexer nas telas.

## 2.5. Como executar o projeto

1. Instalar o Flutter e o Dart.
2. Criar um projeto no Firebase e ativar **Authentication** (e-mail/senha) e **Firestore**.
3. Rodar `flutterfire configure` na pasta do projeto (gera o `firebase_options.dart`).
4. Rodar `flutter pub get`.
5. Publicar as regras do arquivo `firestore.rules` no console do Firebase.
6. Rodar `flutter run`.

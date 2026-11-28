# 6. Tela Livraria

## 6.1. Finalidade

É a loja digital do cliente **Legítimo**. Ela mostra os livros cadastrados no Firestore, permite pesquisar, filtrar por categoria e abrir a tela de compra de cada livro.

> <img width="422" height="560" alt="image" src="https://github.com/user-attachments/assets/d39c304b-939b-40d0-9561-c86728c2a4e5" />

## 6.2. Elementos da tela

| Elemento | Função |
|---|---|
| **Barra superior vermelha** | Logo da Legítimo, carrinho e foto de perfil |
| **Menu hambúrguer** | Menu lateral (`menu_lateral.dart`) |
| **Barra de pesquisa** | Busca por título, autor, categoria, tipo ou editora |
| **Chips de categoria** | Filtram a lista por categoria |
| **Listas horizontais** | Seções de livros em rolagem lateral (`ListaHorizontalLivros`) |
| **Resultados da busca** | Lista vertical com os livros encontrados (`ItemResultadoBusca`) |

Ao tocar no ícone de perfil, abre o **menu do perfil** (`menu_perfil.dart`): se o usuário não estiver logado, aparecem as opções de entrar e criar conta; se estiver, aparecem seus pedidos, o carrinho e, para administradores, o acesso à administração.

## 6.3. Livros em tempo real

A lista é lida por um `Stream`, ou seja, o app fica "ouvindo" o Firestore. Quando um administrador cadastra, edita ou exclui um livro, a tela de todos os usuários se atualiza sozinha.

```dart
static Stream<List<Livro>> ouvir() {
  return _livros.snapshots().map((consulta) {
    final lista = consulta.docs.map(Livro.doFirestore).toList();
    // do mais novo para o mais antigo
    lista.sort((a, b) => ...);
    return lista;
  });
}
```

## 6.4. Pesquisa

A pesquisa ignora maiúsculas e acentos (digitar "ficcao" encontra "Ficção") e exige que **todas as palavras** digitadas apareçam em algum campo do livro.

```dart
bool combinaCom(String busca) {
  final palavras =
      semAcento(busca).split(' ').where((p) => p.isNotEmpty).toList();
  if (palavras.isEmpty) return true;

  final texto = semAcento('$titulo $autor $categoria $tipo $editora');
  for (final palavra in palavras) {
    if (!texto.contains(palavra)) return false;
  }
  return true;
}
```

## 6.5. Modelo Livro

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | texto | Id do documento no Firestore |
| `titulo` | texto | Título do livro |
| `autor` | texto | Autor |
| `preco` | número | Preço em reais |
| `categoria` | texto | Uma das categorias da lista `categoriasLivro` |
| `tipo` | texto | `Livro` ou `E-book` |
| `capa` | texto | Link (URL) da imagem da capa |
| `descricao` | texto | Sinopse |
| `editora` | texto | Editora |
| `paginas` | número | Número de páginas (0 = não informado) |
| `criadoEm` | data | Data de cadastro |

Categorias atuais: Ficção, Fantasia, Romance, Terror, Ficção científica, Biografia, Autoajuda, Negócios, Tecnologia, Infantil, Quadrinhos e Outros.

## 6.6. Tela de compra do livro

Ao tocar em um livro, abre `tela_compra.dart`, inspirada na Amazon e no Mercado Livre. Ela mostra capa, título, autor, preço, parcelamento ("em até 10x sem juros"), descrição, dados técnicos e os botões **Adicionar ao carrinho** e **Comprar agora**. Quem não estiver logado é levado ao login antes de continuar (função `exigirLogin`).

## 6.7. Permissões

| Ação | Cliente | Administrador |
|---|---|---|
| Ver livros e pesquisar | Sim | Sim |
| Usar carrinho e comprar | Sim | Sim |
| Cadastrar, editar e excluir livros | Não | Sim |
| Acessar o painel administrativo | Não | Sim |
| Criar e promover usuários | Não | Sim |

A loja é de todos; apenas as áreas de administração são restritas. Veja mais em [[Painel Administrativo]].

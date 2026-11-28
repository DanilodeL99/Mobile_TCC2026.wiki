# 10. Banco de Dados

## 10.1. Por que Firebase

O projeto começou pensando em MySQL, que exigiria uma API intermediária entre o app e o banco. Foi decidido usar o **Firebase**, que já oferece autenticação e banco de dados online prontos, sem servidor próprio e sem custo para o volume de um projeto escolar.

## 10.2. Coleções do Firestore

| Coleção | Conteúdo |
|---|---|
| `livros` | Catálogo da livraria |
| `usuarios` | Nome, e-mail, papel e data de criação |
| `usuarios/{uid}/carrinho` | Itens do carrinho de cada usuário |
| `pedidos` | Pedidos finalizados |

### Documento de `livros`

```json
{
  "titulo": "Exemplo",
  "autor": "Autor Exemplo",
  "preco": 49.9,
  "categoria": "Ficção",
  "tipo": "Livro",
  "capa": "https://...",
  "descricao": "Sinopse",
  "editora": "Editora",
  "paginas": 320,
  "criadoEm": "(data do servidor)"
}
```

### Documento de `usuarios`

```json
{
  "nome": "Maria",
  "email": "maria@email.com",
  "papel": "cliente",
  "criadoEm": "(data do servidor)"
}
```

## 10.3. Regras de segurança (resumo)

O arquivo `firestore.rules` define quem pode ler e escrever:

| Coleção | Leitura | Escrita |
|---|---|---|
| `livros` | Qualquer pessoa | Somente admin |
| `usuarios` | O próprio usuário e admins | O próprio usuário (sem mudar o papel) e admins |
| `carrinho` | Somente o dono | Somente o dono |
| `pedidos` | O dono do pedido e admins | Criação pelo dono; alteração por admin |

O papel do usuário é verificado por uma função `ehAdmin()`, que consulta o documento do usuário em `usuarios`.

> As regras precisam ser **publicadas** no console do Firebase (Firestore > Regras) para valerem. Se uma operação falhar com "permissão negada", esse é o primeiro ponto a conferir.

## 10.4. Modelo de classes (resumo)

| Classe | Principais atributos |
|---|---|
| **Usuario** | uid, nome, email, papel |
| **Livro** | id, titulo, autor, preco, categoria, tipo, capa, descricao, editora, paginas |
| **ItemCarrinho** | livro, preco, quantidade |
| **Pedido** | id, usuário, itens, endereço, forma de pagamento, subtotal, frete, total, status, data |

Relações: um **Usuario** possui vários **ItemCarrinho** e faz vários **Pedidos**; um **Pedido** contém vários itens; cada item se refere a um **Livro**.

## 10.5. Observação sobre desempenho

As listas usam `snapshots()` (tempo real). Isso é prático para um projeto pequeno; em um sistema muito grande seria melhor paginar os resultados.

# 8. Carrinho e Compra


## 8.1. Finalidade

Permite juntar livros em um carrinho, finalizar a compra com cartão ou Pix e acompanhar os pedidos.

> <img width="423" height="554" alt="image" src="https://github.com/user-attachments/assets/bd7b1fc8-5b32-4c3a-983c-e21e6d17f3b1" />

## 8.2. Fluxo da compra

1. Na tela do livro, o usuário toca em **Adicionar ao carrinho** ou **Comprar agora**.
2. No **carrinho** (`tela_carrinho.dart`) ele altera quantidades e remove itens.
3. Em **Finalizar compra** (`tela_finalizar_compra.dart`) informa o endereço e escolhe a forma de pagamento.
4. O pedido é criado e salvo no Firestore.
5. Em **Meus pedidos** (`tela_meus_pedidos.dart`) o usuário consulta o histórico.

## 8.3. Carrinho

Cada usuário tem seu carrinho em `usuarios/{uid}/carrinho`. Ele é guardado no banco, então continua o mesmo ao trocar de aparelho. A classe `ItemCarrinho` guarda o livro, o preço no momento da adição e a quantidade. A quantidade por item tem um limite (`maxUnidades`, em `pedido.dart`).

## 8.4. Frete e parcelas

| Regra | Valor |
|---|---|
| Frete fixo | R$ 14,90 |
| Frete grátis | Compras a partir de R$ 99,00 |
| Parcelamento | Até 10x sem juros (cartão) |

As constantes ficam em `modelos/pedido.dart` (`valorFrete`, `freteGratisAcima`, `maxParcelas`) e o cálculo é feito por `calcularFrete`.

## 8.5. Pagamento com cartão (simulado)

O formulário valida o cartão antes de aceitar o pedido, em `validadores_pagamento.dart`:

- **Algoritmo de Luhn** para conferir se o número é válido;
- detecção da **bandeira** pelo início do número;
- validade (mês/ano) e código de segurança;
- nome impresso no cartão.

```dart
// Algoritmo de Luhn: dobra um dígito sim, outro não, da direita para a esquerda
bool numeroCartaoValido(String numero) {
  var soma = 0;
  var dobrar = false;
  for (var i = numero.length - 1; i >= 0; i--) {
    var digito = int.parse(numero[i]);
    if (dobrar) {
      digito *= 2;
      if (digito > 9) digito -= 9;
    }
    soma += digito;
    dobrar = !dobrar;
  }
  return soma % 10 == 0;
}
```

Por segurança, **somente os 4 últimos dígitos** são salvos junto ao pedido. O número completo e o código de segurança nunca vão para o banco.

## 8.6. Pagamento com Pix (simulado)

O app mostra um **QR Code de mentira**, desenhado com `CustomPainter` (`qr_simulado.dart`), e um código "copia e cola" fictício. Ao confirmar, o pedido é criado como se o pagamento tivesse sido feito.

## 8.7. Pedidos

Cada pedido guarda: usuário, itens, endereço, forma de pagamento, subtotal, frete, total, status e data. Os modelos estão em `modelos/pedido.dart`. O cliente vê apenas os próprios pedidos; o administrador enxerga todos.

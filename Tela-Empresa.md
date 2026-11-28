# 4. Tela Empresa

## 4.1. Finalidade

Apresenta a **Iperene**, empresa responsável pelo jogo Skimming. É uma página única com rolagem vertical, em que cada seção aparece em sequência.

> <img width="421" height="565" alt="image" src="https://github.com/user-attachments/assets/512ad1d3-8c4c-42d4-8ee1-140d7677494d" />



## 4.2. Seções

| Seção | O que mostra |
|---|---|
| **Topo** | Logo da Iperene integrada ao cabeçalho e frase de abertura |
| **Mascote** | Imagem do mascote da empresa com a explicação de quem ele é |
| **Quem somos** | Texto sobre a história e o propósito da empresa |
| **Objetivos** | Lista dos objetivos da empresa |
| **Projetos** | Cards com imagem, descrição e um botão que leva para a aba correspondente do app (Skimming ou Livraria) |
| **Equipe** | Integrantes, com foto, nome e função |

O mascote substitui o antigo bloco de "missão, visão e valores": em vez de três textos soltos, a empresa é apresentada por um personagem.

## 4.3. Card do mascote

O arquivo `card_mascote.dart` monta o cartão com a imagem do mascote em uma moldura. Atrás do mascote ficam as **faixas diagonais** rosa e roxa, desenhadas pelo `FormaDiagonalPainter`, uma classe que usa `CustomPainter`.

```dart
// Cada faixa é um paralelogramo: quatro pontos ligados por linhas
final caminho = Path()
  ..moveTo(w * 0.38, 0)
  ..lineTo(w * 0.80, 0)
  ..lineTo(w * 0.56, h * 0.78)
  ..lineTo(w * 0.14, h * 0.78)
  ..close();
canvas.drawPath(caminho, Paint()..color = Cores.acento);
```

Os valores `0.38`, `0.80` etc. são frações da largura (`w`) e da altura (`h`) do cartão, por isso a forma se adapta a qualquer tela.

## 4.4. Projetos

Cada projeto vem do JSON (`dados.json`) e é exibido como um card. O botão do card troca a aba atual do `hub_principal.dart`, levando o usuário direto para a aba do projeto.

## 4.5. Dados

Textos, equipe, projetos e caminhos das imagens ficam no `dados.json`. Para trocar a foto de um integrante ou o texto da empresa, edite apenas o JSON e a imagem em `assets/`.

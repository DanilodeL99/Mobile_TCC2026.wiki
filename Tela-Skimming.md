# 5. Tela Skimming

## 5.1. Finalidade

Apresenta o jogo **Skimming**: o que ele é, a história, os personagens, as fases e os recursos. A organização foi inspirada no site oficial de NIKKE.

> **Inserir aqui:** prints de cada seção (trailer, lore, personagens, fases, features).

## 5.2. Seções

### Trailer
Vídeo real do jogo, reproduzido pelo pacote `video_player`, dentro de uma moldura no estilo do app. O vídeo fica em `assets/` e o caminho é informado no JSON.

### Lore
Texto contando a história do mundo do jogo e a ligação com a livraria online que o originou.

### Personagens
Seção inspirada na área *Character* do site de NIKKE, adaptada ao celular:

- um personagem em destaque, com imagem grande;
- lista/seletor com os demais personagens;
- ao escolher um, a imagem e as informações trocam.

Os personagens **não têm classe nem grupo**: cada um mostra apenas nome, descrição e imagem. O código está em `secao_personagens.dart`.

### Fases
Carrossel horizontal de cards, cada um com **imagem em cima e texto embaixo**. Pequenas bolinhas indicam em qual fase o usuário está.

### Features
Carrossel em que a feature principal aparece na frente e a próxima aparece ao lado, convidando o usuário a deslizar (efeito semelhante ao do site de NIKKE).

## 5.3. Como o carrossel funciona

O carrossel usa o `PageView` do Flutter com um `PageController`. A página atual é guardada em uma variável, e as bolinhas são desenhadas comparando o índice de cada uma com essa variável.

```dart
PageView.builder(
  controller: _controlador,
  itemCount: fases.length,
  onPageChanged: (indice) => setState(() => _faseAtual = indice),
  itemBuilder: (context, i) => CardFase(fase: fases[i]),
)
```

## 5.4. Dados

Todos os textos, nomes e caminhos de imagem vêm do `dados.json`:

```json
{
  "skimming": {
    "trailer": "assets/video/trailer.mp4",
    "personagens": [ { "nome": "...", "descricao": "...", "imagem": "..." } ],
    "fases": [ { "titulo": "...", "texto": "...", "imagem": "..." } ],
    "features": [ { "titulo": "...", "texto": "...", "imagem": "..." } ]
  }
}
```

> Os nomes dos campos acima são ilustrativos; confira o `dados.json` do projeto e ajuste se necessário.

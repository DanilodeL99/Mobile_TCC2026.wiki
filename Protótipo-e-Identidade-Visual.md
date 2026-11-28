# 3. Protótipo e Identidade Visual

## 3.1. Inspirações

O visual foi pensado a partir de dois sites oficiais de jogos, que servem de referência de estilo e de organização de conteúdo:

- **NIKKE: Goddess of Victory** (nikke-en.com) — seção de personagens, carrosséis de features;
- **Girls' Frontline 2: Exilium** (gf2exilium.sunborngame.com) — fundo com grade e visual técnico.

A livraria, por outro lado, foi inspirada em lojas como a **Amazon** e o **Mercado Livre**, adaptadas para o celular.

## 3.2. Duas identidades visuais

O app tem duas identidades, uma para cada empresa envolvida.

### Iperene (abas Empresa e Skimming)

- Fundo **claro** com **traços pretos** modernos.
- **Grade** discreta ao fundo (widget `FundoGrade`).
- Cor de destaque **magenta** (`Cores.acento`) e **roxo** (`Cores.roxo`).
- Faixas diagonais em formato de paralelogramo atrás do mascote (`FormaDiagonalPainter`).
- Logo da Iperene (árvore com circuitos e o nome "Iperene") integrada ao topo.

### Legítimo (aba Livraria)

- Paleta baseada no **vermelho** da Legítimo (`Cores.legitimo` e `Cores.legitimoEscuro`).
- Logo da Legítimo em imagem, no topo.
- Estrutura parecida com a Amazon: barra de pesquisa, carrinho, foto de perfil e menu lateral.
- O tema é aplicado por `temaLivraria()`, em `cores.dart`.

## 3.3. Tipografia

| Fonte | Uso |
|---|---|
| **Rajdhani** | Títulos |
| **Share Tech Mono** | Textos técnicos, etiquetas e números |
| **Oswald** | Textos condensados |

As fontes são carregadas pelo pacote `google_fonts` e acessadas por `Fontes.titulo`, `Fontes.tecnico` e `Fontes.condensada`.

## 3.4. Protótipo

O protótipo foi construído diretamente em Flutter, em etapas:

1. Estrutura com a barra de navegação e três abas provisórias.
2. Divisão em arquivos separados e criação do JSON de dados.
3. Redesenho das abas Empresa e Skimming com a identidade da Iperene.
4. Livraria com a identidade da Legítimo.
5. Login e cadastro com Firebase.
6. CRUD de livros, carrinho, compra simulada e painel administrativo.

> **Inserir aqui:** prints comparando a referência (site do jogo) com a tela do app.

## 3.5. Navegação

A navegação principal é uma `NavigationBar` com três destinos (Empresa, Skimming e Livraria), controlada pelo arquivo `hub_principal.dart`. Dentro da Livraria, o menu lateral e o menu do perfil levam às telas de login, carrinho, pedidos e administração.

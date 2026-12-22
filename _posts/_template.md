---
layout: post
title: "TÍTULO_DO_POST"
subtitle: "Subtítulo opcional do post"
date: YYYY-MM-DD
categories: [categoria1, categoria2]
image: /assets/images/hero-image.jpg
# Para reviews de mídia, descomente e preencha:
# media:
#   type: filme         # filme | série | álbum | canção | livro
#   tmdb_id: 12345      # (filmes/séries) ID do TMDB - busca automática de poster, diretor/criador, ano, gêneros
#   musicbrainz_id: ""  # (álbuns/canções) ID do MusicBrainz - busca automática de capa, artista, ano
#   openlibrary_id: ""  # (livros) ID do Open Library - busca automática de capa, autor, ano, editora
#   nota: 8.5           # sua nota de 0 a 10
#   # Campos manuais (opcionais - preenchidos automaticamente se usar IDs acima):
#   # titulo: "Nome do Filme/Série/Álbum/Canção/Livro"
#   # diretor: "Nome do Diretor"        # filmes
#   # criador: "Nome do Criador"        # séries
#   # artista: "Nome do Artista"         # música
#   # album: "Nome do Álbum"            # canções
#   # autor: "Nome do Autor"            # livros
#   # editora: "Nome da Editora"        # livros
#   # ano: 2024
#   # generos: "Drama, Ficção Científica"
#   # capa: /assets/images/poster.jpg   # URL ou caminho local para poster/capa
# Mais de uma obra? Faça de `media:` uma lista (cada item começa com "- "):
# as capas aparecem lado a lado, numa estante acima do texto.
# media:
#   - type: livro
#     openlibrary_id: "OL45804W"
#   - type: filme
#     tmdb_id: 550
#     nota: 9
# Para pôr uma delas na margem, ao lado do parágrafo que a comenta, comece o
# parágrafo com o include obra.html, n=posição na lista (ver README).
# estante: false      # esconde a estante e deixa só as obras na margem
---

Comece a escrever seu post aqui em Markdown...

## Seção 1

Conteúdo da seção...

### Exemplos de Notas

**Sidenote (nota numerada):**
```html
<label for="sn-1" class="margin-toggle sidenote-number"></label>
<input type="checkbox" id="sn-1" class="margin-toggle"/>
<span class="sidenote">Texto da nota aqui.</span>
```

**Margin Note (nota sem numeração):**
```html
<span class="marginnote">Texto da nota de margem aqui.</span>
```

**Footnote (nota de rodapé em Markdown):**
```markdown
Texto com nota[^1].

[^1]: Texto da nota de rodapé.
```

## Seção 2

Mais conteúdo...

### Exemplos de Imagens

**Imagem simples em Markdown:**
```markdown
![Texto alternativo da imagem](/assets/images/nome-da-imagem.jpg)
```

**Figura do Tufte CSS (com legenda):**
```html
<figure>
  <img src="/assets/images/nome-da-imagem.jpg" alt="Descrição da imagem">
  <figcaption>Legenda da figura. Esta é uma característica especial do Tufte CSS.</figcaption>
</figure>
```

**Figura fullwidth (largura total):**
```html
<figure class="fullwidth">
  <img src="/assets/images/nome-da-imagem.jpg" alt="Descrição da imagem">
  <figcaption>Legenda para figura de largura total.</figcaption>
</figure>
```

**Imagem com margin note:**
```html
<figure>
  <img src="/assets/images/nome-da-imagem.jpg" alt="Descrição">
  <figcaption>Legenda principal da imagem.</figcaption>
  <span class="marginnote">Nota adicional sobre a imagem na margem.</span>
</figure>
```

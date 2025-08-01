# Podcast Manager

### Descrição

Um app ao estilo Netflix para centralizar episódios de podcasts separados por categorias

### Domínio

Podcasts feitos em vídeo

### Features

- Listar os podcasts em seção de categorias
  - [saúde, fitness, mentalidade, humor, celebridade, tv]
- Filtrar episódio por nome de podcast

## Como

#### Feature:

Listar os episódios podcasts em seções de categorias

### Como vou implementar:

GET: Vou retornar em uma api rest (json) o nome podcast, nome do episódio, imagem de capa, link

RESPONSE:

```js
[
  {
    podcastName: "flow",
    episode: "YUDI TAMASHIRO - Flow #442",
    videoId: "7kaCOe54P_I",
    cover: "https://i.ytimg.com/vi/7kaCOe54P_I/maxresdefault.jpg",
    link: "https://www.youtube.com/watch?v=7kaCOe54P_I",
    categories: ["celebridade", "tv"],
  },
  {
    podcastName: "flow",
    episode: "KARLA FELMANAS - Flow #394",
    videoId: "9ZoPY-8btsk",
    cover: "https://i.ytimg.com/vi/9ZoPY-8btsk/maxresdefault.jpg",
    link: "https://www.youtube.com/watch?v=9ZoPY-8btsk",
    categories: ["mentalidade", "saúde"],
  },
];
```

GET: retorna lista de episódios baseada em um parâmetro enviado pelo cliente do nome do podcast

# Tocador de Música

Este projeto é um tocador de música simples, desenvolvido em HTML, CSS e JavaScript, com controles de reprodução, progresso da música, modo aleatório, repetição e curtida.

## Funcionalidades

- Reproduzir e pausar música
- Avançar e voltar entre faixas
- Controle de progresso da música
- Modo aleatório
- Repetição da faixa atual
- Curtir músicas
- Interface visual com destaque na capa do álbum

## Estrutura do projeto

```text
.
├── index.html
├── Dockerfile
├── docker-compose.yml
├── covers/
├── songs/
├── script/
│   └── script.js
└── style/
    └── style.css
```

## Como executar

### Usando Docker

No diretório do projeto, execute:

```bash
docker compose up --build
```

Depois abra no navegador:

```text
http://localhost:8080
```

### Sem Docker

Você também pode abrir o arquivo `index.html` diretamente em um navegador.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Docker
- Docker Compose
# musicPlayer

# Music for Everyone 🎵

Protótipo visual (front-end estático) do app **Music for Everyone** — um app de streaming de música para todas as idades, com foco em pessoas de 17 a 50 anos.

## Sobre o projeto

Este repositório contém o protótipo de alta fidelidade das telas do app, construído em HTML/CSS puro. As telas de wireframe (baixa fidelidade) foram desenhadas no Whimsical antes desta etapa.

**Telas incluídas neste protótipo:**
- Pesquisa — descoberta de novos estilos musicais
- Biblioteca — músicas ordenadas da mais ouvida para a menos ouvida

## Paleta de cores

| Cor | Hex |
|---|---|
| Preto | `#000000` |
| Roxo escuro | `#52057B` |
| Roxo | `#892CDC` |
| Lilás | `#BC6FF1` |

## Como visualizar

Basta abrir o `index.html` em qualquer navegador — não precisa de servidor nem instalação:

```bash
open index.html      # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

Ou publique gratuitamente com o **GitHub Pages** (veja abaixo).

## Publicando com GitHub Pages

Depois de subir este repositório pro GitHub:

1. Vá em **Settings** → **Pages**
2. Em "Source", selecione a branch `main` e a pasta `/ (root)`
3. Salve — em alguns minutos o site estará no ar em `https://SEU-USUARIO.github.io/music-for-everyone/`

## Próximos passos

- [ ] Transformar em app real (React Native / Flutter)
- [ ] Conectar API de streaming (ex: Spotify)
- [ ] Adicionar telas de Entrada, Login e Início
- [ ] Implementar player de áudio funcional

## Estrutura

```
music-for-everyone/
├── index.html      # Protótipo (Pesquisa + Biblioteca)
├── assets/         # Imagens e outros recursos
└── README.md
```

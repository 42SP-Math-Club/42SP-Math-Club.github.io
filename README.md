# Clube de Matemática · 42 São Paulo

Site institucional do Clube de Matemática @ 42 São Paulo, publicado via GitHub Pages.

## Sobre

Página única com tema claro/escuro apresentando os valores, objetivos, método de
trabalho, áreas de aprendizado, a rede de conhecimento e os recursos do clube.

## Rede de conhecimento

A seção "Rede de conhecimento" monta um grafo interativo em tempo real a partir do
repositório [knowledge-base](https://github.com/42SP-Math-Club/knowledge-base).
Cada nó representa um subject e os links levam à página publicada no GitHub Pages
do repositório (`/knowledge-base/subjects/<id>/`).

## Estrutura

```
index.html              # Página principal
assets/                 # Logotipos e marca do clube
  logo-mark.svg         #   Marca "42" (globo) isolada
  clube-logo-dark.svg   #   Logotipo para fundo escuro
  clube-logo-light.svg  #   Logotipo para fundo claro
  logos.svg             #   Folha de marca original (fonte de extração)
README.md               # Este arquivo
```

## Desenvolvimento

A página não utiliza build: basta abrir `index.html` no navegador ou servir a pasta
estaticamente. Dependências externas são carregadas por CDN:

- [Vis.js](https://visjs.org) — renderização do grafo de conhecimento
- [MathJax 3](https://www.mathjax.org) — renderização de símbolos matemáticos em LaTeX
- [Google Fonts](https://fonts.google.com) — Inter e JetBrains Mono

## Licença

Consulte o regimento do clube em [club-charter](https://github.com/42SP-Math-Club/club-charter).
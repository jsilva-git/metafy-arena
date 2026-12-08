# Metafy · Arena

Tela inicial (Arena) do **Metafy**, o projeto Fintech da FIAP: um app de controle financeiro para quem está começando a trabalhar, em que cada meta financeira vira um *boss* que perde vida a cada real guardado.

Atividade da Fase 4 (HTML, CSS e Tailwind CSS), recriada a partir das telas desenhadas no Figma na Fase 2.

**Aluno:** Jean Carlo Fernandes da Silva · RM 574345 · Turma 1TDSOU

**Site no ar:** https://jsilva-git.github.io/metafy-arena/

![Tela Arena do Metafy no desktop e no celular](docs/preview.png)

## Como abrir

Pelo navegador, no link acima, ou localmente: abra o arquivo **`dist/index.html`** com duplo clique. Também dá para abrir o `index.html` da raiz, que redireciona para ele.

Localmente, não precisa de internet, Node.js nem servidor: o CSS já está gerado em `dist/css/styles.css` e as fontes e imagens estão dentro do projeto.

## Estrutura

```
metafy-arena/
├── dist/                  # versão final (é o que abre no navegador)
│   ├── index.html         # tela Arena
│   ├── css/styles.css     # CSS gerado pelo Tailwind (build)
│   ├── img/               # bosses, ícones e logo em SVG (exportados do Figma)
│   └── fonts/             # Bricolage Grotesque e Atkinson Hyperlegible (woff2)
├── src/
│   └── input.css          # entrada do Tailwind: @import, fontes, cores e componentes
├── docs/
│   └── preview.png        # imagem da tela usada neste README
├── index.html             # atalho que redireciona para dist/index.html
├── package.json           # scripts de build
└── README.md
```

## Tecnologias

- HTML5 semântico (`aside`, `nav`, `main`, `article`, `section`, `table`)
- Tailwind CSS v4 com a Tailwind CLI. As cores, fontes e sombras da identidade visual estão no bloco `@theme` do `src/input.css`, e os componentes que se repetem (botões, cartões, barra de vida, itens do menu) usam `@apply`.
- Layout mobile-first, com os breakpoints `sm`, `md`, `lg` e `xl`:
  - celular: topo com nível/XP, conteúdo em uma coluna e menu fixo no rodapé
  - tablet: os "Outros bosses" lado a lado
  - desktop: barra lateral fixa com o cartão do jogador, como no Figma
- Sem JavaScript.

## Identidade visual

| Token | Cor | Uso |
|---|---|---|
| `papel` | `#F4EFE4` | fundo |
| `cartao` | `#FFFDF8` | cartões |
| `tinta` | `#1C1B19` | textos, bordas e sombras |
| `tinta-suave` | `#5E584D` | textos de apoio |
| `linha` | `#E3DCCB` | divisórias e fundo das barras |
| `ouro` | `#F2B42C` | XP, selos e avatar |
| `jade` | `#0B7A5A` | ações principais |
| `vinho` | `#8E2A45` | vida dos bosses e valores dos golpes |

Tipografia: **Bricolage Grotesque** (títulos), **Atkinson Hyperlegible Next** (textos) e **Atkinson Hyperlegible Mono** (valores em R$).

## Para editar o estilo

```bash
npm install
npm run build        # gera dist/css/styles.css e fica observando alterações (--watch)
npm run build:final  # gera o CSS uma vez, sem observar
```

## Créditos

Fontes sob a licença SIL Open Font License 1.1, obtidas via [Fontsource](https://fontsource.org). Textos das licenças em `dist/fonts/LICENCAS-FONTES.txt`.

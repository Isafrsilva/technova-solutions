# 🚀 TechNova Solutions

Portal institucional desenvolvido para a **TechNova Solutions**, com foco em estrutura semântica HTML5, acessibilidade, otimização gráfica e estilização moderna em CSS3.

---

## 🌐 Acesso ao Projeto (GitHub Pages)

- **Site publicado:** `https://seu-usuario.github.io/technova-solutions/` *(substitua `seu-usuario` pelo seu usuário do GitHub após ativar o GitHub Pages)*

---

## 📋 Funcionalidades e Estrutura

### 🛠️ Sprint 1 – Estrutura Semântica (HTML5)
- Metadados de SEO e responsividade (`charset`, `viewport`, `description`)
- Cabeçalho (`<header>`) com logotipo e menu de navegação com âncoras internas (`#inicio`, `#sobre`, `#servicos`, `#blog`, `#contato`)
- **Hero Section (`#inicio`):** título principal (`<h1>`), subtítulo, botão CTA e galeria de destaques com `<figure>` e `<figcaption>`
- **Sobre Nós & Equipe (`#sobre`):** história da empresa, blocos de Missão, Visão e Valores e Grade de Especialistas (`<article>`)
- **Serviços & Planos (`#servicos`):** catálogo de soluções em cards e tabela comparativa de planos (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `scope`, `colspan` e `rowspan`)
- **Blog (`#blog`):** campo de busca, filtros de categorias e artigos com `<time>`
- **Contato (`#contato`):** formulário completo com `<fieldset>`, `<legend>`, `<label for>` e validação nativa, além de `<aside>` com `<address>` e mapa incorporado (`<iframe>`)
- **Rodapé (`<footer>`):** direitos autorais, links úteis, redes sociais e âncora `↑ Voltar ao Topo`

### 🎨 Sprint 2 – Estilização CSS3 & Gráficos
- `scroll-behavior: smooth` e reset Box Model (`box-sizing: border-box`)
- Menu superior fixo (`position: sticky`, `top: 0`, `z-index: 1000`)
- Vetores **SVG inline** (logotipo, ícones dos serviços e redes sociais no rodapé) estilizados via CSS (`fill`, `stroke`, `:hover`)
- Galeria Hero com **CSS Scroll Snap** (`scroll-snap-type: x mandatory`)
- Etiquetas de categoria sobrepostas às imagens do Blog (`position: relative` + `position: absolute`)
- Tabela comparativa zebrada (`:nth-child(even)`) e destaque ao passar o mouse
- Formulário com feedback visual em `:focus` e botões com `linear-gradient` e microinterações (`transition` + `transform`)

---

## 📁 Estrutura de Pastas

```text
technova-solutions/
├── index.html
├── README.md
├── wireframe.png
├── css/
│   └── style.css
└── img/
```

---

## ✅ Validação W3C

- **HTML5 Validator:** [Validar no W3C Markup Validation Service](https://validator.w3.org/)
- **CSS3 Validator:** [Validar no W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/)

> 📸 *Adicione aqui os prints ou selos de validação (0 erros) após publicar no GitHub Pages.*
>
> `![Validação HTML W3C](img/validacao-html.png)`
> `![Validação CSS W3C](img/validacao-css.png)`

---
## Figma 

![Figma](img/figma.png)
---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (semântica e acessibilidade)
- **CSS3** (Flexbox, Box Model, Scroll Snap, gradientes, transições e pseudo-classes)
- **SVG Inline**

---

## 👩‍💻 Autoria

Desenvolvido por **Isabela Ferreira**.

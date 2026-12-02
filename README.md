# 🚀 TechNova Solutions

Portal institucional desenvolvido para a **TechNova Solutions**, empresa fictícia de soluções tecnológicas, com foco em **estrutura semântica HTML5**, **acessibilidade**, **otimização gráfica** e **estilização moderna em CSS3**.

---

## 🌐 Acesso ao Projeto

- **Repositório GitHub:** [https://github.com/Isafrsilva/technova-solutions](https://github.com/Isafrsilva/technova-solutions)

---

## 🎯 Objetivos do Projeto

- Aplicar boas práticas de **HTML5 Semântico** para melhorar a acessibilidade e a indexação (SEO).
- Construir interfaces modernas e organizadas utilizando **CSS3 puro** (sem frameworks externos).
- Integrar elementos gráficos vetoriais (**SVG inline**) e multimídia otimizados para a web.
- Validar 100% do código nos padrões oficiais da **W3C**.

---

## ✅ Checklist de Tarefas Concluídas

### 🛠️ Sprint 1 – Estrutura Semântica (HTML5)
- [x] Metadados completos de SEO e responsividade (`charset`, `viewport`, `description`, `author`)
- [x] Cabeçalho (`<header>`) com logotipo vetorial e menu de navegação (`<nav>`) com âncoras internas (`#inicio`, `#sobre`, `#servicos`, `#blog`, `#contato`)
- [x] **Hero Section (`#inicio`):** título principal (`<h1>`), subtítulo, botão de chamada para ação (CTA) e galeria de destaques com `<figure>` e `<figcaption>`
- [x] **Sobre Nós & Equipe (`#sobre`):** história da empresa, blocos estruturados de Missão, Visão e Valores e Grade de Especialistas (`<article>`)
- [x] **Serviços & Planos (`#servicos`):** catálogo de soluções em cards e tabela comparativa de planos completa (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `scope`, `colspan` e `rowspan`)
- [x] **Blog (`#blog`):** campo de busca (`<input type="search">`), filtros por categorias e artigos com marcação temporal (`<time>`)
- [x] **Contato (`#contato`):** formulário acessível com `<fieldset>`, `<legend>`, `<label for>` e validação nativa HTML5, acompanhado de `<aside>` com `<address>` e mapa incorporado (`<iframe>`)
- [x] **Rodapé (`<footer>`):** informações de direitos autorais, links úteis, redes sociais e botão âncora `↑ Voltar ao Topo`

### 🎨 Sprint 2 – Estilização CSS3 & Gráficos
- [x] Navegação suave (`scroll-behavior: smooth`) e padronização de Box Model (`box-sizing: border-box`)
- [x] Menu superior fixo durante a rolagem (`position: sticky`, `top: 0`, `z-index: 1000`)
- [x] Vetores **SVG inline** (logotipo, ícones dos serviços e redes sociais) estilizados dinamicamente via CSS (`fill`, `stroke`, `:hover`)
- [x] Galeria Hero com rolagem horizontal magnetizada via **CSS Scroll Snap** (`scroll-snap-type: x mandatory`)
- [x] Etiquetas de categoria sobrepostas às imagens do Blog (`position: relative` + `position: absolute`)
- [x] Tabela comparativa com efeito zebrado (`:nth-child(even)`) e destaque interativo nas linhas (`:hover`)
- [x] Formulário com feedback visual de foco (`:focus`) e botões estilizados com `linear-gradient` e microinterações (`transition` + `transform`)

### 🚀 Qualidade, Prototipação & Deploy
- [x] Prototipação de alta fidelidade e estruturação visual no **Figma**
- [x] Otimização de imagens para carregamento rápido
- [x] Validação de marcação HTML5 no W3C Validator
- [x] Validação de folhas de estilo CSS3 no W3C CSS Validator
- [x] Versionamento com Git e publicação online via **GitHub Pages**

---

## 🎨 Protótipo & Wireframe (Figma)

O layout e a identidade visual foram planejados previamente no Figma antes da codificação:

![Protótipo no Figma](img/figma.png)

( `https://www.figma.com/design/LmAG49Voh7pjyjhFagCU2v/TechNova-Solutions?node-id=0-1&t=DinWenY1rqEmc377-1`)*

---

## 📁 Estrutura de Pastas

```text
technova-solutions/
├── index.html          # Página principal com toda a estrutura semântica
├── README.md           # Documentação do projeto
├── wireframe.png       # Esboço estrutural da página
├── css/
│   └── style.css       # Folha de estilos principal (CSS3)
└── img/                # Imagens otimizadas, prints do Figma e validações W3C
```

---

## 🧪 Validação W3C

O código do projeto segue rigorosamente os padrões web internacionais estabelecidos pelo **World Wide Web Consortium (W3C)**:

- **HTML5 Validator:** [Validar no W3C Markup Validation Service](https://validator.w3.org/)
- **CSS3 Validator:** [Validar no W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/)

> 📸 *Adicione abaixo os prints das telas de validação com 0 erros após salvar as imagens na pasta `img/`:*
>
> ```markdown
> ![Validação HTML W3C](img/validacao-html.png)
> ![Validação CSS W3C](img/validacao-css.png)
> ```

---

## 🛠️ Tecnologias & Ferramentas Utilizadas

| Tecnologia / Ferramenta | Finalidade no Projeto |
| :--- | :--- |
| **HTML5** | Estruturação semântica, formulários nativos e acessibilidade |
| **CSS3** | Estilização, Flexbox, Scroll Snap, gradientes, animações e pseudo-classes |
| **SVG Inline** | Ícones vetoriais leves e interativos |
| **Figma** | Criação de wireframes, paleta de cores e prototipação |
| **Git & GitHub** | Controle de versão e hospedagem gratuita via GitHub Pages |
| **VS Code** | Ambiente de desenvolvimento |

---

## 💻 Como Executar Localmente

1. Clone este repositório no seu computador:
   ```bash
   git clone https://github.com/Isafrsilva/technova-solutions.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd technova-solutions
   ```
3. Abra o arquivo `index.html` diretamente no seu navegador de preferência (ou utilize a extensão **Live Server** no VS Code).

---

## 👩‍💻 Autoria

Desenvolvido por **Isabela Ferreira** — Curso Técnico em Desenvolvimento de Sistemas (2º Semestre - LIMA).

[![GitHub](https://shields.io)](https://github.com/Isafrsilva)

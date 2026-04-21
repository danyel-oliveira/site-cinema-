# 🎬 Só Cinema

> Catálogo de filmes desenvolvido como projeto prático da disciplina de desenvolvimento Front end— Universidade Católica de Brasília, 2026.

---

## 📋 Sobre o Projeto

O **Só Cinema** é um site de catálogo de filmes criado com foco na prática de **HTML5** e **CSS3**, especialmente no modelo de layout **Flexbox**. O projeto exibe uma seleção de filmes em formato de cards, com informações como capa, título, sinopse e nota de avaliação.

---

## 🚀 Tecnologias Utilizadas

- **HTML5** — estruturação semântica do conteúdo
- **CSS3** — estilização e layout com Flexbox
- **Font Awesome 6.5.1** — ícones das redes sociais (via CDN)

> ⚠️ Nenhum framework ou JavaScript foi utilizado neste projeto, conforme requisito da atividade.

---

## 🗂️ Estrutura de Arquivos

```
Cinema/
├── index.html
├── css/
│   └── main.css
└── images/
    ├── filme1.jpg
    ├── filme2.jpg
    ├── filme3.jpg
    ├── filme4.jpg
    ├── filme5.jpg
    ├── filme6.jpg
    ├── filme7.jpg
    ├── filme8.jpg
    └── imgfundo.jpg
```

---

## 🎨 Funcionalidades

- **Header fixo** com nome do site e linha decorativa em gradiente arco-íris
- **Cards de filmes** organizados com Flexbox, quebrando linha automaticamente conforme o tamanho da tela (`flex-wrap`)
- **Efeito hover** nos cards com animação suave e borda vermelha
- **Imagem de fundo** com efeito parallax e camada escura para legibilidade
- **Footer** com ícones de redes sociais, linha divisória e seção de links legais

---

## 📐 Como o Flexbox foi aplicado

| Elemento | Propriedades principais |
|---|---|
| `body` | `display: flex` + `flex-direction: column` + `min-height: 100vh` |
| `.cinema-header` | `display: flex` + `align-items: center` + `justify-content: flex-start` |
| `.cards-container` | `display: flex` + `flex-wrap: wrap` + `gap: 25px` |
| `.card` | `display: flex` + `flex-direction: column` |
| `.card-body` | `display: flex` + `flex-direction: column` + `flex: 1` |
| `.card-footer` | `display: flex` + `justify-content: space-between` |
| `.social-buttons` | `display: flex` + `justify-content: center` + `gap: 15px` |
| `.btn-social` | `display: flex` + `justify-content: center` + `align-items: center` |

---

## 🎥 Filmes do Catálogo

1. Vingadores: Ultimato
2. Vingadores: Guerra Infinita
3. Vingadores: Era de Ultron
4. Os Vingadores
5. Jogador Nº1
6. Prenda-Me se For Capaz
7. O Lobo de Wall Street
8. Fique Rico ou Morra Tentando

---

## 🤖 Sobre o uso de IA no desenvolvimento

Durante o desenvolvimento, utilizei o **Claude (Anthropic)** como ferramenta de revisão e aprendizado. O processo foi colaborativo e educativo:

- **Revisão de erros estruturais** — o Claude identificou problemas como tags não fechadas, `div` placeholders sem função, aspas incorretas em atributos e `justify-content` duplicado no CSS
- **Sugestões de melhoria** — foram sugeridas e explicadas melhorias como adicionar `display: flex` no `.social-buttons`, usar `object-fit: contain` nas imagens dos cards e usar `flex: 1` no `.card-sinopse` para empurrar a nota para o fundo do card
- **Aprendizado guiado** — em nenhum momento o código foi simplesmente copiado. Cada correção foi aplicada manualmente, entendendo o motivo antes de mudar

> O código final foi escrito e organizado por mim. A IA funcionou como um revisor que aponta o erro e explica o porquê, não como um gerador automático de código.

---

## 👨‍💻 Autor

**Danyel Barros Oliveira**  
Estudante de Ciência da Computação — Universidad de Brasilia (UCB), 2026

---
---

# 🎬 Só Cinema

> Catálogo de películas desarrollado como proyecto práctico de la asignatura de Diseño Web — Universidad de Brasilia (UCB) , 2026.

---

## 📋 Sobre el Proyecto

**Só Cinema** es un sitio web de catálogo de películas creado con enfoque en la práctica de **HTML5** y **CSS3**, especialmente en el modelo de diseño **Flexbox**. El proyecto muestra una selección de películas en formato de tarjetas, con información como portada, título, sinopsis y calificación.

---

## 🚀 Tecnologías Utilizadas

- **HTML5** — estructuración semántica del contenido
- **CSS3** — estilización y diseño con Flexbox
- **Font Awesome 6.5.1** — íconos de redes sociales (vía CDN)

> ⚠️ No se utilizó ningún framework ni JavaScript en este proyecto, según el requisito de la actividad.

---

## 🗂️ Estructura de Archivos

```
Cinema/
├── index.html
├── css/
│   └── main.css
└── images/
    ├── filme1.jpg
    ├── filme2.jpg
    ├── filme3.jpg
    ├── filme4.jpg
    ├── filme5.jpg
    ├── filme6.jpg
    ├── filme7.jpg
    ├── filme8.jpg
    └── imgfundo.jpg
```

---

## 🎨 Funcionalidades

- **Header fijo** con nombre del sitio y línea decorativa en gradiente arcoíris
- **Tarjetas de películas** organizadas con Flexbox, con ruptura de línea automática según el tamaño de la pantalla (`flex-wrap`)
- **Efecto hover** en las tarjetas con animación suave y borde rojo
- **Imagen de fondo** con efecto parallax y capa oscura para legibilidad
- **Footer** con íconos de redes sociales, línea divisoria y sección de enlaces legales

---

## 📐 Cómo se aplicó Flexbox

| Elemento | Propiedades principales |
|---|---|
| `body` | `display: flex` + `flex-direction: column` + `min-height: 100vh` |
| `.cinema-header` | `display: flex` + `align-items: center` + `justify-content: flex-start` |
| `.cards-container` | `display: flex` + `flex-wrap: wrap` + `gap: 25px` |
| `.card` | `display: flex` + `flex-direction: column` |
| `.card-body` | `display: flex` + `flex-direction: column` + `flex: 1` |
| `.card-footer` | `display: flex` + `justify-content: space-between` |
| `.social-buttons` | `display: flex` + `justify-content: center` + `gap: 15px` |
| `.btn-social` | `display: flex` + `justify-content: center` + `align-items: center` |

---

## 🎥 Películas del Catálogo

1. Vengadores: Endgame
2. Vengadores: Infinity War
3. Vengadores: Era de Ultrón
4. Los Vengadores
5. Ready Player One
6. Atrápame si Puedes
7. El Lobo de Wall Street
8. Get Rich or Die Tryin'

---

## 🤖 Sobre el uso de IA en el desarrollo

Durante el desarrollo, utilicé **Claude (Anthropic)** como herramienta de revisión y aprendizaje. El proceso fue colaborativo y educativo:

- **Revisión de errores estructurales** — Claude identificó problemas como etiquetas no cerradas, `div` placeholders sin función, comillas incorrectas en atributos y `justify-content` duplicado en el CSS
- **Sugerencias de mejora** — se sugirieron y explicaron mejoras como agregar `display: flex` en `.social-buttons`, usar `object-fit: contain` en las imágenes de las tarjetas y usar `flex: 1` en `.card-sinopse` para empujar la calificación al fondo de la tarjeta
- **Aprendizaje guiado** — en ningún momento el código fue simplemente copiado. Cada corrección fue aplicada manualmente, entendiendo el motivo antes de realizar el cambio

> El código final fue escrito y organizado por mí. La IA funcionó como un revisor que señala el error y explica el porqué, no como un generador automático de código.

---

## 👨‍💻 Autor

**Danyel Barros Oliveira**  
Estudiante de Ciencias de la Computación — Universidad de Brasilia (UCB), 2026
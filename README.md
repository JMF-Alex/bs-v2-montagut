# Bookstore - Book catalog with cart (BS-V2)

Online bookstore catalog built with Vue 3, Vite and Bootstrap 5.

## Features

- 18 books loaded from a local JSON file
- Live search by title or author
- Filter by genre and sort by price
- "No results" message when no book matches
- Cart in a Bootstrap offcanvas panel, with quantities, +/- buttons and total price
- Cart saved in localStorage
- Catalog pagination (8 books per page)
- Responsive layout for mobile, tablet and desktop

## Installation and usage

Requires Node.js (LTS) and [pnpm](https://pnpm.io/installation).

```bash
pnpm install
pnpm dev
```

Then open the URL shown in the terminal (by default http://localhost:5173).

To create and preview a production build:

```bash
pnpm build
pnpm preview
```

## Project structure

```
src/
├── main.js
├── App.vue
├── data/
│   └── books.json
└── components/
    ├── SearchBar.vue
    ├── BookList.vue
    ├── BookCard.vue
    └── Cart.vue
```

## Components

The assignment's component names are translated to English.

| Component | Name in the assignment | Responsibility | Props | Emits |
|---|---|---|---|---|
| `App` | - | Owns the state: search, genre, sort, page and cart. Filters, sorts, paginates and persists the cart | - | - |
| `SearchBar` | `Buscador` | Search input, used with `v-model` | `modelValue` | `update:modelValue` |
| `BookList` | `ListaLibros` | Responsive grid of books, or the "No results" message | `books` | `add-to-cart` |
| `BookCard` | `TarjetaLibro` | Shows one book and its "Add to cart" button | `book` | `add-to-cart` |
| `Cart` | `Carrito` | Offcanvas panel with the cart items and the total | `items` | `increase`, `decrease` |

Data flows down through props and changes flow up through events. Only `App` modifies the cart.

## Use of AI and external code

This project has been made with the assistance of Claude (by Anthropic).

The initial project skeleton was generated with [create-vite](https://vite.dev/guide/) (`vue` template).

External libraries: [Vue 3](https://vuejs.org) and [Bootstrap 5](https://getbootstrap.com).

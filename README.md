# Loja Avenida — clothing catalog generator

A small **Node.js command-line app** built as a coursework project (Systems Analysis and Development — SENAC RS).
It manages a clothing catalog from the terminal and generates a static **HTML catalog page** from the saved items.

## Features

- Full CRUD from a terminal menu: add, list, search, edit and delete clothing items (name, category, price, sizes and photo URL)
- Catalog summary report
- Data persisted to a plain text file (`itens.txt`, one item per line, `;`-separated)
- Automatic generation of a web catalog page (`catalogo.html`) after each change
- Store landing page (`loja.html`)

## Tech

`Node.js` · `JavaScript` · `prompt-sync` (terminal input) · `fs` / `path` (file handling) · `HTML` · `CSS`

## Running

```bash
npm install
node loja.js
```

Then open `catalogo.html` in the browser to see the generated catalog.

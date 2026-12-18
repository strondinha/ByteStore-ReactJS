# ByteStore — Catálogo de Tecnologia

Projeto acadêmico desenvolvido para a atividade prática de **Programação para Internet II**. A aplicação apresenta um catálogo demonstrativo de produtos de tecnologia, com dados fictícios e componentes reutilizáveis em React.

## Integrantes

- Caio Vieira Vila Nova
- Rafaell Henrique Nogueira Vogado

## Descrição

A ByteStore é uma vitrine virtual estática de produtos de informática e tecnologia. Cada produto aparece em um cartão com nome, descrição, categoria, preço e quantidade disponível em estoque.

Os dados são fictícios e definidos localmente no projeto. A aplicação é demonstrativa: não realiza compras nem operações de cadastro.

## Tecnologias

- React
- Vite
- JavaScript e JSX
- CSS

## Como executar

É necessário ter o Node.js instalado. Clone o repositório, instale as dependências e inicie o servidor de desenvolvimento:

```bash
git clone https://github.com/strondinha/ByteStore-ReactJS.git
cd ByteStore-ReactJS
npm install
npm run dev
```

Abra no navegador o endereço local exibido pelo Vite, normalmente `http://localhost:5173/`. Mantenha o terminal aberto enquanto estiver usando a aplicação.

Para gerar a versão de produção:

```bash
npm run build
```

Os arquivos de produção serão gerados na pasta `dist/`.

## Repositório

[https://github.com/strondinha/ByteStore-ReactJS](https://github.com/strondinha/ByteStore-ReactJS)

## Estrutura do projeto

```text
ByteStore-ReactJS/
├── public/
├── src/
│   ├── components/
│   │   ├── Cabecalho.jsx
│   │   ├── ProdutoCard.jsx
│   │   └── Rodape.jsx
│   ├── dados/
│   │   └── produtos.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
├── README.md
└── vite.config.js
```

## Escopo

O projeto atende à atividade com uma interface React, componentes reutilizáveis, passagem de dados por `props`, seis produtos fictícios e estilização CSS. Não inclui API, banco de dados, formulários funcionais ou operações CRUD.

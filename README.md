# Catálogo Rick and Morty

Catálogo de personagens da série **Rick and Morty**, consumindo a API pública [Rick and Morty API](https://rickandmortyapi.com/). A lista carrega os personagens com foto e nome, mostra o total de personagens cadastrados na API e tem botão **"Carregar mais"** para buscar as próximas páginas.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![styled-components](https://img.shields.io/badge/styled--components-6-DB7093?logo=styledcomponents&logoColor=white)

## Demonstração

👉 [catalogo-rick-and-morty-six.vercel.app](https://catalogo-rick-and-morty-six.vercel.app)

## Como rodar

```bash
# 1. Instale as dependências
npm install

# 2. Rode em desenvolvimento
npm run dev

# 3. Acesse
# http://localhost:5173
```

Outros comandos:

```bash
npm run build    # gera a versão de produção em dist/
npm run preview  # serve o build de produção localmente
```

## Stack

- **React 18** + **Vite 5**
- **styled-components** — estilização dos componentes
- **Axios** — requisições à API `https://rickandmortyapi.com/api/character`

## Estrutura

```
src/
├── App.jsx                  # ponto de entrada da aplicação
├── main.jsx
├── assets/
│   └── loader.gif           # animação de carregamento
├── components/
│   ├── Application/         # busca os personagens na API e controla a paginação
│   └── CardCharacter/       # card de cada personagem (foto, nome, gênero e espécie)
└── styles/
    └── global.js            # estilos globais
```

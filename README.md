<div align="center">
  <img src="./assets/banner.svg" alt="Livraria API — Node.js e MongoDB" width="100%" />
</div>

<div align="center">

<h1>Livraria API — Node.js, Express &amp; MongoDB</h1>

<p>
  <strong>API REST modular para gestão de livros e autores com filtros combináveis, paginação e tratamento centralizado de erros</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Node.js-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-4.17-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose_6-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/ESLint-8.33-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint" />
</p>

<p>
  <a href="#visão-geral">Visão Geral</a> ·
  <a href="#funcionalidades">Funcionalidades</a> ·
  <a href="#arquitetura--estrutura">Arquitetura</a> ·
  <a href="#como-rodar">Como Rodar</a>
</p>

</div>

---

## Visão Geral

A **Livraria API** (`alura-node` v1.0.0) é uma API REST construída em **Node.js (ES Modules)**, **Express** e **MongoDB/Mongoose** durante a formação de Node.js da Alura. O projeto implementa persistência relacional via referências (`ObjectId` + `populate`), buscas dinâmicas com múltiplos filtros, middleware reutilizável de paginação/ordenação e hierarquia própria de tratamento de erros.

---

## Funcionalidades

- **CRUD completo de Livros e Autores:** operações REST para ambos os recursos, com carregamento automático do nome do autor (`populate("autor", "nome")`) nas consultas de livros.
- **Busca avançada com filtros combináveis (`GET /livros/busca`):** filtra por `editora` e `titulo` (regex case-insensitive), faixa de páginas (`minPaginas`, `maxPaginas`) e `nomeAutor`.
- **Paginação e ordenação reutilizáveis:** middleware `paginar` controla `limite` (padrão `5`), `pagina` (padrão `1`) e `ordenacao` no formato `campo:1` ou `campo:-1` (padrão `_id:-1`).
- **Tratamento centralizado de erros:** hierarquia de classes (`ErroBase`, `RequisicaoIncorreta`, `ErroValidacao`, `NaoEncontrado`) integrada aos middlewares `manipulador404` e `manipuladorDeErros`.
- **Validações de schema e globais:** validação global para strings em branco (`validadorGlobal.js`) e regras de domínio no `livroSchema` (ex.: `numeroPaginas` entre `10` e `5000`), executadas também em atualizações (`runValidators: true`).

---

## Arquitetura & Estrutura

```mermaid
flowchart LR
    Client["Cliente HTTP"] --> App["Express App\n(src/app.js)"]
    App --> Routes["Rotas\n(livrosRoutes / autoresRoutes)"]
    Routes --> Controllers["Controllers\n(LivroController / AutorController)"]
    Controllers --> Paginar["Middleware paginar\n(sort / skip / limit)"]
    Controllers --> Models["Models Mongoose\n(Livro / Autor)"]
    Models --> Mongo["MongoDB"]
    App --> Errors["manipulador404 &\nmanipuladorDeErros"]
```

```text
Alura-NodeJS/
├── src/
│   ├── config/
│   │   └── dbConnect.js            # Conexão Mongoose via STRING_CONEXAO_DB
│   ├── controllers/
│   │   ├── livrosController.js     # CRUD, filtros combináveis e whitelist de campos editáveis
│   │   └── autoresController.js    # CRUD de autores com whitelist de campos editáveis
│   ├── erros/
│   │   ├── ErroBase.js             # Classe base HTTP 500
│   │   ├── RequisicaoIncorreta.js  # HTTP 400
│   │   ├── ErroValidacao.js        # HTTP 400 com lista de erros do Mongoose
│   │   └── NaoEncontrado.js        # HTTP 404
│   ├── middlewares/
│   │   ├── paginar.js              # Paginação e ordenação compartilhadas
│   │   ├── manipulador404.js       # Captura rotas inexistentes
│   │   └── manipuladorDeErros.js   # Mapeia CastError, ValidationError e ErroBase
│   ├── models/
│   │   ├── index.js                # Registro do validador global e exportação de models
│   │   ├── validadorGlobal.js      # Impede strings vazias em qualquer campo String
│   │   ├── Livro.js                # Schema de livro (referência para autores)
│   │   └── Autor.js                # Schema de autor
│   ├── routes/
│   │   ├── index.js                # Rota raiz e agregador de routers
│   │   ├── livrosRoutes.js
│   │   └── autoresRoutes.js
│   └── app.js
├── server.js                       # Entrypoint HTTP (dotenv + porta configurável)
├── .env.example
├── .eslintrc.json
└── package.json
```

---

## Endpoints / Módulos Principais

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/` | Rota raiz de verificação (`{ titulo: "Curso de node" }`) |
| `GET` | `/livros` | Lista livros com paginação e ordenação (`?limite=5&pagina=1&ordenacao=titulo:1`) |
| `GET` | `/livros/busca` | Busca paginada por `editora`, `titulo`, `minPaginas`, `maxPaginas` e `nomeAutor` |
| `GET` | `/livros/:id` | Retorna detalhe do livro populado com o nome do autor |
| `POST` | `/livros` | Cadastra novo livro (`titulo`, `autor`, `editora`, `numeroPaginas`) |
| `PUT` | `/livros/:id` | Atualiza campos permitidos do livro com `runValidators: true` |
| `DELETE` | `/livros/:id` | Remove um livro pelo ID |
| `GET` | `/autores` | Lista todos os autores cadastrados |
| `GET` | `/autores/:id` | Busca um autor pelo ID |
| `POST` | `/autores` | Cadastra novo autor (`nome`, `nacionalidade`) |
| `PUT` | `/autores/:id` | Atualiza campos permitidos do autor com `runValidators: true` |
| `DELETE` | `/autores/:id` | Remove um autor pelo ID |

---

## Qualidade & Segurança

- **Proteção contra mass assignment:** `livrosController.js` e `autoresController.js` filtram explicitamente os campos aceitos em `PUT` por meio de `filtrarCamposEditaveis` (`CAMPOS_EDITAVEIS_LIVRO` e `CAMPOS_EDITAVEIS_AUTOR`).
- **Validação consistente em escrita e edição:** `validadorGlobal.js` bloqueia strings em branco em todos os schemas, `numeroPaginas` exige intervalo `10..5000`, e atualizações ativam `{ runValidators: true }`.
- **Segurança de parâmetros de paginação:** `paginar.js` valida números positivos para `limite` e `pagina` e restringe `ordem` exclusivamente a `1` ou `-1`.
- **Configuração por variáveis de ambiente:** credenciais do banco nunca ficam no código-fonte — são carregadas via `dotenv` (`PORT` e `STRING_CONEXAO_DB` documentados em `.env.example`).
- **Padronização de código:** lint configurado com ESLint (`npm run lint`).

---

## Como Rodar

**Pré-requisitos:** Node.js e uma instância MongoDB (local ou MongoDB Atlas).

```bash
git clone https://github.com/JorgeBublitz/Alura-NodeJS.git
cd Alura-NodeJS

npm install
cp .env.example .env    # Configure STRING_CONEXAO_DB e PORT (padrão 3000)

# Ambiente de desenvolvimento (hot reload com nodemon)
npm run dev

# Execução padrão
npm start

# Verificação de lint
npm run lint
```

A API iniciará em `http://localhost:3000` (ou na porta definida em `PORT`).

### Certificados da Formação

- [Node.js: criando uma API REST com Express e MongoDB](https://cursos.alura.com.br/user/bublitzjorge3/course/node-js-api-rest-express-mongodb/formalCertificate)
- [Node.js: lidando com buscas, filtros, paginação e erros em uma API](https://cursos.alura.com.br/user/bublitzjorge3/course/node-js-buscas-filtros-paginacao-erros-api/formalCertificate)

---

Desenvolvido por Jorge Bublitz

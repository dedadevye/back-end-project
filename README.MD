# Projeto Back-end

## Visão Geral

Este projeto é uma API REST desenvolvida em Node.js utilizando Express e Sequelize. Ele fornece funcionalidades para gerenciamento de usuários, autenticação via JWT, produtos e categorias.

## Requisitos do Sistema

* Node.js >= 18
* NPM >= 9
* Banco de dados PostgreSQL

### Principais dependências

* express
* sequelize
* pg
* jsonwebtoken
* bcryptjs
* dotenv

## Instruções de Setup

1. Clone o repositório ou extraia o arquivo ZIP
2. Acesse a pasta do projeto:

```bash
cd project-root
```

3. Instale as dependências:

```bash
npm install
```

4. Configure as variáveis de ambiente criando um arquivo `.env` na raiz:

```env
PORT=3000
DB_HOST=localhost
DB_USER=usuario
DB_PASSWORD=senha
DB_NAME=nome_do_banco
JWT_SECRET=sua_chave_secreta
```

5. Execute as migrations (caso utilize sequelize-cli):

```bash
npx sequelize db:migrate
```

6. Inicie o servidor:

```bash
npm run dev
```

## Estrutura do Projeto

```
src/
 ├── config/        # Configuração do banco de dados
 ├── controllers/   # Lógica das rotas
 ├── models/        # Modelos Sequelize
 ├── routes/        # Definição das rotas
 ├── middleware/    # Middlewares (ex: autenticação)
 ├── services/      # Regras de negócio
 ├── database/      # Inicialização do banco
 ├── app.js         # Configuração do Express
 └── server.js      # Inicialização do servidor
```

## Endpoints da API

### Usuários

#### POST /usuario

Cria um novo usuário

**Body**

```json
{
  "firstname": "João",
  "surname": "Silva",
  "email": "email@exemplo.com",
  "password": "123456",
  "confirmPassword": "123456"
}
```

#### POST /usuario/token

Autenticação do usuário

**Resposta**

```json
{
  "token": "jwt_token"
}
```

#### GET /usuario/:id

Busca usuário por ID

#### PUT /usuario/:id

Atualiza usuário (requer token)

#### DELETE /usuario/:id

Remove usuário (requer token)

---

### Produtos

#### GET /produtos

Lista produtos

#### GET /produtos/:id

Busca produto por ID

#### POST /produtos

Cria produto

#### PUT /produtos/:id

Atualiza produto

#### DELETE /produtos/:id

Remove produto

---

### Categorias

#### GET /categorias

Lista categorias

#### POST /categorias

Cria categoria

#### PUT /categorias/:id

Atualiza categoria

#### DELETE /categorias/:id

Remove categoria

## Banco de Dados

### Principais tabelas

* Users
* Products
* Categories
* ProductImages
* ProductOptions

### Relações

* Produto pertence a uma categoria
* Produto possui várias imagens
* Produto possui opções

## Autenticação e Autorização

A autenticação é feita via JWT:

* O usuário realiza login e recebe um token
* O token deve ser enviado no header:

```bash
Authorization: Bearer <token>
```

Middleware `auth.js` protege rotas privadas

## Como Rodar Testes

```bash
npm test
```

Ferramentas utilizadas:

* Jest
* Supertest

## Possíveis Erros e Soluções

### Erro de conexão com banco

* Verifique variáveis do `.env`
* Confirme se o PostgreSQL está rodando

### Porta em uso

* Altere a variável `PORT`

### Token inválido

* Verifique se o JWT_SECRET está correto

## Informações do desenvolvedor

* Yeda M. Santos Rios - FullStack Online - CPF: 076.606.9**-**
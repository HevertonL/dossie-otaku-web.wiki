## 🎯 Objetivo

O **Dossiê Otaku** é uma aplicação web que permite aos usuários:

-   Buscar animes
-   Visualizar informações detalhadas
-   Compartilhar experiências através de dossiês (reviews)
-   Consumir opiniões de outros usuários

A proposta é evoluir para uma **plataforma social otaku**, centrada em
conteúdo gerado por usuários.

------------------------------------------------------------------------

## 🧱 Arquitetura Geral

A aplicação segue uma arquitetura **client-server**, composta por:

``` text
[ Frontend (React) ]  →  [ API REST (Node.js) ]  →  [ Banco PostgreSQL ]
                              ↓
                         [ API Jikan ]
```

------------------------------------------------------------------------

## 🖥️ Frontend

### Tecnologias

-   React
-   Vite
-   Axios
-   Cypress (testes E2E)

### Responsabilidades

-   Interface do usuário
-   Consumo da API backend
-   Gerenciamento de estado local
-   Autenticação via JWT (armazenado no localStorage)

### Principais telas

-   Home (busca de animes)
-   Login
-   Cadastro
-   Detalhe do Anime
-   Criação de Dossiê

------------------------------------------------------------------------

## ⚙️ Backend

### Tecnologias

-   Node.js
-   Express
-   Prisma ORM
-   PostgreSQL
-   JWT (autenticação)
-   Bcrypt (hash de senha)

### Estrutura

-   Controllers → lógica de negócio
-   Routes → definição de endpoints
-   Middlewares → autenticação e validações

------------------------------------------------------------------------

## 🗄️ Banco de Dados

### Modelos principais

#### User

-   id
-   name
-   email (único)
-   password (hash)

#### Dossier

-   id
-   animeId
-   userId
-   rating (1 a 5)
-   text
-   hasSpoiler
-   createdAt

📌 Regra importante: - Um usuário só pode ter **1 dossiê por anime**

------------------------------------------------------------------------

## 🔐 Autenticação

-   Baseada em **JWT**
-   Token contém:
    -   id do usuário
    -   email
-   Enviado via header:

``` http
Authorization: Bearer <token>
```

-   Expiração: 1 dia

------------------------------------------------------------------------

## 📘 Documentação da API (Swagger)

A API do Dossiê Otaku possui documentação interativa utilizando
**Swagger (OpenAPI 3.0)**.

### Acesso

``` text
http://localhost:3000/api-docs
```

### Funcionalidades do Swagger

-   Visualização de todos os endpoints
-   Execução de requisições diretamente pelo navegador
-   Validação do contrato da API
-   Teste de autenticação via JWT

📌 O Swagger é a fonte oficial do contrato da API.

------------------------------------------------------------------------

## 🔌 Integração Externa

### Jikan API

Utilizada para:

-   Buscar animes (`/animes/search`)
-   Obter detalhes (`/animes/{id}`)
-   Listar top animes (`/animes/top`)

------------------------------------------------------------------------

## 📡 Endpoints da API

### 👤 Usuários

#### POST /users/register

Cria um novo usuário

#### GET /users/profile

Retorna dados do usuário autenticado

------------------------------------------------------------------------

### 🔐 Autenticação

#### POST /auth/login

Retorna token JWT

------------------------------------------------------------------------

### 🎌 Animes

#### GET /animes/search?q=

Busca animes por nome

#### GET /animes/{id}

Detalhes do anime

#### GET /animes/top

Lista animes em destaque

------------------------------------------------------------------------

### 🧾 Dossiês

#### POST /dossiers

Cria um dossiê (autenticado)

#### GET /dossiers/anime/{animeId}

Lista dossiês por anime

------------------------------------------------------------------------

## 🔄 Fluxo de Dados

``` text
Usuário → Frontend → API → Banco
                     ↓
                  Jikan API
```

------------------------------------------------------------------------

## 📏 Regras de Negócio

Principais regras implementadas:

-   Email deve ser único
-   Senha armazenada com hash (bcrypt)
-   JWT obrigatório para rotas protegidas
-   Rating deve ser entre 1 e 5
-   Um dossiê por usuário por anime
-   Controle de spoiler via flag

📌 Baseado no documento de regras do projeto

------------------------------------------------------------------------

## ⚠️ Validações

### Backend

-   Campos obrigatórios
-   Validação de rating
-   Verificação de duplicidade de email
-   Verificação de dossiê existente

### Frontend

-   Campos required
-   Confirmação de senha
-   Bloqueio de envio inválido
-   Conversão de tipos antes do envio

------------------------------------------------------------------------

## 🔒 Segurança

-   Senhas criptografadas com bcrypt
-   JWT com expiração
-   Não exposição de senha na API
-   Validação de token em middleware

📌 Melhorias futuras: - Refresh token - Validação de email no backend -
Sanitização de inputs

------------------------------------------------------------------------

## ⚡ Testes de Performance

O projeto inclui testes de performance utilizando **k6**.

### Objetivos

-   Validar estabilidade da API
-   Simular múltiplos usuários simultâneos
-   Medir tempo de resposta
-   Identificar gargalos

### Cenários avaliados

-   Login de usuários
-   Busca de animes
-   Criação de dossiês

📌 Testes de performance são considerados validações não funcionais.

------------------------------------------------------------------------

## 🚀 Execução do Projeto

### Backend

``` bash
cd api
npm install
npx prisma generate
npx prisma db push
npm run dev
```

------------------------------------------------------------------------

### Frontend

``` bash
cd web
npm install
npm run dev
```

------------------------------------------------------------------------

## 🧪 Testes

### Backend

-   Mocha + Supertest

### Frontend

-   Cypress (E2E)

### Performance

-   k6

### CI/CD

-   GitHub Actions

------------------------------------------------------------------------

## 📌 Considerações Finais

O projeto segue boas práticas de:

-   Separação de responsabilidades
-   Arquitetura REST
-   Testes automatizados
-   Integração contínua

A base atual permite evolução para:

-   Rede social completa
-   Sistema de interação
-   Escalabilidade futura

------------------------------------------------------------------------

📌 **Dossiê Otaku --- Explore. Analise. Compartilhe.**

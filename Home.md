## Dossiê Otaku — Documentação Oficial
Bem-vindo à documentação oficial do **Dossiê Otaku**, uma plataforma
para amantes de anime compartilharem experiências, opiniões e análises
(dossiês) sobre obras que marcaram suas jornadas.

------------------------------------------------------------------------

## 🎯 Visão do Produto

O **Dossiê Otaku** é uma aplicação web voltada para o público otaku, com
foco em:

-   Compartilhamento de experiências sobre animes
-   Publicação de dossiês (reviews com ou sem spoiler)
-   Descoberta de novos animes
-   Interação futura em formato de rede social

📌 Evolução planejada: - Timeline social - Perfis de usuário -
Interações (likes, comentários)

------------------------------------------------------------------------

## 👤 Público-Alvo

-   Fãs de anime
-   Consumidores de conteúdo otaku
-   Usuários que gostam de discutir e analisar obras
-   Comunidade que valoriza reviews com opinião pessoal

👮 Moderação: - O sistema possui um moderador (responsável pelo controle
de conteúdo)

------------------------------------------------------------------------

## 🔄 Fluxo Principal do Usuário

``` text
Usuário acessa a aplicação
        ↓
Busca um anime
        ↓
Visualiza detalhes do anime
        ↓
Lê dossiês de outros usuários
        ↓
Realiza login/cadastro
        ↓
Publica seu próprio dossiê
```

------------------------------------------------------------------------

## 🧱 Arquitetura da Aplicação

O projeto é dividido em dois principais módulos:

### 🔹 Frontend

-   React + Vite
-   Cypress (testes E2E)
-   Consome API REST

### 🔹 Backend

-   Node.js + Express
-   Prisma ORM
-   PostgreSQL
-   JWT (autenticação)
-   Mocha + Supertest (testes de API)

### 🔹 Integração Externa

-   API pública: **Jikan (MyAnimeList)**

------------------------------------------------------------------------

## 🔌 Principais Funcionalidades (MVP 1)

-   Cadastro de usuário
-   Login com autenticação JWT
-   Busca de animes
-   Visualização de detalhes de anime
-   Listagem de dossiês por anime
-   Criação de dossiê (com ou sem spoiler)
-   Listagem de animes em destaque (top)

------------------------------------------------------------------------

## 📚 Estrutura da Documentação

### 📖 Aplicação

-   👉 \[\[Documentação da Aplicação\]\]

------------------------------------------------------------------------

### 🛡️ Engenharia de Qualidade

-   👉 \[\[Política de Testes\]\]
-   👉 \[\[Estratégia de Testes\]\]
-   👉 \[\[Plano de Testes\]\]
-   👉 \[\[Cenários de Teste\]\]
-   👉 \[\[Matriz de Rastreabilidade\]\]
-   👉 \[\[Definition of Done (DoD)\]\]
-   👉 \[\[Definition of Ready (DoR)\]\]


------------------------------------------------------------------------

## 🧠 Regras de Negócio

As regras de negócio e validações incluem:

-   Validação de usuário (email único, senha segura)
-   Autenticação via JWT
-   Regra de 1 dossiê por anime por usuário
-   Rating obrigatório entre 1 e 5
-   Controle de spoiler

📌 Baseado no documento interno de regras do projeto

------------------------------------------------------------------------

## 🚀 Ambientes

Atualmente o projeto roda em:

-   Ambiente local (desenvolvimento)
-   CI/CD via GitHub Actions (em evolução)

📌 Futuro: - Deploy em produção

------------------------------------------------------------------------

## 📌 Status da Documentação

| Documento                   | Status           |
|----------------------------|------------------|
| Home                       | ✅ Completo       |
| Documentação da Aplicação  | ⏳ Em construção  |
| Política de Testes         | ✅ Completo       |
| Estratégia de Testes       | ✅ Completo       |
| Plano de Testes            | ✅ Completo       |
| Cenários de Teste          | ⏳ Pendente       |
| Matriz de Rastreabilidade  | ⏳ Pendente       |

------------------------------------------------------------------------

## 🏁 Considerações

Este projeto segue boas práticas de:

-   Engenharia de Software
-   Testes automatizados
-   Documentação estruturada
-   Integração contínua (CI)

A evolução do sistema será guiada por:

-   Issues (User Stories)
-   Testes automatizados
-   Validação contínua

------------------------------------------------------------------------

📌 **Dossiê Otaku --- Explore. Analise. Compartilhe.**

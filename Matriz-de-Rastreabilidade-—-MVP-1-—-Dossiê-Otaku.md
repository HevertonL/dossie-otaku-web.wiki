## 📌 Objetivo

Este documento apresenta a **Matriz de Rastreabilidade** do MVP 1 do projeto **Dossiê Otaku**, relacionando:

- Funcionalidades
- Requisitos
- Regras de negócio
- Endpoints
- Cenários de teste
- Tipos de teste
- Prioridades
- Status de automação

A matriz tem como objetivo garantir que os principais requisitos do sistema estejam cobertos por testes funcionais, de API, E2E, segurança e performance.

---

## 🧭 Escopo da Matriz

A rastreabilidade cobre o fluxo principal do usuário:

```text
Usuário acessa a aplicação
        ↓
Busca um anime
        ↓
Visualiza detalhes do anime
        ↓
Visualiza dossiês de outros usuários
        ↓
Realiza autenticação
        ↓
Cria seu próprio dossiê
```

Também cobre endpoints de apoio, validações obrigatórias, autenticação e o teste de performance automatizado para consulta de dossiês por anime.

---

## 📊 Matriz de Rastreabilidade

| ID | Funcionalidade | Requisito / Regra de Negócio | Endpoint / Área | Cenário de Teste | Tipo de Teste | Prioridade | Status |
|---|---|---|---|---|---|---|---|
| RT-001 | Cadastro de usuário | Usuário deve informar nome, email e senha obrigatórios | POST `/users/register` | Cadastro realizado com sucesso | API / E2E | Alta | Planejado |
| RT-002 | Cadastro de usuário | Email deve ser único | POST `/users/register` | Tentativa de cadastro com email já utilizado | API | Alta | Planejado |
| RT-003 | Cadastro de usuário | Sistema não deve aceitar campos obrigatórios ausentes | POST `/users/register` | Tentativa de cadastro com campos obrigatórios ausentes | API / E2E | Alta | Planejado |
| RT-004 | Cadastro de usuário | Senha não deve ser exposta na resposta | POST `/users/register` | Cadastro realizado com sucesso sem exposição de senha | API / Segurança | Alta | Planejado |
| RT-005 | Cadastro de usuário | Frontend deve validar confirmação de senha | Tela de Cadastro | Tentativa de cadastro com confirmação de senha divergente | E2E | Média | Planejado |
| RT-006 | Autenticação | Usuário deve conseguir autenticar com credenciais válidas | POST `/auth/login` | Login realizado com sucesso | API / E2E | Alta | Planejado |
| RT-007 | Autenticação | Login deve retornar token JWT | POST `/auth/login` | Login realizado com sucesso retornando token | API | Alta | Planejado |
| RT-008 | Autenticação | Sistema deve negar credenciais inválidas | POST `/auth/login` | Tentativa de login com credenciais inválidas | API / E2E | Alta | Planejado |
| RT-009 | Autenticação | Campos obrigatórios devem ser preenchidos no login | POST `/auth/login` | Tentativa de login com campos ausentes | API / E2E | Alta | Planejado |
| RT-010 | Busca de animes | Usuário deve buscar animes por nome | GET `/animes/search?q=` | Busca de anime realizada com sucesso | API / E2E | Alta | Planejado |
| RT-011 | Busca de animes | Termo de busca é obrigatório | GET `/animes/search?q=` | Tentativa de busca sem informar termo | API / E2E | Alta | Planejado |
| RT-012 | Busca de animes | Sistema deve tratar buscas sem resultados relevantes | GET `/animes/search?q=` | Busca sem resultados relevantes | API / E2E | Média | Planejado |
| RT-013 | Detalhes do anime | Usuário deve visualizar detalhes de um anime | GET `/animes/{id}` | Visualização de detalhes realizada com sucesso | API / E2E | Alta | Planejado |
| RT-014 | Detalhes do anime | Sistema deve tratar anime inexistente | GET `/animes/{id}` | Tentativa de visualizar anime inexistente | API | Média | Planejado |
| RT-015 | Animes em destaque | Usuário deve visualizar animes em destaque | GET `/animes/top` | Listagem de animes em destaque realizada com sucesso | API / E2E | Média | Planejado |
| RT-016 | Animes em destaque | Sistema deve tratar falhas da integração externa | GET `/animes/top` | Falha ao consultar animes em destaque | API / Integração | Média | Planejado |
| RT-017 | Listagem de dossiês | Usuário deve visualizar dossiês públicos de um anime | GET `/dossiers/anime/{animeId}` | Visualização de dossiês de um anime | API / E2E | Alta | Planejado |
| RT-018 | Listagem de dossiês | Dossiês devem exibir autor e ordenação por data decrescente | GET `/dossiers/anime/{animeId}` | Visualização de dossiês com autor e ordenação | API / E2E | Alta | Planejado |
| RT-019 | Listagem de dossiês | Sistema deve tratar anime sem dossiês publicados | GET `/dossiers/anime/{animeId}` | Anime sem dossiês publicados | API / E2E | Média | Planejado |
| RT-020 | Listagem de dossiês | Endpoint deve suportar consulta performática de dossiês por anime | GET `/dossiers/anime/{animeId}` | Performance da listagem de dossiês por anime | Performance / k6 | Alta | Automatizado |
| RT-021 | Criação de dossiê | Usuário autenticado deve criar dossiê válido | POST `/dossiers` | Criação de dossiê realizada com sucesso | API / E2E | Alta | Planejado |
| RT-022 | Criação de dossiê | Criação de dossiê exige autenticação | POST `/dossiers` | Tentativa de criação de dossiê sem autenticação | API / Segurança / E2E | Alta | Planejado |
| RT-023 | Criação de dossiê | Campos obrigatórios devem ser informados | POST `/dossiers` | Tentativa de criação de dossiê sem campos obrigatórios | API / E2E | Alta | Planejado |
| RT-024 | Criação de dossiê | Rating deve ser inteiro entre 1 e 5 | POST `/dossiers` | Tentativa de criação de dossiê com avaliação inválida | API | Alta | Planejado |
| RT-025 | Criação de dossiê | Usuário só pode publicar um dossiê por anime | POST `/dossiers` | Tentativa de criar mais de um dossiê para o mesmo anime | API / Regra de Negócio | Alta | Planejado |
| RT-026 | Criação de dossiê | `userId` deve ser obtido pelo token, não pelo body | POST `/dossiers` | Criação de dossiê associada ao usuário autenticado | API / Segurança | Alta | Planejado |
| RT-027 | Proteção de rotas | Rotas protegidas devem aceitar token válido | Middleware JWT | Acesso a rota protegida com token válido | API / Segurança | Alta | Planejado |
| RT-028 | Proteção de rotas | Rotas protegidas devem negar requisição sem token | Middleware JWT | Acesso a rota protegida sem token | API / Segurança | Alta | Planejado |
| RT-029 | Proteção de rotas | Rotas protegidas devem negar token inválido | Middleware JWT | Acesso a rota protegida com token inválido | API / Segurança | Alta | Planejado |
| RT-030 | Fluxo ponta a ponta | Usuário deve concluir o fluxo principal do MVP | Aplicação Web | Usuário busca anime, visualiza dossiês e publica seu próprio dossiê | E2E | Alta | Planejado |
| RT-031 | Integração externa | Sistema deve consumir dados da Jikan API | Serviços de Anime | Busca, detalhe e top animes via Jikan | API / Integração | Alta | Planejado |
| RT-032 | CI/CD | Pipeline deve executar validações automatizadas | GitHub Actions | Execução dos testes no CI | CI / Qualidade | Alta | Em evolução |
```

---

## ⚡ Cobertura de Performance

| ID | Endpoint | Objetivo | Ferramenta | Status |
|---|---|---|---|---|
| PERF-001 | GET `/dossiers/anime/{animeId}` | Validar tempo de resposta e estabilidade da listagem de dossiês por anime | k6 | Automatizado |

---

## 🧪 Cobertura por Tipo de Teste

| Tipo de Teste | Cobertura |
|---|---|
| API | Cadastro, login, animes, dossiês, autenticação |
| E2E | Fluxo principal do usuário |
| Segurança | JWT, rotas protegidas, não exposição de senha |
| Integração | Consumo da Jikan API |
| Performance | Listagem de dossiês por anime |
| CI/CD | Execução automatizada no GitHub Actions |

---

## 📌 Requisitos Críticos

| Requisito | Justificativa |
|---|---|
| Login com JWT | Necessário para proteger criação de dossiês |
| Criação de dossiê autenticada | Principal ação de valor do MVP |
| Um dossiê por usuário por anime | Garante consistência da regra de negócio |
| Busca e detalhe de anime | Base do fluxo principal do usuário |
| Listagem de dossiês por anime | Permite consumo de conteúdo da comunidade |
| Performance da listagem de dossiês | Endpoint tende a crescer com volume de conteúdo |
| CI/CD | Garante validação contínua do projeto |

---

## ✅ Critérios de Cobertura

A funcionalidade será considerada coberta quando possuir pelo menos:

- Um cenário funcional positivo
- Um cenário negativo relevante
- Validação de regra de negócio associada
- Teste automatizado ou planejado
- Associação clara com endpoint ou tela

---

## 📍 Observações

- A matriz deve ser atualizada conforme novas issues, histórias de usuário e MVPs forem adicionados.
- Cenários de performance devem ser ampliados conforme o volume de usuários e dossiês crescer.
- O endpoint `GET /dossiers/anime/{animeId}` já possui automação de performance registrada nesta matriz.
- A cobertura de testes E2E deve priorizar o fluxo principal do usuário.

---

📌 **Dossiê Otaku — Matriz de Rastreabilidade MVP 1**

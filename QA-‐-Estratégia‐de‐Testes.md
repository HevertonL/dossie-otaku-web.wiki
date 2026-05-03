# Estratégia de Testes — Dossiê Otaku

*Este documento define a abordagem técnica, as ferramentas e os níveis de teste aplicados para garantir a qualidade do Dossiê Otaku, com base no escopo do MVP 1, nas regras de negócio, nos endpoints documentados no Swagger e na automação existente.*

---

## 1. Níveis de Teste e Ferramentas

A qualidade da aplicação será garantida em múltiplas camadas, adotando uma pirâmide de testes adaptada ao contexto do projeto.

### 1.1. Testes de API (Integração e Contrato)

- **Ferramentas:** Node.js, Mocha, Chai e Supertest.
- **Objetivo:** Validar status codes, contratos JSON, regras de negócio e comportamento dos endpoints diretamente no backend, sem depender da interface gráfica.
- **Cobertura esperada:**
  - Cadastro de usuário
  - Login
  - Busca de animes
  - Detalhes de anime
  - Animes em destaque
  - Criação de dossiê
  - Listagem de dossiês por anime
  - Proteção de rotas autenticadas

---

### 1.2. Testes End-to-End (E2E)

- **Ferramenta:** Cypress.
- **Objetivo:** Simular a jornada real do usuário no navegador, validando a integração entre Frontend React, API backend e fluxo funcional do MVP.

#### Fluxo crítico E2E

```text
Usuário acessa a aplicação
        ↓
Busca um anime
        ↓
Visualiza detalhes do anime
        ↓
Visualiza dossiês de outros usuários
        ↓
Realiza login/cadastro
        ↓
Publica seu próprio dossiê
```

#### Fluxos priorizados

- Cadastro de usuário
- Login
- Busca de anime
- Visualização de detalhes
- Visualização de dossiês
- Criação de dossiê autenticada

---

### 1.3. Testes de Performance e Carga

- **Ferramenta:** k6.
- **Objetivo:** Avaliar estabilidade, tempo de resposta e comportamento da API sob carga.

No MVP 1, o endpoint priorizado e automatizado para performance é:

```http
GET /dossiers/anime/{animeId}
```

#### Justificativa

Este endpoint é crítico porque representa o consumo público de conteúdo gerado pela comunidade. Conforme o volume de usuários e dossiês crescer, a listagem de dossiês por anime tende a receber alto volume de acessos.

#### Validações esperadas

- Tempo de resposta aceitável sob múltiplos acessos simultâneos
- Ausência de falhas sob carga
- Estabilidade da API durante a execução
- Comportamento consistente para animes com dossiês publicados

#### Cenários candidatos futuros para performance

- Login de usuários
- Busca de animes
- Consulta de detalhes de anime
- Criação de dossiê

---

## 2. Abordagem de Testes por Épico

Com base no MVP 1, a estratégia de cobertura da aplicação foca nas seguintes validações críticas.

---

### 2.1. Épico: Gestão de Identidade e Autenticação

#### Criação de Conta

Validar o cadastro de usuários através do endpoint:

```http
POST /users/register
```

##### Validações

- Retorno `201 Created` no caminho feliz.
- Bloqueio de cadastro com campos obrigatórios ausentes.
- Bloqueio de e-mail duplicado com retorno `409 Conflict`.
- Garantia de que a senha não seja exposta na resposta.
- Garantia de que a senha seja armazenada com hash no backend.

---

#### Login

Validar autenticação através do endpoint:

```http
POST /auth/login
```

##### Validações

- Retorno `200 OK` no login com credenciais válidas.
- Retorno de token JWT.
- Retorno dos dados públicos do usuário.
- Retorno `401 Unauthorized` para credenciais inválidas.
- Bloqueio de login com campos obrigatórios ausentes.

---

#### Segurança e Perfil

Validar rotas protegidas e comportamento do middleware JWT.

Endpoint protegido previsto:

```http
GET /users/profile
```

##### Validações

- Acesso permitido com token JWT válido.
- Retorno `401 Unauthorized` sem token.
- Retorno `401 Unauthorized` com token inválido ou expirado.
- Garantia de que o JSON retornado jamais contenha senha ou hash de senha.

---

### 2.2. Épico: Descoberta e Catálogo de Animes

#### Busca de Animes

Validar busca de animes através do endpoint:

```http
GET /animes/search?q=
```

##### Validações

- Retorno `200 OK` para buscas válidas.
- Retorno de lista de animes compatíveis com o termo informado.
- Retorno `400 Bad Request` quando o parâmetro `q` não for informado.
- Tratamento adequado para buscas sem resultados relevantes.
- Garantia de que falhas da integração externa não quebrem a aplicação.

---

#### Detalhes do Anime

Validar consulta de detalhes através do endpoint:

```http
GET /animes/{id}
```

##### Validações

- Retorno `200 OK` para anime existente.
- Retorno dos dados detalhados do anime.
- Tratamento de anime inexistente com retorno adequado.
- Propagação/tratamento correto de erros vindos da Jikan API.

---

#### Animes em Destaque

Validar listagem de animes em destaque através do endpoint:

```http
GET /animes/top
```

##### Validações

- Retorno `200 OK` no caminho feliz.
- Retorno de lista de animes em destaque.
- Tratamento de falhas da integração externa.
- Não quebra da experiência do usuário em caso de indisponibilidade da Jikan API.

---

### 2.3. Épico: Sistema de Dossiês

#### Publicação de Dossiê

Validar criação de dossiês através do endpoint:

```http
POST /dossiers
```

##### Validações

- Exigência de JWT no cabeçalho `Authorization: Bearer <token>`.
- Retorno `201 Created` no caminho feliz.
- Associação do dossiê ao usuário autenticado.
- Associação do dossiê ao anime selecionado.
- Validação dos campos obrigatórios:
  - `animeId`
  - `rating`
  - `text`
  - `hasSpoiler`
- Validação de `rating` como inteiro entre 1 e 5.
- Validação de `hasSpoiler` como booleano.
- Bloqueio de criação sem autenticação com retorno `401 Unauthorized`.

---

#### Regra de Negócio de Unicidade

Validar que um usuário só pode publicar um dossiê por anime.

##### Validações

- Bloqueio de segundo dossiê do mesmo usuário para o mesmo anime.
- Retorno `409 Conflict` para tentativa de duplicidade.
- Garantia de que o `userId` utilizado na criação venha do token JWT, e não do corpo da requisição.

---

#### Listagem de Dossiês por Anime

Validar listagem pública de dossiês através do endpoint:

```http
GET /dossiers/anime/{animeId}
```

##### Validações Funcionais

- Retorno `200 OK`.
- Retorno de lista de dossiês relacionados ao anime.
- Exibição do nome do autor.
- Exibição correta da flag `hasSpoiler`.
- Ordenação por `createdAt` em ordem decrescente.
- Tratamento de anime sem dossiês publicados.

##### Validações de Performance

Este endpoint também possui automação de performance com k6.

- Deve manter tempo de resposta aceitável sob carga.
- Não deve apresentar falhas durante acessos simultâneos.
- Deve permanecer estável durante a execução do teste.

---

## 3. Gestão da Massa de Dados (Test Data Management)

Para que os testes automatizados sejam determinísticos e reduzam falsos positivos, a massa de dados será gerenciada da seguinte forma:

### 3.1. Isolamento de Ambiente

Os testes de API, E2E e performance devem rodar em ambiente controlado, preferencialmente com banco de dados específico para testes, separado de desenvolvimento e produção.

---

### 3.2. Hooks de Preparação e Limpeza

Serão utilizados hooks do Mocha e do Cypress, como:

- `before`
- `beforeEach`
- `afterEach`
- `after`

Objetivos:

- Limpar dados criados em execuções anteriores.
- Criar usuários fixos para teste.
- Criar massa mínima de animes/dossiês quando necessário.
- Garantir estado previsível antes de cada execução.

Exemplo de usuário de teste:

```text
qa_tester@dossie.com
```

---

### 3.3. Variáveis de Ambiente

Tokens, URLs base e credenciais de teste devem ser injetados via variáveis de ambiente.

Exemplos:

```env
DATABASE_URL=
JWT_SECRET=
VITE_API_URL=
CYPRESS_BASE_URL=
```

No CI/CD, essas variáveis devem ser configuradas via GitHub Actions Secrets ou variáveis do workflow.

---

## 4. Integração com CI/CD

Os testes automatizados devem ser executados na pipeline do GitHub Actions sempre que houver alterações relevantes no projeto.

### Validações esperadas no CI

- Instalação das dependências
- Geração do Prisma Client
- Preparação do banco de teste
- Execução dos testes de API
- Build do frontend
- Execução dos testes E2E
- Execução ou validação planejada dos testes de performance

### Observação sobre Cypress e Vite

O Cypress deve utilizar a mesma porta exposta pelo servidor do frontend no CI. Quando utilizado `vite preview`, a porta padrão esperada é:

```text
http://localhost:4173
```

---

## 5. Critérios de Priorização

A priorização dos testes seguirá os seguintes critérios:

| Critério | Prioridade |
|---|---|
| Impacto direto no fluxo principal do usuário | Alta |
| Regras de negócio críticas | Alta |
| Segurança e autenticação | Alta |
| Integração com serviços externos | Média |
| Validações visuais e mensagens auxiliares | Média |
| Performance de endpoints críticos | Alta |

---

## 6. Riscos e Mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| Instabilidade da Jikan API | Médio | Tratar falhas e considerar mocks/stubs em testes automatizados |
| Banco de teste inconsistente | Alto | Usar hooks de limpeza e seed |
| Token expirado em testes | Médio | Gerar token durante setup dos testes |
| Conflito de portas no CI | Alto | Padronizar porta do Vite/Cypress |
| Crescimento da listagem de dossiês | Alto | Manter teste de performance para `GET /dossiers/anime/{animeId}` |
| Dados sensíveis expostos | Alto | Validar ausência de senha/hash nas respostas |

---

## 7. Critérios de Aceite da Estratégia

A estratégia será considerada adequada quando:

- Os principais fluxos do MVP estiverem cobertos por testes de API e/ou E2E.
- As regras de negócio críticas estiverem representadas em cenários de teste.
- Rotas protegidas forem validadas com e sem token.
- O endpoint `GET /dossiers/anime/{animeId}` estiver coberto por teste de performance.
- Os testes forem executáveis localmente e integráveis ao CI/CD.
- A documentação de cenários e a matriz de rastreabilidade estiverem alinhadas com esta estratégia.

---

📌 **Dossiê Otaku — Estratégia de Testes**

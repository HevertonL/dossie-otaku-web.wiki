# Estratégia de Testes

*Este documento define a abordagem técnica, as ferramentas e os níveis de teste que serão aplicados para garantir a qualidade do Dossiê Otaku, com base nas User Stories de Implementação e Arquitetura do Backend.*

---

## 1. Níveis de Teste e Ferramentas

A qualidade da aplicação será garantida em múltiplas camadas, adotando a pirâmide de testes adaptada para o contexto do projeto:

*   **Testes de API (Integração e Contrato):**
    *   **Ferramentas:** Node.js, Mocha, Chai e Supertest.
    *   **Objetivo:** Validar os *Status Codes* (200, 201, 401, 404, 409), os contratos JSON e as regras de negócio diretamente no *Backend*, sem depender da interface gráfica.
*   **Testes End-to-End (E2E):**
    *   **Ferramenta:** Cypress.
    *   **Objetivo:** Simular a jornada real do usuário no navegador (Frontend React interagindo com a API), validando os fluxos críticos (Login, Busca e Publicação de Dossiê).
*   **Testes de Performance e Carga:**
    *   **Ferramenta:** k6.
    *   **Objetivo:** Estressar as rotas públicas (ex: `GET /animes`) para garantir estabilidade sob alto volume de acessos.

---

## 2. Abordagem de Testes por Épico (Backend)

Com base nas especificações técnicas, a estratégia de cobertura da API foca nas seguintes validações críticas:

### 2.1. Épico: Gestão de Identidade e Autenticação
*   **Criação de Conta:** Garantir o retorno `201 (Created)` no caminho feliz e validar o bloqueio de e-mails duplicados com retorno `400` ou `409 (Conflict)`.
*   **Login:** Validar a geração e retorno de um token JWT válido (`200 OK`) no sucesso, e garantir o retorno `401 (Unauthorized)` em caso de credenciais incorretas.
*   **Segurança e Perfil:** Testar o bloqueio da rota protegida `GET /profile` na ausência de token ou com token expirado (`401`). **Teste de Segurança Crítico:** Garantir que o JSON retornado no perfil jamais contenha o *hash* da senha criptografada.

### 2.2. Épico: Descoberta e Catálogo (Busca)
*   **Listagem e Filtros:** Validar a rota pública `GET /animes`. Testar o comportamento do *Query Parameter* `?search=` para garantir que a API não quebre em buscas sem correspondência, retornando um *array* vazio `[]` com `status 200`.
*   **Detalhes do Anime:** Garantir a entrega do contrato completo (sinopse, episódios) via `GET /animes/:id`. Validar o tratamento de exceção exigido: retorno `404 (Not Found)` com a mensagem exata `"Anime não encontrado"` para IDs inexistentes.

### 2.3. Épico: Sistema de Dossiês (Reviews)
*   **Publicação de Dossiê:** Validar a exigência de JWT no cabeçalho (*Authorization: Bearer*). Garantir a tipagem estrita do *payload* (ex: `rating` obrigatoriamente entre 1 e 5, `hasspoiler` estritamente booleano).
*   **Regra de Negócio de Unicidade:** Implementar caso de teste obrigatório para forçar o retorno `400` ou `409` quando o mesmo usuário tentar enviar dois dossiês para a mesma obra.
*   **Listagem de Reviews:** Garantir que a *flag* `hasspoiler` e o nome do autor sejam corretamente populados no retorno público para consumo do Frontend.

---

## 3. Gestão da Massa de Dados (Test Data Management)

Para que os testes automatizados sejam determinísticos (não quebrem por falsos positivos), a massa de dados será gerenciada da seguinte forma:
1.  **Isolamento de Ambiente:** Os testes de API e E2E rodarão em um banco de dados de teste (separado de produção/desenvolvimento).
2.  **Hooks (Before/After):** Utilização de ganchos do Mocha e do Cypress (`beforeEach`, `afterEach`) para limpar o banco de dados e "semear" (seed) usuários fixos (ex: `qa_tester@dossie.com`) antes das execuções, garantindo um estado limpo a cada teste.
3.  **Variáveis de Ambiente:** Tokens e URLs base serão injetados via arquivo `.env` para facilitar a execução local e na pipeline do GitHub Actions.
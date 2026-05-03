## 📌 Objetivo

A **Definition of Done (DoD)** define os critérios obrigatórios que uma
funcionalidade deve atender para ser considerada concluída com
qualidade.

O objetivo é garantir consistência, qualidade e confiabilidade nas
entregas.

------------------------------------------------------------------------

## ✅ Critérios de Done

Uma tarefa será considerada **Done** quando atender a todos os critérios
abaixo:

------------------------------------------------------------------------

### 1. 💻 Implementação concluída

-   Código implementado conforme requisitos
-   Funcionalidade operando corretamente

------------------------------------------------------------------------

### 2. 🧪 Testes implementados e aprovados

-   Testes de API (Mocha + Supertest) implementados
-   Testes E2E (Cypress) implementados (quando aplicável)
-   Todos os testes devem passar

------------------------------------------------------------------------

### 3. ⚡ Validação de Performance (quando aplicável)

-   Endpoints críticos validados com k6
-   Exemplo: GET /dossiers/anime/{animeId}

------------------------------------------------------------------------

### 4. 🔐 Regras de segurança atendidas

-   Rotas protegidas exigem JWT
-   Dados sensíveis não são expostos
-   Validações de autenticação implementadas

------------------------------------------------------------------------

### 5. 📏 Regras de negócio respeitadas

-   Validações obrigatórias implementadas
-   Regras como unicidade (ex: 1 dossiê por anime) garantidas

------------------------------------------------------------------------

### 6. 🔗 Cobertura na Matriz de Rastreabilidade

-   A funcionalidade está mapeada na matriz
-   Possui cenários associados

------------------------------------------------------------------------

### 7. 📚 Documentação atualizada

-   Cenários de teste atualizados (se necessário)
-   Swagger atualizado (se aplicável)
-   Documentação da aplicação consistente

------------------------------------------------------------------------

### 8. 🚀 Integração contínua validada

-   Pipeline do GitHub Actions executa sem erros
-   Build do frontend realizado com sucesso
-   Testes automatizados executados no CI

------------------------------------------------------------------------

## 📌 Observações

-   Um item só é considerado entregue quando todos os critérios forem
    atendidos
-   O DoD garante qualidade mínima antes de qualquer entrega

------------------------------------------------------------------------

📌 **Dossiê Otaku --- Definition of Done**

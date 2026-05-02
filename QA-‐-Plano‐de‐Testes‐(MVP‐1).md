# Plano de Testes - MVP 1

*Este documento detalha o escopo, os critérios de aceitação e os riscos associados à fase de testes do MVP 1 (Minimum Viable Product) da aplicação Dossiê Otaku.*

---

## 1. Objetivo
Validar as funcionalidades essenciais de Gestão de Identidade (Login/Cadastro), Descoberta de Catálogo (Busca de Animes) e Sistema de Dossiês (Reviews) desenvolvidas para o MVP 1, garantindo que estejam aptas para uso em produção através de testes automatizados na *pipeline*.

## 2. Escopo de Testes (In-Scope)

As seguintes áreas e fluxos serão cobertos por automação nesta fase:

### 2.1. Testes de API (Supertest + Mocha)
*   **Gestão de Identidade:** Cadastro de Usuário (validação de unicidade de e-mail), Login (Geração de JWT) e Acesso ao Perfil.
*   **Catálogo:** Busca de animes com e sem parâmetros (`query params`) e busca por ID específico.
*   **Dossiês:** Inserção de nova *review* (validando regra de um dossiê por obra por usuário) e listagem de *reviews* vinculadas a um anime.

### 2.2. Testes End-to-End - E2E (Cypress)
*   **Fluxo 1:** Cadastro seguido de Login com sucesso na interface web.
*   **Fluxo 2:** Busca de Anime via barra de pesquisa e Publicação de Dossiê (Caminho Feliz).
*   **Otimização:** Implementação de *Custom Commands* no Cypress para realizar o *login* via API (injetando o *token* direto no *localStorage*), pulando a UI quando necessário para otimizar o tempo de execução dos demais fluxos.

### 2.3. Testes de Performance (k6)
*   **Cenário:** Simulação de múltiplos usuários virtuais (VUs) simultâneos realizando acessos de leitura.
*   **Alvo:** Rota pública `GET /animes`.
*   **Limiares de Aceitação (Thresholds):** Tempo de resposta p95 < 500ms e 0% de falhas.

## 3. Fora de Escopo (Out-of-Scope)
Para otimizar a entrega do MVP 1, os seguintes itens **não** serão testados nesta fase:
*   Testes de Regressão Visual (ex: *Percy* ou *Applitools*).
*   Testes E2E de recuperação de senha ou edição de perfil de usuário.
*   Testes de Carga/Stress em rotas de gravação (POST/PUT), para evitar onerar o banco de dados principal de testes prematuramente.

## 4. Critérios de Sucesso e CI/CD

O MVP 1 será considerado "Pronto" e validado do ponto de vista de Qualidade (*Definition of Done*) quando:
1.  **Integração Contínua:** A *pipeline* no GitHub Actions estiver configurada executando o *Linter* e os Testes de API a cada *commit*.
2.  **Automação UI:** Os testes E2E do Cypress executarem com sucesso no modo *headless* dentro da esteira.
3.  **Bloqueio de Qualidade:** A *pipeline* impedir o *Merge* na *branch* `main` caso qualquer etapa de validação falhe.
4.  **Evidências:** Relatórios de execução detalhados (*Mochawesome* ou similar) forem gerados ao final das baterias.

## 5. Riscos e Mitigações

| Risco | Impacto | Estratégia de Mitigação |
| :--- | :--- | :--- |
| **Instabilidade da Jikan API (Externa)** | Alto (Quebra testes de busca) | Utilizar *Mocks* e *Fixtures* (interceptações de rede) no Cypress para os fluxos E2E não dependerem de serviços de terceiros durante o teste de UI. |
| **Sujeira no Banco de Dados** | Médio (Testes intermitentes) | Aplicar *hooks* (`beforeEach`) na suíte de API para limpar as tabelas e recriar o usuário de teste padrão, garantindo isolamento total de cenários. |
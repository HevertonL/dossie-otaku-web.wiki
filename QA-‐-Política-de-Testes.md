# Política de Testes

*Documento baseado nas diretrizes da norma ISO-29119-3.*

## Histórico de Mudanças

| ID | Autor | Mudanças | Data e Hora | Aprovadores |
| :--- | :--- | :--- | :--- | :--- |
| 1.0 | Heverton | Criação do documento base de Política de Testes. | 01/05/2026 | Heverton |

---

## Escopo
O escopo desta política abrange a validação e garantia de qualidade da aplicação web **Dossiê Otaku**. A automação cobrirá os fluxos críticos da interface de usuário (Frontend Web), as rotas e contratos da API (Backend) e os testes de carga para avaliar os limites de tráfego e estabilidade da infraestrutura.

## Objetivos dos Testes
* Garantir que o usuário final consiga completar as jornadas principais na aplicação sem erros.
* Prevenir regressões nas regras de negócio e nos contratos JSON da API.
* Assegurar que a infraestrutura suporte picos de acesso simulados, mantendo a estabilidade e tempos de resposta aceitáveis.

## Processo de Testes
O processo de testes é regido pela Integração Contínua (CI). A cada evento de *Push* ou *Pull Request*, uma pipeline no **GitHub Actions** é acionada automaticamente. A validação estática (Linter) e os testes de API rodam em todos os commits. Os Testes End-to-End (E2E) são executados em modo *headless* na pipeline. *Pull Requests* direcionados à branch `main` são bloqueados automaticamente caso qualquer teste falhe.

## Estrutura da Organização de Testes
A organização de testes é centralizada no papel do **Engenheiro de QA**, que atua de forma estratégica desde a definição das métricas e cenários até a implementação da arquitetura de automação (E2E, API e Performance).

## Treinamento e Certificações dos Testadores
A equipe de qualidade mantém atualização e capacitação constante nas tecnologias que compõem a *stack* de automação do projeto: **Cypress** (Frontend), **Mocha + Supertest** (Backend) e **k6** (Performance). O foco contínuo baseia-se nas melhores práticas de engenharia de software e padrões de projeto para automação.

## Mentalidade dos Testadores
A abordagem principal é preventiva, baseada no conceito de ***Shift-Left Testing***. O objetivo central não é apenas encontrar *bugs* no final do ciclo de desenvolvimento, mas utilizar os testes automatizados na *pipeline* e a validação rígida de esquemas para impedir que falhas sejam introduzidas no ambiente de produção.

## Normas
A documentação, terminologia e processos de testes deste projeto seguem as diretrizes estabelecidas pela norma internacional **ISO-29119-3**.

## Outras Políticas Relevantes
* Política de Versionamento de Código (*Git Flow*).
* Política de Integração e Entrega Contínua (CI/CD via GitHub Actions).

## Mensuração do Valor dos Testes
O valor das atividades de teste será comprovado através de:
* Cobertura de rotas críticas e validação de *status codes* esperados (200, 201, 400, 401, 404, 409, 500).
* Cumprimento rigoroso de *Thresholds* (limiares) de performance, exigindo percentil 95 (p95) abaixo de 500ms e 0% de taxa de falha nas requisições.
* Geração de relatórios de execução transparentes.

## Arquivamento e Reutilização de Artefatos de Teste
Os testes gerarão relatórios formais de execução (*Mochawesome*). O código fonte da automação será otimizado com a implementação de *Custom Commands* no Cypress e modularização no Mocha para maximizar o reaproveitamento de rotinas (como autenticação) e evitar redundância. Todos os artefatos, massas de dados e *scripts* estarão devidamente arquivados e versionados no repositório principal do projeto.

## Melhoria do Processo de Testes
Os *scripts* e a infraestrutura de automação serão revisados continuamente. O objetivo é garantir tempos de execução rápidos na esteira de CI/CD e adicionar novas suítes de teste de forma escalável conforme a aplicação evolui para novas versões (MVPs futuros).
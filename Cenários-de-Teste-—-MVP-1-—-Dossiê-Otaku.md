## 📌 Objetivo

Este documento descreve os cenários de teste do **MVP 1** do projeto **Dossiê Otaku**, utilizando linguagem **Gherkin declarativa**.

Os cenários foram definidos com base no fluxo principal do usuário, nas funcionalidades disponíveis na API, nas regras de negócio e nas validações do sistema.

---

## 👤 Fluxo Principal do Usuário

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

---

## 🧭 Diretrizes dos Cenários

Os cenários seguem uma abordagem declarativa, focando no comportamento esperado do sistema, e não em detalhes de implementação.

### Convenções

- **Feature** representa uma funcionalidade do sistema.
- **Scenario** representa um comportamento testável.
- **Given** descreve o contexto inicial.
- **When** descreve a ação executada.
- **Then** descreve o resultado esperado.
- **And** complementa contexto, ação ou resultado.

---

# Feature: Cadastro de usuário

## Contexto

O cadastro permite que um novo usuário crie uma conta na aplicação para posteriormente autenticar-se e publicar dossiês.

---

## Cenário: Cadastro realizado com sucesso

```gherkin
Feature: Cadastro de usuário

  Scenario: Cadastro realizado com sucesso
    Given que o visitante acessa a página de cadastro
    And informa nome, email e senha válidos
    And aceita os termos obrigatórios
    When solicita a criação da conta
    Then o sistema deve cadastrar o usuário com sucesso
    And não deve expor a senha na resposta
```

---

## Cenário: Tentativa de cadastro com campos obrigatórios ausentes

```gherkin
Feature: Cadastro de usuário

  Scenario: Tentativa de cadastro com campos obrigatórios ausentes
    Given que o visitante acessa a página de cadastro
    And não informa todos os campos obrigatórios
    When solicita a criação da conta
    Then o sistema deve impedir o cadastro
    And deve informar que existem campos obrigatórios não preenchidos
```

---

## Cenário: Tentativa de cadastro com email já utilizado

```gherkin
Feature: Cadastro de usuário

  Scenario: Tentativa de cadastro com email já utilizado
    Given que já existe um usuário cadastrado com determinado email
    When outro visitante tenta se cadastrar com o mesmo email
    Then o sistema deve impedir o cadastro
    And deve informar que o email já está em uso
```

---

## Cenário: Tentativa de cadastro com confirmação de senha divergente

```gherkin
Feature: Cadastro de usuário

  Scenario: Tentativa de cadastro com confirmação de senha divergente
    Given que o visitante acessa a página de cadastro
    And informa senha e confirmação de senha diferentes
    When tenta concluir o cadastro
    Then o sistema deve impedir o envio do formulário
    And deve informar que as senhas não coincidem
```

---

# Feature: Autenticação de usuário

## Contexto

A autenticação permite que usuários cadastrados acessem funcionalidades protegidas, como a criação de dossiês.

---

## Cenário: Login realizado com sucesso

```gherkin
Feature: Autenticação de usuário

  Scenario: Login realizado com sucesso
    Given que existe um usuário cadastrado
    And o usuário informa email e senha válidos
    When solicita autenticação
    Then o sistema deve autenticar o usuário com sucesso
    And deve retornar um token JWT
    And deve retornar os dados públicos do usuário
```

---

## Cenário: Tentativa de login com credenciais inválidas

```gherkin
Feature: Autenticação de usuário

  Scenario: Tentativa de login com credenciais inválidas
    Given que o usuário informa email ou senha inválidos
    When solicita autenticação
    Then o sistema deve negar o acesso
    And deve informar que as credenciais são inválidas
```

---

## Cenário: Tentativa de login com campos obrigatórios ausentes

```gherkin
Feature: Autenticação de usuário

  Scenario: Tentativa de login com campos obrigatórios ausentes
    Given que o usuário acessa a página de login
    And não informa email ou senha
    When tenta realizar login
    Then o sistema deve impedir a autenticação
    And deve informar que os campos obrigatórios devem ser preenchidos
```

---

# Feature: Busca de animes

## Contexto

A busca permite que usuários encontrem animes por nome utilizando a integração com a API Jikan.

---

## Cenário: Busca de anime realizada com sucesso

```gherkin
Feature: Busca de animes

  Scenario: Busca de anime realizada com sucesso
    Given que o usuário acessa a página inicial
    And informa um termo de busca válido
    When solicita a busca por animes
    Then o sistema deve exibir uma lista de animes compatíveis com o termo informado
```

---

## Cenário: Tentativa de busca sem informar termo

```gherkin
Feature: Busca de animes

  Scenario: Tentativa de busca sem informar termo
    Given que o usuário acessa a página inicial
    And não informa nenhum termo de busca
    When tenta realizar a busca
    Then o sistema não deve disparar a requisição
    And deve manter o usuário na tela inicial
```

---

## Cenário: Busca sem resultados relevantes

```gherkin
Feature: Busca de animes

  Scenario: Busca sem resultados relevantes
    Given que o usuário acessa a página inicial
    And informa um termo de busca válido
    When solicita a busca por animes
    And nenhum anime compatível é encontrado
    Then o sistema deve exibir uma mensagem informativa ao usuário
```

---

# Feature: Visualização de detalhes do anime

## Contexto

A visualização de detalhes permite que o usuário consulte informações completas de um anime selecionado.

---

## Cenário: Visualização de detalhes realizada com sucesso

```gherkin
Feature: Visualização de detalhes do anime

  Scenario: Visualização de detalhes realizada com sucesso
    Given que o usuário realizou uma busca por animes
    And seleciona um anime da lista
    When acessa os detalhes do anime
    Then o sistema deve exibir as informações detalhadas do anime selecionado
```

---

## Cenário: Tentativa de visualizar anime inexistente

```gherkin
Feature: Visualização de detalhes do anime

  Scenario: Tentativa de visualizar anime inexistente
    Given que o usuário acessa uma URL de detalhe com identificador inválido
    When o sistema consulta os detalhes do anime
    Then o sistema deve informar que o anime não foi encontrado
```

---

# Feature: Listagem de animes em destaque

## Contexto

A listagem de animes em destaque apresenta animes populares ou melhor ranqueados através da integração com a API Jikan.

---

## Cenário: Listagem de animes em destaque realizada com sucesso

```gherkin
Feature: Listagem de animes em destaque

  Scenario: Listagem de animes em destaque realizada com sucesso
    Given que o usuário acessa a aplicação
    When o sistema solicita os animes em destaque
    Then deve exibir uma lista de animes em destaque
```

---

## Cenário: Falha ao consultar animes em destaque

```gherkin
Feature: Listagem de animes em destaque

  Scenario: Falha ao consultar animes em destaque
    Given que o serviço externo de animes está indisponível
    When o sistema solicita os animes em destaque
    Then deve exibir uma mensagem de erro adequada
    And não deve quebrar a experiência do usuário
```

---

# Feature: Listagem de dossiês por anime

## Contexto

A listagem de dossiês permite que qualquer usuário visualize opiniões publicadas por outros usuários sobre um anime.

---

## Cenário: Visualização de dossiês de um anime

```gherkin
Feature: Listagem de dossiês por anime

  Scenario: Visualização de dossiês de um anime
    Given que existem dossiês publicados para um anime
    When o usuário acessa os detalhes desse anime
    Then o sistema deve exibir os dossiês relacionados ao anime
    And deve exibir o nome do autor de cada dossiê
    And deve ordenar os dossiês do mais recente para o mais antigo
```

---

## Cenário: Anime sem dossiês publicados

```gherkin
Feature: Listagem de dossiês por anime

  Scenario: Anime sem dossiês publicados
    Given que não existem dossiês publicados para um anime
    When o usuário acessa os detalhes desse anime
    Then o sistema deve informar que ainda não há dossiês publicados
```

---

# Feature: Criação de dossiê

## Contexto

A criação de dossiê permite que usuários autenticados publiquem experiências, avaliações e comentários sobre um anime.

---

## Cenário: Criação de dossiê realizada com sucesso

```gherkin
Feature: Criação de dossiê

  Scenario: Criação de dossiê realizada com sucesso
    Given que o usuário está autenticado
    And acessa os detalhes de um anime
    And informa avaliação, texto e indicação de spoiler válidos
    When publica o dossiê
    Then o sistema deve criar o dossiê com sucesso
    And deve associar o dossiê ao usuário autenticado
    And deve associar o dossiê ao anime selecionado
```

---

## Cenário: Tentativa de criação de dossiê sem autenticação

```gherkin
Feature: Criação de dossiê

  Scenario: Tentativa de criação de dossiê sem autenticação
    Given que o usuário não está autenticado
    When tenta criar um dossiê
    Then o sistema deve impedir a publicação
    And deve solicitar que o usuário realize login
```

---

## Cenário: Tentativa de criação de dossiê sem campos obrigatórios

```gherkin
Feature: Criação de dossiê

  Scenario: Tentativa de criação de dossiê sem campos obrigatórios
    Given que o usuário está autenticado
    And acessa os detalhes de um anime
    And não informa todos os campos obrigatórios do dossiê
    When tenta publicar o dossiê
    Then o sistema deve impedir a publicação
    And deve informar que existem campos obrigatórios não preenchidos
```

---

## Cenário: Tentativa de criação de dossiê com avaliação inválida

```gherkin
Feature: Criação de dossiê

  Scenario: Tentativa de criação de dossiê com avaliação inválida
    Given que o usuário está autenticado
    And informa uma avaliação fora do intervalo permitido
    When tenta publicar o dossiê
    Then o sistema deve impedir a publicação
    And deve informar que a avaliação deve estar entre 1 e 5
```

---

## Cenário: Tentativa de criar mais de um dossiê para o mesmo anime

```gherkin
Feature: Criação de dossiê

  Scenario: Tentativa de criar mais de um dossiê para o mesmo anime
    Given que o usuário já possui um dossiê publicado para um anime
    When tenta publicar outro dossiê para o mesmo anime
    Then o sistema deve impedir a publicação
    And deve informar que já existe um dossiê desse usuário para o anime
```

---

# Feature: Proteção de rotas autenticadas

## Contexto

Rotas protegidas devem exigir token JWT válido para garantir que apenas usuários autenticados realizem ações restritas.

---

## Cenário: Acesso a rota protegida com token válido

```gherkin
Feature: Proteção de rotas autenticadas

  Scenario: Acesso a rota protegida com token válido
    Given que o usuário possui um token JWT válido
    When acessa uma rota protegida
    Then o sistema deve permitir o acesso
    And deve identificar o usuário autenticado
```

---

## Cenário: Acesso a rota protegida sem token

```gherkin
Feature: Proteção de rotas autenticadas

  Scenario: Acesso a rota protegida sem token
    Given que o usuário não possui token JWT
    When tenta acessar uma rota protegida
    Then o sistema deve negar o acesso
    And deve retornar erro de autenticação
```

---

## Cenário: Acesso a rota protegida com token inválido

```gherkin
Feature: Proteção de rotas autenticadas

  Scenario: Acesso a rota protegida com token inválido
    Given que o usuário possui um token JWT inválido
    When tenta acessar uma rota protegida
    Then o sistema deve negar o acesso
    And deve retornar erro de autenticação
```

---

# Feature: Fluxo ponta a ponta do usuário

## Contexto

Este cenário cobre o principal caminho de valor do MVP 1.

---

## Cenário: Usuário busca anime, visualiza dossiês e publica seu próprio dossiê

```gherkin
Feature: Fluxo ponta a ponta do usuário

  Scenario: Usuário busca anime, visualiza dossiês e publica seu próprio dossiê
    Given que o usuário acessa a aplicação
    And realiza uma busca por anime
    And seleciona um anime da lista
    And visualiza os detalhes do anime
    And visualiza os dossiês existentes
    And realiza autenticação com credenciais válidas
    When publica um dossiê válido para o anime
    Then o sistema deve registrar o dossiê com sucesso
    And o dossiê deve aparecer na listagem do anime
```

---

## 📊 Classificação dos Cenários

| Funcionalidade              | Tipo de Teste           | Prioridade |
|----------------------------|-------------------------|------------|
| Cadastro de usuário        | API / E2E               | Alta       |
| Login                      | API / E2E               | Alta       |
| Busca de animes            | API / E2E               | Alta       |
| Detalhes do anime          | API / E2E               | Alta       |
| Animes em destaque         | API / E2E               | Média      |
| Listagem de dossiês        | API / E2E / k6          | Alta       |
| Criação de dossiê          | API / E2E               | Alta       |
| Proteção de rotas          | API / Segurança         | Alta       |
| Fluxo ponta a ponta        | E2E                     | Alta       |
| Performance                | Não funcional / k6      | Média      |

---

# Feature: Performance da API

## Contexto

Os testes de performance avaliam o comportamento do sistema sob carga, garantindo estabilidade, disponibilidade e tempo de resposta adequado para endpoints críticos.

No MVP 1, o endpoint **GET `/dossiers/anime/{animeId}`** possui automação de performance utilizando **k6**, por ser uma rota diretamente ligada ao consumo de conteúdo da comunidade.

---

## Cenário: Performance da listagem de dossiês por anime

```gherkin
Feature: Performance da API

  Scenario: Performance da listagem de dossiês por anime
    Given que existem dossiês publicados para um anime
    And múltiplos usuários acessam simultaneamente a listagem de dossiês
    When realizam requisições para o endpoint de dossiês por anime
    Then o sistema deve responder dentro do tempo aceitável
    And não deve apresentar falhas sob carga
```

---

## 📌 Observação

Este cenário é validado por teste automatizado com **k6** no endpoint:

```http
GET /dossiers/anime/{animeId}
```

As métricas específicas de carga, duração, thresholds e tempo de resposta devem ser mantidas na Estratégia de Testes e/ou no script de performance.

---

## ⚡ Cenários candidatos para Performance

Além do endpoint já automatizado, os seguintes fluxos podem evoluir para testes de performance em próximos ciclos:

- Login de usuários
- Busca de animes
- Consulta de detalhes de anime
- Criação de dossiê

---

## ✅ Critérios Gerais de Aceite

- O usuário deve conseguir buscar e visualizar animes sem autenticação.
- O usuário deve conseguir visualizar dossiês públicos sem autenticação.
- O usuário deve precisar estar autenticado para publicar dossiês.
- O sistema deve impedir duplicidade de dossiê para o mesmo anime e usuário.
- O sistema deve validar campos obrigatórios e regras de negócio.
- O sistema não deve expor dados sensíveis, como senha.
- O sistema deve responder adequadamente a erros de autenticação.
- O sistema deve manter a experiência do usuário mesmo em falhas de integração externa.

---

📌 **Dossiê Otaku — Cenários de Teste MVP 1**

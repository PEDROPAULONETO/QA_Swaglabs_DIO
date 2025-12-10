# ⚙️ Plano de Fluxo de Trabalho de QA e Ciclo de Vida do Bug

## A. Fluxo de Trabalho de QA (Integrado ao Desenvolvimento)

Este fluxo é tipicamente usado em metodologias ágeis como Scrum ou Kanban.

| Etapa | Responsável Principal | Descrição |
| :--- | :--- | :--- |
| **1. Planejamento** | PO/PM, QA, Dev | Definição de User Stories e critérios de aceitação. Estimativa de esforço e identificação de riscos. QA começa a criar o Plano de Testes e a estrutura do projeto de automação. |
| **2. Desenvolvimento** | Dev | O desenvolvedor escreve o código baseado na User Story. QA colabora com o Dev para tirar dúvidas e garantir que a funcionalidade está sendo construída para ser testável (Shift-Left). |
| **3. Testes Unitários/Integração**| Dev | O desenvolvedor executa testes para validar a menor parte da aplicação e a comunicação entre módulos. |
| **4. Entrega p/ QA** | Dev, QA | O Dev entrega a branch (ramificação do código) para o ambiente de staging ou teste, marcando a task (tarefa) como "Pronta para Teste". |
| **5. Testes de QA** | QA | Execução de Testes Funcionais (Manuais e/ou Automatizados), Testes de Regressão e Testes Exploratórios. Se um bug for encontrado, ele entra no Ciclo de Vida do Bug (veja abaixo). |
| **6. Aprovação / Rejeição** | QA | Se todos os testes passarem e os critérios de aceitação forem atendidos, a task (funcionalidade) é aprovada (✅). Se houver bugs críticos, ela é rejeitada (❌) e volta para o Dev. |
| **7. Deploy / Produção** | DevOps, Dev | A feature (funcionalidade) aprovada é liberada para o ambiente de produção. |
| **8. Monitoramento** | QA, DevOps | Acompanhamento do ambiente de produção para identificar bugs pós-lançamento. Se necessário, execução de Testes de Sanidade. |

## B. Ciclo de Vida do Bug (Bug Life Cycle)

Este é o fluxo padrão que um defeito (bug) segue desde o momento em que é encontrado até ser corrigido e fechado.

| Status | Descrição | Próxima Ação Típica |
| :--- | :--- | :--- |
| **Novo** (New) | O QA encontra o bug e o registra no sistema (Jira, Azure DevOps, etc.). | O QA o atribui ao Líder de Equipe ou Analista de Negócios para triagem. |
| **Atribuído** (Assigned) | O Líder de Equipe valida o bug e o atribui a um desenvolvedor específico. | O Dev começa a trabalhar na correção. |
| **Em Correção** (In Progress/Fixing) | O Desenvolvedor está ativamente trabalhando para corrigir o código. | O Dev move o status para "Corrigido" após o commit da correção. |
| **Corrigido** (Fixed) | O Desenvolvedor implementou a correção e a branch foi entregue ao ambiente de Teste/QA. | O QA é notificado para retestar o bug. |
| **Em Teste** (Testing) | O QA executa o teste original para verificar se o bug foi corrigido (Teste de Confirmação) e executa testes em áreas relacionadas (Teste de Regressão). | Se o teste falhar, move para Reaberto. Se o teste passar, move para Verificado/Fechado. |
| **Reaberto** (Reopened) | O QA confirma que a correção falhou ou que o bug original ainda persiste. | Retorna ao status Atribuído para o Dev. |
| **Verificado/Fechado** (Verified/Closed) | O QA confirma que o bug foi corrigido com sucesso e não há efeitos colaterais. | O bug é arquivado. |
| **Adiado** (Deferred) | O bug é válido, mas não será corrigido na versão atual devido a baixa prioridade ou restrições de tempo. | Será reavaliado em um futuro sprint. |
| **Não é um Bug** (Not a Bug) | O bug relatado não é realmente um defeito, mas sim o comportamento esperado do sistema (por exemplo, um mal-entendido do requisito). | É fechado após a justificativa. |

# 📝 Documento de User Stories

**Projeto:** Swag Labs E-Commerce - Backlog de Melhorias
**Data:** 10 de Dezembro de 2025

---

### User Story #1: Filtro Rápido de Produtos por Faixa de Preço

**ID:** SWAG-US-001
**Prioridade:** Alta
**Pontos de História:** 5
**Status:** Pronta para Desenvolvimento (Ready for Dev)

**Como um** comprador,
**Eu quero** uma opção de filtro rápido na página de produtos que me permita visualizar apenas itens dentro de uma faixa de preço específica (por exemplo, "Abaixo de $15.00" e "Acima de $15.00"),
**Para que** eu possa encontrar produtos que se encaixem no meu orçamento de forma mais eficiente.

| **Critérios de Aceitação (Gherkin)** |
| :--- |
| **Cenário 1: Visualização Padrão** |
| Dado que eu estou logado e na página de Produtos, |
| Quando eu não seleciono nenhum filtro de preço, |
| Então todos os 6 produtos devem ser exibidos. |
| **Cenário 2: Filtrar "Abaixo de $15.00"** |
| Dado que eu estou na página de Produtos, |
| Quando eu seleciono o filtro "Preço Baixo (< $15.00)", |
| Então apenas os produtos com preço inferior a $15.00 devem ser exibidos (Atualmente: Sauce Labs Bike Light e Sauce Labs Onesie). |
| **Cenário 3: Resetar o Filtro** |
| Dado que eu filtrei por "Preço Baixo (< $15.00)", |
| Quando eu seleciono a opção de filtro "Nome (A a Z)" ou "Todos os Produtos", |
| Então todos os 6 produtos devem ser exibidos novamente. |

---

### User Story #2: Confirmação Visual de Adição ao Carrinho

**ID:** SWAG-US-002
**Prioridade:** Média
**Pontos de História:** 3
**Status:** Pronta para Desenvolvimento (Ready for Dev)

**Como um** comprador,
**Eu quero** que um toast message (mensagem pop-up temporária) ou um ícone de check verde apareça brevemente na tela após clicar no botão "Adicionar ao Carrinho",
**Para que** eu tenha uma confirmação visual imediata de que o item foi realmente adicionado antes de navegar para outra página.

| **Critérios de Aceitação (Gherkin)** |
| :--- |
| **Cenário 1: Confirmação de Sucesso** |
| Dado que eu estou na página de Produtos, |
| Quando eu clico no botão "Adicionar ao Carrinho" em um item, |
| Então o ícone do carrinho no canto superior direito deve aumentar em 1 unidade, |
| E uma mensagem "Item adicionado ao seu carrinho!" deve ser exibida no canto da tela por 3 segundos, |
| E o botão do item deve mudar de "Adicionar ao Carrinho" para "Remover". |
| **Cenário 2: Confirmação Múltipla** |
| Dado que eu já adicionei 1 item ao carrinho, |
| Quando eu clico em "Adicionar ao Carrinho" em um segundo item, |
| Então a mensagem de sucesso deve aparecer novamente, |
| E o contador do carrinho deve ser 2. |

# 🧠 Documento de Testes - Mind-Map

**Baseado na User Story #2: Confirmação Visual de Adição ao Carrinho (SWAG-US-002)**
*O Mind-Map é uma representação visual da cobertura de testes. Abaixo está a estrutura de tópicos que o representa.*

**Nó Central: Confirmação de Adição ao Carrinho (US #2)**

## 1. Funcionalidade Principal (Caminho Feliz)

* **1.1. Cenário Simples:**
    * Adicionar 1 Item (Verificar Contador e Mensagem).
    * Adicionar Múltiplos Itens (Verificar Contador e Múltiplas Mensagens).
* **1.2. Alternativas:**
    * Adicionar e Depois Remover (Verificar que a Mensagem *NÃO* Aparece na Remoção).
    * Adicionar Item pela Página de Detalhes do Produto.

## 2. Interface/UX (Usabilidade)

* **2.1. Mensagem (Toast):**
    * Tempo de Exibição (Máximo de 3-5 segundos - Deve sumir automaticamente).
    * Posicionamento (Não deve bloquear o menu, o carrinho ou elementos críticos).
    * Estilo Visual (Cor verde/sucesso, fonte legível, contraste adequado).
    * Comportamento em Mobile (Responsividade e toque).
* **2.2. Contador do Carrinho:**
    * Atualização Imediata (Sem *delay* perceptível).
    * Cor e Destaque (Deveria ser o balão vermelho de notificação).
* **2.3. Botão do Produto:**
    * Mudança de texto (De "Adicionar ao Carrinho" para "Remover").
    * Mudança de estado (O botão deve ficar desabilitado ou mudar de cor para indicar estado "Remover").

## 3. Cenários de Erro/Negativos

* **3.1. Autenticação:**
    * Tentativa de Adicionar sem estar Logado (Deve redirecionar para Login ou mostrar erro de autenticação).
* **3.2. Estoque (Se aplicável):**
    * Adicionar Item Esgotado (Deve mostrar erro de estoque, NÃO a mensagem de sucesso).
* **3.3. Rede:**
    * Teste de Lentidão (*Network Timeout* - Mensagem deve ser consistente ou aparecer após a requisição).
    * Cliques Rápidos e Múltiplos (O sistema deve prevenir a adição duplicada por clique rápido).

## 4. Testes de Regressão

* **4.1. Fluxo de Checkout:**
    * Após a adição, verificar se o fluxo completo de *Checkout* continua funcionando.
* **4.2. Remoção:**
    * Verificar se a remoção de itens dentro da página do Carrinho ainda funciona.
* **4.3. Filtros/Ordenação:**
    * Verificar se a adição de um item não altera a ordem ou a filtragem atual da página de Produtos.
 
# 🧪 Documento de Testes - Casos Step-by-Step (2 Casos)

## CT #1: Login com Sucesso (Caminho Feliz Padrão)

| **ID do CT:** SWAG-CT-001 | **Prioridade:** Alta | **Status:** Pass |
| :--- | :--- | :--- |
| **Módulo:** Login | **Tipo de Teste:** Funcional (Sanity Check) | **Data:** 10/12/2025 |
| **Pré-Condição:** Estar na página inicial do Swag Labs. | **Ambiente:** Chrome/Desktop (ou de sua preferência) | **Versão:** 1.0 |
| **Dados de Teste:** Username: `standard_user`, Password: `secret_sauce` | |

| **Passo** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Navegar para a URL: `https://www.saucedemo.com/` | A página de Login deve ser exibida corretamente. |
| 2 | Inserir `standard_user` no campo **Username**. | O texto deve aparecer no campo de entrada. |
| 3 | Inserir `secret_sauce` no campo **Password**. | O texto deve aparecer mascarado como `******`. |
| 4 | Clicar no botão **LOGIN**. | O usuário deve ser redirecionado para a página **Products** (`inventory.html`). |
| 5 | **Verificar** o título da página e a lista de produtos. | O título deve ser **Products** e 6 itens devem ser listados. |

---

## CT #2: Adicionar um Item ao Carrinho e Validar o Contador

| **ID do CT:** SWAG-CT-002 | **Prioridade:** Média | **Status:** Pass |
| :--- | :--- | :--- |
| **Módulo:** Inventário e Carrinho | **Tipo de Teste:** Funcional | **Data:** 10/12/2025 |
| **Pré-Condição:** Estar logado com sucesso (ver CT #1). | **Ambiente:** Mobile (simulação) | **Versão:** 1.0 |
| **Dados de Teste:** Item a ser adicionado: **Sauce Labs Backpack** | |

| **Passo** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | **Pré-condição:** Verificar o ícone do carrinho. | O ícone do carrinho deve estar vazio, sem número de itens (contador = 0). |
| 2 | Localizar o produto **Sauce Labs Backpack**. | O produto deve ser visível na lista. |
| 3 | Clicar no botão **Add to cart** (Adicionar ao carrinho) abaixo do item. | O texto do botão deve mudar para **Remove**. |
| 4 | **Verificar** o ícone do carrinho. | Um **balão vermelho com o número 1** deve aparecer no ícone do carrinho. |
| 5 | Clicar no botão **Remove** que apareceu no item. | O texto do botão deve voltar para **Add to cart**. |
| 6 | **Verificar** o ícone do carrinho novamente. | O balão vermelho deve sumir ou o contador deve voltar a zero. |

# 🧪 Documento de Testes - Casos BDD (2 Casos)

## CT #3: Tentativa de Login com Credenciais Inválidas

**Feature:** Autenticação de Usuário
**ID do CT:** SWAG-CT-003
**Prioridade:** Alta

```gherkin
Cenário: Tentativa de Login com Username Incorreto
    Dado que eu estou na página de Login do Swag Labs
    Quando eu preencho o campo Username com "usuario_inexistente"
    E eu preencho o campo Password com "secret_sauce"
    E eu clico no botão "Login"
    Então o sistema deve exibir uma mensagem de erro abaixo das credenciais
    E a mensagem de erro deve conter o texto: "Epic sadface: Username and password do not match any user in this service"
    E eu devo permanecer na mesma página de Login
Cenário: Conclusão de Compra com Sucesso
    Dado que eu estou logado como "standard_user"
    E eu adicionei o "Sauce Labs Backpack" ao meu carrinho
    Quando eu clico no ícone do carrinho
    E eu clico no botão "Checkout"
    E eu preencho o campo "First Name" com "João"
    E eu preencho o campo "Last Name" com "Silva"
    E eu preencho o campo "Zip/Postal Code" com "12345"
    E eu clico no botão "Continue"
    Então a página de "Overview" deve ser exibida, mostrando o item, o preço total e o imposto
    Quando eu clico no botão "Finish"
    Então a página de "Checkout Complete" deve ser exibida
    E o sistema deve mostrar a mensagem de sucesso: "Thank you for your order!"
    E o contador do carrinho deve estar zerado

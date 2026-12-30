# 🚀 Portfólio de Automação de Testes - Playwright

[![Playwright Tests](https://github.com/Guga-Dev10/Portfolio-Playwright/actions/workflows/playwright.yml/badge.svg)](https://github.com/Guga-Dev10/Portfolio-Playwright/actions/workflows/playwright.yml)
![Playwright](https://img.shields.io/badge/Playwright-1.62-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-LTS-5FA04E?logo=nodedotjs&logoColor=white)
![Browsers](https://img.shields.io/badge/browsers-Chromium%20%7C%20Firefox%20%7C%20WebKit-informational)

Portfólio de Engenharia de Qualidade (QA) e Automação de Testes, focado em testes ponta a ponta (E2E) com **Playwright** e **TypeScript**: do primeiro teste até uma arquitetura completa, evoluindo em fases documentadas no [roadmap](#️-roadmap-de-estudos).

## 📑 Sumário
- [Objetivo](#-objetivo)
- [Tecnologias](#️-tecnologias-utilizadas)
- [Cenários cobertos](#-cenários-cobertos)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Como executar](#️-como-executar)
- [Integração contínua](#️-integração-contínua)
- [Roadmap de estudos](#️-roadmap-de-estudos)
- [Sites de prática](#-sites-de-prática)

## 🎯 Objetivo
Demonstrar a aplicação prática de engenharia de software na qualidade, desde a configuração inicial até a implementação de testes resilientes, rápidos e escaláveis.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** TypeScript / Node.js (LTS)
- **Framework de Teste:** Playwright Test (`@playwright/test` 1.62)
- **Navegadores:** Chromium, Firefox e WebKit
- **Relatórios:** Playwright HTML Reporter
- **CI/CD:** GitHub Actions

## 🧪 Cenários Cobertos
Os testes são executados contra o site de demonstração [SauceDemo](https://www.saucedemo.com/).

| Arquivo | Cenário | Validações |
|---|---|---|
| `tests/login.spec.ts` | Login com sucesso usando credenciais válidas (`standard_user`) | Redirecionamento para `/inventory.html` e título "Products" visível |

Os testes seguem o padrão **AAA** (Arrange, Act, Assert) e usam os atributos `data-test` do site como localizadores, que são mais estáveis que classes CSS. Cada teste roda nos 3 navegadores configurados.

## 📁 Estrutura do Projeto
```text
📦 Portfolio-Playwright
 ┣ 📂 .github
 ┃ ┗ 📂 workflows
 ┃   ┗ 📜 playwright.yml    # Pipeline de CI: executa os testes a cada push/PR na main
 ┣ 📂 tests                 # Especificações de testes (arquivos .spec.ts)
 ┃ ┗ 📜 login.spec.ts       # Teste E2E de login no SauceDemo
 ┣ 📜 .gitignore            # Arquivo de segurança (ignora node_modules e artefatos)
 ┣ 📜 package.json          # Identidade do projeto e dependências e scripts npm
 ┣ 📜 playwright.config.ts  # O "cérebro" da automação (configurações, timeouts, browsers)
 ┗ 📜 README.md             # Documentação do projeto (este arquivo)
```

## ▶️ Como Executar

**Pré-requisito:** [Node.js](https://nodejs.org/) (versão LTS)

```bash
# Instalar as dependências
npm ci

# Instalar os navegadores do Playwright
# (no Linux, use --with-deps para instalar também as dependências do sistema)
npx playwright install

# Executar todos os testes (Chromium, Firefox e WebKit)
npm test

# Executar com o navegador visível
npm run test:headed

# Abrir o relatório HTML da última execução
npm run report
```

| Script npm | Comando | Para que serve |
|---|---|---|
| `npm test` | `playwright test` | Roda a suíte completa em modo headless |
| `npm run test:headed` | `playwright test --headed` | Roda mostrando o navegador |
| `npm run report` | `playwright show-report` | Abre o relatório HTML |

**Dicas úteis:**
```bash
# Rodar em um navegador só
npx playwright test --project=chromium

# Rodar um arquivo específico
npx playwright test tests/login.spec.ts

# Modo interativo (UI Mode), ótimo para depurar
npx playwright test --ui
```

## ⚙️ Integração Contínua
A cada `push` ou `pull request` na branch `main`, o GitHub Actions instala as dependências, executa a suíte de testes e publica o relatório HTML como artefato da execução (retido por 30 dias).

Localmente, os testes rodam em paralelo (`fullyParallel`) nos três navegadores. No ambiente de CI, a configuração do Playwright ajusta o comportamento para mais estabilidade:
- **Retries:** até 2 novas tentativas para testes que falharem
- **Workers:** execução com 1 worker
- **Trace:** coletado na primeira nova tentativa, facilitando a depuração de falhas
- **`test.only` bloqueado:** a build falha se algum teste focado for esquecido no código

## 🗺️ Roadmap de Estudos
Este portfólio evolui em fases. Cada item concluído vira um commit no repositório.

### Fase 1: Fundamentos
- [x] Primeiro teste E2E de login no padrão AAA, em Chromium, Firefox e WebKit
- [x] Pipeline de CI com GitHub Actions e relatório HTML
- [ ] Localizadores semânticos (`getByRole`, `getByLabel`, `getByPlaceholder`)
- [ ] Cenários negativos de login (usuário bloqueado, senha inválida, campos vazios)
- [ ] Organização com `test.describe`, hooks e tags (`@smoke`) com `--grep`
- [ ] Ferramentas de depuração: `codegen`, modo `--ui`, `--debug` e Trace Viewer

### Fase 2: Arquitetura e reaproveitamento
- [ ] Padrão **Page Object Model**
- [ ] `baseURL` e credenciais fora do código (`.env` + `dotenv`)
- [ ] Fixtures personalizadas (`test.extend`)
- [ ] Login reaproveitado entre testes com `storageState` (projeto de *setup*)
- [ ] Testes *data-driven* com os usuários do SauceDemo

### Fase 3: Fluxos e rede
- [ ] Fluxo de compra completo (carrinho → checkout → confirmação)
- [ ] Testes de API com o `request` do Playwright
- [ ] Mock e interceptação de rede (`page.route`, `waitForResponse`)
- [ ] Dados criados pela API e validados na interface

### Fase 4: Além do básico
- [ ] Teste visual (`toHaveScreenshot`)
- [ ] Acessibilidade com `@axe-core/playwright`
- [ ] Emulação mobile, geolocalização, fuso horário e modo escuro
- [ ] Iframes, novas abas, upload/download e alertas do navegador

### Fase 5: Qualidade de engenharia
- [ ] Mais de um reporter ao mesmo tempo e integração com Allure
- [ ] CI com `--shard`, testes `@smoke` em PRs e execução diária agendada
- [ ] Relatório publicado no GitHub Pages
- [ ] ESLint com `eslint-plugin-playwright`

### Fase 6: Integrações
- [ ] BDD com `playwright-bdd` (Gherkin)
- [ ] Playwright MCP: agentes de IA controlando o navegador

## 🧭 Sites de Prática
- [SauceDemo](https://www.saucedemo.com/): e-commerce de exemplo (alvo atual)
- [The Internet](https://the-internet.herokuapp.com/): um exemplo de cada situação difícil de automação
- [Practice Software Testing](https://practicesoftwaretesting.com/): loja completa, com API
- [TodoMVC (Playwright)](https://demo.playwright.dev/todomvc): demo oficial do Playwright

---
*Desenvolvido e mantido por Gustavo Pereira de Moraes Souza.*

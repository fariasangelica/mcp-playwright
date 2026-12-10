# Playwright MCP

Este projeto reúne prompts e um exemplo de configuração para utilizar o **Playwright** integrado ao **Playwright MCP (`@playwright/mcp`)**, permitindo que um agente de IA navegue pela aplicação em tempo real, execute fluxos passo a passo e gere testes automatizados em TypeScript com `@playwright/test`.

## Estrutura do Projeto

- `example.mcp.json`: exemplo de configuração do servidor MCP do Playwright (`@playwright/mcp@latest`).
- `prompts/project-scaffolding.md`: prompt para inicializar a estrutura do projeto Playwright (configuração de `baseURL`, pasta `tests/` e workflow de CI no GitHub Actions).
- `prompts/generate_test.prompt.md`: prompt com as diretrizes para o agente atuar como gerador de testes Playwright usando as ferramentas do MCP.
- `prompts/generate-tests.md`: prompt de exemplo para iniciar a navegação na aplicação de testes (`https://www.saucedemo.com/`).

## Pré-requisitos

- [Node.js](https://nodejs.org/) (versão 18 ou superior)
- npm (instalado junto com o Node.js)

## Instalação das Dependências

### 1. Instalar o Playwright

Primeiro, inicialize o projeto Node (caso ainda não exista um `package.json`) e instale o Playwright:

```bash
npm init -y
npm install -D @playwright/test
```

Em seguida, instale os binários do navegador (por exemplo, apenas o Chromium, que é mais leve e rápido):

```bash
npx playwright install --with-deps chromium
```

### 2. Instalar e configurar o `@playwright/mcp`

Instale o pacote do Playwright MCP como dependência de desenvolvimento (ou execute diretamente via `npx`):

```bash
npm install -D @playwright/mcp
```

Configure o servidor MCP no seu editor/cliente de IA utilizando o arquivo `example.mcp.json` como referência:

```json
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest",
        "--extension"
      ],
      "env": {
        "PLAYWRIGHT_MCP_EXTENSION_TOKEN": "YOUR_TOKEN_HERE"
      }
    }
  }
}
```

> Substitua `YOUR_TOKEN_HERE` pelo seu token da extensão do Playwright MCP, caso esteja utilizando o modo `--extension`.

## Como Usar

Para executar qualquer ação com o agente de IA, você pode enviar os prompts da pasta `prompts/` para o chat de duas formas:

- **Copiar e colar:** abra o arquivo de prompt desejado, copie o conteúdo e cole diretamente no chat.
- **Adicionar o arquivo ao contexto do chat (Cursor):** clique com o botão direito sobre o arquivo desejado na pasta `prompts/` e selecione **"Add File to Cursor Chat"** (ou **"Add File to New Cursor Chat"**). Assim, o Cursor anexa o arquivo automaticamente como contexto da conversa, sem precisar copiar e colar o texto manualmente.

### Fluxo recomendado

1. **Criar a estrutura inicial do projeto (scaffolding):**
   Envie `prompts/project-scaffolding.md` no chat (copiando o conteúdo ou usando **Add File to Cursor Chat**) para configurar o Playwright, criar o diretório `tests/` e o workflow do GitHub Actions.
2. **Gerar testes automatizados com o Playwright MCP:**
   Envie `prompts/generate_test.prompt.md` no chat junto com o cenário que você deseja testar (ou use `prompts/generate-tests.md` como ponto de partida para navegar até a página).
3. O agente executará os passos no navegador através das ferramentas do Playwright MCP, salvará o arquivo de teste gerado na pasta `tests/` e rodará o teste até passar.

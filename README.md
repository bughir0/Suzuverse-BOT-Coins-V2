# Suzuverse BOT Coins V2

Bot de Discord de moeda virtual ("suzu pts") com saldo, transferências, ranking e jogo de dados.

## Funcionalidades

- Saldo individual de suzu pts por usuário, salvo em um arquivo JSON.
- Transferência de pontos entre membros.
- Administração de saldo: adicionar (individual ou para vários IDs de uma vez), remover e consultar saldo de outros.
- Ranking dos 10 usuários com mais pontos.
- Jogo de dados que soma ou subtrai pontos aleatoriamente (de -50 a +149).
- Envio de logs em embed para um canal fixo ao adicionar, remover ou transferir pontos.

## Tecnologias

- Node.js (CommonJS)
- [discord.js](https://discord.js.org/) v14
- Armazenamento em arquivo JSON (`fs`)

## Requisitos

- Node.js 18 ou superior (exigido pelo discord.js 14; o projeto não fixa uma versão)
- Um bot criado no [Discord Developer Portal](https://discord.com/developers/applications)

## Instalação

```bash
npm install
```

## Configuração

Crie um `config.json` na raiz do projeto (ele está no `.gitignore`) com as chaves:

| Chave | Uso |
| --- | --- |
| `token` | Token do bot |
| `clientId` | ID da aplicação, usado para registrar os comandos |

Outros pontos fixos no código (edite direto nos arquivos de `src/commands/`):

- ID do cargo com permissão administrativa (`allowedRoleId`)
- ID do canal de logs (`logChannelId`)
- Caminho do banco em `src/utils/database.js` (`databasePath`)

## Registro de comandos

Registra os slash commands globalmente usando `token` e `clientId`:

```bash
node src/deploy.js
```

## Como executar

Não há script `start` no `package.json`; rode o arquivo principal diretamente:

```bash
node src/index.js
```

## Comandos

| Comando | Descrição | Permissão |
| --- | --- | --- |
| `/meu-saldo` | Mostra o seu saldo de suzu pts | Todos |
| `/enviar-suzu-pts <usuario> <quantidade>` | Envia suzu pts para outro usuário | Todos |
| `/jogardado` | Joga o dado e ganha ou perde pontos aleatoriamente | Todos |
| `/ver-saldo <usuario>` | Verifica o saldo de outro usuário | Admin ou cargo permitido |
| `/adicionar-suzu-pts <usuario> <quantidade>` | Adiciona suzu pts a um usuário | Admin, cargo permitido ou ID fixo |
| `/adicionar-saldo-multiplo <ids> <quantidade>` | Adiciona saldo a vários IDs (separados por vírgula) | Admin ou cargo permitido |
| `/remover-suzu-pts <usuario> <quantidade>` | Remove suzu pts de um usuário | Admin ou cargo permitido |
| `/rank-suzu-pts` | Ranking dos 10 usuários com mais suzu pts | Somente cargo permitido |

## Estrutura

```
src/
  index.js            # cliente e carregamento dos comandos
  deploy.js           # registro dos slash commands
  commands/           # um arquivo por comando
  utils/database.js   # leitura/escrita do saldo em JSON
```

## Hospedagem

O repositório inclui `squarecloud.config` para deploy na [Square Cloud](https://squarecloud.app/). Confira os campos `MAIN` e `START` antes de subir: hoje eles não apontam para `src/index.js`.

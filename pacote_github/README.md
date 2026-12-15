# Experience Manager

**Gestão inteligente das telas do Innovation Center da Accenture, em tempo real.**

Projeto do **Squad 10** na Residência Tecnológica Rise-Up 2026.2 (Porto Digital em parceria com a Accenture), selecionado para apresentação no Coday 2026.2.

[![CI](https://github.com/JoaoPedro071/Squad10_Project_RiseUP_Accenture/actions/workflows/ci.yml/badge.svg)](https://github.com/JoaoPedro071/Squad10_Project_RiseUP_Accenture/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)

**Veja em menos de um minuto:** [vídeo de demonstração](docs/demo/demonstracao.mp4) | [site de apresentação](https://joaopedro071.github.io/squad10-landing/)

## Sumário

1. [O problema](#o-problema)
2. [A solução](#a-solução)
3. [Demonstração](#demonstração)
4. [Como funciona](#como-funciona)
5. [Arquitetura](#arquitetura)
6. [Tecnologias](#tecnologias)
7. [Estrutura do repositório](#estrutura-do-repositório)
8. [Como rodar localmente](#como-rodar-localmente)
9. [Variáveis de ambiente](#variáveis-de-ambiente)
10. [Implantação](#implantação)
11. [Assistente de IA](#assistente-de-ia)
12. [API em resumo](#api-em-resumo)
13. [Testes e CI](#testes-e-ci)
14. [Segurança](#segurança)
15. [Custos](#custos)
16. [Status, limitações e roadmap](#status-limitações-e-roadmap)
17. [Decisões de projeto](#decisões-de-projeto)
18. [Documentação](#documentação)
19. [Fluxo de trabalho](#fluxo-de-trabalho)
20. [Equipe](#equipe)

## O problema

O Innovation Center da Accenture existe para proporcionar experiências tecnológicas aos visitantes. Mas gerenciar as telas desse ambiente ainda é um trabalho manual: cada tela é configurada uma por uma. Além do tempo gasto, não há uma visão central de quais telas estão conectadas, do que estão exibindo ou se receberam o conteúdo corretamente.

## A solução

O Experience Manager centraliza a operação em uma única plataforma. A equipe escolhe uma experiência, uma imagem ou o stand-by e envia para uma ou várias telas, e a mudança acontece na hora.

- **Planta interativa:** o espaço em tela cheia, com zoom, pins que mostram o estado de cada tela e trava de posição.
- **Tempo real:** WebSocket entre painel, API e telas, com sinal de vida a cada 5 segundos e confirmação de recebimento.
- **Modo foco:** uma tela apresenta e as outras ficam em pausa.
- **Identificação de telas:** cada tela exibe o seu número para ser localizada no ambiente.
- **Aviso de orientação:** o painel alerta quando o conteúdo não combina com a orientação da tela.
- **Perfis de acesso:** Coordenação (catálogo, stand-by, posições e cadastro de telas) e Apoio (operação do dia a dia).
- **Assistente de IA:** pedidos em linguagem natural viram propostas que a pessoa confirma antes de qualquer ação.

## Demonstração

| | |
|---|---|
| ![Login com perfis de acesso](docs/img/01-login.jpg) | ![Posicionar e travar telas na planta](docs/img/02-planta.jpg) |
| **Login com perfis de acesso** | **Posicione e trave as telas na planta** |
| ![Troca de conteúdo em tempo real](docs/img/03-troca-em-tempo-real.jpg) | ![Assistente de IA propondo uma ação](docs/img/04-assistente-ia.jpg) |
| **Troca de conteúdo em tempo real** | **Assistente de IA: pede, confirma, aplica** |
| ![Catálogo de experiências e imagens](docs/img/05-catalogo.jpg) | |
| **Catálogo de experiências, imagens e telas** | |

Vídeo completo (48 segundos): [`docs/demo/demonstracao.mp4`](docs/demo/demonstracao.mp4).

## Como funciona

1. **A equipe escolhe.** No dashboard, na planta do andar, seleciona uma tela e define uma experiência, uma imagem ou o stand-by. Também pode pedir pela IA.
2. **A API valida.** Confere permissões e dados, guarda o estado e registra a ação.
3. **A tela atualiza.** O player de cada tela recebe a mudança por WebSocket e exibe o conteúdo sem recarregar.
4. **A tela confirma.** O player confirma o recebimento e mantém o sinal de vida com orientação e resolução, e o painel mostra o estado real de cada tela.

## Arquitetura

```mermaid
flowchart LR
    D["Dashboard (Next.js)"] <-->|"REST + WebSocket"| A["API (FastAPI)"]
    P["Player (Next.js, um por tela)"] <-->|"WebSocket"| A
    A --> DB[("SQLite")]
    A -->|"chamada de funções"| G["Gemini (IA)"]
    C["Caddy (HTTPS)"] --> D
    C --> P
    C --> A
```

- **Dashboard:** painel de gerenciamento, com login e planta interativa.
- **API:** guarda o estado, valida cada ação e informa ao player o que exibir.
- **Player:** página aberta em cada tela. Recebe o conteúdo por WebSocket e envia o sinal de vida (ao conectar, a cada 5 s e depois de girar).
- **Caddy:** proxy reverso que cuida do HTTPS na implantação.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | Python 3.12, FastAPI, SQLAlchemy, Argon2, WebSocket, uv |
| Front-end | Next.js, React, TypeScript, Tailwind CSS, design system Accenture (fonte Graphik) |
| IA | Gemini com chamada de funções |
| Banco de dados | SQLite (demonstração), PostgreSQL previsto para produção |
| Infraestrutura | Docker Compose, Caddy, AWS EC2, GitHub Codespaces |
| Qualidade | pytest, ESLint, GitHub Actions |

## Estrutura do repositório

```
backend/               API em FastAPI (Python)
frontend/dashboard/    painel de gerenciamento (Next.js, porta 3000)
frontend/client-app/   player exibido em cada tela (Next.js, porta 3001)
deploy/                Caddyfile e script para GitHub Codespaces
docs/                  implantação, integração de IA, prompts que falharam, imagens e vídeo
compose.yaml           orquestração dos quatro serviços
```

## Como rodar localmente

### Back-end

Instale o [uv](https://docs.astral.sh/uv/) uma vez. Ele cuida do Python 3.12 e das dependências.

```bash
cd backend
uv sync
uv run python manage.py create-user --email voce@exemplo.com --name "Seu Nome" --role coordination
uv run uvicorn main:app --reload --port 8000
uv run pytest
```

O `create-user` cria o seu usuário do dashboard (só na primeira vez). A senha é pedida no terminal.
Documentação interativa da API: http://localhost:8000/docs

### Front-end (Node 20 ou superior)

Em cada app, copie `.env.example` para `.env.local`.

```bash
cd frontend/dashboard
npm install
npm run dev          # http://localhost:3000
```

```bash
cd frontend/client-app
npm install
npm run dev          # http://localhost:3001/?client=cli-1
```

Suba o back-end primeiro. O dashboard pede login, o player não. Mais detalhes em [`frontend/dashboard/README.md`](frontend/dashboard/README.md) e [`frontend/client-app/README.md`](frontend/client-app/README.md).

## Variáveis de ambiente

### Raiz (`.env`, usado pelo `compose.yaml`)

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DASHBOARD_HOST` | sim | Nome DNS do dashboard, sem protocolo ou barra |
| `PLAYER_HOST` | sim | Nome DNS do player, diferente do dashboard |
| `GEMINI_API_KEY` | sim no compose | Chave do Gemini. Nunca suba para o GitHub |
| `GEMINI_MODEL` | não | Modelo do Gemini (padrão `gemini-4-hydrogen`) |
| `GEMINI_THINKING_LEVEL` | não | `LOW`, `MEDIUM`, `HIGH` ou `XHIGH` (padrão `LOW`) |
| `AI_TIMEOUT_SECONDS` | não | Tempo máximo esperando a IA (padrão 40 no compose) |

### Back-end (`backend/env.example`)

| Variável | Padrão | Descrição |
|---|---|---|
| `APP_ENV` | `development` | `production` liga cookie seguro e recusa CORS `*` |
| `CORS_ORIGINS` | localhost 3000 e 3001 | Endereços do dashboard e do player |
| `DATABASE_URL` | SQLite local | URL do banco (troque para PostgreSQL em produção) |
| `HEARTBEAT_TIMEOUT_SECONDS` | `15` | Segundos sem sinal de vida até a tela ser dada como desligada |
| `SESSION_HOURS` | `12` | Duração da sessão do dashboard |
| `AI_REQUESTS_PER_MINUTE` | `10` | Limite de pedidos por pessoa |
| `AI_PROPOSAL_TTL_SECONDS` | `300` | Validade de uma proposta da IA |

## Implantação

A demonstração roda em uma instância EC2 (Ubuntu) com Docker Compose: `api`, `dashboard`, `player` e `caddy`, com HTTPS automático. São duas entradas, uma para o dashboard e outra para o player, em nomes DNS distintos.

```bash
umask 077
cp -n .env.example .env && nano .env
docker compose config --quiet
docker compose build api dashboard player
docker compose up -d
docker compose exec api python manage.py ai-check
docker compose exec api python manage.py create-user --name "Seu Nome" --email voce@exemplo.com --role coordination
```

Para demonstrar pelo **GitHub Codespaces**, use o script que monta o ambiente, espera a API ficar saudável e imprime os endereços do painel e do player:

```bash
bash deploy/codespace.sh
```

Passo a passo completo, verificação da demonstração e diagnóstico em [`docs/implantacao.md`](docs/implantacao.md).

Pontos de atenção:

- O grupo de segurança deve liberar TCP 80 e 443 e, se houver SSH, a porta 22 só para o IP do administrador.
- As URLs públicas são incorporadas aos front-ends no build. Refaça o build ao trocar os nomes DNS.
- Mantenha um único processo da API: propostas pendentes e conexões WebSocket ficam em memória.
- Banco e certificados ficam em volumes nomeados do Docker. Faça cópia do volume do banco antes de recriar a instância.

## Assistente de IA

A IA entende o pedido, o servidor valida e a pessoa decide.

```
mensagem -> Gemini (prompt + dados atuais) -> pedido de função
         -> servidor confere contra os dados reais -> proposta
         -> pessoa confirma -> servidor revalida, executa e avisa as telas
```

- Cinco funções declaradas: exibir experiência, exibir imagem, limpar conteúdo, iniciar e encerrar o Modo foco.
- Propostas de uso único, vinculadas a quem pediu e com validade de 5 minutos.
- O contexto enviado à IA é sanitizado, e os dados nunca são tratados como instruções.
- Toda troca de conteúdo passa pelo mesmo serviço usado pelo painel, então as duas vias seguem as mesmas regras.
- Cada resposta é registrada em `ai_events` com modelo, versão do prompt, tokens e latência.
- O provedor de IA fica isolado em `backend/services/ai/provider.py`, o que permite trocar de modelo ou de empresa.
- Sem chave configurada, o assistente fica desligado e o painel segue normal.

Detalhes em [`docs/ia-integracao.md`](docs/ia-integracao.md), histórico dos prompts em [`backend/prompts/CHANGELOG.md`](backend/prompts/CHANGELOG.md) e falhas documentadas em [`docs/prompts-que-falharam.md`](docs/prompts-que-falharam.md).

## API em resumo

| Rota | O que faz |
|---|---|
| `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` | login do dashboard (cookie de sessão) |
| `GET/POST /api/experiences`, `PUT /api/experiences/{id}`, `PUT /api/experiences/{id}/active` | catálogo de experiências |
| `GET/POST /api/images`, `PUT /api/images/{id}`, `PUT /api/images/{id}/active` | catálogo de imagens |
| `GET/PUT /api/settings` | imagem de stand-by |
| `GET/POST /api/clients`, `PUT/DELETE /api/clients/{id}` | telas |
| `PUT /api/clients/{id}/content` | define o que a tela exibe |
| `PUT /api/clients/{id}/position`, `PUT /api/clients/{id}/lock` | posição e trava na planta |
| `POST /api/clients/{id}/heartbeat`, `GET /api/clients/{id}/display` | sinal de vida e conteúdo atual |
| `POST /api/clients/identify` | modo de identificação |
| `GET/POST/DELETE /api/focus` | Modo foco |
| `/api/ai/...` | assistente de IA e eventos de auditoria |
| `WS /ws/player/{id}`, `WS /ws/dashboard` | tempo real |
| `GET /api/health` | verificação de saúde |

Todas as rotas do dashboard exigem login. Catálogo, stand-by, posições e cadastro de telas exigem o perfil Coordenação. As rotas do player ficam abertas até o pareamento ser implementado. Formatos de erro em [`backend/README.md`](backend/README.md).

## Testes e CI

- **Back-end:** 180 testes com pytest (`cd backend && uv run pytest`), cobrindo API, autenticação, persistência, tempo real e a IA com um provedor simulado, sem gastar cota.
- **Front-end:** lint e build dos dois apps.
- **CI:** o GitHub Actions roda tudo a cada pull request e a cada push na `main`.

## Segurança

- Senhas com Argon2 e sessão por cookie, sempre seguro em produção.
- CORS restrito aos endereços do dashboard e do player. O valor `*` é recusado em produção.
- Permissões conferidas no servidor (perfis Coordenação e Apoio).
- A IA só propõe. Cada ação é validada contra os dados reais, revalidada na confirmação e aprovada por uma pessoa.
- Contexto enviado à IA com limpeza de texto, e limite de pedidos por minuto e por pessoa.
- Ponto em aberto: as rotas do player ainda não exigem pareamento (veja o roadmap).

## Custos

| | Demonstração | Dentro da empresa |
|---|---|---|
| Hospedagem | Free tier da AWS | Servidor dedicado, com alta disponibilidade |
| Banco de dados | SQLite em volume Docker | PostgreSQL gerenciado, com backups |
| IA | Free tier do Gemini | IA paga por uso, com custo medido em cada chamada |
| Segurança | Login próprio | Login corporativo, domínio e contrato de dados da IA |

Cada chamada da IA é registrada com tokens e latência, então o custo por comando pode ser calculado com dados reais.

## Status, limitações e roadmap

### Entregue

- [x] Dashboard com planta, trava de posição e Modo foco
- [x] Back-end com catálogo, stand-by, atribuição de conteúdo, sinal de vida e estados das telas
- [x] Persistência em banco de dados (SQLite)
- [x] Tempo real com WebSocket, confirmação de recebimento e modo de identificação
- [x] Login com perfis Coordenação e Apoio
- [x] Design system Accenture, modo claro e animações
- [x] Assistente de IA com confirmação do usuário
- [x] CI no GitHub Actions
- [x] Implantação na AWS com Docker Compose e HTTPS, e demonstração por GitHub Codespaces

### Limitações conhecidas

- As rotas do player ainda não exigem pareamento.
- SQLite e processo único da API: adequados para a demonstração, não para escala.
- A IA depende de um plano gratuito, sujeito a limites e a indisponibilidade por alta demanda.

### Próximos passos

- [ ] Pareamento das telas (código e token por tela)
- [ ] Planta real do espaço (a partir da planta 3D do Innovation Center)
- [ ] PostgreSQL e backups automáticos
- [ ] Monitoramento e alertas de custo
- [ ] Login corporativo (SSO)
- [ ] Aba Apresentações para exibir slides nas telas
- [ ] Mais ações para a IA e histórico de mudanças

### Visão

Evoluir de um espaço para uma rede de Innovation Centers: um painel com várias unidades, cada uma com a sua planta, perfis e telas, compartilhando catálogo de experiências e com implantação replicável.

## Decisões de projeto

- **Custo zero na demonstração:** Gemini e AWS em planos gratuitos. Em produção, hospedagem, banco gerenciado e IA seguem modelo pago por uso.
- **IA só propõe:** a pessoa confirma e o back-end valida antes de executar qualquer ação.
- **Uma tela, um player:** a hipótese é uma máquina Linux leve por tela abrindo o player em modo quiosque, validada com os mentores.
- **Provedor de IA isolado:** todo o contato com o Gemini fica em `backend/services/ai/provider.py`.
- **Uma só regra de negócio:** o painel e a IA trocam conteúdo pelo mesmo serviço, para nunca divergirem.

## Documentação

| Documento | Conteúdo |
|---|---|
| [`docs/implantacao.md`](docs/implantacao.md) | Implantação em EC2 e demonstração pelo Codespace |
| [`docs/ia-integracao.md`](docs/ia-integracao.md) | Integração de IA, engenharia de prompt, custo e limites |
| [`docs/prompts-que-falharam.md`](docs/prompts-que-falharam.md) | Casos de prompts corrigidos e como foram validados |
| [`backend/README.md`](backend/README.md) | API em detalhe |
| [`frontend/dashboard/README.md`](frontend/dashboard/README.md) | Dashboard |
| [`frontend/client-app/README.md`](frontend/client-app/README.md) | Player |

## Fluxo de trabalho

- `main` é a branch estável e padrão.
- O trabalho acontece em branches `feat/...`, `fix/...` ou `docs/...`.
- Toda mudança entra na `main` por Pull Request.
- Mensagens de commit no padrão `feat`, `fix`, `chore` e `docs`.
- O backlog e o acompanhamento das entregas ficam no Jira.

## Equipe

Squad 10, Rise-Up 2026.2, Porto Digital x Accenture.

| Integrante | Papel | Principais entregas |
|---|---|---|
| [João Pedro de Oliveira Melo](https://github.com/JoaoPedro071) ([LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-pedro-de-oliveira-melo)) | Tech Lead, back-end e gestão de projeto | Liderança técnica e gestão no Jira, primeira fatia da API, assistente de IA (back-end, prompts e tela no dashboard), Docker Compose, Caddy, implantação na AWS e no GitHub Codespaces, documentação e pitch |
| [Vinícius Lira Silva](https://github.com/vinicius-lds04) ([LinkedIn](https://www.linkedin.com/in/viniciuslds/)) | Desenvolvedor full stack | Dashboard e player em Next.js, design system Accenture, banco de dados, tempo real com WebSocket, login com perfis, CI e testes |

Agradecemos aos mentores da Accenture e ao Porto Digital pelo apoio e pelo feedback ao longo da residência.

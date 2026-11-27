# Survey App — Sistema de Pesquisas com Controle de Acesso

Aplicação web full stack para **criar, publicar e responder pesquisas de múltipla escolha**, com login pelo Google, três perfis de usuário e resultados em gráficos.

Pensado para cenários como pesquisa de satisfação de clientes, enquetes internas de uma empresa, avaliações em escolas ou clínicas e coleta rápida de opiniões.

## Funcionalidades

- **Login com Google (OAuth 2.0)**: sem senha para o usuário lembrar. A sessão usa token JWT com expiração de 1 dia.
- **Três perfis de acesso**, verificados no servidor em cada rota:

| Perfil | O que pode fazer |
|---|---|
| **Respondente** (padrão ao entrar) | Responder pesquisas abertas e ver os resultados das pesquisas respondidas |
| **Coordenador** | Tudo do respondente, mais criar pesquisas, abrir, fechar e excluir |
| **Administrador** | Tudo do coordenador, mais gerenciar usuários (promover respondente a coordenador e voltar) |

- **Ciclo de vida da pesquisa**: criação, abertura para respostas, encerramento e consulta dos resultados.
- **Resultados em gráficos de pizza** (Chart.js), com a contagem de votos por alternativa em cada pergunta.
- **Rotas protegidas** no front-end e **middlewares de autorização** no back-end.
- **Interface responsiva** com Tailwind CSS.

## Tecnologias

**Front-end:** React 18, React Router 6, Context API, Axios, Tailwind CSS, Chart.js (react-chartjs-2)

**Back-end:** Node.js, Express, MongoDB com Mongoose, Passport (Google OAuth 2.0), JSON Web Token, CORS

**Deploy:** back-end na Vercel (configuração em `server/vercel.json`)

## Estrutura

```
survey-app/
├── client/                  # React
│   └── src/
│       ├── components/      # Telas: Home, Dashboard, SurveyCreator, SurveyResponder...
│       ├── contexts/        # AuthContext (usuário logado)
│       ├── services/        # Chamadas de autenticação
│       └── api/             # Instância do Axios
└── server/                  # API REST
    ├── config/              # Estratégia do Passport (Google)
    ├── controllers/         # Regras de negócio das pesquisas e usuários
    ├── middlewares/         # Autenticação e autorização por perfil
    ├── models/              # User, Survey, Response (Mongoose)
    └── routes/              # /auth, /api/surveys, /api/users
```

## API

| Método | Rota | Acesso |
|---|---|---|
| GET | `/auth/google` | Público (inicia o login) |
| GET | `/auth/current_user` | Logado |
| GET | `/api/surveys` | Logado |
| GET | `/api/surveys/open` | Logado |
| GET | `/api/surveys/:id` | Logado |
| GET | `/api/surveys/results/:id` | Logado |
| POST | `/api/surveys` | Coordenador ou Administrador |
| PUT | `/api/surveys/open/:id` e `/close/:id` | Coordenador ou Administrador |
| DELETE | `/api/surveys/:id` | Coordenador ou Administrador |
| POST | `/api/surveys/response` | Respondente |
| GET | `/api/users` | Administrador |
| PUT | `/api/users/:id/role` | Administrador |

## Como rodar localmente

**Pré-requisitos:** Node.js 18+, MongoDB (local ou Atlas) e um projeto no [Google Cloud Console](https://console.cloud.google.com/) com credenciais OAuth 2.0.

### 1. Back-end

```bash
cd server
npm install
cp .env.example .env   # preencha os valores
npm start
```

Variáveis do `.env`:

| Variável | Descrição |
|---|---|
| `PORT` | Porta da API (ex.: 5000) |
| `MONGO_URI` | Conexão com o MongoDB |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Credenciais OAuth do Google |
| `JWT_SECRET` | Chave para assinar os tokens (gere com `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`) |
| `CLIENT_URL` | Endereço do front-end (ex.: http://localhost:3000) |

> **Atenção:** no código atual, a URL de callback do Google (`server/config/passport.js`) e a URL base da API no front-end (`client/src/api/axiosInstance.js`) apontam para o ambiente de produção. Para rodar localmente, troque as duas para `http://localhost:5000` e cadastre `http://localhost:5000/auth/google/callback` como URI de redirecionamento autorizada no Google Cloud.

### 2. Front-end

```bash
cd client
npm install
npm start
```

Acesse http://localhost:3000.

### 3. Criar o primeiro administrador

Todo usuário novo entra como Respondente. Faça o primeiro login com sua conta Google e, no MongoDB, altere o campo `role` desse usuário para `SurveyAdmin`. A partir daí, a promoção dos demais é feita pela tela de gerenciamento de usuários.

## Próximos passos

- Testes automatizados (Jest no back-end e React Testing Library no front-end)
- Datas de início e fim das pesquisas
- Exportação dos resultados em CSV/PDF
- Validação de dados com Joi ou Zod

## Autor

**Thallys** — Desenvolvedor Full Stack (PHP/Laravel e JavaScript)
[GitHub](https://github.com/thallys97)

## Licença

Distribuído sob a licença ISC.
